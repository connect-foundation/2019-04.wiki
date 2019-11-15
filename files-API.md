## - URI

| Method | URI                                      | Feat    |
| ------ | ---------------------------------------- | --------|
| POST   | /api/projects/:project_id/files          | 파일 생성 |
| PATCH  | /api/projects/:project_id/files/:file_id | 파일 수정 |
| DELETE | /api/projects/:project_id/files/:file_id | 파일 삭제 |


### - 파일 생성

#### 시나리오

1. projet_id 값으로 식별하여 해당 프로젝트에 파일을 추가한다.

#### URI

```
POST /api/projects/:project_id/files 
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
PATCH /api/projects/:project_id/files/:file_id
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
DELETE /api/projects/:project_id/files/:file_id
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