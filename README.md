# 교대달력 (shift-calendar)

기아 화성공장 교대근무 달력 웹앱입니다. 만든 사람: 박인혁

- 라이브 주소: https://harmonious-crepe-7eb1fb.netlify.app
- 이 저장소(`main` 브랜치)에 파일을 올리면 Netlify가 자동으로 다시 배포합니다. (약 10초, 무료)

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 (화면·기능 전부) |
| `dan.json` | 2027 임단협·복지·수당 데이터 |
| `sw.js` | 오프라인 캐시(PWA) 서비스 워커 |
| `manifest.webmanifest` | 홈 화면에 추가할 때 쓰는 설정 |
| `icon-192.png`, `icon-512.png` | 앱 아이콘 |

## 수정한 뒤 올리는 방법

1. 이 저장소에서 바꾼 파일을 올립니다.
   - 웹에서: `Add file` → `Upload files` → 파일 선택 → `Commit changes`
   - 컴퓨터에서: 파일을 이 폴더에 덮어쓰고 `git add -A`, `git commit -m "수정"`, `git push`
2. 1~2분 뒤 라이브 주소를 새로 고치면 바뀐 화면이 나옵니다.
3. 휴대폰에서 예전 화면이 계속 보이면 브라우저 새로 고침(캐시 비우기)을 한 번 해 주세요.

## Netlify 설정 (참고)

- 연결 저장소: `dolsan2b-ui/shift-calendar`
- 배포 브랜치: `main`
- Build command: 없음 · Publish directory: `.` (빌드 없이 파일 그대로 배포)
