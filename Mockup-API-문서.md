## 1. 메인요리 목록조회 API

| 구분     | 요청 메서드 | URL   |
| -------- | ----------- | ----- |
| 메인요리 | GET         | /main |
| 국물요리 | GET         | /soup |
| 반찬     | GET         | /side |

## 2. 상세보기 API

| 구분     | 요청 메서드 | URL       |
| -------- | ----------- | --------- |
| 메인요리 | GET         | /main/:id |
| 국물요리 | GET         | /soup/:id |
| 반찬     | GET         | /side/:id |



https://github.com/Malloc72P/sidedish/wiki/Sidedish-API-%EC%84%A4%EA%B3%84



요런느낌 좋을꺼같음




# 든든한 반찬
```
"[{
    "detail_hash": "HBDEF",
    "image": "https://cdn.bmf.kr/_data/product/HF56E/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
    "alt": "[윤식당] 불고기 with Rice (재료)",
    "delivery_type": ["새벽배송", "전국택배"],
    "title": "[윤식당] 불고기 with Rice (재료)",
    "description": "윤식당 불고기메뉴의 가장 기본인 불고기라이스! (마더소스 포함)",
    "s_price": "7,000원"
  },
  {
    "detail_hash": "HDF73",
    "image": "https://cdn.bmf.kr/_data/product/HDF73/7674311a02ba7c88675f3186ddaeef9e.jpg",
    "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
    "delivery_type": ["새벽배송", "전국택배"],
    "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
    "description": "편식하는 아이도 좋아하는 건강한 연근조림",
    "s_price": "5,500원"
  },{  
  }
]"
```
# 베스트반찬
```
"[{
    "category_id": "17011200",
    "name": "할인특가 세트상품",
    "items": [{
        "detail_hash": "H9881",
        "image": "https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg",
        "alt": "[소중한식사] 경상도 한상차림",
        "delivery_type": ["새벽배송", "전국택배"],
        "title": "[소중한식사] 경상도 한상차림",
        "description": "경상도 명물 요리 세 가지를 한 상에!",
        "n_price": "39,000",
        "s_price": "31,200원",
        "badge": ["이벤트특가"]
      },
      {
        "detail_hash": "HDF4C",
        "image": "https://cdn.bmf.kr/_data/product/HDF4C/954b78f9111bbef54ede9fdcdf1298d8.jpg",
        "alt": "[딩고] 시그니처 3종 SET",
        "delivery_type": ["새벽배송", "전국택배"],
        "title": "[딩고] 시그니처 3종 SET",
        "description": "오늘 저녁은 이상하게 안주빨을 세워보고 싶다!",
        "n_price": "32,800",
        "s_price": "24,000원",
        "badge": ["이벤트특가"]
      },
      {
        
      }
    ]
  }
]"
```