# 스터디 노트 & 스터디 패널

문제 풀이(연습문제/모의고사 모드), OMR 답안지, 뽀모도로 자동 패턴, **우선순위 계획 및 요일별 작성 분석**을 한곳에서 관리하는 웹 노트와 크롬 확장 프로그램입니다.

## 1. GitHub Pages 배포 방법 (`index.html`)
1. 이 저장소 루트(`/`)에 `index.html` 파일을 업로드합니다.
   - `study-note-clean-v5.html` 파일명을 `index.html`로 변경해서 올리면 짧은 주소로 바로 열립니다.
2. 저장소 상단 **Settings → Pages**로 이동합니다.
3. **Build and deployment**에서 `Source: Deploy from a branch`, `Branch: main` / `/(root)` 선택 후 **Save**를 누릅니다.
4. 약 1분 뒤 배포가 완료되면 아래 주소로 접속할 수 있습니다.
   - `https://angerdenny.github.io/linux-master-2/`

## 2. 크롬 확장 프로그램(`스터디 패널`) 적용 방법
1. 로컬 폴더에 아래 파일만 둡니다.
   - `manifest.json`
   - `background.js`
   - `panel.js`
   - `icons/` (`icon16.png`, `icon48.png`, `icon128.png`)
2. `panel.js` 상단의 `CUSTOM_NOTE_URL`에 위 GitHub Pages 주소를 입력합니다.
   ```js
   const CUSTOM_NOTE_URL = "[https://angerdenny.github.io/linux-master-2/](https://angerdenny.github.io/linux-master-2/)";
