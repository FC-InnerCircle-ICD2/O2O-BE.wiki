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
        String ID "주문ID"
        String STORE_ID "점포ID"
        Long USER_ID "사용자ID"
        String ROAD_ADDRESS "도로명주소"
        String JIBUN_ADDRESS "지번주소"
        String DETAIL_ADDRESS "상세주소"
        String TEL "핸드폰번호"
        String STATUS "주문상태"
        LocalDateTime ORDER_TIME "주문시간"
        String TYPE "배송여부"
        String IS_DELETED "삭제여부"
        LocalDateTime DELIVERY_COMPLETE_TIME "배달완료시간"
        Long ORDER_PRICE "주문금액"
        Long DELIVERY_PRICE "배송금액"
        Long PAYMENT_PRICE "결제금액"
    }

    TB_ORDER_DETAIL {
        Long ID "주문내역ID"
        Long ORDER_ID "주문ID"
        Long PRICE "금액"
        Long PRODUCT_ID "상품ID"
        String PRODUCT_NAME "상품이름"
        Long PRODUCT_QUANTITY "상품수량"
        Long PRODUCT_PRICE "상품가격"
    }

    TB_ORDER_OPTION {
        Long ID "주문옵션ID"
        Long PRODUCT_OPTION_ID "상품옵션ID"
        String PRODUCT_OPTION_NAME "상품옵션이름"
        Long PRODUCT_OPTION_PRICE "상품옵션가격"
    }
```
### 📋 Order 상세 설명
#### ORDER
| 컬럼명          | 데이터 타입  | 설명           |
|-----------------|-------------|----------------|
| ID              | String (PK) | 주문ID         |
| STORE_ID        | String      | 점포ID         |
| USER_ID         | Long        | 사용자ID       |
| ROAD_ADDRESS    | String      | 도로명주소     |
| JIBUN_ADDRESS   | String      | 지번주소       |
| DETAIL_ADDRESS  | String      | 상세주소       |
| TEL             | String      | 핸드폰번호     |
| STATUS          | String      | 주문상태       |
| ORDER_TIME      | LocalDateTime | 주문시간       |
| TYPE            | String      | 배송여부       |
| IS_DELETED      | String      | 삭제여부       |
| DELIVERY_COMPLETE_TIME   | LocalDateTime | 배달완료시간 |
| ORDER_PRICE     | Long        | 주문금액 |
| DELIVERY_PRICE  | Long        | 배송금액 |
| DELIVERY_PRICE  | LocalDateTime | 결제금액 |

#### TB_ORDER_DETAIL
| 컬럼명              | 데이터 타입 | 설명           |
|---------------------|-------------|----------------|
| ID                  | Long (PK) | 주문내역ID     |
| ORDER_ID            | Long      | 주문ID         |
| PRICE               | Long      | 금액           |
| PRODUCT_ID          | Long      | 상품ID         |
| PRODUCT_NAME        | String      | 상품이름       |
| PRODUCT_QUANTITY    | Long      | 상품수량       |
| PRODUCT_PRICE       | Long      | 상품가격       |

#### TB_ORDER_OPTION
| 컬럼명                  | 데이터 타입 | 설명               |
|-------------------------|-------------|--------------------|
| ID                      | Long (PK) | 주문옵션ID         |
| PRODUCT_OPTION_ID       | Long      | 상품옵션ID         |
| PRODUCT_OPTION_NAME     | String      | 상품옵션이름       |
| PRODUCT_OPTION_PRICE    | Long      | 상품옵션가격       |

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