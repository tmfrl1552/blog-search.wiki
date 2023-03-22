# 블로그 검색 API

## ▶️   Request

### Info
```
GET /v1.0/search/blog
HOST: http://localhost:8080
Content-Type: application/json
```
<br>

### Query param
|Name|Type|Description|
|------|---|---|
|query|String|검색어, UTF-8로 인코딩 필요|
|sort|String|검색 결과 정렬 방식<br> * type : ACCURACY (정확도순), RECENCY(최신순)<br> * default : ACCURACY(정확도순)|
|page|Integer|결과 페이지 번호<br> * default : 1|
|size|Integer|한 페이지에 보여질 게시물 수<br> * default : 10|


<br>

## ▶️   Response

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
|thumbnail|String|대표 미리보기 이미지 URL<br>미리보기 크기 및 화질은 변경될 수 있음|
|datetime|Datetime|블로그 글 작성 시간, ISO 8601<br>[YYYY]-[MM]-[DD]T[hh]:[mm]:[ss].000+[tz]|


<br>

## ▶️   Example

### request
```
curl --location 'http://localhost:8080/v1.0/search/blog?query=%25EB%25A6%25AC%25EB%25B7%25B0&page=1&size=3'
```


### response

#### 🙂 success
```json
{
    "message": "Success",
    "code": 0,
    "value": {
        "total": 800,
        "page": 1,
        "size": 4,
        "documents": [
            {
                "title": "더 글로리 9회 줄거리 <b>리뷰</b> 요약",
                "contents": "1등의 자리에 올랐다. 본격적으로 말라죽어가는 가해자들과 저마다의 연대감으로 뭉친 동은, 여정, 현남은 어떤 이야기를 써 내려갈까. 더 글로리 9회 줄거리 <b>리뷰</b> 요약 지금부터 들여다보자! 더 글로리 파트 2 포스터 손명오 시간은 명오가 죽기 전으로 돌아간다. 동은이 던진 미끼를 덥석 물어든 명오는 소희의 죽음에...",
                "url": "http://mansumu.tistory.com/150",
                "blogname": "세상의 모든 일",
                "thumbnail": "https://search1.kakaocdn.net/argon/130x130_85_c/2qeRmrvGijo",
                "datetime": "2023-03-12T08:33:28.000+00:00"
            },
            {
                "title": "대구 삼덕동 이자카야,태옥 <b>리뷰</b> :-)",
                "contents": "직원분들도 친절하게 대응해주셔서 좋았구요! 대구 동성로나 삼덕동에서 분위기 좋은 이자카야를 찾으신다면 강력추천드립니다!! 2022.11.09 - [맛집<b>리뷰</b>] - 대구 동성로 교동 모츠나베 맛집,크로바 <b>리뷰</b> :-) 대구 동성로 교동 모츠나베 맛집,크로바 <b>리뷰</b> :-) 대구교동맛집/대구동성로맛집/대구교동술집추천/ 교동크로바...",
                "url": "http://mimi0710710710.tistory.com/215",
                "blogname": "쥐똥이의 이것저것리뷰 플레이스 :-)",
                "thumbnail": "https://search3.kakaocdn.net/argon/130x130_85_c/FSOaqjVoE6Y",
                "datetime": "2023-02-24T06:12:35.000+00:00"
            },
                                           ...
        ],
        "is_end": false
    }
}
```

#### ☹️ fail
```json
{
    "message": "Exception occurred",
    "code": 99999
}
```

