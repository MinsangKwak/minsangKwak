# 곽민상 · Minsang Kwak

**웹 접근성과 공통 UI에 강한 웹 퍼블리셔입니다.**

금융결제원·NICE평가정보에서 인증·조회·납부 화면과 공통 UI를 구축하고 운영했습니다.
HTML·CSS·JavaScript로 의미 구조와 화면 동작을 만들고, 키보드 조작·초점 이동·표·모달·고대비를 구현 단계에서 함께 검수합니다.

[포트폴리오](https://kwakminsang.notion.site/overview) · [minsangwork0821@gmail.com](mailto:minsangwork0821@gmail.com) · [010-9816-9939](tel:01098169939)

<br>

| 141개 PC 화면 | 21개 화면 단독 구축 | 웹 접근성 심사 통과 |
| :-- | :-- | :-- |
| 어카운트인포 PC 개편의 공통 컴포넌트·레이아웃·초기화 구조 설계 | 국세 납부 POS의 사용자·관리자 화면과 UI 가이드, 최종 QA | 운영 중인 금융결제원 홈페이지, 2025년 12월 공식 심사 |

<br>

## 접근성을 이렇게 구현합니다

[KWCAG 2.2](https://www.rra.go.kr/ko/reference/kcsList_view.do?nb_seq=5247&nb_type=6) 검사항목을 실제 UI에 연결한 사례입니다.

| 검사항목 | 구현·검수 사례 |
| :-- | :-- |
| 6.1.1 키보드 사용 보장 | 금융 UI의 Tab·Shift+Tab 이동, 검색의 방향키·Enter 선택, 메뉴·모달의 Escape 닫기 |
| 6.1.2 초점 이동과 표시 | focus-visible 외곽선, 모달 최초 초점과 닫은 뒤 실행 요소로 복귀, 오류·경로 이동 후 제목으로 초점 안내 |
| 5.3.1 표의 구성 | 어카운트인포·국세 납부 POS에서 caption·th·scope로 제목 셀과 데이터 셀의 관계 구성 |
| 7.3.2 레이블 제공 | label·for로 입력 이름을 연결하고 aria-describedby로 도움말·오류 설명 제공 |
| 7.3.1 오류 정정 | 은행 본인확인·Spring MVC·neighbo에서 오류 안내와 입력 상태를 연결하고 수정할 위치로 초점 이동 |
| 5.4.3 명도 대비 | neighbo 본문 색상 토큰 11개 조합을 4.5:1 기준으로 자동 검사, 국세 납부 POS 고대비 테마 검수 |

<br>

## 경력 · 6년 3개월

<sub>2026.11.30 기준, 고용보험 자격이력 일 단위 합산</sub>

**금융결제원** · UX/UI팀 · 2025.06 ~ 현재<br>
<sub>(주)휴머니아 소속 · 금융결제원 상주</sub>

**담당:** 어카운트인포·결제서비스 포털과 22개 대외 서비스 UI 운영 단독 전담, 금융 서비스 UI 신규 구축 3건

- 웹 접근성: 금융결제원 홈페이지의 과학기술정보통신부 웹 접근성 인증(WA)을 획득했습니다. (웹와치, 2025.12.09 ~ 2026.12.08)
- 공통 컴포넌트: 모달·선택상자·펼침형 표를 포함해 UI에 들어가는 요소 대부분을 새 규격으로 시스템화하고, 키보드·스크린리더 대응을 기본으로 넣었습니다. 외부 라이브러리를 쓰기 어려운 폐쇄적인 개발 환경에 맞춰 jQuery 없이 Vanilla JavaScript로만 구현했고, 담당 서비스 전체에 적용해 작업 기간을 1달 줄였습니다.
- 운영 개선: 레거시 서비스를 정리해 월평균 수정 요청을 20~30건에서 0~5건으로 줄였습니다.
- 신규 구축: 국세 납부 POS 21개 화면과 UI 가이드를 단독 구축하고 최종 QA를 맡았습니다. 은행 공동망 본인확인 7개 화면을 신규 구축했고, 어카운트인포 PC 141개 화면은 AI를 활용해 개발 일정을 1달 앞당겼습니다. (2027.07 배포 예정)

**NICE평가정보** · 플랫폼사업실 · 2023.05 ~ 2025.05<br>
<sub>주식회사 코리아인 소속 · NICE평가정보 상주</sub>

**담당:** 본인인증 모듈 구조 개선, Flutter 기반 하이브리드 앱 올리미 프론트엔드 개발, 신용·제휴 서비스 UI 운영

- 인증 모듈: 통신 3사·MVNO별로 달랐던 인증 흐름을 공통 구조로 다시 짰습니다. 이 구조는 퇴사 후 현재까지 그대로 운영되고 있습니다.
- 올리미: 신용점수 예측 서비스인 Flutter 기반 하이브리드 앱의 프론트엔드 개발에 참여해, 앱에 들어가는 웹뷰 화면 전체를 직접 개발했습니다.
- 레거시·성능 개선: jQuery 1.8 → 1.10 전환을 서비스 중단 없이 적용하고, 웹폰트 정리로 당시 Lighthouse LCP를 약 3초에서 1초대로 줄였습니다.
- 제휴 서비스 운영: 통신사 외부채널과 KB·BC·우리·롯데·삼성·신한·하나카드·겟차 제휴 서비스의 화면을 운영했습니다.

**이지 회계사·세무 아카데미 · 프리랜서** · 2025 · 단기 외주

- 메인·마이페이지 등 교육 웹서비스의 프론트엔드 개발을 맡아 Next.js·React·TypeScript로 화면과 사용자 입력 동작을 구현했습니다.
- 컴포넌트를 사용자 흐름에 맞춰 나누고 Sass로 PC·태블릿·모바일 반응형 레이아웃을 구성했습니다.

**이전 경력 · 웹 퍼블리싱·프론트엔드 개발** · 2019.09 ~ 2023.01

- 웹 에이전시 퍼블리싱팀과 IT·교육 기업 개발팀에서 반응형 웹 퍼블리싱과 서비스 화면 개발·운영을 맡았습니다.

<sub>금융기관 프로젝트의 상세 산출물은 공개 가능한 범위를 확인한 뒤 [이메일](mailto:minsangwork0821@gmail.com)로 안내해 드립니다.</sub>

<br>

## 개인 프로젝트

금융권 실무는 폐쇄적인 환경이라 Vanilla JavaScript 중심으로 구현하고, React·Next.js 같은 라이브러리·프레임워크는 개인 프로젝트에서 꾸준히 쓰며 익히고 있습니다. 실무의 접근성 검수 경험을 도구로 만들고, 퍼블리싱 경험을 서버·데이터·운영까지 연결해 봅니다.

| 프로젝트 | 집중한 과제 | 주요 구현 |
| :-- | :-- | :-- |
| [A11y Lens](#a11y-lens) | 접근성 검수의 찾기·수정 요청·재검사 왕복 줄이기 | 명암비·규칙 검사와 수정 전후 대조, 검사 대상 코드 미실행, OpenAPI 문서와 서버 대조 테스트 |
| [대한민국 조간](#대한민국-조간) | 출처를 확인하는 읽기 흐름과 발행 자동화 | PC·모바일 정보 배치, 데이터 검증·발행·복구, 검사 실패 원인 분석 |
| [Spring MVC](#spring-mvc) | 접근성 UI로 요청·응답 비교 | 시맨틱 HTML·반응형 Grid, 레이블·오류 초점·상태 알림, 계약 테스트 |
| [neighbo](#neighbo) | 접근성을 갖춘 입력·대화상자와 거래·채팅 | 공통 Field·Dialog, 오류·경로 초점, 명도 대비 검사, 실시간 복구 |
| [moncamp](#moncamp) | 실사용 서비스의 성능·탐색 개선 | 접근성 공통 UI, 데이터·이미지 경량화, 이용 지표·회귀 검사·배포 확인 |

<a id="a11y-lens"></a>

### [A11y Lens](https://a11y-lens.minsangkwak.com/) · 접근성 검수의 왕복을 줄이는 웹 검사 도구

> **만든 이유** · 금융 화면과 외주 산출물을 검수할 때마다 문제 위치 확인, 수정 요청, 재검사를 손으로 반복했습니다. 이 왕복을 하나의 흐름으로 묶어 실무 경험을 제품으로 옮기고 싶었습니다.

납품받은 화면의 명암비·접근성 문제를 찾아 수정 요청서를 만들고, 수정본을 다시 검사해 같은 자리가 고쳐졌는지 대조합니다.

- 기준 미달 자리마다 선택자·측정값·기준과 추천색을 보여 주고, 수정본은 개선 확인·계속 확인·신규 발견으로 나눕니다. 판정 엔진은 TypeScript로 만들어 웹과 명령줄 도구가 함께 씁니다.
- 그림·그라데이션 위의 글자처럼 배경을 정할 수 없는 자리는 추정하지 않고 "판정 불가"로 표시하며, 자동으로 판단할 수 없는 항목은 수동 점검표로 넘깁니다.
- 검사 대상 문서는 샌드박스 프레임에서 해석하고 스크립트를 실행하지 않습니다. 서버 API는 OpenAPI 3.1로 문서화하고 문서와 서버가 어긋나면 실패하는 테스트로 대조합니다.
- 2026.11.30 기준 웹 테스트 188건이 통과했습니다. 12월 둘째 주 정식 공개를 목표로 다듬고 있습니다.

`TypeScript` `axe-core` `Cloudflare Workers` `Supabase` `OpenAPI 3.1` `Playwright`

[서비스](https://a11y-lens.minsangkwak.com/) · [만든 방식](https://a11y-lens.minsangkwak.com/about/) · [API 문서](https://a11y-lens.minsangkwak.com/developers/) · 소스는 공개 준비 중

<a id="대한민국-조간"></a>

### [대한민국 조간](https://github.com/MinsangKwak/korea-jogan) · 출처까지 읽히는 데이터 신문과 발행 자동화

> **만든 이유** · 정치 뉴스에는 '파기환송'처럼 뜻을 알아도 실제 사건에서 무엇을 의미하는지 알기 어려운 말이 나옵니다. 낯선 질문에 한 문장으로 답하고, 그 답의 근거인 기사와 판결문까지 독자가 직접 찾아갈 수 있는 신문을 만들고자 했습니다.

정치·법률 용어를 질문과 답으로 풀고, 기사·판결문 원문까지 확인하도록 만든 신문입니다.

- 프레임워크 없이 HTML·CSS·Vanilla JavaScript로 PC 1,600px 지면과 모바일 요약 배치를 구현했습니다. 키보드 조작·초점 복귀·자동 넘김 일시정지를 지원합니다.
- Python 검증과 정적 HTML 생성, GitHub Actions 배포를 연결하고, 오늘 호 누락·검사 실패·브랜치 충돌 시에는 공개를 중단합니다.
- 로컬에서는 통과한 브라우저 검사가 main에서 실패했을 때, ResizeObserver 이후 requestAnimationFrame 갱신 전에 측정하던 문제를 찾아 대기 조건을 보완했습니다.

`HTML` `CSS` `Vanilla JS` `Python` `SQLite` `Playwright` `GitHub Actions`

[서비스](https://korea-jogan.com/) · [소스](https://github.com/MinsangKwak/korea-jogan)

<a id="spring-mvc"></a>

### [Spring MVC](https://github.com/MinsangKwak/spring-mvc) · 요청·검증·응답을 비교하는 웹 실습

> **만든 이유** · 프론트엔드에서 API를 연결할 때, 보낸 값이 서버에서 어떻게 읽히고 어떤 오류로 돌아오는지 직접 확인하고 싶었습니다. 특히 '같은 잘못된 입력인데 요청 형식에 따라 왜 응답이 다를까?'를 비교하는 데 집중했습니다.

같은 값을 경로·쿼리·폼·JSON으로 보내며 정상·오류 응답의 차이를 비교합니다.

- 바로가기·제목·main 구조와 네이티브 입력을 쓰고, 서버 검증 실패 시 첫 오류로 초점을 옮기며 처리 상태를 알립니다.
- 요청 바인딩 6종·HTTP 메서드 4종과 공통 오류 응답을 구성했습니다. 같은 잘못된 입력이 `@RequestParam`과 `@ModelAttribute`에서 다르게 처리되는 규칙을 계약 테스트로 고정했습니다.
- 최종 CI에서 Java 테스트 53개, Playwright 브라우저 흐름, 512 MB Docker 실행 검사가 통과했습니다.

`Java 17` `Spring Boot` `Thymeleaf` `JUnit` `MockMvc` `Playwright`

[웹 실습](https://spring-mvc-k14y.onrender.com/) · [API 문서](https://spring-mvc-k14y.onrender.com/java-swagger) · [소스](https://github.com/MinsangKwak/spring-mvc)

<a id="neighbo"></a>

### [neighbo](https://github.com/MinsangKwak/neighbo) · 접근성을 갖춘 입력·대화상자와 실시간 거래

> **만든 이유** · 퍼블리싱과 프론트엔드에서 다뤄 온 화면을 서버와 데이터까지 연결해 보고 싶었습니다. '여러 사람이 동시에 요청하거나 연결이 끊겨도 화면이 현재 거래 상태를 제대로 보여줄 수 있을까?'를 고민하며 상품 등록부터 거래 완료까지 구현했습니다.

상품 탐색부터 채팅 약속, 거래 내역까지 이어지는 동네 중고거래 서비스입니다.

- 공통 Field가 레이블·도움말·오류를 연결하고, 첫 오류와 경로 이동 후 제목으로 초점을 안내합니다. 네이티브 Dialog와 상태 알림을 공통화했습니다.
- 디자인 토큰으로 색상·간격·터치 영역을 관리하고, 명도 대비와 보이는 레이블·접근 가능한 이름의 관계를 브라우저에서 검사합니다.
- 방별 메시지 번호로 순서·누락을 확인하고, 유니크 제약·행 잠금으로 중복 요청과 경합을 제어합니다.
- 최종 CI에서 단위·통합·컴포넌트 571개와 E2E 19개가 통과했습니다.

`Next.js` `React` `TypeScript` `TanStack Query` `Express` `PostgreSQL` `Prisma` `Socket.IO` `Zod`

[서비스](https://neighbo-liart.vercel.app/) · [API 문서](https://neighbo-liart.vercel.app/node-swagger) · [소스](https://github.com/MinsangKwak/neighbo)

<a id="moncamp"></a>

### [moncamp](https://moncamp.kr/) · 기획부터 운영까지 맡은 실사용 서비스

> **만든 이유** · 주변에서 포켓몬 GO 이야기를 자주 접하며 직접 만들어 보면 어떨까 하는 호기심으로 시작했습니다. 순위만 보여주는 데서 나아가 '지금 무엇을 잡고, 누구를 키우고, 어떤 팀을 준비할까?'에 답하고 싶었습니다.

포켓몬 GO의 정보 탐색을 후보 비교와 배틀 준비로 연결하는 개인 운영 서비스입니다. 기획·디자인·퍼블리싱부터 프론트엔드·API·배포·운영까지 맡았습니다.

<img src="assets/moncamp-versions.svg" width="100%" alt="moncamp 버전 이력: 9/3 v2 저장소 재시작, 9/11 v3 디자인 시스템, 9/14 서비스명·도메인, 9/17 v4 React·TypeScript 전환, 9/23 v5 Next.js·서버·DB, 10/15 Cloudflare Pages 이전, 10/17 v6 디자인 개편, 11/1 v7 새 디자인 출시, 11/25 API Cloudflare Worker 이전, 11/26 카카오 로그인. 88일, 커밋 1,236개, PR 336건">

<img src="assets/moncamp-growth.svg" width="100%" alt="moncamp 화면 조회 누적 15,275회(9/24~11/29, 한국 접속, 자체 집계). 하루 최고 625회(11/18), 하루 평균 228회">


- 시맨틱 HTML과 입력 레이블, 검색의 방향키·Enter, 모달의 Escape·초점 복귀를 공통 규칙으로 구현했습니다. 라이트·다크 토큰과 반응형 배치로 긴 이름·작은 화면·표의 가독성을 다뤘습니다.
- 공유할 URL 조건, 조회 캐시, 적용 전 임시 선택을 나눠 취소해도 기존 덱이 남게 했고, 인증 만료·계정 변경 뒤 늦게 도착한 응답도 처리했습니다.
- 성능 진단으로 대상을 정해 보스판 데이터를 약 160KB → 28KB, 홈 이미지 3장을 약 444KB → 90KB로 줄였습니다.
- 주간 활성 사용자가 524명(10/26~11/01)에서 1,057명(11/16~22, GA4)으로 늘었습니다.

`React` `Next.js` `TypeScript` `TanStack Query` `Zustand` `Fastify` `PostgreSQL`

[서비스](https://moncamp.kr/) · 소스는 비공개, [이메일](mailto:minsangwork0821@gmail.com)로 열람 요청

<br>

## 기술

| 분야 | 기술 |
| :-- | :-- |
| 웹 접근성 | KWCAG · Semantic HTML · ARIA · Keyboard Navigation · Focus Management |
| 퍼블리싱 | HTML5 · CSS3 · Sass · CSS Custom Properties · Grid/Flexbox · 웹폰트·인쇄 화면 |
| 공통 UI | Atomic Design · Design Token · Storybook |
| 프론트엔드 | JavaScript ES6+ · TypeScript · React · Next.js · jQuery |
| 검증·배포 | Vitest · Playwright · GitHub Actions · Vercel · Cloudflare |
| 서버 학습 | Node.js · Express · PostgreSQL · Java · Spring MVC |

<br>

## 일하는 방식

- 정상 흐름과 함께 입력 오류·인증 만료·빈 결과·재시도 상태를 먼저 정의합니다.
- 공통 규칙과 화면별 차이를 나눠, 바꿀 때 확인할 범위를 좁힙니다.
- 키보드·초점·표 구조·색상 대비는 처음 마크업할 때 넣고 공통 UI와 함께 검수합니다.
- 재현부터 수정·회귀 검사·배포 확인까지 마무리합니다.
