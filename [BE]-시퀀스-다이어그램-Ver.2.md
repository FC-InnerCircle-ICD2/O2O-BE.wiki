```
시퀀스 다이어그램 브레인 스토밍
```
## 회원 (member)
<img width="1220" alt="image" src="https://github.com/user-attachments/assets/aa319719-6f3e-4aa4-a3d4-3e8c9142b4ae" />
<img width="1220" alt="image (1)" src="https://github.com/user-attachments/assets/75e1d855-ed16-430d-9c2b-3cb008a8691a" />

### 질문 사항
#### 멘토닝 회사에서의 로그인 방식은 어떻게 구현되어 있는지

---

## 주문 (order)
<img width="1220" alt="image (1)" src="https://github.com/user-attachments/assets/429f94ab-1f44-4e65-9857-a76ad1b71c40" />

### 질문 사항
#### 주문에 대해서 주문이 진행 중에 따라 `조리중`, `배달 시작`, `배달 완료` 등의 상태 변경은 SSE 로 처리하는 것이 좋은지, 주기적인 요청을 통해 상태를 변경해주는 것이 좋은지

### 멘토링 코멘트
- 정석적인 시퀀스 다이어그램.
- 다만, DB 가 표현되어 있지 않아서 주문 요청이 들어오면 주문을 언제 처리해서 저장을 하는 것인지 잘 모르겠다. 그래서 DB 를 추가해서 저장 같은 것을 표현해주면 좋을 것 같다. 

---

## 매장 (store)
<img width="1220" alt="image (1)" src="https://github.com/user-attachments/assets/bb8f5499-c43a-4bc8-a2b6-4abf7a7557a8" />

### 질문 사항
#### 1. 가게 정보 조회 할 때 RDB를 둬야 할 것인가, 아니면 단건 조회에 대해서 mongoDB 로 처리가 가능할 거 같은데 mongoDB 로 진행해도 괜찮을지
mongoDB 를 검색 용도로 사용하려고 하는거 같은데, 용량과 비용의 차이일 거 같다. 가게 정보 조회를 한다고 했을 때 부하가 심하게 걸릴 거 같진 않다. 매장이라는 전체적인 데이터(상세 정보, 사업자등록번호 등 등)를 저장하는 값이 매장 하나에 몇 바이트인지 예상해서 용량이 얼만큼 나오는지 확인해보고 비용 계산하여 mongoDB 를 사용할 것인지, RDB 를 사용할 것인지 고민할 거 같다.

#### 2. 유저 주변 가게 정보 조회(key, user, 가게종류) 할 때 redis를 통한 캐시가 가능한지
redis key에 user 를 넣는 것은 비효율적인 거 같다. 한 명의 user 가 여러 번 검색하는 것은 가게 종류도 바뀔 것이기 때문에 사실 캐싱에 큰 의미가 없을 거 같다. 그래서 이 부분은, 위치 기반을 우선적으로 생각할 거 같다. redis key 를 유저로 잡는 것이 아니라 같은 위치에 있는 유저들은 비슷한 검색 결과를 보여줘도 될 거 같다는 생각을 했다. 이럴 때 많이 사용하는 방법이 `위치 기반 알고리즘`이 있다. [군집 분석](https://namu.wiki/w/%EA%B5%B0%EC%A7%91%20%EB%B6%84%EC%84%9D)   

위치 기반 알고리즘보다 쉬운 방법은 위치 또는 주소 중에 `동`, `구` 와 같은 것이 있으면 이것을 redis 키로 사용하는 방법이다. 그래서 redis key를 잡을 때 위치를 key로 잡을 것 같다.

### 멘토링 코멘트
캐시 Hit 와 Miss 를 각각 나눠놓은 것이 좋은 거 같다.

---

## 리뷰 (review)
<img width="1220" alt="image (1)" src="https://github.com/user-attachments/assets/83187f27-4676-434e-9f61-c1ec1662bc71" />

### 멘토링 코멘트
서비스가 하나의 어플리케이션에 있는건지 API 통신인지를 구별해주면 좋을 것 같다.
