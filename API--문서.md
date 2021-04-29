# 1. 사용가능한 API 목록
- 서버 주소 : http://13.125.229.168:8080/
### GET
|  번호  | 구분     | 요청 메서드 | URL   |
| :----: | -------- | :---: | ----- |
|1| 리스트 - 메인요리 | GET         | /banchan/best |
|2| 리스트 - 베스트 카테고리 |GET|/banchan/best/{categoryId} |
|3| 상세보기 - id로 상세보기 | GET | /banchan/detail/{itemId} |
|4| 리스트 - 메인 | GET | /banchan/main |
|5| 리스트 - 국물 | GET | /banchan/soup |
|6| 리스트 - 반찬 | GET | /banchan/side |
### POST
|  번호  | 구분     | 요청 메서드 | URL   |
| :----: | -------- | :---: | ----- |
|1| 데이터추가 - 메인 | POST | /banchan/main |
|2| 데이터추가 - 국물 | POST | /banchan/soup |
|3| 데이터추가 - 반찬 | POST | /banchan/side |




# 2. Response 포맷
### 1. 리스트 메인요리 GET >> /banchan/best 
```json
[{
	"category_id": 4,
	"name": "할인특가 세트상품",
	"items": [{
		"id": 2,
		"topImage": "https://cdn.bmf.kr/_data/product/201410/13/b8b0a0aba3386f030155b6cb0c1c75fa.jpg",
		"deliveryTypes": "DOMESTIC_POST, NEXT_DAY",
		"title": "[사계절]편리한 반찬세트 - 사계절 건강식당 작은상",
		"description": "마포엄마들이 사랑해온 건강반찬 사계절 건강식",
		"normalPrice": 23500,
		"salePrice": 19900,
		"badges": "EVENT, LAUNCHING"
	}, {
		"id": 1,
		"topImage": "https://cdn.bmf.kr/_data/product/H206E/325c7aeb1673ffe58052463d93e407b8.jpg",
		"deliveryTypes": "DOMESTIC_POST, NEXT_DAY",
		"title": "[아내가쉐프했다]풍성한 고기반찬 찜닭요리",
		"description": "아내의쉐프가 자신 있게 만들어서 이름도 아쉐찜닭",
		"normalPrice": 10900,
		"salePrice": 9900,
		"badges": "EVENT, LAUNCHING"
	}]
}, {
	"category_id": 5,
	"name": "풍성한 고기반찬",
	"items": [{
		"id": 3,
		"topImage": "https://cdn.bmf.kr/_data/product/H05FB/6ff744c6f36ba437a4f8b9e9a000b0b1.jpg",
		"deliveryTypes": "DOMESTIC_POST, NEXT_DAY",
		"title": "[옹가솜씨] 소고기쩜짜장 280g",
		"description": "옹가솜씨 한국인의 쏘울푸드 쩜짜장 짱맛있다!",
		"normalPrice": 20000,
		"salePrice": 14900,
		"badges": "EVENT, LAUNCHING"
	}]
}, {
	"category_id": 6,
	"name": "편리한 반찬세트",
	"items": [{
		"id": 4,
		"topImage": "https://cdn.bmf.kr/_data/product/HBDEF/289b0fb6c14d2c8cd161205f8dadfa7a.jpg",
		"deliveryTypes": "DOMESTIC_POST, NEXT_DAY",
		"title": "미노리키친] 규동 250g",
		"description": "전세계인의 소울프도 한국인들도 좋아하는 소고기덮밥",
		"normalPrice": 98000,
		"salePrice": 76600,
		"badges": "EVENT, LAUNCHING"
	}]
}]
```
### 2. 리스트 베스트 카테고리 GET >> /banchan/best/{categoryId}
```json

```
### 3. 상세보기 id로 상세보기 GET >> /banchan/detail/{itemId}
```json

```
### 4. 리스트 메인 GET >> /banchan/main
```json

```
### 5. 리스트 국물 GET >> /banchan/soup
```json

```
### 6. 리스트 반찬 GET >> /banchan/side
```json

```