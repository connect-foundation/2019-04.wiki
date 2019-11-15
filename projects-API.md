## - URI

| Method | URI                       | Feat          |
| ------ | ------------------------- | --------------|
| POST   | /api/projects             | 프로젝트 생성     |
| GET    | /api/projects/:project_id | 프로젝트 정보 조회 |
| PATCH  | /api/projects/:project_id | 프로젝트 수정     |
| DELETE | /api/projects/:project_id | 프로젝트 삭제     |


### - 프로젝트 생성

#### 시나리오

1. 사용자 아이디를 body에 담아 보낸다.
1-1. 쿠키값에 담긴 JWT 정보로 사용자를 식별한다.

#### URI

```
POST /api/projects 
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
GET /api/projects/:project_id 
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
PATCH /api/projects/:project_id 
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
DELETE /api/projects/:project_id 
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