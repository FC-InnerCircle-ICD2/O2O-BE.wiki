## ERD 문서화
### ⚠️ 변경사항
변경 사항이 있는 경우 `ERD`와 `상세 설명`을 수정하고 변경 내용을 적어주세요. 변경 내용 작성 예시)   
`1. 25-01-12 22:30 : TB_ORDER 테이블 DELIVERY_TIME 컬럼 추가`   
`2. 25-01-13 09:10 : TB_STORE 스키마 STORE_ID 명칭 변경`   
`3. 25-01-13 22:00 : ORDER쪽 ID 타입들 String/Long->Long 변경, 가격/수량 String->Long 변경`    
`4. 25-01-19 13:30 : ORDER 테이블 ORDER_SUMMARY (주문내용요약) 컬럼 추가`

### 🏷️ 엔티티 목차
* **[Order ERD](#-order-erd)**
* **[Payment ERD](#-payment-erd)**
* **[Store ERD](#-store-erd)**
* **[Cart ERD](#-cart-erd)**
* **[Review ERD](#-review-erd)**
* **[Member ERD](#-member-erd)**

---

### 📚 Order ERD
```mermaid
erDiagram
    ORDER {
        VARCHAR ID "주문ID"
        VARCHAR STORE_ID "점포ID"
        VARCHAR STORE_NAME "점포이름"
        VARCHAR STORE_IMAGE_THUMBNAIL "점포이미지"
        BIGINT USER_ID "사용자ID"
        VARCHAR ROAD_ADDRESS "도로명주소"
        VARCHAR JIBUN_ADDRESS "지번주소"
        VARCHAR DETAIL_ADDRESS "상세주소"
        VARCHAR TEL "핸드폰번호"
        VARCHAR ORDER_SUMMARY "주문내용요약"
        VARCHAR STATUS "주문상태"
        TIMESTAMP ORDER_TIME "주문시간"
        VARCHAR TYPE "배송여부"
        BIGINT PAYMENT_ID "결제ID"
        BOOLEAN IS_DELETED "삭제여부"
        TIMESTAMP DELIVERY_COMPLETE_TIME "배달완료시간"
        BIGINT ORDER_PRICE "주문금액"
        BIGINT DELIVERY_PRICE "배송금액"
        BIGINT PAYMENT_PRICE "결제금액"
        BOOLEAN EXCLUDING_SPOON_AND_FORK "수저, 포크 포함 여부"
        VARCHAR REQUEST_TO_RIDER "라이더에게 요청 사항"
    }

    ORDER_MENU {
        BIGINT ID "주문메뉴ID"
        VARCHAR ORDER_ID "주문ID"
        VARCHAR MENU_ID "메뉴ID"
        VARCHAR MENU_NAME "메뉴이름"
        BIGINT MENU_QUANTITY "메뉴수량"
        BIGINT MENU_PRICE "메뉴가격"
        BIGINT TOTAL_PRICE "총가격"
    }
```
```mermaid
erDiagram
    ORDER_MENU_OPTION_GROUP {
        BIGINT ID "주문메뉴옵션그룹ID"
        BIGINT ORDER_MENU_ID "주문메뉴ID"
        VARCHAR ORDER_MENU_OPTION_GROUP_NAME "주문메뉴옵션그룹이름"
    }

    ORDER_MENU_OPTION {
        BIGINT ID "주문메뉴옵션ID"
        BIGINT ORDER_OPTION_GROUP_ID "주문메뉴옵션그룹ID"
        VARCHAR MENU_OPTION_NAME "메뉴옵션이름"
        BIGINT MENU_OPTION_PRICE "메뉴옵션가격"
    }
```

### 📋 Order 상세 설명
#### ORDER
| 컬럼명          | 데이터 타입  | 설명           |
|-----------------|--------------|----------------|
| ID              | VARCHAR (PK) | 주문ID         |
| STORE_ID        | VARCHAR      | 점포ID         |
| STORE_NAME      | VARCHAR      | 점포이름       |
| STORE_IMAGE_THUMBNAIL | VARCHAR | 점포이미지    |
| USER_ID         | BIGINT       | 사용자ID       |
| ROAD_ADDRESS    | VARCHAR      | 도로명주소     |
| JIBUN_ADDRESS   | VARCHAR      | 지번주소       |
| DETAIL_ADDRESS  | VARCHAR      | 상세주소       |
| TEL             | VARCHAR      | 핸드폰번호     |
| ORDER_SUMMARY   | VARCHAR      | 주문내용요약   |
| STATUS          | VARCHAR      | 주문상태       |
| ORDER_TIME      | TIMESTAMP    | 주문시간       |
| TYPE            | VARCHAR      | 배송여부       |
| PAYMENT_ID      | BIGINT       | 결제ID         |
| IS_DELETED      | BOOLEAN      | 삭제여부       |
| DELIVERY_COMPLETE_TIME   | TIMESTAMP | 배달완료시간 |
| ORDER_PRICE     | BIGINT       | 주문금액       |
| DELIVERY_PRICE  | BIGINT       | 배송금액       |
| PAYMENT_PRICE   | BIGINT       | 결제금액       |
| EXCLUDING_SPOON_AND_FORK | BOOLEAN | 수저, 포크 포함 여부 |
| REQUEST_TO_RIDER | VARCHAR | 라이더에게 요청 사항 |

#### ORDER_MENU
| 컬럼명              | 데이터 타입 | 설명           |
|---------------------|-------------|----------------|
| ID                  | BIGINT (PK) | 주문메뉴ID     |
| ORDER_ID            | VARCHAR     | 주문ID         |
| MENU_ID             | VARCHAR     | 메뉴ID         |
| MENU_NAME           | VARCHAR     | 메뉴이름       |
| MENU_QUANTITY       | BIGINT      | 메뉴수량       |
| MENU_PRICE          | BIGINT      | 메뉴가격       |
| TOTAL_PRICE         | BIGINT      | 총가격         |

#### ORDER_MENU_OPTION_GROUP
| 컬럼명                  | 데이터 타입  | 설명               |
|-------------------------|-------------|--------------------|
| ID                      | BIGINT (PK) | 주문메뉴옵션그룹ID  |
| ORDER_MENU_ID           | BIGINT      | 주문메뉴ID          |
| ORDER_MENU_OPTION_GROUP_NAME | VARCHAR | 주문메뉴옵션그룹이름 |

#### ORDER_MENU_OPTION
| 컬럼명                  | 데이터 타입 | 설명               |
|-------------------------|-------------|--------------------|
| ID                      | BIGINT (PK) | 주문메뉴옵션ID     |
| ORDER_OPTION_GROUP_ID   | BIGINT      | 주문메뉴옵션그룹ID |
| MENU_OPTION_NAME        | VARCHAR     | 메뉴옵션이름       |
| MENU_OPTION_PRICE       | BIGINT      | 메뉴옵션가격       |

---

### 📚 Payment ERD
```mermaid
erDiagram
    PAYMENT {
        BIGINT  ID "결제ID"
        VARCHAR TYPE "PG사"
        BIGINT  PAYMENT_PRICE "결제금액"
        VARCHAR STATUS "결제상태"
        VARCHAR PG_KEY "PG사 키"
    }

    REFUNDS {
        BIGINT ID "환불ID"
        VARCHAR STATUS "환불상태"
        VARCHAR ORDER_ID "주문ID"
        BIGINT ORDER_PRICE "주문금액"
        BIGINT PAYMENT_ID "결제ID"
    }
```

### 📋 Payment 상세 설명
#### PAYMENT
| 컬럼명                  | 데이터 타입 | 설명         |
|-------------------------|-------------|--------------|
| ID                      | BIGINT (PK) | 결제ID       |
| TYPE                    | VARCHAR     | PG사         |
| PAYMENT_PRICE           | BIGINT      | 결제금액     |
| STATUS                  | VARCHAR     | 결제상태     |
| PG_KEY                  | VARCHAR     | PG사 키      |

#### REFUNDS
| 컬럼명                  | 데이터 타입 | 설명         |
|-------------------------|-------------|--------------|
| ID                      | BIGINT (PK) | 환불ID       |
| STATUS                  | VARCHAR     | 환불상태     |
| ORDER_ID                | VARCHAR     | 주문ID       |
| ORDER_PRICE             | BIGINT      | 주문금액     |
| PAYMENT_ID              | BIGINT      | 결제ID       |

---

### 📚 Store ERD
<img width="900" height="700" alt="image (1)" src="https://github.com/user-attachments/assets/33c5f473-9556-40a9-9288-da6bc4c17735" />

### 📋 Store 상세 설명
#### StoreDocument
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| id                    | String (PK) | 점포ID         |
| name                  | String      | 점포이름       |
| address               | String      | 점포주소       |
| latitude              | NumberDouble      | 위도           |
| longitude             | NumberDouble      | 경도           |
| border                | NumberInt   | 주문범위       |
| ownerId               | String      | 점포주         |
| tel                   | String      | 전화번호       |
| imageThumbnail        | String      | 이미지썸네일   |
| imageMain             | String      | 상세이미지     |
| status                | String      | 가게상태       |
| breakTime             | String      | 브레이크타임   |
| roadAddress           | String      | 도로명주소     |
| jibunAddress          | String      | 지번주소       |
| category              | String      | 카테고리       |
| storeMenuCategoryDocument | Array   | 메뉴카테고리   |

#### StoreMenuCategoryDocument
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| id                    | String (PK) | 메뉴카테고리ID |
| name                  | String      | 이름           |
| storeId               | String      | 점포ID         |
| menuDocument          | Array       | 메뉴           |
| order                 | NumberLong  | 순서           |

#### MenuDocument
| 컬럼명                | 데이터 타입 | 설명            |
|-----------------------|-------------|----------------|
| id                    | String (PK) | 메뉴ID         |
| name                  | String      | 이름           |
| price                 | NumberLong  | 가격           |
| desc                  | String      | 설명           |
| imgUrl                | String      | 이미지         |
| isSoldOut             | String      | 품절여부       |
| isHided               | String      | 숨김여부       |
| storeId               | String      | 점포ID         |
| menuOptionGroupDocument | Array     | 옵션그룹       |
| order                 | NumberLong  | 순서           |

#### MenuOptionGroupDocument
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| id                    | String (PK) | 옵션그룹ID     |
| name                  | String      | 이름           |
| menuId                | String      | 메뉴ID         |
| minSel                | NumberInt   | 최소개수       |
| maxSel                | NumberInt   | 최대개수       |
| menuOptionDocument    | Array       | 옵션           |
| order                 | NumberLong  | 순서           |

#### MenuOptionDocument
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| id                    | String (PK) | 옵션ID         |
| name                  | String      | 이름           |
| price                 | NumberLong  | 가격           |
| menuOptionGroupId     | String      | 메뉴옵션그룹ID |
| isSoldOut             | Boolean     | 품절여부       |
| order                 | NumberLong  | 순서           |

---

### 📚 Cart ERD
![image](https://github.com/user-attachments/assets/2d31f9cd-a870-44b2-99f9-b679b65f8c26)

### 📋 Cart 상세 설명
#### CartDocument
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| _id                   | String (PK) | 장바구니ID     |
| userId                | NumberLong  | 사용자ID       |
| storeId               | String      | 점포ID         |
| cartMenuDocuments     | Array       | 장바구니메뉴   |

#### CartMenuDocument
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| sequence              | NumberLong  | 장바구니순서   |
| menuId                | String      | 메뉴ID         |
| quantity              | NumberLong  | 수량           |
| cartMenuOptionGroupDocuments | Array | 장바구니메뉴옵션그룹 |

#### CartMenuOptionGroupDocument
| 컬럼명                | 데이터 타입 | 설명                   |
|-----------------------|-------------|------------------------|
| groupId               | String      | 장바구니메뉴옵션그룹ID |
| optionIds             | Array       | 메뉴옵션               |

---

### 📚 Review ERD
```mermaid
erDiagram
    REVIEW {
        BIGINT ID "리뷰ID"
        VARCHAR ORDER_ID "주문ID"
        BIGINT USER_ID "사용자ID"
        VARCHAR STORE_ID "점포ID"
        VARCHAR CLIENT_REVIEW_CONTENT "리뷰내용"
        BIGINT TOTAL_SCORE "리뷰점수"
        BIGINT TASTE_SCORE "맛점수"
        BIGINT AMOUNT_SCORE "양점수"
        VARCHAR REPRESENTATIVE_IMAGE_URI "리뷰이미지"
        VARCHAR DELIVERY_QUALITY "배달퀄리티"
        BIGINT ADMIN_USER_ID "점주ID"
        VARCHAR ADMIN_REVIEW_CONTENT "점주리뷰내용"
        TIMESTAMP ADMIN_REVIEWED_AT "점주리뷰시간"
    }
```

### 📋 Review 상세설명
#### REVIEW
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| ID                    | BIGINT (PK) | 리뷰ID         |
| ORDER_ID              | VARCHAR     | 주문ID         |
| USER_ID               | BIGINT      | 사용자ID       |
| STORE_ID              | VARCHAR     | 점포ID         |
| CLIENT_REVIEW_CONTENT | VARCHAR     | 리뷰내용       |
| TOTAL_SCORE           | BIGINT      | 리뷰점수       |
| TASTE_SCORE           | BIGINT      | 맛점수         |
| AMOUNT_SCORE          | BIGINT      | 양점수         |
| REPRESENTATIVE_IMAGE_URI | VARCHAR  | 리뷰이미지     |
| DELIVERY_QUALITY      | VARCHAR     | 배달퀄리티     |
| ADMIN_USER_ID         | BIGINT      | 점주ID         |
| ADMIN_REVIEW_CONTENT  | VARCHAR     | 점주리뷰내용   |
| ADMIN_REVIEWED_AT     | TIMESTAMP   | 점주리뷰시간   |

---

### 📚 Member ERD
```mermaid
erDiagram
    MEMBERS {
        BIGINT ID "사용자ID"
        String ROLE "권한"
        String STATE "상태"
        String SIGN_NAME "아이디"
        String PASSWORD "비밀번호"
        String USER_NAME "실명"
        String NICK_NAME "닉네임"
        String PHONE "핸드폰번호"
    }

    FAVORITES {
        BIGINT ID "찜ID"
        BIGINT USER_ID "사용자ID"
        VARCHAR STORE_ID "점포ID"
    }
```

### 📋 Member 상세설명
#### MEMBERS
| 컬럼명              | 데이터 타입 | 설명           |
|---------------------|-------------|----------------|
| ID                  | BIGINT (PK) | 사용자ID       |
| ROLE                | VARCHAR     | 권한           |
| STATE               | VARCHAR     | 상태           |
| SIGN_NAME           | VARCHAR     | 아이디         |
| PASSWORD            | VARCHAR     | 비밀번호       |
| USER_NAME           | VARCHAR     | 실명           |
| NICK_NAME           | VARCHAR     | 닉네임         |
| PHONE               | VARCHAR     | 핸드폰번호     |

#### FAVORITES
| 컬럼명              | 데이터 타입 | 설명           |
|---------------------|-------------|----------------|
| ID                  | BIGINT (PK) | 찜ID           |
| USER_ID             | BIGINT      | 사용자ID       |
| STORE_ID            | VARCHAR     | 점포ID         |