# 김하늘 웹툰 포트폴리오 — Between the Glances (2026)

웹툰 작화 · 캐릭터 디자인 · 웹툰 제작 어시스턴트 포트폴리오 원페이지 웹사이트입니다.  
모든 이미지가 `index.html` 단일 파일에 내장되어 있어 별도 에셋 경로 설정 없이 GitHub Pages에서 바로 배포됩니다.

## 포함된 파일
- `index.html` — 포트폴리오 메인 원페이지 (반응형, 라이트박스, 세로 스크롤 웹툰 뷰어 포함)
- `.nojekyll` — GitHub Pages가 Jekyll 빌드 없이 정적 HTML을 그대로 서빙하도록 설정
- `.gitignore` — OS·에디터 임시 파일 제외

## GitHub Pages로 배포하기 (웹 브라우저 업로드 방식)
1. GitHub에 로그인한 뒤 새 저장소(`New repository`)를 만듭니다. (예: `portfolio` 또는 `<아이디>.github.io`)
2. 저장소 상단의 **Add file → Upload files**를 클릭합니다.
3. 이 폴더 안의 `index.html`, `.nojekyll`, `.gitignore`, `README.md` 파일을 드래그해서 올린 뒤 **Commit changes**를 누릅니다.
4. 저장소의 **Settings → Pages** 메뉴로 이동합니다.
5. **Build and deployment > Source**를 `Deploy from a branch`로 두고, Branch를 `main` / `/ (root)`로 선택 후 **Save**를 누릅니다.
6. 약 1~2분 뒤 상단에 표시되는 주소(`https://<아이디>.github.io/<저장소명>/`)로 접속해 확인합니다.

## Git CLI로 배포하기 (Git 설치 환경)
```bash
git init -b main
git add .
git commit -m "Deploy webtoon portfolio"
git remote add origin https://github.com/<아이디>/<저장소명>.git
git push -u origin main
```
