## - URI

| Method | URI                      | Feat           |
| ------ | -------------------------| -------------- |
| POST   | /api/projects            | 프로젝트 fork      |
| GET    | /api/projects/:projectId | 프로젝트 정보 조회  |
| PATCH  | /api/projects/:projectId | 프로젝트 수정      |
| DELETE | /api/projects/:projectId | 프로젝트 삭제      |


### - 프로젝트 fork

#### 시나리오

1. 쿠키값에 담긴 JWT 정보로 사용자를 식별한다.

#### URI

```
POST /api/projects 
```

#### Request

```json
{
    "_id": "5de8fe595eb3afd1df503585",
    "name": "react template",
    "description": "this is react template",
    "author": "lallaheeee",
    "root": "5de8fe595eb3afd1df503586",
    "entry": "5de8fe595eb3afd1df503588",
    "files": [
        {
            "_id": "5de8fe595eb3afd1df503586",
            "projectId": "5de8fe595eb3afd1df503585",
            "name": "root",
            "type": "directory",
            "child": [
                "5de8fe595eb3afd1df503587",
                "5de8fe595eb3afd1df50358c"
            ]
        },
        {
            "_id": "5de8fe595eb3afd1df503587",
            "projectId": "5de8fe595eb3afd1df503585",
            "name": "src",
            "type": "directory",
            "child": [
                "5de8fe595eb3afd1df503588",
                "5de8fe595eb3afd1df503589",
                "5de8fe595eb3afd1df50358a"
            ]
        },
        {
            "_id": "5de8fe595eb3afd1df503588",
            "name": "index.js",
            "projectId": "5de8fe595eb3afd1df503585",
            "type": "js",
            "contents": "const { useState } = React;\n\nfunction App() {\n\tconst [state, setState] = useState(\"Cocode\");\n\n\treturn(\n\t\t<>\n\t\t\t<h1>Hi! {state}</h1>\n\t\t</>\n\t)\n}\n\nReactDOM.render(<App />, document.getElementById(\"coconut-root\"));\n"
        },
        {
            "_id": "5de8fe595eb3afd1df503589",
            "name": "Apple.js",
            "projectId": "5de8fe595eb3afd1df503585",
            "type": "js",
            "contents": "function Apple() {\n\treturn(\n\t\t<>\n\t\t\t<h1>Apple!</h1>\n\t\t</>\n\t)\n}\n\nexport default Apple;\n"
        },
        {
            "_id": "5de8fe595eb3afd1df50358a",
            "projectId": "5de8fe595eb3afd1df503585",
            "name": "Component",
            "type": "directory",
            "child": [
                "5de8fe595eb3afd1df50358b"
            ]
        },
        {
            "_id": "5de8fe595eb3afd1df50358b",
            "name": "Banana.js",
            "projectId": "5de8fe595eb3afd1df503585",
            "type": "js",
            "contents": "function Banana() {\n\treturn(\n\t\t<>\n\t\t\t<h1>Banana!</h1>\n\t\t</>\n\t)\n}\n\nexport default Banana;\n"
        },
        {
            "_id": "5de8fe595eb3afd1df50358c",
            "name": "package.json",
            "projectId": "5de8fe595eb3afd1df503585",
            "type": "npm",
            "contents": "{\n  \"name\": \"new\",\n  \"version\": \"1.0.0\",\n  \"description\": \"\",\n  \"keywords\": [],\n  \"main\": \"src/index.js\",\n  \"dependencies\": {\n    \"react\": \"16.8.6\",\n    \"react-dom\": \"16.8.6\",\n    \"react-scripts\": \"3.0.1\"\n  },\n  \"devDependencies\": {\n    \"typescript\": \"3.3.3\"\n  },\n  \"scripts\": {\n    \"start\": \"react-scripts start\",\n    \"build\": \"react-scripts build\",\n    \"test\": \"react-scripts test --env=jsdom\",\n    \"eject\": \"react-scripts eject\"\n  },\n  \"browserslist\": [\">0.2%\", \"not dead\", \"not ie <= 11\", \"not op_mini all\"]\n}\n"
        }
    ]
}
```

#### Response

```
201 : Created
{}
```

```
409 : Confilct
{}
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
{
    "name": "root",
    "description": "directory",
    "author": "YukJiSoo",
    "files": [
        {
            "child": [
                "5dd553be4561ae2bae9cb45f",
                "5dd553be4561ae2bae9cb462"
            ],
            "_id": "5dd553be4561ae2bae9cb463",
            "projectId": "5dd61901353f4858e1b5a9d0",
            "name": "root",
            "type": "directory",
            "__v": 0,
            "createdAt": "2019-12-04T08:12:59.385Z",
            "updatedAt": "2019-12-04T08:12:59.386Z"
        },
        {
            "child": [
                "5dd553be4561ae2bae9cb45d",
                "5dd553be4561ae2bae9cb45e",
                "5dd553be4561ae2bae9cb461"
            ],
            "_id": "5dd553be4561ae2bae9cb45f",
            "projectId": "5dd61901353f4858e1b5a9d0",
            "name": "src",
            "type": "directory",
            "__v": 0,
            "createdAt": "2019-12-04T08:12:59.387Z",
            "updatedAt": "2019-12-04T08:12:59.387Z"
        },
        {
            "child": [],
            "_id": "5dd553be4561ae2bae9cb45d",
            "name": "index.js",
            "projectId": "5dd61901353f4858e1b5a9d0",
            "type": "js",
            "contents": "const { useState } = React;\n\nfunction App() {\n\tconst [state, setState] = useState(\"Cocode\");\n\n\treturn(\n\t\t<>\n\t\t\t<h1>Hi! {state}</h1>\n\t\t</>\n\t)\n}\n\nReactDOM.render(<App />, document.getElementById(\"coconut-root\"));\n",
            "__v": 0,
            "createdAt": "2019-12-04T08:12:59.387Z",
            "updatedAt": "2019-12-04T08:12:59.387Z"
        },
        {
            "child": [],
            "_id": "5dd553be4561ae2bae9cb45e",
            "name": "Apple.js",
            "projectId": "5dd61901353f4858e1b5a9d0",
            "type": "js",
            "contents": "function Apple() {\n\treturn(\n\t\t<>\n\t\t\t<h1>Apple!</h1>\n\t\t</>\n\t)\n}\n\nexport default Apple;\n",
            "__v": 0,
            "createdAt": "2019-12-04T08:12:59.388Z",
            "updatedAt": "2019-12-04T08:12:59.388Z"
        },
        {
            "child": [
                "5dd553be4561ae2bae9cb460"
            ],
            "_id": "5dd553be4561ae2bae9cb461",
            "projectId": "5dd61901353f4858e1b5a9d0",
            "name": "Component",
            "type": "directory",
            "__v": 0,
            "createdAt": "2019-12-04T08:12:59.388Z",
            "updatedAt": "2019-12-04T08:12:59.388Z"
        },
        {
            "child": [],
            "_id": "5dd553be4561ae2bae9cb460",
            "name": "Banana.js",
            "projectId": "5dd61901353f4858e1b5a9d0",
            "type": "js",
            "contents": "function Banana() {\n\treturn(\n\t\t<>\n\t\t\t<h1>Banana!</h1>\n\t\t</>\n\t)\n}\n\nexport default Banana;\n",
            "__v": 0,
            "createdAt": "2019-12-04T08:12:59.388Z",
            "updatedAt": "2019-12-04T08:12:59.388Z"
        },
        {
            "child": [],
            "_id": "5dd553be4561ae2bae9cb462",
            "name": "package.json",
            "projectId": "5dd61901353f4858e1b5a9d0",
            "type": "npm",
            "contents": "{\n  \"name\": \"new\",\n  \"version\": \"1.0.0\",\n  \"description\": \"\",\n  \"keywords\": [],\n  \"main\": \"src/index.js\",\n  \"dependencies\": {\n    \"react\": \"16.8.6\",\n    \"react-dom\": \"16.8.6\",\n    \"react-scripts\": \"3.0.1\"\n  },\n  \"devDependencies\": {\n    \"typescript\": \"3.3.3\"\n  },\n  \"scripts\": {\n    \"start\": \"react-scripts start\",\n    \"build\": \"react-scripts build\",\n    \"test\": \"react-scripts test --env=jsdom\",\n    \"eject\": \"react-scripts eject\"\n  },\n  \"browserslist\": [\">0.2%\", \"not dead\", \"not ie <= 11\", \"not op_mini all\"]\n}\n",
            "__v": 0,
            "createdAt": "2019-12-04T08:12:59.388Z",
            "updatedAt": "2019-12-04T08:12:59.388Z"
        }
    ]
}
```

```bash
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