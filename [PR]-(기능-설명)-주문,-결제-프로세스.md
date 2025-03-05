주문 결제 플로우 입니다.

![order-final drawio](https://github.com/user-attachments/assets/7ad46bb4-686d-49ca-b599-8e299197a9c0)

1. 주문 결제하기
    1. 사용자가 결제수단을 선택한 뒤, 결제하기를 눌렀을 때 주문정보를 먼저 생성합니다.
    2. 주문요청 메뉴들을 검증하면서 주문정보와 결제정보를 생성하고, 주문번호 등을 응답합니다.
<img src="https://github.com/user-attachments/assets/b0a9f16c-90f2-4143-95d0-f86ea8487ca8" width="215" height="465"/>

2. 사용자 PG 결제
    1. 생성된 주문 정보를 바탕으로 사용자가 PG 결제를 진행합니다.
<img src="https://github.com/user-attachments/assets/6037fc80-f65b-47fa-a99e-eff3ef46c07c" width="215" height="465"/>

3. 결제 승인요청
    1. 사용자가 PG 결제를 끝내면 서버에서 결제에 대한 최종 승인을 PG사에 요청합니다.
    2. 정상 승인 및 커밋이 완료되면 주문이벤트를 점주서버로 전송합니다. (Redis Pub/Sub)
    3. 점주서버는 연결된 점주에게 주문정보 SSE 알림을 보냅니다.
<img src="https://github.com/user-attachments/assets/1135c812-ff17-4131-bc06-d64e8626d1ec" width="215" height="465"/>

---

PG 승인내역 - PAY200 핀테크팀
<img src="https://github.com/user-attachments/assets/24c9ef5c-f8d5-4df5-be16-7ba83c02f030" width="1010" alt="image"/>

PG 승인내역 - 토스페이먼츠
<img src="https://github.com/user-attachments/assets/2d0fdf7c-bc20-4d9a-afba-683c0c575738" width="1582" alt="image"/>

