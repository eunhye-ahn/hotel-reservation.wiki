# 멱등키 (Idempotency Key) & Redis Object 직렬화 설정

---

## 1. 멱등키란?

같은 요청이 여러번 와도 딱 한번만 처리하도록 하는 키

### 왜 필요한가?
1. 버튼 중복 클릭 → 같은 요청 여러번 전송
2. 네트워크 오류로 재시도 → 중복 처리 위험
3. 결제가 엮이면 돈이 두번 빠질 수도 있음

### 클라이언트가 키를 만드는 이유
서버가 만들면 요청 자체가 멱등하지 않음
→ 클라이언트가 UUID로 생성해서 요청에 포함

---

## 2. Redis 저장 구조

key   : idempotency:{reservationKey}
value : {
    status      : processing | completed | failed
    userId      : 다른 유저가 같은 키 쓰는 거 방지
    requestHash : 요청 본문 해시 (변조 감지)
    createdAt   : 생성 시간
}
TTL : 24시간

---

## 3. 흐름

클라이언트가 reservationKey(UUID) 생성
        ↓
POST /v1/reservations 요청
        ↓
tryProcessing() - Redis SET NX 선점 시도
        ↓
┌── true (선점 성공) → process() 예약 처리
│       ├── 성공 → complete() → processing → completed
│       └── 실패 → fail()    → processing → failed
│
└── false (이미 있음) → handleDuplicate()
        ├── userId 다름      → 403
        ├── requestHash 다름 → 422
        ├── processing       → 409 (처리 중)
        ├── completed        → 200 (이전 결과 반환)
        └── failed           → 500

---

## 4. SET NX가 동시성을 해결하는 이유

요청A ──┐
        ├──→ SET idempotency:abc "processing" NX
요청B ──┘

결과:
요청A → OK  (선점 성공) → 처리 진행
요청B → nil (이미 있음) → 409

Redis는 싱글스레드 → SET NX가 원자적으로 실행
→ "둘 다 OK"가 절대 나올 수 없음

---

## 5. 3중 방어선

Redis SET NX  → 중복 요청 조기 차단
낙관적 락     → 동시 수정 충돌 감지
DB UNIQUE     → 최후 방어선 (Redis 죽어도 중복 저장 방지)

각자 막는 케이스가 달라서 역할이 겹치지 않음

---

## 6. Redis Object 직렬화 설정

### 왜 설정이 필요한가?

RedisTemplate<String, String> → Spring Boot 자동생성
RedisTemplate<String, Object> → 직접 빈 등록 필요 + 직렬화 설정 필요

---

### 막혔던 흐름과 해결

### 문제 1. LocalDateTime 직렬화 실패

오류: Java 8 date/time type LocalDateTime not supported

원인: new ObjectMapper()는 기본 설정만 있음
      → JavaTimeModule 없음
      → Spring MVC yml 설정은 Redis ObjectMapper에 안 먹힘

해결:
ObjectMapper objectMapper = new ObjectMapper();
objectMapper.registerModule(new JavaTimeModule());
objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);

---

### 문제 2. LinkedHashMap 캐스팅 실패

오류: LinkedHashMap cannot be cast to IdempotencyValue

원인: 타입 정보(@class) 없이 저장하면
      꺼낼 때 Jackson이 클래스를 모름
      → LinkedHashMap으로 반환

해결: get()에서 convertValue로 변환
IdempotencyValue idempotencyValue = redisObjectMapper.convertValue(value, IdempotencyValue.class);

---

### 문제 3. activateDefaultTyping 충돌

오류: need Array value to contain WRAPPER_ARRAY type information

원인: activateDefaultTyping이 WRAPPER_ARRAY 방식으로 저장
      → 다른 ObjectMapper로 역직렬화 시 충돌

해결: activateDefaultTyping 제거
      대신 get()에서 convertValue 사용