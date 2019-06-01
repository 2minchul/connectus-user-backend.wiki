
URI : `/websocket`

<hr />

### 내 정보

#### request

```json
{
  "sequence_id": "c9a01e456f",
  "type": "client_info"
}
```

#### response

```json
{
  "sequence_id": "c9a01e456f",
  "mac": "00-00-00-00-00-00",
  "connected_host": "192.168.0.152"
}
```

<hr />

### 그룹 정보

#### request

```
{
  "sequence_id": "a9df086ab23",
  "type": "query",
  "query_type": "info",
  "my_info": {
    "id": "01050282038", # 필요없음
    "battery": 100, # 있으면 보내고 없으면 null
    "my_host": "192.168.0.1", # 필요없음
    "connected_host": "192.168.100.12", # 필요없음
    "is_online": false, # 필수
    "gps": "37.495470,127.038855" # 필수
  }
}
```

#### response

```json
{
  "sequence_id": "a9df086ab23",
  "group": {
    "group_id": "19b8cf4e102",
    "number": 3
  },
  "users": [
    {
      "user_id": "01044195689", "distance":1
    },
    {
      "user_id": "01012345678", "distance":3
    }
  ]
}
```

<hr />

### 상태 업데이트

#### request
```json
{
    "type": "update",
    "sequence_id": "ff70a4cd231",
    "id": "01050282038",
    "battery": 100,
    "my_host": "192.168.0.1",
    "connected_host": "192.168.100.12",
    "is_online": false,
    "gps":"37.495470,127.038855"
}
```

#### response

```json
{
  "sequence_id": "ff70a4cd231",
  "status": "ok"
}
```

<hr />

### 채팅

#### request

```json
{
  "sequence_id": "b87a5c6e44a",
  "type": "msg",
  "target": "{msg_target}",
  "msg": "help me!"
}
```

##### msg_target (유저 -> 유저 or 관리자)

| value    | description |
|:--------:|:------------|
| general  | 전체 채팅|
| rescue | 구조팀 |

##### msg_target (관리자 -> 유저)

| value    | description |
|:--------:|:------------|
| general  | 전체 채팅|
| notice | 공지사항 |
| *user_id* | 핸드폰 번호 |

### response

```json
{
  "sequence_id": "b87a5c6e44a",
  "status": "ok"
}
```

```json
{
  "sequence_id": "ac12f56df12",
  "type": "msg",
  "from": "{user_id}",
  "msg": "help me!"
}
```
