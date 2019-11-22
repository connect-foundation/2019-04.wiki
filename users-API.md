## - URI

| Method | URI                           | Feat          |
| ------ | ----------------------------- | ------------- |
| GET    | /api/users                    | 유저 조회       |
| GET    | /api/users/login              | 로그인          |
| GET    | /api/users/:username/projects | 프로젝트 목록 조회 |

### - 유저 조회

#### 시나리오

1. req.cookie의 jwt 값을 확인한다.
2. decode하여 유효한 값을 식별할 수 있다면 로그인을 한 유저로 판별한다.

#### URI

```
GET /api/users
```

#### Request

```
{}
```

#### Response

```
200 : Ok
{
    "data": {
        "username":
        "avatar":
    }
}
```

```
401 : Unauthorized
{}
```


### - 로그인

#### 시나리오

1. github OAuth를 사용한다.

#### URI

```
GET /api/users/login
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

### - 프로젝트 목록 조회

#### 시나리오

1. username으로 식별하여 유저별 프로젝트 목록을 조회한다.

#### URI

```
GET /api/users/:username/projects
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