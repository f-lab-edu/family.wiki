## 답변 생성

### Request

```
Method: POST
Endpoint: /api/v1/answers
```

### Request Parameters

|Parameter|Description|
|:---:|:---:|
|`userToken`|유저 대체키|
|`questionToken`|질문 대체키|
|`content`|답변 내용|

### Response

```
HTTP/1.1 201 Created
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

## 질문 별 답변 조회

### Request

```
Method: GET
Endpoint: /api/v1/answers?questionToken=qun_eaklioyvsa
```

### Request Parameters

|Parameter|Description|
|:---:|:---:|
|`questionToken`|질문 대체키|

### Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "code" : 200,
    "message" : "요청에 성공하셨습니다.",
    "data" : {
        "answerList" : [ {
            "answerToken" : "ans_keoliudvlk",
            "userToken" : "usr_ekjhasdiuh",
            "orderNumber" : 1,
            "content" : "댓글 내용1"
            "createdAt" : "2024-08-28T00:00:00"
            "modifiedAt" : "2024-08-28T00:00:00"
            },
            ...
        ]
  }
}
```

### Response Fields

|Path|Type|Description|
|:---:|:---:|:---:|
|`code`|`Number`|결과 코드|
|`message`|`String`|결과 메세지|
|`data.answerList[].answerToken`|`String`|답변 대체키|
|`data.answerList[].userToken`|`String`|답변 작성자 대체키|
|`data.answerList[].orderNumber`|`String`|댓글 순서 번호|
|`data.answerList[].content`|`String`|답변 내용|
|`data.answerList[].createdAt`|`String`|댓글 생성 시간|
|`data.answerList[].modifiedAt`|`String`|댓글 수정 시간|


<br>