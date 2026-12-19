# 카렌 무료특강 사전 학습 페이지 (부동산 기초 3가지)

정적 페이지입니다. 빌드 과정 없이 그대로 배포됩니다.

## 배포
1. vercel.com → Add New → Project → 이 폴더를 끌어다 놓기 (또는 `npx vercel --prod`)
2. Framework Preset: Other / Build Command: 비움 / Output Directory: 비움(루트)

## 공개 일정 (한국 시간, 자동)
- 기초 1~3: 12월 19일(토)부터 모두 공개
- 종료: 12월 22일(화) 18:00 (카운트다운 종료 문구로 바뀜)

시각을 바꾸려면 index.html 맨 아래 `<script>`의 `open:` 값과 `END` 값을 고치면 됩니다.

## 카카오톡 미리보기 이미지
배포 후 index.html의 `<meta property="og:image" content="/og.jpg">`를
`https://배포된주소/og.jpg` 처럼 전체 주소로 바꿔 다시 배포하세요.
