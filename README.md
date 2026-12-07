# 내 미니도서관 (Dropbox 개인 웹앱)

서버 없이 iPhone Safari에서 직접 Dropbox 계정에 연결해 `e-book 01` · `e-book 02` 폴더의 이북을 검색·열람·기록하는 정적 웹앱입니다.

- 라이브 주소: `https://paultreclau.github.io/my-library/`
- OAuth 2.0 PKCE 방식을 사용해 서버나 비밀키 없이 브라우저에서 직접 Dropbox API와 통신합니다.
- 모든 책 목록·독서기록·형광펜·북마크·메모는 기기 내부(`IndexedDB`, `localStorage`)에만 저장됩니다.
