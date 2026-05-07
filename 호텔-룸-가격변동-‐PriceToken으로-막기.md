## 호텔 룸 가격변동 - PriceToken으로 막기

### 문제
예약폼 진입 후 결제 시점 사이에 가격이 변동될 수 있음.
프론트에서 가격을 넘기면 위조 가능성 존재.

### 해결 방법 - PriceToken (Redis)

**흐름**
1. 예약폼 진입 시 서버에서 가격 계산 후 PriceToken 발급 (TTL 10분)
2. 결제 시 PriceToken을 같이 전송
3. 서버에서 토큰 유효성 검사
   - 토큰 없음 → 404 (만료 또는 미발급)
   - 유효하면 토큰의 totalPrice로 예약 생성
4. 사용된 토큰은 즉시 삭제 (일회성)

### Redis 구조
| 필드 | 값 |
|---|---|
| key | priceToken:{UUID} |
| value | totalPrice |
| TTL | 10분 |

### 가격 계산 방식
- 체크인 ~ 체크아웃 전날까지 날짜별 Rate 합산
- totalDemandRate(기간 합산) * numberOfRooms = totalPrice
- Redis에 totalPrice 저장

### 가격 위조 방지
- 프론트에서 가격을 받지 않음
- 서버가 Redis에서 직접 totalPrice를 꺼내서 사용
- 프론트에서 가격 조작 불가

### DB 방식 대비 장점
- TTL 설정으로 만료 토큰 자동 삭제 (스케줄러 불필요)
- 메모리 기반이라 조회 빠름
- 별도 테이블 불필요
- 이미 멱등키에서 Redis 사용 중으로 일관성 유지