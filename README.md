# 라이브핏 AI 코칭 — 웹/PWA 배포본

휴대폰에서 바로 열고 홈 화면에 앱처럼 추가할 수 있게 만든 GitHub Pages용 파일 모음입니다.

## 올릴 파일 (이 폴더의 파일 전부)

| 파일 | 하는 일 |
| --- | --- |
| `index.html` | 앱 본체 (한 장짜리 화면) · 하단에 © 2026 이기복 고지 |
| `manifest.webmanifest` | 앱 이름·색·아이콘 정보 (홈 화면 추가에 쓰임) |
| `sw.js` | 오프라인 캐시 (인터넷이 끊겨도 열림) |
| `icon-192.png`, `icon-512.png` | 안드로이드 홈 화면 아이콘 |
| `icon-180.png` | 아이폰 홈 화면 아이콘 |
| `icon-maskable-512.png` | 안드로이드 적응형 아이콘 |
| `privacy.html` | 개인정보처리방침 (Play 스토어 등록용 공개 주소) |
| `terms.html` | 이용약관 (사용 범위·저작권 안내) |

## GitHub에 올리는 순서

1. <https://github.com/new> → Repository name `livefit-ai`, **Public**, "Add a README file"은 체크하지 않음 → **Create repository**
2. 저장소 첫 화면의 **uploading an existing file** → 이 폴더의 파일을 모두 끌어다 놓기 → **Commit changes**
3. **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main** / **/(root)** → **Save**
4. 1~2분 뒤 <https://kiboklee.github.io/livefit-ai/> 접속
5. 휴대폰 크롬에서 오른쪽 위 ⋮ → **홈 화면에 추가** (아이폰은 사파리 공유 → 홈 화면에 추가)

## 나중에 앱 내용을 고칠 때

`index.html`만 새 파일로 바꿔 올리면 됩니다. 방문자에게는 새로 열 때 최신 화면이 보입니다.
(캐시 이름을 바꿔야 할 만큼 크게 바뀌면 `sw.js`의 `livefit-ai-v1`을 `livefit-ai-v2`처럼 올려 주세요.)
