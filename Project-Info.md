# 커뮤니티 게시판

## 프로젝트 소개
사용자들이 자유롭게 글, 댓글을 작성하며, 서로 소통 할 수 있는 애플리케이션 입니다.

<img width="500" alt="스크린샷 2024-07-31 오후 11 36 56" src="https://github.com/user-attachments/assets/0b90cad4-96eb-4262-8332-7e18a5cc0d67">

---

## 주요 기능

<details>
<summary><b>회원 기능</b></summary>
<div markdown="1">

### 1. 회원 가입: 사용자가 새로운 계정을 생성 합니다.
   
<img width="500" alt="스크린샷 2024-07-31 오후 11 41 40" src="https://github.com/user-attachments/assets/07ead836-57d8-42f3-b76f-86e0354eeccc">

### 2. 로그인 : 사용자가 계정에 로그인 합니다.

<img width="500" alt="스크린샷 2024-07-31 오후 11 49 11" src="https://github.com/user-attachments/assets/adbb97ce-57e6-4b00-aeef-986c6b674e0d">

### 3. 정보 수정 : 사용자 계정의 정보를 수정 합니다.

<img width="500" alt="스크린샷 2024-07-31 오후 11 49 11" src="https://github.com/user-attachments/assets/c7b83328-7c62-4335-8216-ea05a3e7343c">

### 4. 회원 탈퇴 : 사용자 계정을 삭제 합니다.

<img width="500" alt="스크린샷 2024-07-31 오후 11 49 11" src="https://github.com/user-attachments/assets/648464e9-be23-4803-b11e-0aa63dadbc0e">

</div>
</details>

---

<details>
<summary><b>게시글 기능</b></summary>
<div markdown="1">

### 2. 게시글
   - 게시글 작성 : 사용자가 게시글을 작성 합니다.
   - 게시글 조회 : 사용자가 게시글을 조회 합니다.
   - 게시글 수정 : 사용자가 게시글을 수정 합니다.
   - 게시글 삭제 : 사용자가 게시글을 삭제 합니다.
   - 게시글 검색 : 사용자가 게시글을 검색 합니다.

</div>
</details>

---

<details>
<summary><b>댓글 기능</b></summary>
<div markdown="1">
   
### 3. 댓글
  - 댓글 작성 : 사용자가 게시글에 댓글을 작성 합니다.
  - 댓글 수정 : 사용자가 댓글을 수정 합니다.
  - 댓글 삭제 : 사용자가 댓글을 삭제 합니다.
  
</div>
</details>

---

<details>
<summary><b>좋아요</b></summary>
<div markdown="1">

### 4. 좋아요
  - 게시글 좋아요, 취소 : 사용자가 게시글에 좋아요를 추가 or 취소 합니다.
  - 댓글 좋아요, 취소 : 사용자가 댓글에 좋아요를 추가, 취소 합니다.

</div>
</details>

---

## 기술 스택
### **Frontend**
<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=React&logoColor=white">
<img src="https://img.shields.io/badge/React Router-CA4245?style=for-the-badge&logo=React Router&logoColor=white">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white">

### **Backend**
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=Node.js&logoColor=white">
<img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=Express&logoColor=white">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white">

### **DB**
<img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=MariaDB&logoColor=white">

### **인증**
<img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JSON Web Tokens&logoColor=white">

## **프로젝트 구조**
```
📦 community-board
┣ 📂 client # FE 폴더
┃ ┣ 📂 src
┃ ┃ ┣ 📂 api # http request 함수
┃ ┃ ┣ 📂 assets # 렌더링 할 사진 파일
┃ ┃ ┣ 📂 component # 각 기능별 컴포넌트
┃ ┃ ┣ 📂 page # app.tsx에서 routing하는 페이지
┃ ┃ ┣ 📂 state # 전역 state with Zustand
┃ ┃ ┗ 📂 hooks # 커스텀 훅
┃ ┗ 📜 app.tsx # client main
┣ 📂 server # BE 폴더
┃ ┣ 📂 controller # 실제 API 구현
┃ ┣ 📂 route # 라우팅
┃ ┣ 📂 DB # database 관련 기능
┃ ┃ ┣ 📂 context # 각 table 별 접근(CRUD) 로직 정의 (sql문...)
┃ ┃ ┣ 📂 sql # table.sql
┃ ┃ ┣ 📂 model # db data를 server에서 다루기 쉽게 변환하는 model type , interface
┃ ┃ ┗ 📂 mapper # select한 db data를 model로 바꿔줌.
┃ ┗ 📂 middleware # 개발한 middleware 모아놓는 곳
┗ 📂 shared # 공용 타입 및 함수 (로컬 패키지)
```