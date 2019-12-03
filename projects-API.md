## - URI

| Method | URI                      | Feat           |
| ------ | -------------------------| -------------- |
| POST   | /api/projects            | 프로젝트 생성      |
| GET    | /api/projects/:projectId | 프로젝트 정보 조회  |
| PATCH  | /api/projects/:projectId | 프로젝트 수정      |
| DELETE | /api/projects/:projectId | 프로젝트 삭제      |


### - 프로젝트 생성

#### 시나리오

1. 쿠키값에 담긴 JWT 정보로 사용자를 식별한다.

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
}
```

```
400 : Bad Request
{
}
```

### - 프로젝트 정보 조회

#### 시나리오

1. `projecId` 값으로 해당 프로젝트를 식별하여 정보를 조회한다.

#### URI

```
GET /api/projects/:projectId 
```

#### Request

```
{}
```

#### Response

```
200 : Ok
{}
```

```
400 : Bad Request
{}
```

### - 프로젝트 정보 수정

#### 시나리오

1. `projecId` 값으로 해당 프로젝트를 식별하여 정보를 수정한다.

#### URI

```
PATCH /api/projects/:projectId 
```

#### Request

```
{
    "name": "변경할 이름입니다.",
    "description": "변경할 설명입니다.",
}
```

#### Response

```
200 : Ok
{ /* 프로젝트 정보 */}
```

```
401 : Unauthorized
{}
```

```
403 : Forbidden
{}
```

```
404 : NotFound
{}
```

### - 프로젝트 삭제 

#### 시나리오

1. `projecId` 값으로 해당 프로젝트를 식별하여 정보를 삭제한다.

#### URI

```
DELETE /api/projects/:projectId 
```

#### Request

```
{}
```

#### Response

```
204 : No Content
{}
```

```
401 : Unauthorized
{}
```

```
403 : Forbidden
{}
```

```
404 : NotFound
{}
```

참고
https://restfulapi.net/resource-naming/
https://code-maze.com/top-rest-api-best-practices/