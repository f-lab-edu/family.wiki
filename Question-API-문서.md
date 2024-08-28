## 질문 조회

### Request

```
Method: POST
Endpoint: /api/v1/answers
```

### Request Parameters

|Parameter|Description
|:---:|:---:|
|`question`|질문|

### Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "code" : 200,
  "message" : "요청에 성공하셨습니다.",
  "data" : {
    "question_token" : String
  }
}
```