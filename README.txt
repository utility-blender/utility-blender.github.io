Mikusa Archive — 1차 제작본 (PC 우선)

1. 실행
   ZIP을 원하는 폴더에 풀고 index.html을 브라우저로 여세요.
   HTML 파일, style.css, assets 폴더는 같은 위치에 유지하세요.

2. GitHub Pages
   압축을 푼 mikusa-archive 폴더 안의 파일과 assets 폴더를
   GitHub Pages의 게시 루트에 올리면 됩니다.
   별도 빌드, 서버, JavaScript는 필요 없습니다.

3. 메인 페이지 수정
   index.html의 [수정 01]~[수정 07] 주석을 확인하세요.
   사진: assets/cover-placeholder.png, assets/profile-placeholder.png
   사진 교체: 실제 이미지 파일을 assets에 넣고 img 태그의 src/alt,
   대표 사진의 figcaption을 바꾸거나 기존 자리표시 이미지를 같은 이름으로 덮어쓰세요.
   SNS: https://example.com/... 주소를 실제 공개 계정 링크로 교체하세요.
   @your_handle, 소개문 및 링크 목록도 필요에 따라 수정하세요.

4. 메뉴
   Home → index.html
   About → about.html
   Music → music.html
   Collection → collection.html
   Activities → activities.html
   Etc. → etc.html
   Links → links.html
   Archive → archive.html

   하위 페이지는 정상 이동을 위해 기본 골격만 만들었습니다.
   메뉴 구조가 달라지면 이후 모든 HTML 파일에서 같은 메뉴를 수정해야 합니다.

5. 디자인
   CSS 파일 맨 위의 :root 색상 변수에서 전반적인 테마를 바꿀 수 있습니다.
   PC 화면을 우선 설계했으며 작은 창에서 본문이 깨지지 않도록 기본 대응만 넣었습니다.
