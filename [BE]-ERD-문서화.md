## ERD 문서화
### ERD
```mermaid
erDiagram
    TB_ORDER {
        Long ID
        String STORE_ID
        String ROAD_ADDRESS
        String JIBUN_ADDRESS
        String STATUS
        String ORDER_TIME
        String TYPE
        String IS_DELETED
        String DELIVERY_TIME
    }

    TB_ORDER_DETAIL {
        String ID
        String orderId
        String PRICE
        String PRODUCT_ID
        String PRODUCT_NAME
        String PRODUCT_QUANTITY
        String PRODUCT_PRICE
    }
    TB_ORDER_OPTION {
        String ID
        String PRODUCT_OPTION_ID
        String PRODUCT_OPTION_NAME
        String PRODUCT_OPTION_PRICE
    }
```