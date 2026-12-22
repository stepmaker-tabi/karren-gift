# 조준 카렌 20기 무료특강 혜택자료 페이지

- 비밀번호: 261222000 (index.html 하단 스크립트의 PW 값, 숫자 9자리)
- 비밀번호가 맞으면 계산기 3종 버튼이 열리고, 각 카드도 해당 계산기로 연결돼요 (새 창)
  1. 대출 한도 계산기 https://claude.ai/artifact/Vk8MmGhicTx4mezS6UjVps
  2. 재건축 계산기 https://claude.ai/artifact/MLeiEGX1b2YNtZzemT7Pe4
  3. 재개발 계산기 https://claude.ai/artifact/MfsjnxjSQTE4GqfVv961j6
- 카드 영상(v/ 폴더)은 계산기 예시 화면이고, 화면에 보일 때 자동 재생돼요
- 페이지를 열 때마다 비밀번호 입력 전 화면부터 보여요
- 검색엔진 노출 방지: vercel.json 의 X-Robots-Tag: noindex

## 배포
1. Vercel → Add New → Project → 이 폴더를 드래그(또는 Git 업로드)
2. Framework Preset: Other, Build 설정 없음
3. 배포 후 og:image 는 절대주소(https://도메인/og.jpg)로 바꾸면 카톡 미리보기가 더 안정적이에요

## 수정할 곳
- 비밀번호: `const PW = '261222000';` (자릿수를 바꾸면 input의 maxlength와 스크립트의 slice·자릿수 안내도 같이 바꿔 주세요)
- 계산기 주소: 스크립트의 `URLS` 배열과 혜택 열림 영역의 a 태그 3개
