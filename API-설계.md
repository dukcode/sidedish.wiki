## 카테고리 관련 API

### 카테고리 목록 조회

* Method : GET
* URI : /categories
* response body

```json
[
{
  "id" : 1,
  "name" : "모두가 좋아하는 든든한 메인요리",
  "count" : 3
},
{
  "id" : 2,
  "name" : "정성이 담긴 뜨끈한 국물요리",
  "count" : 2
},
{
  "id" : 3,
  "name" : "식탁을 풍성하게 하는 정갈한 밑반찬",
  "count" : 1
}
]
```



## 상품 관련 API

### 카테고리 별 상품 목록 조회

* Method : GET
* URI : /products?categoryId=1
* response body

```json
[
{
  "id" : 1,
  "name" : "오리 주물럭_반조리",
  "imageUrl" : "https://recipe1.ezmember.co.kr/cache/data/goods/19/10/43/1000003443/1000003443_detail_08.jpg",
  "discription" : "감질맛 나는 매콤한 양념",
  "price" : 15800,
  "discount_price" : 12640
  "events" : ["런칭특가"]
},
{
  "id" : 3,
  "name" : "소갈비찜",
  "imageUrl" : "https://recipe1.ezmember.co.kr/cache/data/goods/19/10/43/1000003443/1000003443_detail_08.jpg",
  "discription" : "촉촉하게 벤 양념이 일품",
  "price" : 28000,
  "discount_price" : 26010
  "events" : ["이벤트특가", "런칭특가"]
},
{
  "id" : 4,
  "name" : "간장 코다리조림",
  "imageUrl" : "https://recipe1.ezmember.co.kr/cache/data/goods/19/10/43/1000003443/1000003443_detail_08.jpg",
  "discription" : "쫀득한 식감이 일품",
  "price" : 14900,
  "discount_price" : 14900
  "events" : []
},
]
```

* 예외처리
  * categoryId가 존재하지 않는 Id일 때 (참고 : [LINK](https://laeshiny.medium.com/get-요청-시-데이터가-없으면-200-or-404-4ab7430084af))

```sh
TBD
```

### 상품 상세 조회

* Method : GET
* URI : /products/{productId}
* response body

```json
{
  "id" : 1,
  "name" : "오리 주물럭_반조리",
  "imageUrls" : ["https://recipe1.ezmember.co.kr/cache/data/goods/19/10/43/1000003443/1000003443_detail_08.jpg",
                 "https://recipe1.ezmember.co.kr/cache/data/goods/19/10/43/1000003443/1000003443_detail_08.jpg"],
  "description" : "감질맛 나는 매콤한 양념",
  "price" : 15800,
  "discount_price" : 12640
  "event" : ["런칭특가"]
  "point" : 126,
  "deliveryInfo" : ["서울 경기 새벽 배송", "전국 택배 배송"],
  "deliveryCost" : 2500,
  "deliveryFreeCost" : 40000
}
```

## 주문 관련 API

* Method : PATCH
* URI : /products
* request body

```json
{
  "id" : 1,
  "amount" : 10
}
```

* response

1. 정상 처리

```json
{
  "id" : 1,
  "remainStock" : 10
}
```

2. 없는 id를 요청할 때

```sh
TBD
```

3. 재고가 주문 수량보다 많을 때

```sh
TBD
```