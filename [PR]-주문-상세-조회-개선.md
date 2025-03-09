주문상세 정보를 보여주기 위해서는 많은 정보가 필요합니다. `주문정보` `메뉴정보` `결제정보` `배달정보` …   

![image](https://github.com/user-attachments/assets/e027cc4e-7fb4-4ceb-b6e0-02cd9c74977c)
```json
{
  "status": 200,
  "message": "OK",
  "data": {
    "orderId" : "F251232323-12321323",
    "storeName" : "파스타집이야",
    "status" : {
      "code" : "S2",
      "desc" : "주문접수"
    },
    "orderTime" : "2025-01-13 10:20:30.123456",
    "deleted" : false,
    "deliveryCompleteTime" : null,
    "tel" : "010-1234-5678",
    "roadAddress" : "서울특별시 구구구 동동동 123-4",
    "jibunAddress" : "서울특별시 구구구 경리단길 123",
    "detailAddress" : "401호",
    "excludingSpoonAndFork": false,
    "requestToRider": "문 앞에 두고 벨 눌러주세요.",
    "paymentPrice" : 39400,
    "orderPrice" : 38900,
    "deliveryPrice" : 500,
    "type" : {
      "code" : "T1",
      "desc" : "배달"
    },
    "paymentId" : 1,
    "paymentType" : {
      "code" : "P1",
      "desc" : "카카오페이"
    },
    "orderMenus" : [
      {
        "id" : 1,
       ...

```

## 조인 연산으로 인한 성능저하
```SQL
SELECT *
FROM orders o LEFT JOIN order_menu om ON ...
              LEFT JOIN order_menu_option_group omog ON ...
              LEFT JOIN order_menu om2 ON ...
              LEFT JOIN payment p ON ...
```
그러기 위해서는 주문 테이블 기준으로 `조인 연산`을 필요로 하게 되었고, 주문 데이터가 많아질 경우 성능 저하로 이어질 것이라 생각했습니다.

## 역정규화를 통한 모델링
그래서 조회 성능을 높이기 위해서 `단일 도큐먼트`로 역정규화를 진행했습니다. 이렇게 해서 주문 상세 내역 정보를 가져오기 위해서는, 단순하게 주문 아이디 기반 조회 연산으로 쿼리되도록 개선했습니다.
```SQL
db.orderDetails.find({"orderId" : "20250227-EB2A27FF"});
```

## 동기화는 어떻게 했을까?
### 주문 도메인 생명주기
주문은 `주문 생명주기`에서만 도메인 변경이 발생합니다.   

![image (1)](https://github.com/user-attachments/assets/634ff754-6827-4ab5-9c76-182f240769bd)

### 데이터 동기화
주문 도메인 생명주기에 발생하는 도메인 이벤트를 통해 데이터 동기화를 진행했습니다. 결과적으로 `빨간색`으로 표시한 주문 요청은 RDBMS 에 정규화시켜 저장하면서 데이터 정합성을 보장하고, `초록색`으로 표시한 주문 요청은 역정규화를 통해, 조회 성능을 위한, MongoDB 에 저장하도록 개선했습니다.

![image (2)](https://github.com/user-attachments/assets/dba37ec6-229e-41a7-9cf7-2dac01acdb63)
