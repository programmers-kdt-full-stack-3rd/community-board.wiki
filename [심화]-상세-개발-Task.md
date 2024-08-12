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
-   권한 확인 기능

### 3. Permisson check 미들웨어 개발

### 참고 문서

https://medium.com/@jayantchoudhary271/building-role-based-access-control-rbac-in-node-js-and-express-js-bc870ec32bdb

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

### 4. 게시물 상태 변경 (공개/비공개)

-   posts DBschema 변경 (isPrivate Column추가)
-   posts 게시판 불러오는 부분 수정
-   게시글 공개 API: `PATCH /api/admin/post/:post_id/public`
    -   DB에서 isPrivate = 0으로 바꾸는 기능 추가
-   게시글 비공개 API: `PATCH /api/admin/post/:post_id/private`
    -   DB에서 isPrivate = 1으로 바꾸는 기능 추가

## 통계 데이터 수집 기능 구현

### 1. 사용자 활동 로그 수집

-   활동 로그 DB 생성
-   게시글, 댓글 생성시 로그 DB에 저장

## 통계 데이터 제공 기능 구현

### 1. 전체 통계 데이터 API 구현

-   `GET /api/admin/stat?startDate={}&endDate={}&interval={}`
-   게시물 수, 댓글수, 조회수, 유저수 출력
-   날짜별 통계 데이터 출력 기능 (추후 구현)

### 2. 유저별 통계 데이터 API 구현

-   `GET /api/admin/stat/:user_id`
-   해당 유저가 쓴 게시물 수, 댓글수, 조회수 출력
