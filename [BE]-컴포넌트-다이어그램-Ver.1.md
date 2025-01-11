```
컴포넌트 다이어그램 브레인 스토밍
```
## 박희찬
<img alt="image" src="https://github.com/user-attachments/assets/c348ad03-93f1-4666-b3bc-d14bebd88a52" />

### 멘토링 코멘트
- `이벤트를 놓쳤을 때 어떻게 할까?` 에 대한 부분도 설계에 필요할 거 같다.
- `파란색 부분(async 하거나 이벤트 리스너)`은 실패한 경우에 시퀀스도 표현하면 좋을 거 같다.
- `검색`, `주문`, `로그인`으로 액션이 나눠져 있는데 해당 액션의 화살표 색깔을 동일하게 가져가면 좋을 거 같다.
- 검색 트래픽이 들어왔을 때, Redis 에 계속 업데이트하는 것보다 MongoDB, ElasticSearch 를 바라보고 이중적으로 사용하는 것이 좋을 거 같다.
- 동일한 트랜잭션으로 묶여있는 건 동일한 화살표 색으로 표현하면 좋을 거 같다. 예를 들어, DB 조회에 실패했을 때 트랜잭션 롤백을 해줘야 하는 경우, 결제 요청이 들어왔을 때 실패를 하는 경우를 표현해 주는 것이 좋을 거 같다.

---

## 한해용
<img width="1220" alt="image (4)" src="https://github.com/user-attachments/assets/41785d1e-ea4f-4b0b-bac8-c515bdc45355" />

### 멘토링 코멘트
- 멘토링 코멘트 없음

---

## 최해혁
<img width="1220" alt="image (4)" src="https://github.com/user-attachments/assets/c9849698-b8a3-4eb2-926d-b9fcc0db988d" />   

```
추가 관계   
1. Order Service <--> Caching Service : 주문 데이터를 캐싱하여 빠르게 조회   
2. Search Service <---> Caching Service : 검색 결과를 캐싱하여 빠르게 응답   
3. Notification Service <---> Order Service : 주문 상태 변경 시 실시간 알림 전송   
4. Search Service <---> Geo Database : 위치 기반 데이터 검색 요청 및 응답   
```

### 멘토링 코멘트
- 어떤 내용인지 이해하기 어렵다.

---

## 신용진
<img width="1220" alt="image (4)" src="https://github.com/user-attachments/assets/f2d4b311-a1ef-421b-8bab-8be32d0f3574" />

### 멘토링 코멘트
- 모듈 간의 의존 관계를 표현해보려고 하신거 같은데, 한눈에 봤을 때 이해하기 어려운 것 같다. “하나의 네모 박스는 모듈이다” 정도만 명시해놔도 될 거 같다. 

---

## 박수현
<img alt="스크린샷 2024-12-28 오후 1 58 55" src="https://github.com/user-attachments/assets/2f401c62-786a-4e2f-819b-5bfdc6bdf19c" />

### 멘토링 코멘트
- rdb, redis, mongoDB, frontEnd, 사용자, 점주 이러한 것들을 하나의 전체 다이어그램으로 넣어서 그려보면 훨씬 한눈에 서비스 파악이 될 거 같다.
- 아파트 설계를 한다면 아파트 한 동이 아닌 전체 아파트 단지 설계도 같은 느낌으로 진행해보면 좋을 거 같다.

---

## 강민성
<img width="1220" alt="image (6)" src="https://github.com/user-attachments/assets/2a7c67b8-456a-41e9-9b5a-97720deb069f" />

### 멘토링 코멘트
- 사용자와 점주 입장에서 어떤 컴포넌트를 사용하는지 각각 다를 거 같은데, 그런 것들을 표현해주면 좋을 거 같다.