## - URI

| Method | URI                           | Feat          |
| ------ | ----------------------------- | ------------- |
| GET    | api/dependency/search?name=uuid | 디펜던시 검색     |

### - 디펜던시 검색


#### URI

```
GET /api/dependency/search?name=uuid
```

#### Request

```
{}
```

#### Response
20개의 검색 결과 반환 

```json
200 : Ok
[
        {
            "name": "uuid",
            "version": "3.3.3",
            "npm": "https://www.npmjs.com/package/uuid",
            "github": "https://github.com/kelektiv/node-uuid"
        },
        {
            "name": "shortid",
            "version": "2.2.15",
            "npm": "https://www.npmjs.com/package/shortid",
            "github": "https://github.com/dylang/shortid"
        },
        {
            "name": "uri-js",
            "version": "4.2.2",
            "npm": "https://www.npmjs.com/package/uri-js",
            "github": "https://github.com/garycourt/uri-js"
        },
        {
            "name": "short-uuid",
            "version": "3.1.1",
            "npm": "https://www.npmjs.com/package/short-uuid",
            "github": "https://github.com/oculus42/short-uuid"
        }, 
]
```

```json
404 : Not Found
{}
```

```json
412 : Precondition Failed
{}
```

```json
500 : Sever Error
{}
```



