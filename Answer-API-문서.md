## 답변 생성

### Request

```
Method: POST
Endpoint: /api/v1/answers
```

### Request Parameters

|Parameter|Description|
|:---:|:---:|
|`questionToken`|질문 대체키|
|`content`|답변 내용|

### Response

```
HTTP/1.1 201 OK
Content-Type: application/json

{
    "code" : 201,
    "message" : "요청에 성공하셨습니다.",
    "data" : {
        "answerToken" : "ans_evlkjsdfh"
  }
}
```

### Response Fields

|Path|Type|Description|
|:---:|:---:|:---:|
|`code`|`Number`|결과 코드|
|`message`|`String`|결과 메세지|
|`data.answerToken`|`String`|답변 대체키|

<br>