# files API

## - URI

| Method | URI                    | feat    |
| ------ | ---------------------- | --------|
| POST   | /api/v1/files          | 파일 생성 |
| GET    | /api/v1/files/:file_id | 파일 조회 |
| PUT    | /api/v1/files/:file_id | 파일 수정 |
| DELETE | /api/v1/files/:file_id | 파일 삭제 |


### - 파일 생성

#### 시나리오

1. 프로젝트 아이디를 body에 담아 보낸다.

#### URI

```
POST /api/v1/files 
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

### - 파일 조회

#### 시나리오

1. file_id 값으로 해당 파일을 식별하여 조회한다.

#### URI

```
GET /api/v1/files/:file_id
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

### - 파일 수정

#### 시나리오

1. file_id 값으로 해당 파일을 식별하여 수정한다.


#### URI

```
PUT /api/v1/files/:file_id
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

### - 파일 삭제

#### 시나리오

1. file_id 값으로 해당 파일을 식별하여 삭제한다.


#### URI

```
DELETE /api/v1/files/:file_id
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