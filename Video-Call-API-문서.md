```
영상 통화는 가족 구성원간 통화가 가능합니다.
```

## 영상 통화 세션 생성

### Request

```
Method: POST
Endpoint: /api/v1/video-calls/start
```

### Request Body

|Key|Description|
|:---:|:---:|
|`userToken`|유저 대체키|
|`roomName`|통화 방 이름|

### Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "code": 200,
    "message": "통화 세션이 성공적으로 생성되었습니다.",
    "data": {
        "callId": "unique_call_id",
        "joinUrl": "https://example.com/join?callId=unique_call_id"
    }
}
```

### Response Fields

|Path|Type|Description|
|:---:|:---:|:---:|
|`code`|`Number`|결과 코드|
|`message`|`String`|결과 메세지|
|`data.callId`|`String`|생성된 통화 세션의 고유 ID|
|`data.joinUrl`|`String`|통화 방에 참여할 수 있는 URL|

<br>

## 영상 통화 방 참여

### Request

```
Method: POST
Endpoint: /api/v1/video-calls/join
```

### Request Body

|Key|Description|
|:---:|:---:|
|`userToken`|유저 대체키|
|`callId`|통화 세션 ID|

### Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "code": 200,
    "message": "통화 방에 성공적으로 참여하였습니다.",
    "data": {
        "joinUrl": "https://example.com/join?callId=unique_call_id"
    }
}
```

### Response Fields

|Path|Type|Description|
|:---:|:---:|:---:|
|`code`|`Number`|결과 코드|
|`message`|`String`|결과 메세지|
|`data.joinUrl`|`String`|통화 방에 참여할 수 있는 URL|

<br>

## 영상 통화 세션 종료

### Request

```
Method: POST
Endpoint: /api/v1/video-calls/end
```

### Request Body

|Key|Description|
|:---:|:---:|
|`userToken`|유저 대체키|
|`callId`|통화 세션 ID|

### Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "code": 200,
    "message": "통화 세션이 종료되었습니다."
}
```

### Response Fields

|Path|Type|Description|
|:---:|:---:|:---:|
|`code`|`Number`|결과 코드|
|`message`|`String`|결과 메세지|

<br>

## 영상 통화 상태 확인

### Request

```
Method: GET
Endpoint: /api/v1/video-calls/status?callId
```

### Request Parameters

|Key|Description|
|:---:|:---:|
|`callId`|통화 세션 ID|

### Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "code": 200,
    "message": "통화 세션 상태 조회 완료",
    "data": {
        "status": "active", // or "inactive"
        "participants": [
            "user1",
            "user2"
        ]
    }
}
```

### Response Fields

|Path|Type|Description|
|:---:|:---:|:---:|
|`code`|`Number`|결과 코드|
|`message`|`String`|결과 메세지|
|`data.status`|`String`|통화 세션 상태 (active, inactive 등)|
|`data.participants`|`Array`|현재 참여 중인 유저 목록|

<br>