## 게시글 API

&nbsp;

### 게시글 목록 조회: `GET /api/post?index={}&perPage={}&keyword={}&sortBy={}`

조건에 따라 게시글 목록을 조회합니다.

- **Request**
  - Query
    - `index`: 1부터 시작하는 페이지 번호. 양의 정수. (기본값: `1`)
    - `perPage`: 페이지당 게시글 개수. 양의 정수. (기본값: `10`)
    - `keyword`: 검색 키워드. 문자열.
    - `sortBy`: 정렬 방법.
      - 지정하지 않음: 작성일 내림차순 정렬.
      - `1`: 조회수 내림차순 정렬.
      - `2`: 좋아요 내림차순 정렬.
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      total: number,
      postHeaders: {
        id : number,
        title : string,
        author_nickname : string,
        created_at : Date,
        likes : number,
        views : number,
      }[],
    }
    ```

&nbsp;

### 게시글 내용 조회: `GET /api/post/{post_id}`

게시글 하나의 내용을 조회합니다.

- **Request**
  - Param
    - `post_id`(필수): 게시글 ID. 양의 정수.
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      post: {
        id: number,
        title: string,
        content: string,
        author_id: number,
        author_nickname: string,
        is_author: boolean,
        created_at: string,
        updated_at: string | undefined,
        views: number,
        likes: number,
        user_liked: boolean,
      },
    }
    ```

&nbsp;

### 게시글 생성: `POST /api/post`

주어진 내용으로 게시글을 생성합니다.

- **Request**
  - 로그인 필요
  - Body
    ```typescript
    {
      title: string,
      content: string,
    }
    ```
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      message: string,
    }
    ```

&nbsp;

### 게시글 수정: `PATCH /api/post/{post_id}`

게시글 ID가 `post_id`인 회원 자신의 게시글을 수정합니다.

- **Request**
  - 로그인 필요
  - Param
    - `post_id`(필수): 로그인한 회원 자신의 게시글 ID. 양의 정수.
  - Body: 비어 있지 않은 문자열을 담은 필드 하나 이상 필요.
    ```typescript
    {
      title: string | undefined,
      content: string | undefined,
    }
    ```
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      message: string,
    }
    ```

&nbsp;

### 게시글 삭제: `DELETE /api/post/{post_id}`

게시글 ID가 `post_id`인 회원 자신의 게시글을 삭제합니다. DB 레코드를 삭제하지 않고, 삭제 여부 컬럼만 변경합니다.

- **Request**
  - 로그인 필요
  - Param
    - `post_id`(필수): 로그인한 회원 자신의 게시글 ID. 양의 정수.
  - Body: 없음.
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      message: string,
    }
    ```

&nbsp;

---

&nbsp;

## 댓글 API

&nbsp;

### 댓글 목록 조회: `GET /api/comment?post_id={}&index={}&perPage={}`

게시글 ID가 `post_id`인 게시글에 달린 댓글 목록을 조회합니다.

- **Request**
  - Query
    - `post_id`(필수): 게시글 ID. 양의 정수.
    - `index`: 1부터 시작하는 페이지 번호. 양의 정수. (기본값: 마지막 페이지)
    - `perPage`: 페이지당 댓글 개수. 양의 정수. (기본값: `50`)
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      comments: {
        id: number,
        content: string,
        author_id: number,
        author_nickname: string,
        created_at: string,
        updated_at: string | null,
        likes: number,
        user_liked: boolean,
      }[]
    }
    ```

&nbsp;

### 댓글 생성: `POST /api/comment`

게시글 ID가 `post_id`인 게시글에 `content`라는 내용으로, 로그인한 회원의 새 댓글을 생성합니다.

- **Request**
  - 로그인 필요
  - Body
    ```typescript
    {
      post_id: number, // 양의 정수
      content: string,
    }
    ```
- **Response**
  - Status code: 201
  - Body: 없음

&nbsp;

### 댓글 수정: `PATCH /api/comment`

댓글 ID가 `comment_id`인, 회원 자신의 댓글 내용을 수정합니다.

- **Request**
  - 로그인 필요
  - Body
    ```typescript
    {
      comment_id: number, // 양의 정수
      content: string,
    }
    ```
- **Response**
  - Status code: 200
  - Body: 없음

&nbsp;

### 댓글 삭제: `DELETE /api/comment/{comment_id}`

댓글 ID가 `comment_id`인, 회원 자신의 댓글을 삭제합니다. DB 레코드를 삭제하지 않고, 삭제 여부 컬럼만 변경합니다.

- **Request**
  - 로그인 필요
  - Body: 없음
- **Response**
  - Status code: 200
  - Body: 없음

&nbsp;

---

&nbsp;

## 회원 API

&nbsp;

### 회원 가입: `POST /api/user/join`

주어진 정보로 회원을 생성합니다.

- **Request**
  - Body
    ```typescript
    {
      email: string,
      password: string,
      nickname: string,
    }
    ```
- **Response**
  - Status code: 201
  - Body
    ```typescript
    {
      message: string,
    }
    ```

&nbsp;

### 로그인: `POST /api/user/login`

회원 이메일과 비밀번호가 일치하면 쿠키로 토큰을 발급합니다.

- **Request**
  - Body
    ```typescript
    {
      email: string,
      password: string,
    }
    ```
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      message: string,
      result:{
        nickname: string,
        loginTime: string, // ISO 8601 형태, 한국 시간대
        isLogin: boolean,
      }
    }
    ```

&nbsp;

### 로그아웃: `POST /api/user/logout`

쿠키에서 토큰을 제거하고, 서버에 저장한 리프레시 토큰을 파기합니다.

- **Request**
  - 로그인 필요
  - Body: 없음
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      message: string,
    }
    ```

&nbsp;

### 비밀번호 확인: `POST /api/user/check-password`

회원 정보 수정, 회원 탈퇴 등의 중요한 작업을 수행하기 전에 비밀번호를 확인합니다.

- **Request**
  - 로그인 필요
  - Body
    ```typescript
    {
      password: string,
    }
    ```
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      message: string,
    }
    ```

&nbsp;

### 회원 정보 수정: `PUT /api/user`

회원 자신의 비밀번호와 닉네임을 변경합니다.

- **Request**
  - 로그인 필요
  - 비밀번호 확인 필요
  - Body
    ```typescript
    {
      password: string,
      nickname: string,
    }
    ```
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      message: string,
    }
    ```

&nbsp;

### 회원 탈퇴: `DELETE /api/user`

회원 자신을 탈퇴 처리합니다. DB 레코드를 삭제하지 않고, 삭제 여부 컬럼만 변경합니다.

- **Request**
  - 로그인 필요
  - 비밀번호 확인 필요
  - Body: 없음
- **Response**
  - Status code: 200
  - Body
    ```typescript
    {
      message: string,
    }
    ```

&nbsp;

---

&nbsp;

## 좋아요 API

&nbsp;

### 게시글 좋아요 등록: `POST /api/like/post/{post_id}`

게시글 ID가 `post_id`인 게시글에, 회원의 좋아요를 등록합니다.

- **Request**
  - 로그인 필요
  - Body: 없음
- **Response**
  - Status code: 201
  - Body: 없음

&nbsp;

### 게시글 좋아요 취소: `DELETE /api/like/post/{post_id}`

게시글 ID가 `post_id`인 게시글에서, 회원의 좋아요를 취소합니다.

- **Request**
  - 로그인 필요
  - Body: 없음
- **Response**
  - Status code: 200
  - Body: 없음

&nbsp;

### 댓글 좋아요 등록: `POST /api/like/comment/{comment_id}`

게시글 ID가 `comment_id`인 댓글에, 회원의 좋아요를 등록합니다.

- **Request**
  - 로그인 필요
  - Body: 없음
- **Response**
  - Status code: 201
  - Body: 없음

&nbsp;

### 댓글 좋아요 취소: `DELETE /api/like/comment/{comment_id}`

게시글 ID가 `comment_id`인 댓글에서, 회원의 좋아요를 취소합니다.

- **Request**
  - 로그인 필요
  - Body: 없음
- **Response**
  - Status code: 200
  - Body: 없음
