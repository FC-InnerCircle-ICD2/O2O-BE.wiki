```
시퀀스 다이어그램 브레인 스토밍
```
## 최해혁
![음식 주문 시스템 시퀀스 다이어그램](https://github.com/user-attachments/assets/6d81453e-112e-45fa-8d02-ba070aac9403)
```java
title 음식 주문 시스템 시퀀스 다이어그램

사용자(Client) -> Authentication Service: 로그인 요청 (아이디/비밀번호)
Authentication Service -> Main Database: 사용자 인증 정보 확인
Main Database --> Authentication Service: 사용자 정보 반환
Authentication Service --> 사용자(Client): 로그인 성공 (JWT 토큰 발급)

사용자(Client) -> Search Service: 음식점 검색 요청 (위치 정보 포함)
Search Service -> Caching Service: 캐시된 검색 결과 조회
Caching Service --> Search Service: 캐시된 데이터 없음
Search Service -> Geo Database: 위치 기반 음식점 데이터 검색
Geo Database --> Search Service: 음식점 검색 결과 반환
Search Service -> Caching Service: 검색 결과를 캐싱
Search Service --> 사용자(Client): 검색 결과 반환

사용자(Client) -> Order Service: 주문 생성 요청 (음식점 ID, 메뉴 정보, 사용자 정보 포함)
Order Service -> Authentication Service: 사용자 정보 검증 (JWT 토큰 확인)
Authentication Service --> Order Service: 사용자 인증 성공
Order Service -> Main Database: 주문 정보 저장
Order Service -> Payment Gateway: 결제 요청 (결제 정보 포함)
Payment Gateway --> Order Service: 결제 성공 응답
Order Service -> Main Database: 결제 상태 업데이트
Order Service -> Notification Service: 주문 상태 변경 알림 (WebSocket 전송)
Notification Service --> 사용자(Client): 주문 상태 알림 (결제 완료)

사용자(Client) -> Notification Service: 주문 상태 실시간 확인 요청
Notification Service -> Order Service: 최신 주문 상태 조회
Order Service -> Main Database: 주문 상태 확인
Main Database --> Order Service: 주문 상태 반환
Order Service --> Notification Service: 최신 주문 상태 반환
Notification Service --> 사용자(Client): 최신 주문 상태 실시간 반환
```

### 멘토링 코멘트
- `로그인`, `검색`, `주문 생성`과 같은 각각의 액션은 시퀀스 다이어그램을 쪼개서 그리는 것이 좋을 거 같다.
- 캐싱 서비스가 remote redis 인지 local cache인지 구분이 불가능하다. redis를 사용할거면 redis라고 표현해주는 것이 좋을 거 같다.
- 시퀀스 다이어그램의 주 목적 중 하나는 트랜잭션 관리라고 생각한다. 트랜잭션이 실패했을 때 롤백을 어디서부터 어디까지 할 건지를 나타내 주는 것이 시퀀스 다이어그램의 주 목적 중 하나라고 생각하기 때문에 조그마한 네모난 박스(트랜잭션 표시)로 표시를 해 주는 게 좋을 거 같다.
- 주문 상태 확인이 올 때마다 서비스를 통해서 db 체크하는 건 피크 타임 때 db 에 부하가 발생할 것이다. 그래서 중간에 cache를 사용하던지, db 를 덜 바라보는 방향으로 업그레이드하는 것이 좋을 거 같다.

---

## 박수현
<img width="1220" alt="스크린샷 2025-01-02 오후 10 15 29" src="https://github.com/user-attachments/assets/f4c53e8c-63fd-4b30-9101-e071d9339357" />

### 멘토링 코멘트
- 멘토링 코멘트 없음

---

## 신용진
<img width="1220" alt="image (4)" src="https://github.com/user-attachments/assets/9fcf21bd-bbae-48ac-87b8-f6af12eb22f4" />   

### 멘토링 코멘트
- 캐시가 빠져있는 거 같다. 비즈니스 로직 같은 느낌으로만 보여진다. 실제로 가게를 조회할 때 db 에서 조회를 할 건지 캐시에서 조회를 할 것인지 시퀀스로 그려보면 되게 좋을 거 같다. 회원, 가게, 주문, 배송, 리뷰를 각각의 애플리케이션 서비스로 나눠서 캐시 및 db 를 추가해서 그려보면 좋을 거 같다. 
- 공통적인 코멘트인데, 화살표 방향 표시 시에 함수 호출인 건지 API 통신인 건지, 웹소켓 통신인 건지 나타내주면 좋을 거 같다.

---

## 강민성
<img width="1220" alt="image" src="https://github.com/user-attachments/assets/aa319719-6f3e-4aa4-a3d4-3e8c9142b4ae" />
<img width="1220" alt="image (1)" src="https://github.com/user-attachments/assets/75e1d855-ed16-430d-9c2b-3cb008a8691a" />
<img width="1220" alt="image (2)" src="https://github.com/user-attachments/assets/2e80f39d-958a-4d8d-ac8e-96d05a6cfd6c" />
<img width="1220" alt="image (3)" src="https://github.com/user-attachments/assets/a0df6390-4eff-4e79-9e29-114e89a2e024" />
<img width="1220" alt="image (4)" src="https://github.com/user-attachments/assets/9c80419b-79e3-46b6-9721-48933629b4e9" />

### 멘토링 코멘트
- 역할별로 나눠서 각각 시퀀스를 그린 것이 좋은 거 같다.
- 트랜잭션 박스로 프로세스 시작부터 종료 지점까지 같이 명시해 주면 좋을 거 같다.
- 요청 성공과 실패와 같은 경우의 수를 표현할 때 섹션을 분리하여 표현해주면 좋을 거 같다.
- DB 는 있었는데, Cache 가 없다. Cache 를 사용하는 곳엔 Cache 를 포함하는 것도 좋지 않을까 생각한다.

---

## 한해용
<img width="1220" alt="image (4)" src="https://github.com/user-attachments/assets/fa3b3cf5-167d-4aad-91ea-aa2aedafb33c" />

### 멘토링 코멘트
- 트랜잭션 박스는 박스 첫 부분부터 시작을 해야한다. 트랜잭션 박스 중간에 화살표가 박혀있는 것은 보통 async 방식을 표현할 때 사용된다. 
- 트랜잭션 관리는 결제 부분 빼고는 다른 곳은 사실 필요가 없다.