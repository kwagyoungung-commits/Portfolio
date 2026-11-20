# KWAK YOUNGUNG · 활동 포트폴리오

네이비·화이트 디자인의 정적 웹 포트폴리오입니다. 별도 설치나 빌드가 필요 없습니다.
올리브영 / 퓨처앤드림 / 학업&직무능력의 11개 활동과 상세 과정, 과제 이미지를 포함합니다.

## GitHub Pages에 올리는 순서

1. GitHub에서 새 Public 저장소를 만듭니다. 이름 예시: `youngung-portfolio`.
2. 압축을 풀고 **이 폴더 안의 파일과 assets 폴더**를 저장소 최상위에 업로드합니다. `index.html`이 최상위에 있어야 합니다. ZIP 자체를 올리면 웹페이지로 표시되지 않습니다.
3. 업로드를 Commit합니다. 기본 브랜치 이름이 main인지 확인합니다.
4. 저장소의 Settings → Pages를 엽니다.
5. Build and deployment의 Source에서 Deploy from a branch를 선택합니다.
6. Branch에서 main, 폴더에서 /(root)를 선택한 뒤 Save를 누릅니다.
7. 배포가 끝나면 Pages 설정 화면에 표시되는 실제 주소를 이력서에 넣습니다. 저장소 주소와 웹페이지 주소는 다릅니다.

공식 안내: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 파일 구성

- index.html: 첫 화면과 카테고리 영역
- style.css: 기본 디자인과 화면 크기별 배치
- readability.css: 굵은 제목, 진한 글자색, 모바일 글자 크기 설정
- app.js: 활동 내용, 상세 화면과 이미지 확대
- assets/: 프로필·결과물 이미지와 PDF
- .nojekyll: 정적 파일을 그대로 제공하기 위한 설정

## 자료 안내

- 웹페이지의 모든 PDF 다운로드·열기 버튼을 제거했습니다.
- 활동 상세의 과제 이미지는 클릭하면 확대할 수 있습니다.
- AI 생성·재구성 이미지와 기획안·목표 수치는 화면의 설명을 확인하세요.
- 공개 게시 대상은 제공된 포트폴리오 파일입니다. 비밀번호·인증정보·개인 작업 경로는 포함하지 않았습니다.

## 이후 수정

app.js의 활동 내용, index.html의 표지 문구, style.css의 디자인을 수정한 뒤 변경 파일을 같은 저장소에 올리고 Commit하면 됩니다. 기존 ChatGPT 웹주소와 GitHub Pages는 각각 별도 배포본이므로 GitHub에 옮긴 뒤에는 수정 파일도 GitHub에 반영해야 합니다.

## 활동 이미지 추가

스크래퍼·선크림 상품 이미지, 컨테이너·인코텀즈 학습 참고 이미지, AI로 재구성한 창고 이미지를 해당 활동의 대표 이미지와 상세 갤러리에 반영했습니다. 창고는 실제 개선 전후를 촬영한 사진이 아니며, 학습 도표는 직접 작성한 노트가 아닙니다.
