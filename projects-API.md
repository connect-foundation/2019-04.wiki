# projects API

## - URI

| Method | URI                          | feat          |
| ------ | ---------------------------- | --------------|
| GET    | /api/v1/projects?user_id=    | 프로젝트 목록 조회 |
| POST   | /api/v1/projects             | 프로젝트 생성     |
| GET    | /api/v1/projects/:project_id | 프로젝트 정보 조회 |
| PUT    | /api/v1/projects/:project_id | 프로젝트 정보 수정 |
| DELETE | /api/v1/projects/:project_id | 프로젝트 삭제     |


### - 프로젝트 목록 조회

#### 시나리오

1. 쿼리 스트링의 `user_id` 을 github `username` 값으로 하여, 사용자별로 사용자의 프로젝트를 필터링한다.

#### URI

```
GET /api/v1/projects?user_id=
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

### - 프로젝트 생성

#### 시나리오

1. 사용자 아이디를 body에 담아 보낸다.

#### URI

```
POST /api/v1/projects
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

### - 프로젝트 정보 조회

#### 시나리오

1. `projec_id` 값으로 해당 프로젝트를 식별하여 정보를 조회한다.

#### URI

```
GET /api/v1/projects/:project_id 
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

### - 프로젝트 정보 수정

#### 시나리오

1. `projec_id` 값으로 해당 프로젝트를 식별하여 정보를 수정한다.

#### URI

```
PUT /api/v1/projects/:project_id 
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

### - 프로젝트 삭제 

#### 시나리오

1. `projec_id` 값으로 해당 프로젝트를 식별하여 정보를 삭제한다.

#### URI

```
DELETE /api/v1/projects/:project_id 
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