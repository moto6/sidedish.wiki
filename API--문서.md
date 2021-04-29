# 1. 사용가능한 API 목록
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
### 리스트 - 메인요리 / GET >> /banchan/best 

### 리스트 - 베스트 카테고리 / GET >> /banchan/best/{categoryId}
### 상세보기 - id로 상세보기 / GET >> /banchan/detail/{itemId}
### 리스트 - 메인 / GET >> /banchan/main
### 리스트 - 국물 / GET >> /banchan/soup
### 리스트 - 반찬 / GET >> /banchan/side