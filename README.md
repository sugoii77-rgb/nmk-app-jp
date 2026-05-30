# 韓国国立中央博物館 必見の10選 ガイド

오이시상(大石さん)의 국립중앙박물관 방문을 위한 일본어 가이드 웹앱.
순수 정적 HTML — 빌드 불필요.

## 배포 방법

### A. Vercel 웹 (가장 빠름, 1분)
1. https://vercel.com/new 접속
2. "Deploy" → 이 폴더를 드래그&드롭 또는 GitHub 레포 연결
3. Framework Preset: **Other** / 빌드 명령 비움 / 루트 그대로 → Deploy

### B. GitHub + Vercel 연동
\`\`\`bash
git init
git add .
git commit -m "feat: NMK Japanese guide for Oishi-san"
git branch -M main
git remote add origin https://github.com/sugoii77-rgb/nmk-guide-jp.git
git push -u origin main
\`\`\`
그 후 Vercel에서 Import Project → 위 레포 선택 → Deploy.

### C. Vercel CLI
\`\`\`bash
npm i -g vercel
vercel --prod
\`\`\`

## 수록 유물 10선
주먹도끼 · 빗살무늬토기 · 다뉴세문경 · 백제금동대향로 · 신라금관 · 반가사유상 · 성덕대왕신종 · 청자상감운학문매병 · 세한도 · 백자철화포도문호
