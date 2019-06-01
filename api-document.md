# API Document

## Websocket API

URI : `/`

<hr />

### 그룹 정보

#### request

```json
{
  "sequence_id": "a9df086ab23",
  "type": "query",
  "query_type": "info",
  "my_info": {
    "id": "01050282038",
    "battery": 100,
    "my_host": "192.168.0.1",
    "connected_host": "192.168.100.12",
    "is_online": false,
    "gps": "37.4954178,127.0366575,17z"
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
      "user_id": "01044195689"
    },
    {
      "user_id": "01012345678"
    }
  ]
}
```

<hr />

### 상태 업데이트

#### request
```json
{
    "sequence_id": "ff70a4cd231",
    "id": "01050282038",
    "battery": 100,
    "my_host": "192.168.0.1",
    "connected_host": "192.168.100.12",
    "is_online": false,
    "gps":"37.4954178,127.0366575,17z"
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
  "target": "general",
  "msg": "help me!"
}
```

### response

```json
{
  "sequence_id": "b87a5c6e44a",
  "status": "ok"
}
```
