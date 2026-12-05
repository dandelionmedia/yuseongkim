# yuseongkim

AI콘텐츠마케팅연구소 유쌤클래스 김유성 소장(친절한유성쌤) 퍼스널브랜딩 웹페이지입니다.

- 주소: https://dandelionmedia.github.io/yuseongkim/
- 공식 홈페이지: https://www.yussamclass.com/

## 파일 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 페이지 전체 (HTML·CSS·JS 한 파일, 반응형) |
| `img/` | 프로필 사진, 로고, 저서 표지, 교육 현장 사진 |
| `data/gallery.json` | 「교육 현장 기록」 갤러리 목록 (최신 글이 맨 위) |
| `robots.txt`, `sitemap.xml` | 검색엔진 노출용 |
| `.nojekyll` | GitHub Pages가 파일을 그대로 쓰도록 하는 설정 |

## 내용 고치기

- 최근 활동, 이번 주 일정, 저서, 프로그램, 채널, FAQ 등은 `index.html` 아래쪽 `/* ===== 내용 수정은 이 부분에서 ===== */` 구역의 목록을 고치면 됩니다.
- 교육 현장 기록은 `data/gallery.json`의 `items` 맨 앞에 글을 추가하면 됩니다.
  `{"cat":"교육기관/학교 교육","title":"제목","date":"2026-12-05","url":"게시글 주소","img":""}`
  `img`를 비워 두면 제목으로 디자인 카드가 자동으로 만들어지고, `img/파일명.jpg`를 넣으면 사진으로 보입니다.

## GitHub Pages 켜기

Settings → Pages → Build and deployment → Source: `Deploy from a branch` → Branch: `main`, 폴더 `/ (root)` → Save
