# 블로그 검색 API

## Request
```
GET /v1.0/search/blog
HOST: http://localhost:8080
Content-Type: application/json
```
<br>

### (1) Query param
|Name|Type|Description|
|------|---|---|
|query|String|검색어, UTF-8로 인코딩 필요|
|sort|String|검색 결과 정렬 방식<br> * type : ACCURACY (정확도순), RECENCY(최신순)<br> * default : ACCURACY(정확도순)|
|page|Integer|결과 페이지 번호<br> * default : 1|
|size|Integer|한 페이지에 보여질 게시물 수<br> * default : 10|


<br>

## Response

### body

|Name|Type|Description|
|------|---|---|
|message|String|응답 메세지|
|code|Integer|응답 코드|
|value|JSON Object|응답 결과|

### value
|Name|Type|Description|
|------|---|---|
|total|Integer|노출 가능한 문서 수|
|page|Integer|조회한 페이지|
|size|Integer|조회한 사이즈|
|is_end|Boolean|현재 페이지가 마지막 페이지인지 여부<br>값이 false면 page를 증가시켜 다음 페이지를 요청|
|documents|JSON Object|검색된 문서 리스트|

### documents
|Name|Type|Description|
|------|---|---|
|title|String|블로그 글 제목|
|contents|String|블로그 글 요약|
|url|String|블로그 글 URL|
|blogname|String|블로그 이름|
|thumbnail|String|대표 미리보기 이미지 URL|
|datetime|Datetime|블로그 글 작성 시간|





