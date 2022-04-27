| No | Description | URL | Method |
| --- | --- | --- | --- |
| 1 | 전체 기획전 데이터  | /api/categories | GET |
| 2 | 기획전 카테고리 데이터 | /api/categories/{category_id} | GET |
| 3 | 상세보기 | /api/dishes/{item_id} | GET |


### 전체 기획전 데이터

>       
       {
            "dishId": 1,
            "name": "오리 주물럭_반조리",
            "description": "감칠맛 나는 매콤한 양념",
            "categoryId": 1,
            "price": 15800,
            "badge": "EVENT",
            "thumbnail": "http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg",
            "categoryDescription": "식탁을 풍성하게 하는 정갈한 밑반찬",
            "descriptionDetail": "풍성한 고기 반찬"
        }


<br/><br/>

### 기획전 카테고리 데이터

>       
       {
            "dishId": 5,
            "name": "꼬막비빔밥",
            "description": "매콤하게 입맛 돋우는",
            "categoryId": 3,
            "price": 10900,
            "badge": "LAUNCHING",
            "thumbnail": "http://public.codesquad.kr/jk/storeapp/data/main/417_ZIP_P_0041_T.jpg",
            "categoryDescription": "모두가 좋아하는 든든한 메인 요리",
            "descriptionDetail": "맛있는 제철 요리"
        }



<br/><br/>

### 상세보기

>       
       {
            "dishId": 1,
            "name": "오리 주물럭_반조리",
            "description": "감칠맛 나는 매콤한 양념",
            "price": 15800,
            "badge": "EVENT",
            "deliveryPriceOption": "EARLY_MORNING_DELIVERY",
            "thumbnail": "http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg",
            "dishStatus": "IN_STOCK",
            "count": 4,
            "images": [
                {
                    "imageId": 1,
                    "imagePath": "http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
                },
                {
                    "imageId": 2,
                    "imagePath": "http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_S.jpg"
                }
            ],
            "deliveryType": "EARLY_MORNING_DELIVERY"
}

