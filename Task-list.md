# 전체 Task

Task 나누기

1. 회원 기능 개발

   - 회원 가입

     - POST : /api/user/join
     - Request body 유효성 검사 -> 에러 띄우기
     - 비밀번호 해싱 (crypto 패키지 사용)
     - 사용자 정보 DB에 저장
     - 성공 response 반환
     - Login 페이지로 리다이렉트 (백엔드에서 구현해도 되고, 프론트에서 구현해도 됨)

   - 로그인

     - POST : /api/user/login
     - Request body 유효성 검사 -> 에러 띄우기
     - DB에서 조회 -> 없으면 에러 띄우기
     - 단, isDelete == true면 없는 것 취급
     - 비밀번호 해싱 후 비교 -> 틀리면 에러 띄우기
     - 토큰 생성 후 클라이언트 저장
       - Access token
         - 저장 : 클라이언트 cookie
         - 기간 : 1시간
       - Refresh token
         - 저장 : 클라이언트 cookie, 서버 DB -> 새로 table 생성 후 PR 해주기
         - 기간 : 24시간 ( 1일 )
     - 성공 response 반환

   - 미들웨어

     - 토큰 검증 미들웨어
     - 토큰 재발급 미들웨어

   - 회원 정보 수정 (닉네임, 비밀번호)

     - PUT : /api/user
     - Request body 유효성 검사 -> 에러 띄우기
     - 비밀번호 확인 절차 거치기 -> 에러 띄우기
     - DB 수정하기
     - 성공 response 반환

   - 회원 탈퇴 (삭제)
     - DELETE : /api/user
     - Request body 유효성 검사 -> 에러 띄우기
     - 비밀번호 확인 절차 거치기 -> 에러 띄우기
     - DB 삭제하기
     - 성공 response 반환

-> 로그인을 해야 사용할 수 있는 거??

1. 게시글 & 댓글 기능

   - 게시글 열람 (로그인 노필요)

     - 게시글 목록 불러오기
       - GET : /api/post?index={}&perPage={}&keyword={} => 키워드는 null 허용
       - If keyword != null
         - DB에서 서칭하기 (posts의 title, content에서 포함하는게 있는지?)
       - Else
         - DB에서 서칭하기 (해당 index의 posts array)
       - 단, isDelete == true는 안보이게 하기
       - Posts array 반환
       - (Array.length == 0 -> 클라이언트에서 “없습니다” 표시 보여주기)
     - 게시글 내용 보기
       - GET : /api/post/{post_id}
       - DB 서칭 -> 없으면 에러
       - Posts 반환
         - Id, author_id -> nickname, title, content, create_at, updated_at, post_id -> likes, views

   - 로그인 인증 필요 -> 토큰 인증 미들웨어

   - 게시글 생성

     - POST : /api/post
     - Request body 유효성 검사 -> 에러 띄우기
     - Posts DB에 저장
     - 성공 response 반환
     - 내용 보는 페이지로 이동 (클라이언트에서 해도 됨)

   - 게시글 수정

     - PUT : /api/post
     - Request body 유효성 검사 -> 에러 띄우기
     - Posts DB 수정
     - 성공 response 반환
     - 메인 페이지로 (1 page)

   - 게시글 삭제
     - DELETE : /api/post
     - Request body 유효성 검사 -> 에러 띄우기
     - Posts DB의 isDelete 수정
     - 성공 response 반환
     - 메인 페이지로 (1 page)

2. 댓글

   - 댓글 열람 (로그인 노필요)

     - 댓글 목록 불러오기
       - GET : /api/comment/{post_id}
       - Comments array 반환
         - Comments (id, content, created_at, updated_at, id -> likes, author_id -> nickname)
       - 단, isDelete == true는 안보이게 하기
       - (Array.length == 0 -> 클라이언트에서 “없습니다” 표시 보여주기)

   - 로그인 인증 필요 -> 토큰 인증 미들웨어

   - 댓글 생성

     - POST : /api/comment
     - Request body 유효성 검사 -> 에러 띄우기
     - Comments DB에 저장
     - 성공 response 반환
     - 해당 게시글 페이지 업데이트 (클라이언트에서 해도 됨)

   - 댓글 수정

     - PUT : /api/comment
     - Request body 유효성 검사 -> 에러 띄우기
     - Comments DB 수정
     - 성공 response 반환
     - 해당 게시글 페이지 업데이트 (클라이언트에서 해도 됨)

   - 댓글 삭제
     - DELETE : /api/comment
     - Request body 유효성 검사 -> 에러 띄우기
     - Comments DB의 isDelete 수정
     - 성공 response 반환
     - 해당 게시글 페이지 업데이트 (클라이언트에서 해도 됨)

회원, 게시글, 댓글은 테이블에 isDelete boolean 추가 -> 실제 삭제가 아니게 하기

# 백엔드 (BE) 상세 Task 목록

향후 추가

# 프론트엔드 (FE) 상세 Task 목록

향후 추가
