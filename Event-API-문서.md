## 이벤트 생성

### Request

```
Method: POST
Endpoint: /api/v1/events
```

### Request Parameters

|Parameter|Description|
|:---:|:---:|
|`userToken`|유저 대체키|
|`content`|이벤트 내용|
|`startAt`|이벤트 시작일|
|`endAt`|이벤트 종료일|


### Response

```
HTTP/1.1 201 Created
Content-Type: application/json

{
    "code" : 201,
    "message" : "요청에 성공하셨습니다.",
    "data" : {
        "eventToken" : "evn_evlkjsdfh"
    }
}
```

### Response Fields

|Path|Type|Description|
|:---:|:---:|:---:|
|`code`|`Number`|결과 코드|
|`message`|`String`|결과 메세지|
|`data.eventToken`|`String`|이벤트 대체키|

<br>

## 이벤트 조회

### Request

```
Method: POST
Endpoint: /api/v1/events
```

### Request Parameters

|Parameter|Description|
|:---:|:---:|
|`userToken`|유저 대체키|

### Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "code" : 200,
    "message" : "요청에 성공하셨습니다.",
    "data" : {
        "eventList" : [ {
            "eventToken" : "evn_evlkjsdfh",
            "content" : "이벤트 내용",
            "createdAt" : "2024-08-28T00:00:00",
            "modifiedAt" : "2024-08-28T00:00:00",
            "startAt" : "2024-08-28T00:00:00",
            "endAt" : "2024-08-28T00:00:00",
            }
            ...
    }
}
```

### Response Fields

|Path|Type|Description|
|:---:|:---:|:---:|
|`code`|`Number`|결과 코드|
|`message`|`String`|결과 메세지|
|`data.eventList[].eventToken`|`String`|이벤트 대체키|
|`data.eventList[].content`|`String`|이벤트 내용|
|`data.eventList[].createdAt`|`Date`|이벤트 생성|
|`data.eventList[].modifiedAt`|`Date`|이벤트 수정|
|`data.eventList[].startAt`|`Date`|이벤트 시작일|
|`data.eventList[].endAt`|`Date`|이벤트 종료일|

<br>