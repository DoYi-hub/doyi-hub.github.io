# DOYI LAB 홈페이지 — 제작 완료본 (배포 전)

사용자가 보낸 시안 이미지(`attachments/2026-12-19/1000114661-6321e8fbe54a4b08834f69e8d0fab7f7.jpg`)를 그대로 구현한 정적 멀티페이지 홈페이지입니다.
배포 예정 주소: **https://doyi-hub.github.io/** (GitHub 계정 `@DoYi-hub`) — 아직 푸시/배포하지 않았습니다.

---

## 1. 파일 구성

```
downloads/doyilab-site/
├── index.html          메인 — 히어로 + 네 가지 이야기 카드 + 김도이 소개 티저
├── about.html          김도이 소개 (확인된 사실만 사용)
├── monthly.html        월간 도이 — 창간 준비호(Vol. 01) 에디토리얼
├── standard.html       프로의 기준 — 세 가지 축 + 다섯 가지 기준
├── technote.html       네일 테크노트 — 손톱 구조·프렙·샌딩·위생
├── growth.html         샵의 성장 — 단가·재방문·예약·클레임 + Q&A
├── css/style.css       공용 스타일 (팔레트·타이포·반응형·모바일 메뉴)
├── js/main.js          모바일 햄버거 메뉴 토글 전용 (본문은 JS 없이도 그대로 읽힘)
├── assets/
│   ├── favicon.svg           파비콘 (올리브 사각형 + D)
│   ├── apple-touch-icon.png  180×180 아이폰 홈화면 아이콘
│   └── og-image.png          1200×630 카카오톡·SNS 공유 썸네일
├── robots.txt          Googlebot·Yeti·OAI-SearchBot·GPTBot·ChatGPT-User·
│                       PerplexityBot·ClaudeBot 등 전체 허용 + Sitemap
├── sitemap.xml         6개 페이지 (lastmod 2026-12-19)
└── README.md           이 문서
```

## 2. 디자인 재현 메모

- 팔레트: 배경 `#F6F3EC`, 딥 올리브 `#3E4B3B`, 세이지 `#D4D6C8`, 테라코타 `#9B5B4A`, 본문 `#232622`, 구분선 `#E2DDD3` (시안 픽셀 측정값과 대조해 1~3px 안으로 맞춤).
- 헤더: `DOYI LAB`(Playfair Display 세리프) + `NAIL · PEOPLE · GROWTH`, 우측 메뉴 5개. **920px 이하에서 햄버거 메뉴**로 접힘(JS 미동작 환경용 noscript 스타일 포함).
- 히어로: 좌측 2줄 헤드라인(2행 딥 올리브), 리드 3줄, `월간 도이 만나기 ↗` 버튼 / 우측 세이지 카드(462×331px)에 `DOYI LAB / EDITORIAL`, 이탤릭 `Skill. / Mindset. / Growth.`, 하단 `전문성 · 태도 · 지속 가능한 성장`, 동심원 2개(SVG, 중심 372,160 / r=150,172 — 시안 실측값).
- 콘텐츠 섹션: `함께 성장하는 네 가지 이야기` + `CONTENTS`, 4열 카드(266px, 16px 간격) → 960px 이하 2열 → 560px 이하 1열.
- 폰트: Google Fonts `Playfair Display`(세리프 영문) + `Noto Sans KR` + `Noto Serif KR`. 외부 접속이 없어도 시스템 폰트(Apple SD Gothic Neo·Malgun Gothic·Georgia)로 자연스럽게 대체됩니다.
- 시안의 750px 아래(카드 본문·소개 티저·푸터)는 시안 스타일을 이어 받아 새로 디자인했습니다.

## 3. SEO / AI 검색 대응

- **JS 렌더링 없음**: 모든 본문이 HTML 소스에 그대로 들어 있어 크롤러가 그대로 읽습니다. JS는 모바일 메뉴 토글에만 씁니다.
- 페이지별 `<title>`, `meta description`, `canonical`, `robots(index, follow, max-image-preview:large)`, Open Graph, Twitter 카드, `theme-color`.
- **JSON-LD 구조화 데이터** (`<script type="application/ld+json">`):
  - index.html — `WebSite` + `Person`(김도이) + `CollectionPage`(ItemList: 네 개 페이지)
  - about.html — `ProfilePage` + `Person` + `Book` 9권(《업하려면 엎어라》 ISBN 9791187213994, 《1인 네일샵, 창업의 모든 것》 ISBN 9791171298235, 전공·실무서 7권) + `BreadcrumbList`
  - monthly.html — `Blog` + `BlogPosting`(창간 준비호) + `BreadcrumbList`
  - standard.html / technote.html — `Article` + `BreadcrumbList`
  - growth.html — `Article` + `FAQPage`(4문항) + `BreadcrumbList`
- **robots.txt**: `Googlebot`, `Googlebot-Image`, `Bingbot`, `Yeti`, `Applebot`, `OAI-SearchBot`, `GPTBot`, `ChatGPT-User`, `PerplexityBot`, `Perplexity-User`, `ClaudeBot`, `Claude-SearchBot`, `Claude-User` 모두 `Allow: /` + `Sitemap: https://doyi-hub.github.io/sitemap.xml`.
- **sitemap.xml**: 6개 URL. canonical·og:url·JSON-LD·sitemap·robots 모두 `https://doyi-hub.github.io/` 기준으로 이미 맞춰 두었습니다.

## 4. 사용자 확인 후 바꿀 자리

| 자리 | 파일·위치 | 바꿀 내용 |
|---|---|---|
| A–E. 프로필·걸어온 길·저서 | `about.html`, `index.html` | **2026-12-19 반영 완료** — 직함 '대학 교수'(학교명 미표기), 자격 '미국 뉴욕주 네일 스페셜티·왁싱 라이선스', 학위 '이학박사(패션과 뷰티문화전공)·향장학석사(향장미용전공)·경영학석사(경영전공)', 《업하려면 엎어라》 포함 저서 9권, 걸어온 길 서사. 근거: 네이버 인물정보, 교보문고 《업하려면 엎어라》 책 소개 |
| D. 월간 도이 1호 본문 | `monthly.html` `<article id="post-01">` | 지금은 창간 준비호 초안. 사용자 원고가 오면 본문·`BlogPosting` headline/description 수정 |
| F. SNS 연결(선택) | 각 페이지 JSON-LD `Person` | 공개할 계정이 정해지면 `"sameAs": ["https://www.instagram.com/doyi.lab/"]` 같은 식으로 추가 |
| G. 개인 도메인 연결 시 | 전체 파일 | `doyi-hub.github.io` → 새 도메인으로 일괄 치환 (아래 명령 참고) |

```bash
# 개인 도메인으로 바꿀 때 (예: https://doyilab.kr)
cd downloads/doyilab-site
grep -rl 'https://doyi-hub.github.io' . | xargs sed -i 's#https://doyi-hub.github.io#https://doyilab.kr#g'
```

### 기준으로 삼은 사실 (이 밖의 수치·후기는 넣지 않았습니다)
2001년부터 네일 현장 · 미국 뉴욕주 네일 스페셜티·왁싱 라이선스 · 네일샵 5곳 약 15년 운영(체인점화 포함) · 2014년부터 대학 강단(겸임조교수)·2017년부터 대학 교수 · 교육과정·교재·시험 개발 · 고객 상담·예약·불만 응대 교육 · 이학박사(패션과 뷰티문화전공)·향장학석사(향장미용전공)·경영학석사(경영전공) · 저서 《업하려면 엎어라》(생각수레, 2021.08.25, ISBN 9791187213994), 《1인 네일샵, 창업의 모든 것》(ISBN 9791171298235) 외 네일·뷰티 전공·실무서 7권(《뷰티 색채학》 2018, 《NCS기반 베이직 메이크업》 2017, 《완전정복 네일미용사 총정리 문제집》·《네일미용학》 2014, 《Pattern to Pattern》·《Illustration to Illustration》·《Make Up to Make Up》 2013).
수강생 수·매출·후기 같은 확인되지 않은 수치는 일부러 비워 두었습니다. (본문의 원칙·조언 글은 위 경력 범위 안의 일반적인 내용으로만 작성한 **초안**이므로, 사용자가 쓴 글이 오면 그대로 교체하는 것이 가장 좋습니다.)

### 테크노트 사실 메모
- 자연 손톱 파일 그릿 180~240, 샌딩은 한 방향, 손톱 전체 교체 약 6개월 — 이전 원고 검증(2026-11-28)에서 확인된 표현만 사용했습니다.

## 5. 배포 방법 (아직 실행 안 함)

1. GitHub `@DoYi-hub` 계정에 **`doyi-hub.github.io`** 이름의 공개 저장소를 만듭니다. (GitHub Pages는 `사용자명.github.io` 저장소가 있어야 `https://doyi-hub.github.io/` 루트 주소로 열립니다. 다른 이름의 저장소에 올리면 `https://doyi-hub.github.io/저장소명/`이 되어 canonical 주소와 달라집니다.)
2. 이 폴더(`downloads/doyilab-site/`) 안의 파일을 저장소 루트에 그대로 올립니다(`index.html`이 최상위).
   ```
   index.html about.html monthly.html standard.html technote.html growth.html
   css/ js/ assets/ robots.txt sitemap.xml
   ```
3. 저장소 `Settings → Pages → Build and deployment`에서 `Deploy from a branch` → `main` / `/ (root)` 선택 → 저장.
4. 1~3분 뒤 `https://doyi-hub.github.io/` 에서 열리는지 확인합니다.
5. 공개 후 할 일 (검색 노출):
   - Google Search Console → `https://doyi-hub.github.io/sitemap.xml` 제출 → URL 검사로 홈·소개 페이지 색인 요청.
   - 네이버 서치어드바이저 → 사이트 등록 + sitemap 제출 (robots.txt에 Yeti 허용됨).
   - Bing Webmaster Tools → sitemap 제출 (ChatGPT 검색 등에 쓰임).
   - 카카오톡 공유 미리보기는 `og-image.png`(1200×630)로 표시됩니다.

## 6. 검증 결과 (2026-12-19, 헤드리스 Chromium·파서 검사)

- 6개 HTML: 태그 열림/닫힘 균형 모두 정상, `h1` 페이지당 1개, 내부 링크·앵커·에셋 깨짐 **0건**, JSON-LD 6개 블록 모두 유효한 JSON.
- `sitemap.xml` XML 파싱 정상(6 URL), 각 URL 파일 존재 확인. `robots.txt` 필수 7개 UA `Allow: /` 및 Sitemap 확인.
- 1200×750 데스크톱 렌더: 시안과 위치 대조 — 헤더 구분선 y=94(시안 94), 히어로 하단선 y=603(602), 카드 694,187·462×331(시안 694,186·462×331), 카드 4개 x=44/326/608/890(시안 44/326/608/889).
- 390×844 모바일: 가로 스크롤 0px, 햄버거 메뉴 열림(`aria-expanded=true`) 확인, 콘솔 오류 0건.
- 스크린샷(검증용, 사이트 폴더 밖): `downloads/doyilab-site-preview/` — 01 데스크톱 메인(1200px), 02~07 전체 페이지, 08~09 모바일(390px, 햄버거 메뉴 열림 포함). Google Fonts를 막은 상태에서도 레이아웃·가로 스크롤 0px 유지 확인.
