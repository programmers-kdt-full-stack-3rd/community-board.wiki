## 목차

- [OAuth 서비스별 초기 설정](https://github.com/programmers-kdt-full-stack-3rd/community-board/wiki/OAuth(%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8)-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%B3%84-%EC%B4%88%EA%B8%B0-%EC%84%A4%EC%A0%95#oauth-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%B3%84-%EC%B4%88%EA%B8%B0-%EC%84%A4%EC%A0%95)
  - [Kakao](https://github.com/programmers-kdt-full-stack-3rd/community-board/wiki/OAuth(%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8)-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%B3%84-%EC%B4%88%EA%B8%B0-%EC%84%A4%EC%A0%95#kakao)
  - [NAVER](https://github.com/programmers-kdt-full-stack-3rd/community-board/wiki/OAuth(%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8)-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%B3%84-%EC%B4%88%EA%B8%B0-%EC%84%A4%EC%A0%95#naver)
  - [Google](https://github.com/programmers-kdt-full-stack-3rd/community-board/wiki/OAuth(%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8)-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%B3%84-%EC%B4%88%EA%B8%B0-%EC%84%A4%EC%A0%95#google)
- [환경 변수 설정 (`.env`)](https://github.com/programmers-kdt-full-stack-3rd/community-board/wiki/OAuth(%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8)-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%B3%84-%EC%B4%88%EA%B8%B0-%EC%84%A4%EC%A0%95#%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95-env)

<br>

## OAuth 서비스별 초기 설정

`<포트번호>` 자리에는 각자 루트 디렉터리의 `.env` 파일에 적용한 번호를 기입합니다.

<br>

### Kakao

> https://developers.kakao.com/

- 내 애플리케이션 → 애플리케이션 추가하기 → 필수 항목을 기입하고 계속 진행
- 사이드바 → 앱 키
  - REST API 키: `.env` 파일에 `OAUTH_KAKAO_CLIENT_ID`의 값으로 기록
- 사이드바 → 카카오 로그인
  - 활성화 설정: ON
  - Redirect URI: `http://localhost:<포트번호>/oauth/redirect/kakao`
- 사이드바 → 카카오 로그인 → 보안 (카카오는 클라이언트 시크릿이 필수 사항은 아님)
  - Client Secret: 코드 생성 → `.env` 파일에 `OAUTH_KAKAO_CLIENT_SECRET`의 값으로 기록
  - 활성화 상태: 사용함

<br>

### NAVER

> https://developers.naver.com/

- GNB → Application → 애플리케이션 등록
  - 사용 API: 네이버 로그인 (제공 정보 선택 없음)
  - 로그인 오픈 API 서비스 환경 추가: ‘PC 웹’, ‘모바일 웹’
    - 서비스 URL: `http://localhost:<포트번호>`
    - 네이버 로그인 Callback URL: `http://localhost:<포트번호>/oauth/redirect/naver` (= Redirect URI)
- 개요 → 애플리케이션 정보
  - Client ID: `.env` 파일에 `OAUTH_NAVER_CLIENT_ID`의 값으로 기록
  - Client Secret: `.env` 파일에 `OAUTH_NAVER_CLIENT_SECRET`의 값으로 기록

<br>

### Google

> https://console.cloud.google.com/

- 프로젝트 만들기
- 알림의 프로젝트 선택 클릭, 또는 좌상단 로고 우측의 드롭다운 메뉴에서 프로젝트 선택
- 좌상단 햄버거 메뉴 → API 및 서비스 → OAuth 동의 화면
  - User Type: 외부
  - Step 1. OAuth 동의 화면: 필수 항목만 채우기
  - Step 2. 범위: `...auth/userinfo.profile` 선택
  - Step 3. 테스트 사용자: 생략
  - Step 4. 요약: 설정 확인 후 최하단, ‘대시보드로 돌아가기’
- 사이드바 → 사용자 인증 정보
  - 사용자 인증 정보 만들기 → OAuth 클라이언트 ID
  - 애플리케이션 유형: 웹 애플리케이션
  - 승인된 JavaScript 원본: `http://localhost:<포트번호>`
  - 승인된 리디렉션 URI: `http://localhost:<포트번호>/oauth/redirect/google`
  - 결과 확인 (나중에 항목 수정하는 페이지에서도 확인 가능)
    - 클라이언트 ID: `.env` 파일에 `OAUTH_GOOGLE_CLIENT_ID`의 값으로 기록
    - 클라이언트 보안 비밀번호: `.env` 파일에 `OAUTH_GOOGLE_CLIENT_SECRET`의 값으로 기록

<br>

## 환경 변수 설정 (`.env`)

**Client Secret은 외부로 노출되면 안 됩니다.** Client ID는 로그인 URL 등으로 노출될 수 있으나 정상입니다.

```
OAUTH_GOOGLE_CLIENT_ID= # Google 클라이언트 ID
OAUTH_GOOGLE_CLIENT_SECRET= # Google 클라이언트 시크릿

OAUTH_KAKAO_CLIENT_ID= # Kakao 클라이언트 ID
OAUTH_KAKAO_CLIENT_SECRET= # Kakao 클라이언트 시크릿

OAUTH_NAVER_CLIENT_ID= # NAVER 클라이언트 ID
OAUTH_NAVER_CLIENT_SECRET= # NAVER 클라이언트 시크릿
```
