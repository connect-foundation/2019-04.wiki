## - URI

| Method | URI                 | Feat         |
| ------ | ------------------- | -------------|
| GET    | /api/v1/users/login | 로그인         |


### - 로그인

#### 시나리오

1. github OAuth 사용

#### URI

```
GET /api/v1/users/login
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