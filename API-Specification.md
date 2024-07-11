# API Spec

1. 게시판 API

   - 게시글 생성 (POST) - Request : {title, content} - Response : { x }
   - 게시글 열람 (GET)
     - 게시글 목록
       - Pagenation 사용 ( 1페이지에 10개 )
       - Request : {index(요청하는 페이지 인덱스), perPage(인덱스 당 최대 게시글 개수), keyword(검색어)}
       - Response : {post_id, title, author_name, created_at, likes}의 array, 댓글 array
     - 게시글 내용
       - Request : {post_id}
       - Response : {post_id와 일치하는 post}
   - 게시글 수정 (PUT) - Request : {post_id, 수정된 title, 수정된 content} - Response : { x }
   - 게시글 삭제 (DELETE) - Request : {post_id} - Response : { x }

2. 댓글 API

   - 댓글 생성 (POST) - Request : {post_id, content} - Response : { x }
   - 댓글 열람 (GET) - Request : {post_id} - Response : {post_id와 일치하는 comment(id, content, author, created_at, likes)의 array}
   - 댓글 수정 (PUT) - Request : {comment_id, 수정된 content} - Response : { x }
   - 댓글 삭제 (DELETE) - Request : {comment_id} - Response : { x }

3. 회원 API

   - POST : /api/user/join
     - 설명 : 회원가입
     - Request : { email, password, nickname }
     - Response : { message }
   - POST : /api/user/login
     - 설명 : 로그인
     - Request : { email, password }
     - Response : { message }
   - POST : /api/user/logout (로그인 필요)
     - 설명: 로그아웃
     - Request : { x }
     - Response : { message }
   - POST : /api/user/check-password (로그인 필요)
     - 설명 : 비밀번호 확인
     - Request : { password }
     - Response : { message }
   - PUT : /api/user (로그인 필요, 비밀번호 확인 필요)
     - 설명 : 회원정보 수정
     - Request : { password, nickname }
     - Response : { message }
   - DELETE : /api/user (로그인 필요, 비밀번호 확인 필요)
     - 설명 : 회원 탈퇴
     - Request : { x }
     - Response : { message }

# 상세 Spec

향후 추가
