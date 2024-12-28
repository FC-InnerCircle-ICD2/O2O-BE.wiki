# 🏠 [Home](https://github.com/FC-InnerCircle-ICD2/O2O-BE/wiki)
# 🔙 백엔드
## 📦 패키지 구조
```
📦 o2o
 ┣ 📂member
 ┃  ┣ 📂controller
 ┃  ┣ 📂service
 ┃  ┣ 📂repository
 ┃  ┣ 📂entity
 ┃  ┣ 📂dto
 ┃  ┗ 📂exception
 ┣ 📂order
 ┃  ┣ 📂controller
 ┃  ┣ 📂service
 ┃  ┣ 📂repository
 ┃  ┣ 📂entity
 ┃  ┣ 📂dto
 ┃  ┗ 📂exception
 ┣ 📂payment
 ┃  ┣ 📂controller
 ┃  ┣ 📂service
 ┃  ┣ 📂repository
 ┃  ┣ 📂entity
 ┃  ┣ 📂dto
 ┃  ┗ 📂exception
 ┣ 📂delivery
 ┃  ┣ 📂controller
 ┃  ┣ 📂service
 ┃  ┣ 📂repository
 ┃  ┣ 📂entity
 ┃  ┣ 📂dto
 ┃  ┗ 📂exception
 ┣ 📂store
 ┃  ┣ 📂controller
 ┃  ┣ 📂service
 ┃  ┣ 📂repository
 ┃  ┣ 📂entity
 ┃  ┣ 📂dto
 ┃  ┗ 📂exception
 ┣ 📂review
 ┃  ┣ 📂controller
 ┃  ┣ 📂service
 ┃  ┣ 📂repository
 ┃  ┣ 📂entity
 ┃  ┣ 📂dto
 ┃  ┗ 📂exception
 ┣ 📂notification
 ┃  ┣ 📂controller
 ┃  ┣ 📂service
 ┃  ┣ 📂repository
 ┃  ┣ 📂entity
 ┃  ┣ 📂dto
 ┃  ┗ 📂exception
 ┗ 📂common
    ┣ 📂config
    ┣ 📂util
    ┣ 📂error
    ┃  ┣ 📂handler
    ┃  ┣ 📂exception
    ┃  ┗ 📂errorcode
    ┗ 📂error
```
### 도메인별 상세 설명
#### 회원 (member)
```
controller: 계정 생성, 로그인/로그아웃, 프로필 관리 API 구현.
service: 회원 관련 비즈니스 로직.
repository: 회원 데이터 CRUD.
entity: 회원 엔티티 정의.
dto: 요청/응답 DTO 정의.
exception: 회원 관련 커스텀 예외 처리.
```
#### 주문 (order)
```
controller: 주문 생성, 조회, 취소 API 구현.
service: 주문 관련 비즈니스 로직.
repository: 주문 데이터 CRUD.
entity: 주문 엔티티 정의.
dto: 요청/응답 DTO 정의.
exception: 주문 관련 커스텀 예외 처리.
```
#### 결재 (payment)
```
controller: 주문 생성, 조회, 취소 API 구현.
service: 주문 관련 비즈니스 로직.
repository: 주문 데이터 CRUD.
entity: 주문 엔티티 정의.
dto: 요청/응답 DTO 정의.
exception: 주문 관련 커스텀 예외 처리.
```
#### 배달 (delivery)
```
controller: 배달 관련 API 구현.
service: 배달 관련 비즈니스 로직.
repository: 배달 데이터 CRUD.
entity: 배달 엔티티 정의.
dto: 요청/응답 DTO 정의.
exception: 배달 관련 커스텀 예외 처리.
```
#### 매장 (store)
```
controller: 매장 검색, 상품 등록, 매장 관리 API 구현.
service: 매장 관련 비즈니스 로직.
repository: 매장 데이터 CRUD.
entity: 매장 엔티티 정의.
dto: 요청/응답 DTO 정의.
exception: 매장 관련 커스텀 예외 처리.
```
### 리뷰 (review)
```
controller: 리뷰 등록, 조회, 답글, 삭제, 수정 API 구현.
service: 리뷰 관련 비즈니스 로직.
repository: 리뷰 데이터 CRUD.
entity: 리뷰 엔티티 정의.
dto: 요청/응답 DTO 정의.
exception: 리뷰 관련 커스텀 예외 처리.
```
### 알림 (notification)
```
controller: 주문 알림, 결제 알림, 리뷰 알림, 전체 알림 조회 API 구현.
service: 알림 관련 비즈니스 로직.
repository: 알림 데이터 CRUD.
entity: 알림 엔티티 정의.
dto: 요청/응답 DTO 정의.
exception: 알림 관련 커스텀 예외 처리.
```

### 공통 모듈 (common)
```
config: 공통 설정 (예: Spring Security, CORS 설정).
util: 공통적으로 사용하는 유틸리티 클래스.
error: 전역 예외 처리, 에러 코드 관리.
base: 공통적으로 상속되는 엔티티나 DTO 클래스 정의.
```

- 확장성 고려.
- 각 도메인은 독립적이며 기능 추가/변경 시 특정 패키지에 집중 가능.
- common 패키지는 모든 도메인에서 활용 가능한 공통 기능 제공.
- 도메인에 맞는 커스텀 예외 및 DTO 설계로 코드 품질 유지.