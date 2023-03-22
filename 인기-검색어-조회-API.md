# 인기 검색어 조회 API

## ▶️   Request

### Info
```
GET /v1.0/search/popular/keyword
HOST: http://localhost:8080
Content-Type: application/json
```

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
|keywords|JSON Obejct|인기 검색어 리스트|

### keywords
|Name|Type|Description|
|------|---|---|
|keyword|String|인기 검색어|
|score|Integer|검색 횟수|


<br>

## ▶️   Example

### request
```
curl --location 'http://localhost:8080/v1.0/search/popular/keyword'
```


### response

#### 🙂 success
```json
{
    "message": "Success",
    "code": 0,
    "value": {
        "keywords": [
            {
                "keyword": "카카오",
                "score": 30
            },
            {
                "keyword": "뱅크",
                "score": 22
            },
            {
                "keyword": "슬기 짱짱",
                "score": 15
            },
        ]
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

