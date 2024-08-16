# BE 상세 Task 목록

## 1. 권한 분리 시스템 구현 (RBAC)

### 1. DB 생성

-   role DB 생성 (역할)
    -   admin : 운영자
    -   user: 로그인 유저
    -   anonymous: 비로그인 유저
-   permission DB 생성 (권한)
    -   게시글 관련 권한
        -   게시글 조회 권한은 기본적으로 모든 사용자에게 부여
        -   게시글 쓰기
        -   게시글 지우기
    -   댓글 관련 권한
        -   댓글 쓰기
        -   댓글 지우기
    -   좋아요 관련 권한
        -   좋아요 추가
        -   좋아요 삭제
    -   유저 관련 권한
        -   로그인 (비로그인 유저만 가능)
        -   로그아웃(로그인 유저만 가능)
        -   회원탈퇴
-   roles_permission DB 생성 (각 역할에 부여될 권한 매핑)
-   usersDB에 role_id 추가

### 2. RBAC 함수 생성

-   해당 유저의 Role 조회 기능
-   해당 유저의 권한 확인 기능
-   해당 역할의 권한 확인 기능
-   권한 추가 기능
-   역할 추가 기능
-   역할에 권한 맵핑 기능

### 참고 문서

https://medium.com/@jayantchoudhary271/building-role-based-access-control-rbac-in-node-js-and-express-js-bc870ec32bdb

---

## 2. 사용자 관리 기능 구현

### 1. 사용자 목록 조회

-   `GET /api/admin/user?index={}&perPage={}&nickname={}&email={}`
-   삭제된 사용자도 목록에 포함
-   가입일 스키마에 추가
-   pagination기능 추가

### 2. 사용자 계정 삭제/복구

-   사용자 계정 삭제 : `DELETE /api/admin/user/:user_id`
    -   `handleDeleteUser` 함수 사용
-   사용자 계정 복구 : `PATCH /api/admin/user/:user_id/restore`
    -   DB에서 isDelete = 0으로 바꾸는 기능 추가

### 3. 사용자 활동 로그 조회

-   `GET /api/admin/log/:user_id?index={}&perPage={}`
-   활동 로그 DB 데이터 가져오기
-   pagination기능 추가

---

## 3. 게시글 관리

### 1. 게시글 목록 조회

-   `GET /api/admin/post?index={}&perPage={}&keyword={}`
-   삭제된 게시글도 목록에 포함
-   pagination기능 추가
-   posts_contexts에 `getPostHeaders` 참고

### 2. 게시글 삭제/복구

-   게시물 삭제 : `DELETE /api/admin/post/:post_id`
    -   posts_controller에 `handlePostDelete` 함수 사용
-   게시물 복구 : `PATCH /api/admin/post/:post_id/restore`
    -   DB에서 isDelete = 0으로 바꾸는 기능 추가

### 3. 게시물 상태 변경 (공개/비공개)

-   posts DBschema 변경 (isPrivate Column추가)
-   posts 게시판 불러오는 부분 수정
-   게시글 공개 API: `PATCH /api/admin/post/:post_id/public`
    -   DB에서 isPrivate = 0으로 바꾸는 기능 추가
-   게시글 비공개 API: `PATCH /api/admin/post/:post_id/private`
    -   DB에서 isPrivate = 1으로 바꾸는 기능 추가

---

## 4. 통계 데이터 수집 기능 구현

### 1. 사용자 활동 로그 수집

-   활동 로그 DB 생성
-   게시글, 댓글 생성시 로그 DB에 저장

---

## 5. 통계 데이터 제공 기능 구현

### 1. 전체 통계 데이터 API 구현

-   `GET /api/admin/stat?startDate={}&endDate={}&interval={}`
-   게시물 수, 댓글수, 조회수, 유저수 출력
-   날짜별 통계 데이터 출력 기능 (추후 구현)

### 2. 유저별 통계 데이터 API 구현

-   `GET /api/admin/stat/:user_id`
-   해당 유저가 쓴 게시물 수, 댓글수, 조회수 출력

---

## 6. 소셜 로그인 (OAuth 2.0)

### 1. DB 테이블 생성 및 스키마 수정

- `oauth_providers` 테이블 생성 (OAuth 서비스 제공자 목록)
  - id: integer (PK)
  - name: varchar(30)
- `oauth_connections` 테이블 생성 (OAuth와 유저 연결)
  - id: integer (PK)
  - user_id: integer => `users.id`
  - oauth_provider_id: integer => `oauth_providers.id`
  - oauth_account_id: integer
- `users` 테이블 수정
  - email, password, salt: NOT NULL 제약 조건 제거
    - OAuth로 가입하는 시점에는 이 필드를 세팅할 수 없다.

### 2. 소셜 로그인 구현

#### 1. OAuth 회원가입·로그인

- 서비스별 OAuth 로그인 요청 URL 조회 API 구현
- Redirect URI로 GET 요청 시 핸들링 구현
  1. 인가 코드로 액세스 토큰 요청
  2. 1에서 전달받은 액세스 토큰 검증 요청
  3. 유저 리소스 요청 (1에서 전달받은 액세스 토큰 사용)
  4. 3에서 전달받은 회원번호를 통해 회원가입 여부를 확인하여 로그인 또는 회원가입 처리
     - 닉네임 임의 부여 또는 직접 설정

#### 2. OAuth 회원탈퇴

- OAuth 재로그인 요청 API 구현
- 이메일 정보가 없고 OAuth 연동이 하나만 남은 회원의 탈퇴 API 구현
  1. OAuth 재로그인 요청
  2. 1에서 전달받은 액세스 토큰 검증 요청
  3. OAuth 연결 끊기 (1에서 전달받은 액세스 토큰 사용)
  4. 회원탈퇴 처리

#### 3. 이메일 회원의 OAuth 연동 추가·해제 구현

- 이메일 회원의 OAuth 연동 추가 구현
  - 회원가입·로그인 구현 내용 재사용
- 이메일 회원의 OAuth 연동 해제 구현
  - 회원탈퇴 구현 내용 일부 재사용

#### 4. OAuth 가입 회원의 정보 수정 구현

- 최초 1회 이메일 부여 구현 (회원 정보 수정 가능하도록)
  - OAuth 재로그인 요청 API 활용

---

## 7. 인가 시스템 및 권한별 API 접근 제한

### 1. Permisson check 미들웨어 작성

- Express의 Request 객체에 주입한 userId 필드를 사용하여, DB에서 유저의 권한 보유 여부 확인 (users, roles_permission 테이블 조회)

### 2. 권한별 API 접근 제한 구현

- 어떤 권한을 요구하는 API에 Permission check 미들웨어 연결
