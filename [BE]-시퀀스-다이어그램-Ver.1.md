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

## 박수현
<img width="1220" alt="스크린샷 2025-01-02 오후 10 15 29" src="https://github.com/user-attachments/assets/f4c53e8c-63fd-4b30-9101-e071d9339357" />


## 신용진
<img width="1220" alt="image (4)" src="https://github.com/user-attachments/assets/9fcf21bd-bbae-48ac-87b8-f6af12eb22f4" />   

## 강민성
<img width="1220" alt="image" src="https://github.com/user-attachments/assets/aa319719-6f3e-4aa4-a3d4-3e8c9142b4ae" />
<img width="1220" alt="image (1)" src="https://github.com/user-attachments/assets/75e1d855-ed16-430d-9c2b-3cb008a8691a" />
<img width="1220" alt="image (2)" src="https://github.com/user-attachments/assets/2e80f39d-958a-4d8d-ac8e-96d05a6cfd6c" />
<img width="1220" alt="image (3)" src="https://github.com/user-attachments/assets/a0df6390-4eff-4e79-9e29-114e89a2e024" />
<img width="1220" alt="image (4)" src="https://github.com/user-attachments/assets/9c80419b-79e3-46b6-9721-48933629b4e9" />
