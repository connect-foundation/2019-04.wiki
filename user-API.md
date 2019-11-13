# user API

## - URI

| Method | URI                | feat         |
| ------ | ------------------ | -------------|
| GET    | /api/v1/user/login | 로그인         |


### - 로그인

#### 시나리오

1. github OAuth 사용

#### URI

```
GET /api/v1/user/login
```

#### Request

```
{}
```

#### Response

```
200 : Ok
{
    "status": "SUCCESS",
}
```

```
400 : Bad Request
{
    "status": "FAIL",
    "message": ""
}
```