## ERD 문서화
### ⚠️ 변경사항
변경 사항이 있는 경우 `ERD`와 `상세 설명`을 수정하고 변경 내용을 적어주세요. 변경 내용 작성 예시)   
`1. 25-01-12 22:30 : TB_ORDER 테이블 DELIVERY_TIME 컬럼 추가`   
`2. 25-01-13 09:10 : TB_STORE 스키마 STORE_ID 명칭 변경`   
`3. 25-01-13 22:00 : ORDER쪽 ID 타입들 String/Long->Long 변경, 가격/수량 String->Long 변경`    

---

### 📚 Order ERD
```mermaid
erDiagram
    ORDER {
        VARCHAR ID "주문ID"
        VARCHAR STORE_ID "점포ID"
        BIGINT USER_ID "사용자ID"
        VARCHAR ROAD_ADDRESS "도로명주소"
        VARCHAR JIBUN_ADDRESS "지번주소"
        VARCHAR DETAIL_ADDRESS "상세주소"
        VARCHAR TEL "핸드폰번호"
        VARCHAR STATUS "주문상태"
        TIMESTAMP ORDER_TIME "주문시간"
        VARCHAR TYPE "배송여부"
        BOOLEAN IS_DELETED "삭제여부"
        TIMESTAMP DELIVERY_COMPLETE_TIME "배달완료시간"
        BIGINT ORDER_PRICE "주문금액"
        BIGINT DELIVERY_PRICE "배송금액"
        BIGINT PAYMENT_PRICE "결제금액"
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
|-----------------|-------------|----------------|
| ID              | VARCHAR (PK) | 주문ID         |
| STORE_ID        | VARCHAR      | 점포ID         |
| USER_ID         | BIGINT       | 사용자ID       |
| ROAD_ADDRESS    | VARCHAR      | 도로명주소     |
| JIBUN_ADDRESS   | VARCHAR      | 지번주소       |
| DETAIL_ADDRESS  | VARCHAR      | 상세주소       |
| TEL             | VARCHAR      | 핸드폰번호     |
| STATUS          | VARCHAR      | 주문상태       |
| ORDER_TIME      | TIMESTAMP   | 주문시간       |
| TYPE            | VARCHAR      | 배송여부       |
| IS_DELETED      | BOOLEAN     | 삭제여부       |
| DELIVERY_COMPLETE_TIME   | TIMESTAMP | 배달완료시간 |
| ORDER_PRICE     | BIGINT        | 주문금액 |
| DELIVERY_PRICE  | BIGINT        | 배송금액 |
| DELIVERY_PRICE  | BIGINT        | 결제금액 |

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

### 📚 Store ERD
```mermaid
erDiagram
    TB_STORE {
        Long ID "점포ID"
        String NAME "점포이름"
        String ADDRESS "점포주소"
        String LATITUDE "위도"
        String LONGITUDE "경도"
        String BORDER "주문범위"
        String OWNER_ID "점포주"
        String TEL "전화번호"
        String IMAGE_THUMBNAIL "이미지썸네일"
        String IMAGE_MAIN "상세이미지"
        String STATUS "가게상태"
        String BREAKTIME "브레이크타임"
        String ROAD_ADDRESS "도로명주소"
        String JIBUN_ADDRESS "지번주소"
        String CATEGORY "카테고리"
    }

    TB_STORE_MENU_CATEGORY {
        Long ID "메뉴카테고리ID"
        String NAME "이름"
        String STORE_ID "점포ID"
    }

    TB_MENU {
        Long ID "메뉴ID"
        String NAME "이름"
        String PRICE "가격"
        String DESC "설명"
        String IMG_URL "이미지"
        String IS_SOLDED_OUT "품절여부"
        String IS_HIDED "숨김여부"
        String STORE_ID "점포ID"
    }
```
```mermaid
erDiagram
    TB_MENU_OPTION_GROUP {
        Long ID "옵션그룹ID"
        String NAME "이름"
        String MENU_ID "메뉴ID"
        String MIN_SEL "최소개수"
        String MAX_SEL "최대개수"
        String ORDER "순서"
    }

    TB_MENU_OPTION {
        Long ID "옵션ID"
        String NAME "이름"
        String PRICE "가격"
        String MENU_OPTION_GROUP_ID "메뉴옵션그룹ID"
        String IS_SOLD_OUT "품절여부"
        String ORDER "순서"
    }
```

### 📋 Store 상세 설명
#### TB_STORE
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| ID                    | Long (PK)   | 점포ID         |
| NAME                  | String      | 점포이름       |
| ADDRESS               | String      | 점포주소       |
| LATITUDE              | String      | 위도           |
| LONGITUDE             | String      | 경도           |
| BORDER                | String      | 주문범위       |
| OWNER_ID              | String      | 점포주         |
| TEL                   | String      | 전화번호       |
| IMAGE_THUMBNAIL       | String      | 이미지썸네일   |
| IMAGE_MAIN            | String      | 상세이미지     |
| STATUS                | String      | 가게상태       |
| BREAKTIME             | String      | 브레이크타임   |
| ROAD_ADDRESS          | String      | 도로명주소     |
| JIBUN_ADDRESS         | String      | 지번주소       |
| CATEGORY              | String      | 카테고리       |

#### TB_STORE_MENU_CATEGORY
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| ID                    | Long (PK)   | 메뉴카테고리ID |
| NAME                  | String      | 이름           |
| STORE_ID              | String      | 점포ID         |

#### TB_MENU
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| ID                    | Long (PK)   | 메뉴ID         |
| NAME                  | String      | 이름           |
| PRICE                 | String      | 가격           |
| DESC                  | String      | 설명           |
| IMG_URL               | String      | 이미지         |
| IS_SOLDED_OUT         | String      | 품절여부       |
| IS_HIDED              | String      | 숨김여부       |
| STORE_ID              | String      | 점포ID         |

#### TB_MENU_OPTION_GROUP
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| ID                    | Long (PK)   | 옵션그룹ID     |
| NAME                  | String      | 이름           |
| MENU_ID               | String      | 메뉴ID         |
| MIN_SEL               | String      | 최소개수       |
| MAX_SEL               | String      | 최대개수       |
| ORDER                 | String      | 순서           |

#### TB_MENU_OPTION
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| ID                    | Long (PK)   | 옵션ID         |
| NAME                  | String      | 이름           |
| PRICE                 | String      | 가격           |
| MENU_OPTION_GROUP_ID  | String      | 메뉴옵션그룹ID |
| IS_SOLD_OUT           | String      | 품절여부       |
| ORDER                 | String      | 순서           |

---

### 📚 Review ERD
```mermaid
erDiagram
    TB_REVIEW {
        Long ID "리뷰ID"
        String CONTENT "리뷰내용"
        String GRADE "평점"
        String TASTE "맛"
        String AMOUNT "수량"
        String IMAGE "이미지"
        String USER_ID "사용자ID"
        String ORDER_ID "주문ID"
        String STORE_ID "점포ID"
        String IS_DELIVERY_STF "배달만족"
    }
```

### 📋 Review 상세설명
#### TB_REVIEW
| 컬럼명                | 데이터 타입 | 설명           |
|-----------------------|-------------|----------------|
| ID                    | Long (PK)   | 리뷰ID         |
| CONTENT               | String      | 리뷰내용       |
| GRADE                 | String      | 평점           |
| TASTE                 | String      | 맛             |
| AMOUNT                | String      | 수량           |
| IMAGE                 | String      | 이미지         |
| USER_ID               | String      | 사용자ID       |
| ORDER_ID              | String      | 주문ID         |
| STORE_ID              | String      | 점포ID         |
| IS_DELIVERY_STF       | String      | 배달만족       |

---

### 📚 Member ERD
```mermaid
erDiagram
    TB_MEMBER {
        Long ID "사용자ID"
        String USERNAME "실명"
        String NICK_NAME "닉네임"
        String SIG_NAME "아이디"
        String ROLE "권한"
        String PASSWORD "비밀번호"
        String STATUS "상태"
        String ROAD_ADDRESS "도로명주소"
        String JIBUN_ADDRESS "지번주소"
    }
```

### 📋 Member 상세설명
#### TB_MEMBER
| 컬럼명              | 데이터 타입 | 설명           |
|---------------------|-------------|----------------|
| ID                  | Long (PK)   | 사용자ID       |
| USERNAME            | String      | 실명           |
| NICK_NAME           | String      | 닉네임         |
| SIG_NAME            | String      | 아이디         |
| ROLE                | String      | 권한           |
| PASSWORD            | String      | 비밀번호       |
| STATUS              | String      | 상태           |
| ROAD_ADDRESS        | String      | 도로명주소     |
| JIBUN_ADDRESS       | String      | 지번주소       |