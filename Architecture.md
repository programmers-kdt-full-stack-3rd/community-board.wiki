### 프로젝트 아키텍쳐
<img width="700" alt="스크린샷 2024-08-03 오전 12 20 22" src="https://github.com/user-attachments/assets/6e5710d6-523d-4aae-83a5-e5a8f5ebef75">

### 우리의 Server = web server + WAS
- web server
    - API 요청 -> WAS에 라우팅
    - 화면 요청 -> index.html or 정적 파일 응답
- WAS
    - API 요청 처리 -> 관련 response 반환
- Our Server
    - 화면 요청 -> 화면을 보내줌
    - API 요청 -> 데이터베이스에 접근 + 처리