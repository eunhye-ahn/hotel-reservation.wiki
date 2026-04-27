예약 완료 이벤트 기반으로
```
예약 확정
      ↓
Kafka에 "예약완료" 이벤트 발행
      ↓
┌─────────────────────────┐
↓           ↓             ↓
이메일 발송  Redis 캐시 갱신  결제 처리
(Debezium 대신 직접 구현)
```


단계별로 구현
```
1단계  예약 완료 → Kafka 이벤트 발행
2단계  이메일 발송 Consumer 구현
3단계  Redis 캐시 갱신 Consumer 구현
4단계  Debezium으로 CDC 구현
```

```
Kafka Producer  → 이벤트 발행
Kafka Consumer  → 이벤트 구독
Redis 연동      → 캐시 갱신
Debezium        → CDC 자동화
Docker Compose  → 전체 인프라 세팅
```