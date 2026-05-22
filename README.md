# COLLECTOR 2030 — Gallery Website

David Kracov 단독전 페이지. 단일 HTML + 이미지 폴더 구조입니다.

## 구조
- index.html        : 메인 페이지 (이 파일 하나만 열면 됩니다)
- images/           : 작품 이미지 8장 (JPEG)

## 여는 법 (Cursor)
1. 압축을 풀고 `collector2030` 폴더를 Cursor에서 "Open Folder"로 엽니다.
2. index.html 을 브라우저로 열면 사이트가 보입니다.
   (VS Code/Cursor 의 Live Server 확장 사용을 권장)

## 자주 바꾸는 부분
- 작품명/캡션 : index.html 의 <figcaption class="cap"> 안 텍스트
- 작가 소개   : id="artist" 섹션
- 주소/시간/연락처 : id="visit" 섹션 + <footer>
- 정책 링크   : <footer> 의 .foot-policy (현재 빈 링크 #)

## 이미지 파일
- images/butterfly-heart.jpg
- images/love.jpg
- images/flower-lips.jpg
- images/hot-air-balloons.jpg
- images/bang.jpg
- images/pop.jpg
- images/musical-notes.jpg
- images/installation-view.jpg
