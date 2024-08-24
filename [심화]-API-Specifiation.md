## 사용자 관리 API

&nbsp;

### 사용자 목록 조회: `GET /api/admin/user?index={}&perPage={}&nickname={}&email={}`

- **Request**
    - Query
        - `index`: 1부터 시작하는 페이지 번호. 양의 정수. (기본값: `1`)
        - `perPage`: 페이지당 게시글 개수. 양의 정수. (기본값: `10`)
        - `nickname` : 검색할 닉네임
        - `email`: 검색할 이메일
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
          total:number// 총 유저수
          userInfo:{
            id: number,
            email: string,
            nickname: string,
            createdAt: Date,
            isDelete: boolean
            "statistics": {
              "comments": number
              "posts": number
            }
          }[]
        }
        ```
    - Status code: 400
    - Body
        ```json
        {
          "message": "유저가 존재하지 않습니다"
        }
        ```

&nbsp;

### 사용자 계정 삭제: `DELETE /api/admin/user/:user_id`

- **Request**
    - Param
        - `user_id` : 유저 id
- **Response**
    - Status code: 200
    - Body
        ```json
        {
          "message": "회원 탈퇴 성공",
        }
        ```

&nbsp;

### 사용자 계정 복구: `PATCH /api/admin/user/:user_id/restore`

- **Request**
    - Param
        - `user_id` : 유저 id
- **Response**
    - Status code: 200
    - Body
        ```json
        {
          "message": "회원 복구 성공",
        }
        ```

&nbsp;

### 사용자 활동 로그 조회: `GET /api/admin/log/:user_id?index={}&perPage={}`

- **Request**
    - Param
        - `user_id` : 유저 id
    - Query
        - `index`: 1부터 시작하는 페이지 번호. 양의 정수. (기본값: `1`)
        - `perPage`: 페이지당 게시글 개수. 양의 정수. (기본값: `10`)
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
          total:number,
          logs:{
            title:string,
            category: string,
            createdAt: Date
          }[]
        }
        ```

&nbsp;

---

&nbsp;

## 게시글 관리 API

&nbsp;

### 게시글 목록 조회: `GET /api/admin/post?index={}&perPage={}&keyword={}`

- **Request**
    - Query
        - `index`: 1부터 시작하는 페이지 번호. 양의 정수. (기본값: `1`)
        - `perPage`: 페이지당 게시글 개수. 양의 정수. (기본값: `10`)
        - `keyword` : 검색 키워드. 문자열.
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
          total: number // 총 게시글 수
          postHeaders: {
            id : number,
            title : string,
            author : string,
            createdAt : Date,
            isDelete: boolean,
            isPrivate: boolean
          }[]
        }
        ```

&nbsp;

### 게시글 삭제: `DELETE /api/admin/post/:post_id`

- **Request**
    - Param
        - `post_id` : 게시글 id
- **Response**
    - Status code: 200
    - Body
        ```json
        {
          "message": "게시글 삭제 success",
        }
        ```

&nbsp;

### 게시글 복구: **`PATCH /api/admin/post/:post_id/restore`**

- **Request**
    - Param
        - `post_id` : 게시글 id
- **Response**
    - Status code: 200
    - Body
        ```json
        {
          "message": "게시글 복구 success",
        }
        ```

&nbsp;

### 게시글 공개: `PATCH /api/admin/post/:post_id/public`

- **Request**
    - Param
        - `post_id` : 게시글 id
- **Response**
    - Status code: 200
    - Body
        ```json
        {
          "message": "게시글 공개 success",
        }
        ```

&nbsp;

### 게시글 비공개: `PATCH /api/admin/post/:post_id/private`

- **Request**
    - Param
        - `post_id` : 게시글 id
- **Response**
    - Status code: 200
    - Body
        ```json
        {
          "message": "게시글 비공개 success",
        }
        ```

&nbsp;

---

&nbsp;

## 통계 API

&nbsp;

### 전체 통계 조회: `GET /api/admin/stat?startDate={}&endDate={}&interval={}`

- **Request**
    - Query
        - `startDate`: 통계 집계 시작 날짜
        - `endDate`:  통계 집계 마지막 날짜
            - `startDate` 만 null일시 db에 저장된 처음 날짜부터 endDate까지 출력
            - `endDate` 만 null일시 startDate부터 db에 저장된 마지막 날짜 까지 출력
            - 둘다 null일시 db에 저장된 처음 날짜부터 db에 저장된 마지막 날짜 까지 출력
        - `interval` :
            - 기본값 : `daily`
            - `daily` : 하루 동안의 통계 (ex. 2024-08-22, 2024-08-23)
            - `mothly` : 한달 동안의 통계 (ex. 2024-07, 2024-08)
            - `yearly` : 1년 동안의 통계(ex.2024, 2025)
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
          totalStat: {
            posts: number,
            comments:number,
            views: number,
            users:number
          },
          intervalStats: {
              date: Date,
              posts: number,
              comments: number,
              views: number,
              users: number
            }[],
        }
        ```

&nbsp;

### 유저별 통계 조회 `GET /api/admin/stat/:user_id`

- **Request**
    - Param
        - `user_id` : 유저 id
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
          stats: {
            posts: number,
            comments:number,
            views: number,
          }
        }
        ```

&nbsp;

---

&nbsp;

## OAuth(소셜 로그인) API

&nbsp;

### 단순 로그인 및 회원가입

- 소셜 로그인으로, 연동된 계정에 로그인을 시도합니다.
- 연동된 계정이 없다면 랜덤 닉네임으로 회원가입 및 연동 후 로그인합니다.

#### 소셜 로그인 URL 조회 `GET /api/oauth/login-url/:provider`

- **Request**
    - Param
        - `provider`: 소문자만으로 구성된 OAuth 프로바이더 이름 (`google | kakao | naver`)
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
          "url": string,
        }
        ```

#### 소셜 로그인 처리 `POST /api/oauth/login`

- **Request**
    - Body
        ```tsx
        {
          "provider": "google" | "kakao" | "naver",
          "code": string, // 로그인 후 Redirect URI로 받은 Authorization code
        }
        ```
- **Response**
    - Status code: 200
    - Set-Cookie: accessToken, refreshToken
    - Body
        ```tsx
        {
          "message": "로그인 성공",
          "result": {
            "nickname": string,
            "loginTime": string, // ISO 8601 포맷, KST 기준(+09:00) 날짜·시각
          },
        }
        ```

&nbsp;

### 소셜 로그인 재확인

- 소셜 로그인으로 회원가입하여 이메일과 비밀번호가 없는 유저의 ‘비밀번호 재확인’을 대신하는 기능입니다.

#### 소셜 로그인 재확인 URL 조회 `GET /api/oauth/reconfirm-url/:provider`

- **Request**
    - Param
        - `provider`: 소문자만으로 구성된 OAuth 프로바이더 이름 (`google | kakao | naver`)
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
          "url": string,
        }
        ```

#### 소셜 로그인 재확인 처리 `POST /api/oauth/reconfirm`

- **Request**
    - Body
        ```tsx
        {
          "provider": "google" | "kakao" | "naver",
          "code": string, // 로그인 후 Redirect URI로 받은 Authorization code
        }
        ```
- **Response**
    - Status code: 200
    - Set-Cookie: tempToken
    - Body
        ```tsx
        {
          "message": "소셜 계정 확인 성공",
        }
        ```

&nbsp;

### 소셜 로그인 연동 추가

- 기존 유저에 소셜 로그인 연동을 추가합니다.

#### 연동 추가를 위한 소셜 로그인 URL 조회 `GET /api/oauth/link-url/:provider`

- **Request**
    - Param
        - `provider`: 소문자만으로 구성된 OAuth 프로바이더 이름 (`google | kakao | naver`)
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
          "url": string,
        }
        ```

#### 소셜 로그인 연동 추가 처리 `POST /api/oauth/link`

- **Request**
    - Body
        ```tsx
        {
          "provider": "google" | "kakao" | "naver",
          "code": string, // 로그인 후 Redirect URI로 받은 Authorization code
        }
        ```
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
          "message": "소셜 계정 연동 성공",
        }
        ```

&nbsp;

### 소셜 로그인 연동 해제 `DELETE /api/oauth/link/:provider`

- 회원의 소셜 로그인 연동 하나를 해제합니다.
- 소셜 로그인으로 가입하여 이메일·비밀번호 정보가 없는 상태에서는 마지막으로 하나 남은 소셜 로그인 연동을 해제할 수 없습니다.
- **Request**
    - Param
        - `provider`: 소문자만으로 구성된 OAuth 프로바이더 이름 (`google | kakao | naver`)
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
          "message": "소셜 계정 연동 해제 성공",
        }
        ```

&nbsp;

---

&nbsp;

## 회원 API 확장

### 유저 자신의 정보 조회 `GET /api/user`

- **Request**
    - 로그인 필요
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
            "email": string | null,
            "nickname": string,
            "connected_oauth": ("google" | "kakao" | "naver")[],
        }
        ```

&nbsp;

### 유저 정보 수정 (확장) `PUT /api/user`

- **Request**
    - 로그인 필요
    - Body
        - `email` 옵셔널 필드 추가
            - 이메일을 이미 등록했는데 입력하면 에러
            - 이메일을 등록하지 않았는데 누락하면 에러
        ```typescript
        {
        "email"?: string | undefined,
        "nickname": string,
        "password": string,
        }
        ```
- **Response**
    - Status code: 200
    - Body
        ```tsx
        {
            "message": "회원정보 수정 성공",
        }
        ```
