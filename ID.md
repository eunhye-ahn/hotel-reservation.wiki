숫자 ID → 단순하고 빠름, 내부에서만 쓸 때 적합

UUID → 외부에 노출되는 ID, 보안이 중요할 때 사용(외부에서 추측가능한Id X)

커스텀 ID (U12345678) → 사람이 직접 읽고 써야 할 때 사용
```
Stripe (결제 서비스) 예시:
cus_xxxxx   → customer (고객)
pay_xxxxx   → payment (결제)
sub_xxxxx   → subscription (구독)
```


호텔아이디 : 숫자id (식별키) - 왜? 커스텀id로 안하고?
room아이디 : 커스텀id (프론트에서 객실정보 확인을 위해??)
reservation아이디 : uuid 멱등키 - 그럼 뭘로할까?
결제승인아이디 : 해시