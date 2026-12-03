# 토실이 준비 노트 🐣

도완 · 명주 부부의 출산·육아 준비 페이지. (출산 예정 2027년 4월)

- 배포: https://gangdo98.github.io/tosil-story/
- 잠금: 메인 포털(https://gangdo98.github.io/)에서 4자리 비밀번호로 한 번 풀고 들어옵니다. 이 사이트 자체 잠금 화면은 2026-11-27에 없앴습니다.
- 상단 오른쪽 `메인` 버튼으로 포털로 돌아갑니다.

## 구성

| 탭 | 내용 |
| --- | --- |
| 📸 사진 | 주수별 초음파 타임라인(8/28 7주4일 · 9/29 12주1일 2장 · 10/17 14주5일 · 11/24 20주1일) · 한 줄 성장 기록 |
| 🛒 살 것 | 우리 구매 리스트(일본 구매·출산 직후 3종·신생아 준비물·회사 복지)와 `지혜구매`(지인 홈런이 리스트)를 분리. `찌구매but일본구매`에는 후쿠오카에서 살 것만 |
| ✅ 할 일 | 중기(20~27주) / 후기(28~36주) / 막달(37~40주, 대청소·세탁기·에어컨) / 출산 직후 + 출생신고·행복출산 원스톱 안내 카드 |
| 🏥 병원 | 주수별 필수 검사 안내 · 다음 검진 카드 · 루안느 예약확인서(개인정보 가림) · 검진 메모 · 선택 제왕 안내·대처 팁 |
| 💰 지원금 | 첫만남이용권·부모급여·아동수당·부산형 산후조리비·진료비(국민행복카드 발급 완료)·동구 첫 돌 축하꾸러미·유축기 대여·품안愛·철분제·배우자 출산전후휴가 + 산후도우미 비용 비교 + 6+6 육아휴직 플랜 |
| 🎒 출산가방 | 산모 / 아기 / 아빠 / 서류 체크리스트 |
| ✏️ 이름 | 이름 후보 · 선물 기록 |

## 동작

- 접속한 날짜로 임신 주수·D-Day·진행률·태아 크기 비유를 자동 계산합니다 (기준: 2027-04-12 = 40주 0일, 280일).
- 체크 상태는 Firebase Realtime Database(`tosil_story/state/checks`)로 두 폰이 실시간 공유하고, `localStorage`는 오프라인 캐시로 함께 씁니다. 이름 후보·선물 기록도 `tosil_story/home/story/names` · `tosil_story/home/story/gifts`로 두 폰이 함께 씁니다(지운 항목은 `{d:1,t}` 흔적으로 남겨 다른 폰에서 되살아나지 않게 함). 메모는 이 기기에만 저장됩니다.
- 파일만 있으면 동작합니다(빌드 없음). `index.html`을 열면 되고, GitHub Pages는 main 브랜치 루트를 그대로 씁니다.

## 실시간 동기화 (Firebase)

- 프로젝트: `tosil-family` · Realtime Database URL: `https://tosil-family-default-rtdb.asia-southeast1.firebasedatabase.app` (싱가포르 리전)
- 경로: `tosil_story/state/checks` (체크된 항목 id만 `true`로 저장) · `tosil_story/home/story/names`, `tosil_story/home/story/gifts` (항목마다 `{t, ...}` , 지움은 `{d:1,t}`)
- `state/names` 같은 새 경로는 아직 규칙에 없습니다. 이름·선물은 이미 열려 있는 `home` 아래(`home/story/...`)에 두어 규칙을 바꾸지 않았습니다. `home` 노드는 `토실이 방` 사이트가 `home/checks`·`home/memos`·`home/custom`으로 쓰고 있어 `story`로 갈라 두었습니다.
- 2026-12-01에 `gangdo98@gmail.com` 계정으로 프로젝트를 새로 만들었습니다. 보안 규칙은 루트(`/`)를 막고, 이 사이트가 쓰는 `tosil_story/state/checks`만 읽고 쓰게 열어 두었습니다. DB 전체 덤프는 401로 막힙니다.
- 규칙 요약: 루트 `.read/.write false` · `tosil_story/state/checks` · `home` · `trip/fukuoka/*` · `playroom` 열기 · `hitstay/rooms/*`는 익명 로그인 필요(방장만 패 쓰기, 자기 패만 읽기).

## 수정할 때

- 내용은 `app.js`의 데이터 블록(`SIZE`, `JPBUY`, `BIRTH3`, `ESSENTIALS`, `COMPANY`, `TASK_STAGES`, `EXAMS`, `MONEY`, `BAG`)만 고치면 됩니다. 지인 리스트는 `friend-list.js`.
- `index.html`의 `styles.css?v=`, `app.js?v=` 쿼리를 함께 올리면 캐시가 갱신됩니다.

## 지원금 수치 출처 (2026-11-25 확인)

- 보건복지부·복지로: 첫만남이용권, 부모급여, 아동수당
- 부산광역시·동구: 출산지원금, 부산형 산후조리비
- 국민건강보험공단: 임신·출산 진료비
- 고용노동부: 부모 함께 육아휴직제(6+6), 배우자 출산전후휴가

2027년 예산·조례에 따라 달라질 수 있으니 신청 전에 원문을 확인하세요.
