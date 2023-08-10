
### 과제 1. 사용자 회원가입 엔드포인트 <br/>

```html
🎯 [POST] /join
```


#### Request
```json
{
  "email": "wnated@wanted.com",
  "password": "wanted-internship"
}
```

#### Response

성공
```json
{
  "code": "200",
  "message": "회원가입을 성공하였습니다.",
  "data": null
}
```

실패
```json
{
  "code": "400",
  "message": "유효성검사 실패",
  "data": {
    "email": "이메일 조건: @ 포함"
  }
}
```

실패
```json
{
  "code": "400",
  "message": "유효성검사 실패",
  "data": {
    "password": "비밀번호 조건: 8자 이상"
  }
}
```
실패
```json
{
  "code": "400",
  "message": "유효성검사 실패",
  "data": {
    "password": "비밀번호 조건: 8자 이상"
  }
}
```
실패
```json
{
  "code": "400",
  "message": "이미 가입된 이메일입니다.",
  "data": null
}
```
### 과제 2. 사용자 로그인 엔드포인트 <br/>
```html
🎯 [POST] /login
```
#### Request
```json
{
  "email": "wnated@wanted.com",
  "password": "wanted-internship"
}
```

#### Response

성공
```json
{
  "code": "200",
  "message": "로그인 성공",
  "data": {
    "id": 1,
    "email": "wnated@wanted.com"
  }
}
```
Response Header
```
authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ3YW50ZWQiLCJyb2xlIjoiVVNFUiIsImlkIjoyLCJleHAiOjE2OTIyNDQ2ODMsImVtYWlsIjoid25hdGVkQHdhbnRlZC5jb20ifQ.ulHmMgsdf3C-ni9lwZr1m-sP6JHKcEbZgPeQBsf1qMctkBDEv8p2O-kN9DFrnsnzcLQheLR8R7yhAg4V9tn3ag 
```

실패
```json
{
  "code": "400",
  "message": "로그인실패",
  "data": null
}
```

### 과제 3. 새로운 게시글을 생성하는 엔드포인트 <br/>
```html
🎯 [POST] /user/posts
```
#### Request
```json
{
  "title": "원티드 백엔드 인텁십",
  "content": "글 생성 엔드포인트"
}
```

#### Response

성공
```json
{
  "code": "200",
  "message": "글 작성을 성공했습니다.",
  "data": null
}
```

실패
```json
{
  "code": "400",
  "message": "로그인을 진행해 주세요",
  "data": null
}
```

### 과제 4. 게시글 목록을 조회하는 엔드포인트 <br/>
```html
🎯 [GET] /posts?page=1&size=10
```

#### Response

성공
```json
{
  "code": "200",
  "message": "글 리스트 조회를 성공했습니다.",
  "data": [
    {
      "id": 7,
      "title": "과제 7",
      "content": "게시글 삭제 기능 구현"
    },
    {
      "id": 6,
      "title": "과제 6",
      "content": "게시글 수정 기능 구현"
    },
    {
      "id": 5,
      "title": "과제 5",
      "content": "게시글 단건조회 기능 구현"
    },
    {
      "id": 4,
      "title": "과제 4",
      "content": "게시글 목록조회 기능 구현"
    },
    {
      "id": 3,
      "title": "과제 3",
      "content": "게시글 등록 기능 구현"
    },
    {
      "id": 2,
      "title": "과제 2",
      "content": "로그인 기능 구현"
    },
    {
      "id": 1,
      "title": " 1",
      "content": "회원가입 기능 구현"
    }
  ]
}
```

### 과제 5. 특정 게시글을 조회하는 엔드포인트 <br/>
```html
🎯 [GET] /posts/{postId}
```

#### Response

성공
```json
{
  "code": "200",
  "message": "글 조회에 성공했습니다.",
  "data": {
    "id": 1,
    "title": " 1",
    "content": "회원가입 기능 구현"
  }
}
```

실패
```json
{
  "code": "404",
  "message": "존재하지 않는 글입니다.",
  "data": null
}
```

### 과제 6. 특정 게시글을 수정하는 엔드포인트 <br/>
```html
🎯 [POST] /user/posts/{postId}
```
#### Request
```json
{
  "title": "제목을 수정합니다.",
  "content": "수정된 내용입니다."
}
```

#### Response

성공
```json
{
  "code": "200",
  "message": "글 수정을 성공했습니다.",
  "data": null
}
```

실패
```json
{
  "code": "404",
  "message": "존재하지 않는 글입니다.",
  "data": null
}
```
실패
```json
{
  "code": "400",
  "message": "로그인을 진행해 주세요",
  "data": null
}
```

실패
```json
{
  "code": "403",
  "message": "게시글을 수정/삭제 할 수 있는 사용자는 게시글 작성자만이어야 합니다.",
  "data": null
}
```

### 과제 7. 특정 게시글을 삭제하는 엔드포인트 <br/>
```html
🎯 [DELETE] /user/posts/{postId}
```
#### Response

성공
```json
{
  "code": "200",
  "message": "글 삭제를 성공했습니다.",
  "data": null
}
```

실패
```json
{
  "code": "404",
  "message": "존재하지 않는 글입니다.",
  "data": null
}
```
실패
```json
{
  "code": "400",
  "message": "로그인을 진행해 주세요",
  "data": null
}
```

실패
```json
{
  "code": "403",
  "message": "게시글을 수정/삭제 할 수 있는 사용자는 게시글 작성자만이어야 합니다.",
  "data": null
}
```
