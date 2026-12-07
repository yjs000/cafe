# 모카이브 (Mocarchive)

사진으로 발견하고 지도로 기록하는 개인 카페 커뮤니티 UI 데모입니다.

## 로컬 실행

Python 3가 설치된 환경에서 프로젝트 루트에서 실행합니다.

```sh
python3 -m http.server 4173 --directory dist
```

브라우저에서 http://localhost:4173 에 접속합니다. 별도 빌드나 패키지 설치는 필요하지 않습니다.

## 구성

- `dist/index.html`: 반응형 탐색 화면과 사진 상세·업로드 모달
- `dist/style.css`: 데스크톱·모바일 스타일
- `dist/app.js`: 카페 탐색, 지역·분위기 필터, 사진 업로드, 저장, 좋아요, 댓글
- `.openai/hosting.json`: 기존 비공개 Sites 배포 설정

지도와 카페 정보는 데모용 예시입니다. 사진은 Unsplash, 글꼴은 Google Fonts에서 불러오므로 인터넷 연결이 필요합니다. 사용자 기록은 브라우저의 localStorage에 저장되며, 실제 로그인·서버·지도 API는 연결되어 있지 않습니다.

## 배포

GitHub Pages: https://yjs000.github.io/cafe/

`main` 브랜치에 push하면 `.github/workflows/pages.yml`이 `dist/`를 GitHub Pages에 자동 배포합니다. 저장소 Settings → Pages의 Source는 GitHub Actions로 설정합니다.

기존 비공개 Sites 데모: https://mocarchive-cafe-map-k7p4.mossy-shore-3609.chatgpt.site
