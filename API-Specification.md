# API Spec

## 1. 게시판 API

### 게시글 생성 (POST)

- Request : {title, content} - Response : { x }

### 게시글 열람 (GET)

- 게시글 목록
  - Pagenation 사용 ( 1페이지에 10개 )
  - Request : {index(요청하는 페이지 인덱스), perPage(인덱스 당 최대 게시글 개수), keyword(검색어)}
  - Response : {post_id, title, author_name, created_at, likes}의 array, 댓글 array
- 게시글 내용
  - Request : {post_id}
  - Response : {post_id와 일치하는 post}

### 게시글 수정 (PUT)

- Request : {post_id, 수정된 title, 수정된 content} - Response : { x }

### 게시글 삭제 (DELETE)

- Request : {post_id} - Response : { x }

## 2. 댓글 API

### 댓글 생성: `POST /api/comment`

- 설명: 로그인한 회원의 댓글을 게시글 ID가 `post_id`인 게시글에 `content`라는 내용으로 생성
- 로그인 필요
- Request body:
  ```typescript
  {
    post_id: number, // 양의 정수
    content: string,
  }
  ```
- Response body: 없음

### 댓글 열람: `GET /api/comment?post_id={}&index={}&perPage={}`

- 설명: 게시글 ID가 `post_id`인 게시글에 달린 댓글 목록 조회
- Request
  - body: 없음
  - query
    - `post_id`: 게시글 ID. 양의 정수.
    - `index`: 1부터 시작하는 페이지 번호. 양의 정수. (기본값: 마지막 페이지)
    - `perPage`: 페이지당 댓글 개수. 양의 정수. (기본값: 50)
- Response body:
  ```typescript
  {
    comments: {
      id: number,
      content: string,
      author_id: number,
      author_nickname: string,
      created_at: string, // ISO 8601 날짜/시각 형태
      updated_at?: string | null, // ISO 8601 날짜/시각 형태
      likes: number,
      user_liked: boolean,
    }[]
  }
  ```

### 댓글 수정: `PATCH /api/comment`

- 설명: 댓글 ID가 `comment_id`인, 회원 본인의 댓글 내용 수정
- 로그인 필요
- Request body:
  ```typescript
  {
    comment_id: number, // 양의 정수
    content: string,
  }
  ```
- Response body: 없음

### 댓글 삭제: `DELETE /api/comment/{comment_id}`

- 설명: 댓글 ID가 `comment_id`인, 회원 본인의 댓글 삭제
- 로그인 필요
- Request body: 없음
- Response body: 없음

## 3. 회원 API

### 회원가입: `POST /api/user/join`

- Request Body:
  ```ts
  {
      email: string,
      password: string,
      nickname: string
  }
  ```
- Response Body:
  ```ts
  {
      message: string,
  }
  ```

### 로그인: `POST /api/user/login`

- Request Body:
  ```ts
  {
      email: string,
      password: string,
  }
  ```
- Response Body:
  ```ts
  {
      message: string,
      result:{
        nickname: string,
        loginTime: string, // 한국 시간으로 ISO 8601 형태
        isLogin: boolean,
      }
  }
  ```

### 로그아웃: `POST /api/user/logout`

- 로그인 필요
- Request Body: 없음
- Response Body:
  ```ts
  {
      message: string,
  }
  ```

### 비밀번호 확인: `POST /api/user/check-password`

- 설명 : 중요한 작업을 수행하기 전 비밀번호 확인
- 로그인 필요
- Request Body:
  ```ts
  {
      password: string,
  }
  ```
- Response Body:
  ```ts
  {
      message: string,
  }
  ```

### 회원정보 수정: `PUT /api/user`

- 설명 : 비밀번호, 닉네임 수정
- 로그인, 비밀번호 확인 필요
- Request Body:
  ```ts
  {
      password: string,
      nickname: string,
  }
  ```
- Response Body:
  ```ts
  {
      message: string,
  }
  ```

### 회원 탈퇴: `DELETE /api/user`

- 설명 : User db에 `isdeleted = true`로 변경
- 로그인, 비밀번호 확인 필요
- Request Body: 없음
- Response Body:
  ```ts
  {
      message: string,
  }
  ```
