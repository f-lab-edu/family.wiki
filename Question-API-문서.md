## 가족 질문 생성

### Request

```
Method: POST
Endpoint: /api/v1/answers
```

### Request Parameters

|Parameter|Description|
|:---:|:---:|
|`question`|질문|
|`type`|질문 타입|

### Response

```
HTTP/1.1 201 OK
Content-Type: application/json

{
  "code" : 200,
  "message" : "요청에 성공하셨습니다.",
  "data" : {
    "questionToken" : String
  }
}
```

### Response Fields

|Path|Type|Description|
|:---:|:---:|:---:|
|`code`|`Number`|결과 코드|
|`message`|`String`|결과 메세지|
|`data.questionToken`|`String`|질문 대체키|

## 구성원 질문 생성