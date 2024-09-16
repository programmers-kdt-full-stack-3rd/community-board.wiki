### 1. Project clone

프로젝트를 로컬에 다운로드 합니다.

```sh
 git clone https://github.com/programmers-kdt-full-stack-3rd/community-board.git
```

<br>

### 2. package 설치

프로젝트에서 사용한 패키지를 설치합니다. (최초 디렉토리는 community-board)

```sh
 # client, server, shared가 workspaces로 묶여있음
 # 따라서 root 폴더에서만 npm i 하면 모든 프로젝트의 의존성이 root의 node_modules에 설치됨!
 (sudo) npm i
```

<br>

### 3. DB table 추가

프로젝트에서 사용하는 database, table을 추가합니다.

#### 방법 1: 사용 중인 MariaDB에 직접 추가하기

```
 # community-board/server/db/sql 디렉토리에서 마리아 DB 로그인
 mariadb -u root -p #로그인 예시

 # 프로젝트 데이터베이스 생성
 CREATE DATABASE community_board;
 # 데이터베이스 생성 성공 시 데이터베이스 선택
 use community_board

 # sql파일 실행 -> table 추가 (참조 무결성 때문에 반드시 순서대로 실행!)
 SOURCE 1_roles.sql;
 SOURCE 2_users.sql;
 SOURCE 3_posts.sql;
 SOURCE 4_comments.sql;
 SOURCE 5_chats.sql;
 SOURCE 6_refresh_tokens.sql;
 SOURCE 7_oauth.sql;
 SOURCE 8_permissions.sql;
 SOURCE 9_role_permission.sql;
 SOURCE 10_user_log_caategories.sql;
 SOURCE 11_user_logs.sql;

 # 실제로 테이블 설치 결과 확인
 show tables;
```

#### 방법 2: Docker Compose에 세팅하기

```sh
# sql 디렉토리에서
docker-compose -f docker-compose.yaml up -d
```

<br>

### 4. 환경 변수 설정 (.env 파일 추가하기)
- client와 server 디렉토리에 .env 파일을 생성하고 변수들을 추가합니다.
- server/.env (OAuth 관련 환경 변수는 [OAuth(소셜 로그인) 서비스별 초기 설정](OAuth(소셜-로그인)-서비스별-초기-설정) 문서 참고)
```sh
PORT # server에서 사용하는 포트번호

# DB config
DB_HOST=localhost
DB_PORT=3306 # DB의 포트번호
DB_USER # server에서 DB 접근할 때 사용하는 USER ID
DB_PSWORD # server에서 DB 접근할 때 사용하는 PASSWORD
DB_NAME=community_board # DB 이름

# 각 토큰 암호화, 복호화에 사용하는 시크릿 키 (아무거나 입력해도 됨)
ACCESS_TOKEN_KEY
REFRESH_TOKEN_KEY
TEMP_TOKEN_KEY

# OAuth(소셜 로그인) Client ID / Client Secret
OAUTH_GOOGLE_CLIENT_ID
OAUTH_GOOGLE_CLIENT_SECRET
OAUTH_KAKAO_CLIENT_ID
OAUTH_KAKAO_CLIENT_SECRET
OAUTH_NAVER_CLIENT_ID
OAUTH_NAVER_CLIENT_SECRET
```
- client/.env
```sh
VITE_SERVER_ADDRESS=http://localhost:${SERVER_PORT} # client -> server api 요청 시 사용하는 서버 주소
VITE_CHAT_ADDRESS=http://localhost:3000 # chat_server의 주소
```
- chat_server/.env
```sh
API_SERVER_ADDRESS=http://localhost:${SERVER_PORT} # 메인 서버 주소
DOCKER_HOST_IP=localhost
REDIS_PORT=6379
KAFKA_PORT_1=9092
KAFKA_PORT_2=9093
KAFKA_PORT_3=9094
CHAT_PORT # 채팅 서버 포트
HTTP_PORT # 메인 서버 포트
```
- consumer_server
```sh
API_SERVER_ADDRESS=http://localhost:${SERVER_PORT}
DOCKER_HOST_IP=localhost
DB_PORT=3306
DB_USER
DB_PSWORD
DB_NAME=community_board
KAFKA_PORT_1=9092
KAFKA_PORT_2=9093
KAFKA_PORT_3=9094
```

<br>

### 5. kafka 세팅

- 카프카 세팅
```sh
# community_board 디렉토리에서
docker-compose -f docker-compose.yaml up -d
```

<br>

### 6. 프로젝트 실행 방법

client 빌드 파일을 server에서 제공하기 때문에 </br>
server 실행 후, 해당 주소로 접속하면 client 화면을 만날 수 있음.

```sh
 # 터미널을 3개 띄우기
 
 # 1번째 터미널 -----------------
 # 위치 : client 디렉토리
 npm run build # client가 빌드됨

 # 위치 : server 디렉토리
 npm run dev # server가 실행됨

 # 2번째 터미널
 # 위치 : chat_server
 npm run dev

 # 3번째 터미널
 # 위치 : consumer_server
 npm run dev

 # 각각의 터미널에서 에러 발생하는지 확인

 # 이후, 프로젝트 실행 확인하기
 http://localhost:${PORT}에 접근 (브라우저 사용)

```