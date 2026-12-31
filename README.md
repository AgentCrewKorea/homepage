# agentcrew.kr homepage

agentcrew.kr 홈페이지 정본. 홈 PC `D:\fr-workspace\homepage`에서 Caddy로 서빙한다.

## 공지사항 올리는 방법

출시·업데이트·서비스 변경이 있을 때마다 공지 1건을 올린다.

1. `notice/2026-12-30-agent-inbox-1-0-0/`를 복사해 `notice/YYYY-MM-DD-짧은-영문-이름/`을 만든다.
2. 새 폴더의 `index.html`에서 제목(`<title>`, `<h2>`), canonical 주소, 날짜, 본문을 바꾼다. 본문은 무엇이 바뀌었는지와 어디서 받는지(링크)만 쓴다. 메일 수신 설정 전까지 문의 메일은 넣지 않는다.
3. `notice/index.html` 목록의 주석 바로 아래에 한 줄을 추가한다(최신이 위).
4. main에 반영하고 홈 PC 폴더(`D:\fr-workspace\homepage`)에도 반영돼야 사이트에 나온다. 게시는 오너 확인 후에 한다.

## 방문 통계 (Google Analytics 4)

- 모든 페이지 `<head>`에 `/assets/analytics.js`를 넣는다(새 공지 폴더는 기존 폴더를 복사하면 같이 들어간다).
- 측정 ID는 `assets/analytics.js`의 `GA_MEASUREMENT_ID` 한 곳만 바꾼다. `XXXX`가 남아 있으면 아무것도 보내지 않는다.
- blog.agentcrew.kr, agentcrew.kr/galaxy/도 같은 ID를 쓴다. 켤 때 개인정보처리방침의 시행일·최종 수정일을 배포일로 바꾼다.
