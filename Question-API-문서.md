## 질문 생성

### Request

```
Method: POST
Endpoint: /api/v1/questions?questionType=family
```

### Request Parameters

|Parameter|Description|
|:---:|:---:|
|`question`|질문|
|`questionType`|질문 타입|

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

<br>

## 질문 단건 조회

### Request

```
Method: GET
Endpoint: /api/v1/questions/{questionToken}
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
        "title" : "제목",
        "commentList" : [ {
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
|`data.title`|`String`|질문 제목|
|`data.commentList[].userToken`|`String`|댓글 작성자 대체키|
|`data.commentList[].orderNumber`|`String`|댓글 순서 번호|
|`data.commentList[].content`|`String`|댓글 내용|
|`data.commentList[].createdAt`|`String`|댓글 생성 시간|
|`data.commentList[].modifiedAt`|`String`|댓글 수정 시간|

<br>

## 질문 전체 조회

### Request

```
Method: GET
Endpoint: /api/v1/questions
```

### Request Parameters

|Parameter|Description|
|:---:|:---:|
|``||

### Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "code" : 200,
    "message" : "요청에 성공하셨습니다.",
    "data" : {
        "questionList" : [ {
            "questionToken" : "qun_ekjhasdiuh",
            "title" : "제목",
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
|`data.questionList[].questionToken`|`String`|질문 대체키|
|`data.questionList[].title`|`String`|질문 내용|
|`data.questionList[].createdAt`|`String`|질문 생성 시간|
|`data.questionList[].modifiedAt`|`String`|질문 수정 시간|

<br>

## 질문 검색

### Request

```
Method: GET
Endpoint: /api/v1/questions/search?keyword="검색어"
```

### Request Parameters

|Parameter|Description|
|:---:|:---:|
|`keyword`|검색어|

### Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "code" : 200,
    "message" : "요청에 성공하셨습니다.",
    "data" : {
        "questionList" : [ {
            "questionToken" : "qun_ekjhasdiuh",
            "title" : "제목",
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
|`data.questionList[].questionToken`|`String`|질문 대체키|
|`data.questionList[].title`|`String`|질문 내용|
|`data.questionList[].createdAt`|`String`|질문 생성 시간|
|`data.questionList[].modifiedAt`|`String`|질문 수정 시간|