<p align="center">
  <img src="images/hero.png" alt="JBOB, 제주대 학식 메뉴와 실시간 품절 확인" width="720">
</p>

<p align="center">
  <b>제주대 학생식당 네 곳의 오늘 메뉴, 품절, 대체 메뉴를 한 화면에서.</b><br>
  식당이 직접 올리고, 학생은 앱이나 평소 쓰는 AI에게 물어봅니다.
</p>

<p align="center">
  <a href="https://jbob-rose.vercel.app"><b>JBOB 열기 →</b></a>
</p>

---

## 우리가 정의한 '본 적 없는'

> **식당 안에서만 알던 실시간 품절을, 학생이 줄을 서기 전에 앱과 AI 대화 어디서든 처음으로 본다.**
> <sub>(초안. 팀에서 확정한 문장으로 바꾸기)</sub>

제주대에는 학생식당이 네 곳(교수회관, 학생생활관 6호관, 1호관, 학생회관 백두관) 있지만, 메뉴는 식당마다 다른 곳에 올라오고 **품절은 어디에도 알려지지 않습니다.**
줄을 서서 키오스크 앞에 가서야 먹고 싶던 메뉴가 떨어진 걸 알게 되고, 대체 메뉴가 뭔지는 식당에 가 봐야 압니다.
학생도, 식당 밖의 누구도 **본 적 없는 정보**였습니다.

| 본 적 없던 것 | JBOB에서 |
|---|---|
| 식당 안에서만 알던 품절·대체 메뉴 | 식당이 대표 폰에서 버튼 한 번으로 올리고, 학생 화면·채팅·AI 앱 답변에 바로 반영 |
| 종이 식단표와 벽에 붙은 메뉴판 | 식당은 사진만 찍어 올리면 AI가 날짜·끼니별로 읽어 메뉴 초안을 만듦 |
| 학식을 '앱을 열어서' 찾는 방식 | 평소 쓰는 Claude·ChatGPT에 JBOB을 연결해 대화 속에서 묻고, Claude에서는 답이 JBOB 카드로 보임 (MCP) |
| 식당에 닿지 않던 학생의 한마디 | 메뉴별 평가·의견이 운영진 확인을 거쳐 식당 리포트로 전달 |

## 화면

### 학생

| 오늘 | 식당 상세 | 주간 메뉴 | JBOB 채팅 |
|:---:|:---:|:---:|:---:|
| <img src="images/student-home.jpg" width="200"> | <img src="images/student-detail.jpg" width="200"> | <img src="images/student-week.jpg" width="200"> | <img src="images/student-ask.jpg" width="200"> |
| 지금 여는 식당이 위로, 배식 사진과 메뉴 | 끼니별 사진·메뉴·품절, 평가하기 | 이번 주·다음 주 메뉴, 쉬는 날 안내 | 하루 2번 AI에게 학식 질문 |

| 식당 룰렛 | 메뉴 평가 | AI 앱에서 JBOB 쓰기 |
|:---:|:---:|:---:|
| <img src="images/student-roulette.jpg" width="200"> | <img src="images/student-rate.jpg" width="200"> | <img src="images/student-guide.jpg" width="200"> |
| 지금 여는 식당 중에서 골라 줘요 | 메뉴마다 좋아요·아쉬워요 | Claude·ChatGPT에 JBOB 연결 |

### 식당 (대표 폰 한 대)

| 품절 | 오늘 메뉴 | 주간 식단표 | 학생 의견 |
|:---:|:---:|:---:|:---:|
| <img src="images/owner-soldout.jpg" width="200"> | <img src="images/owner-menu.jpg" width="200"> | <img src="images/owner-week.jpg" width="200"> | <img src="images/owner-feedback.jpg" width="200"> |
| 누르면 바로 품절, 대체 메뉴까지 | 배식 사진과 메뉴 확인 | 식단표 사진을 올리면 AI가 읽어 채움 | 오늘·최근 7일 평가와 리포트 |

### 넓은 화면

<img src="images/web-home.jpg" alt="노트북에서 본 JBOB 오늘 화면">

## 주요 기능

- **실시간 품절과 대체 메뉴**: 식당이 품절 버튼을 누르면 학생 화면, 채팅, AI 앱 답변에 바로 반영됩니다.
- **AI가 읽는 식단표**: 식당은 주간 식단표나 메뉴판 사진만 올리면 됩니다. AI가 날짜·끼니별로 읽어 초안을 만들고, 식당이 확인한 뒤 올립니다.
- **JBOB 채팅**: 앱 안에서 "2시에 수업 끝나는데 점심 먹을 데 있어?"처럼 물어봅니다 (하루 2번).
- **AI 앱 연결 (MCP)**: Claude, ChatGPT에 JBOB을 연결하면 평소 대화 중에 메뉴·품절을 묻고, 의견도 식당에 보낼 수 있습니다. Claude에서는 답이 JBOB 카드로 보입니다.
- **평가와 리포트**: 학생 평가와 의견은 운영진이 확인한 뒤 식당에 전달되고, 식당은 끼니·메뉴별로 모아 보고 리포트를 PDF로 저장합니다.
- **4개 언어**: 한국어, English, 中文, 日本語. 메뉴 이름은 AI가 번역하고 한국어 읽는 법을 함께 보여 줍니다.
- **설치 없이 앱처럼**: 웹이지만 홈 화면에 추가해 앱처럼 쓰고, 고른 식당의 첫 배식 사진·품절·공지를 푸시 알림으로 받습니다.

## AI를 어떻게 썼나

### 만들 때

| 도구 | 어떻게 | 예 |
|---|---|---|
| **Claude Code** | 196개 PR 중 182개. 원인 분석, 코드·테스트·문서, 이슈·PR 작성. 다른 저장소의 API 명세·DB 스키마를 읽고 맞춤 | [FE#4](https://github.com/Azik-JJJfour/Azik-FE/pull/4), [BE#105](https://github.com/Azik-JJJfour/Azik-BE/pull/105), [MCP#23](https://github.com/Azik-JJJfour/Azik-MCP/pull/23) |
| **Figma MCP** | 피그마 시안을 읽어 화면 구현, 캐릭터 제밥이 SVG·앱 아이콘·OG 이미지를 가져옴 | [FE#8](https://github.com/Azik-JJJfour/Azik-FE/pull/8), [FE#107](https://github.com/Azik-JJJfour/Azik-FE/pull/107), [FE#116](https://github.com/Azik-JJJfour/Azik-FE/pull/116) |
| **Claude in Chrome (MCP)** | AWS 콘솔(CloudFront, EC2), Discord 개발자 포털 설정, 이슈·PR 등록 | [BE#16](https://github.com/Azik-JJJfour/Azik-BE/pull/16), [BE#39](https://github.com/Azik-JJJfour/Azik-BE/pull/39), [FE#23](https://github.com/Azik-JJJfour/Azik-FE/pull/23) |
| **Notion MCP** | 노션 설계안의 응답 모양 확인 | [FE#2](https://github.com/Azik-JJJfour/Azik-FE/pull/2) |
| **Skill** | `ui-ux-pro-max`로 정보 위계·색 대비 검토, `claude-api`로 Claude SDK 사용법 확인, `brainstorming` | [FE#70](https://github.com/Azik-JJJfour/Azik-FE/pull/70), [BE#41](https://github.com/Azik-JJJfour/Azik-BE/pull/41), [FE#97](https://github.com/Azik-JJJfour/Azik-FE/pull/97) |
| **헤드리스 Chrome · Playwright** | 폰·웹 폭별 스크린샷, 요소 위치·높이 측정, iPhone(WebKit) 흉내로 화면 검증 | [FE#47](https://github.com/Azik-JJJfour/Azik-FE/pull/47), [FE#155](https://github.com/Azik-JJJfour/Azik-FE/pull/155), [FE#245](https://github.com/Azik-JJJfour/Azik-FE/pull/245) |

모든 PR에 **'AI 활용'** 칸을 두고, AI가 틀렸거나 사람이 바로잡은 부분을 함께 기록했습니다.

### 서비스 안에서

- **식단표 읽기 (OCR)**: 메뉴판·식단표 사진을 날짜·끼니별 메뉴로. 정확도가 중요해 Claude Opus를 쓴다 [BE#8](https://github.com/Azik-JJJfour/Azik-BE/pull/8), [BE#41](https://github.com/Azik-JJJfour/Azik-BE/pull/41)
- **JBOB 채팅**: 지금 메뉴·품절·운영 시간을 근거로만 답하는 챗봇. 가벼운 Claude Haiku를 쓰고, 학식과 관계없는 질문은 거절 [BE#43](https://github.com/Azik-JJJfour/Azik-BE/pull/43), [BE#89](https://github.com/Azik-JJJfour/Azik-BE/pull/89)
- **번역과 분류**: 메뉴 이름 영·중·일 번역, 밥·김치 같은 기본 반찬 분류 [BE#57](https://github.com/Azik-JJJfour/Azik-BE/pull/57), [BE#91](https://github.com/Azik-JJJfour/Azik-BE/pull/91)
- **의견 필터**: 학생 의견의 욕설·장난을 걸러 운영진에게
- **두 회사 AI 함께 쓰기**: Claude와 Gemini 중 고를 수 있고, 모델이 붐비면 다음 모델로 넘어감 [BE#32](https://github.com/Azik-JJJfour/Azik-BE/pull/32), [BE#41](https://github.com/Azik-JJJfour/Azik-BE/pull/41)

### 우리가 만든 MCP 서버

[Azik-MCP](https://github.com/Azik-JJJfour/Azik-MCP)는 AI 앱이 JBOB을 부르는 **MCP 서버**입니다. 도구 `get_cafeterias`, `get_menu`, `send_feedback`를 내보내고 [MCP#7](https://github.com/Azik-JJJfour/Azik-MCP/pull/7), [MCP#8](https://github.com/Azik-JJJfour/Azik-MCP/pull/8), [MCP#9](https://github.com/Azik-JJJfour/Azik-MCP/pull/9),
**MCP Apps**를 지원하는 Claude에서는 답이 글 대신 JBOB 카드(사진·품절·공지)로 보입니다 [FE#10](https://github.com/Azik-JJJfour/Azik-FE/pull/10), [MCP#12](https://github.com/Azik-JJJfour/Azik-MCP/pull/12).
이 MCP 서버를 개발 중 디버깅 도구로도 써서, 1호관 간편식이 조식에 섞여 저장된 것을 찾아냈습니다 [BE#75](https://github.com/Azik-JJJfour/Azik-BE/pull/75).

## 도전과 해결

<details open>
<summary><b>메뉴판 사진을 AI가 잘못 읽을 때</b></summary>

- 요일만 적힌 식단표를 목요일에 올리자 AI가 '월'을 지난 월요일로 읽었다 → 날짜 규칙을 프롬프트에 넣었다 [BE#8](https://github.com/Azik-JJJfour/Azik-BE/pull/8)
- 비용을 줄이려 가벼운 모델로 바꿨더니 6호관 주간표를 많이 틀렸다 → 식단표 읽기만 큰 모델로 되돌리고, 채팅은 가벼운 모델로 나눴다 [BE#41](https://github.com/Azik-JJJfour/Azik-BE/pull/41)
- 1호관 메뉴판 4장에서 메뉴 32개를 모두 맞게 읽는지 실제 사진으로 확인했다 [BE#26](https://github.com/Azik-JJJfour/Azik-BE/pull/26)
</details>

<details>
<summary><b>AI 앱(Claude) 카드에 사진이 안 뜰 때</b></summary>

- AI는 보안 정책(CSP)에 사진 주소만 더하면 된다고 봤지만, 배포 뒤에도 사진이 안 나왔다. Claude가 카드 주소 기준으로 정책을 저장해 두고 있었다 → 카드 주소를 바꿨다
- 그러자 예전 도구 목록을 기억한 Claude에서 카드가 아예 안 떴다 → 예전 주소에도 같은 카드를 내주게 했다 [MCP#27](https://github.com/Azik-JJJfour/Azik-MCP/pull/27), [MCP#29](https://github.com/Azik-JJJfour/Azik-MCP/pull/29), [MCP#31](https://github.com/Azik-JJJfour/Azik-MCP/pull/31)
</details>

<details>
<summary><b>남용을 막는데 학교 와이파이가 걸릴 때</b></summary>

- AI는 IP별 횟수 제한을 제안했지만, 학교 와이파이에서는 학생 모두가 같은 IP라 함께 막힌다 → 서비스 전체 하루 한도로 바꿨다 [BE#14](https://github.com/Azik-JJJfour/Azik-BE/pull/14)
- 봇 확인을 늘 켜면 불편해서, 10분에 50건이 몰릴 때만 Cloudflare Turnstile을 켠다 [BE#47](https://github.com/Azik-JJJfour/Azik-BE/pull/47), [FE#112](https://github.com/Azik-JJJfour/Azik-FE/pull/112)
</details>

<details>
<summary><b>AI가 없는 말을 지어낼 때</b></summary>

- 채팅이 메뉴 이름만 보고 "담백한 국물"이라고 지어냈다 → 이름에 드러난 근거만 쓰고 근거를 먼저 적게 했다 [BE#43](https://github.com/Azik-JJJfour/Azik-BE/pull/43), [BE#61](https://github.com/Azik-JJJfour/Azik-BE/pull/61)
- '1호관'이 "Building 1"로 번역됐다 → 학생들이 부르는 이름을 고정했다 [BE#65](https://github.com/Azik-JJJfour/Azik-BE/pull/65)
- 거절 기준이 너무 엄격해 칼로리 질문까지 거절했다 → 기준을 다시 잡았다 [BE#89](https://github.com/Azik-JJJfour/Azik-BE/pull/89)
</details>

<details>
<summary><b>AI 서비스가 붐비거나 답이 잘릴 때</b></summary>

- 한도 초과인 줄 알았던 오류가 실제로는 '붐빔(503)'이었다 → 여러 모델을 순서대로 시도하게 했다 [BE#32](https://github.com/Azik-JJJfour/Azik-BE/pull/32)
- AI가 답을 거절하거나 잘리면 학생 의견이 사라졌다 → 재현 테스트를 먼저 쓰고 고쳤다 [BE#105](https://github.com/Azik-JJJfour/Azik-BE/pull/105)
</details>

<details>
<summary><b>배포가 실패했을 때 되돌리기</b></summary>

- AI가 처음 짠 복구는 백업을 흘려 넣는 방식이라, 깨진 백업으로 실험하니 DB가 반쯤 빈 채로 남았다 → 백업을 끝까지 푼 뒤 한 번에 넣게 바꿨다
- DB 구조가 바뀐 배포만 DB까지 되돌리고, 서버 설정 파일은 띄우기 전에 검사한다 [BE#110](https://github.com/Azik-JJJfour/Azik-BE/pull/110)
</details>

<details>
<summary><b>여러 사람이 동시에 평가를 고칠 때</b></summary>

평가를 보내면 식당 화면의 버튼이 ‘평가 남김, 수정하기’로 바뀐다. 그런데 이 버튼으로 다시 보내면 이전 평가가 고쳐지지 않고 새 평가가 하나 더 쌓였다. AI는 "서버가 그 식당·끼니의 바로 앞 평가를 내린다"는 방법을 추천했다. 이 방법으로는 같은 시각에 다른 학생이 보낸 평가가 대신 내려갈 수 있었다.
사용자가 이 허점을 짚고 "보낸 시각으로 내 평가를 찾자"고 제안했다. AI는 잘못을 인정했고, 시각은 겹치거나 남이 짐작할 수 있어서 서버가 만든 무작위 **수정 열쇠**로 바꿨다. 남의 평가는 내릴 수 없는지 확인하는 테스트도 추가했다 [FE#277](https://github.com/Azik-JJJfour/Azik-FE/pull/277), [BE#112](https://github.com/Azik-JJJfour/Azik-BE/pull/112).

### 대화 화면으로 보는 바로잡는 과정

**1. 평가를 고쳤는데 하나 더 생긴다** (문제 발견)

<img src="images/fix-app-button.png" alt="6호관 식당 화면의 아랫부분. 메뉴 목록 아래 '평가 남김, 수정하기' 버튼이 빨간 네모로 표시되어 있다.">

평가를 보내면 식당 화면의 버튼이 ‘평가 남김, 수정하기’로 바뀐다. 그런데 이 버튼으로 다시 보내면 이전 평가가 고쳐지지 않고 새 평가가 하나 더 쌓였다.

**2. “다른 사람이 보낸 평가를 내릴 수 있는 거 아니야?”** (AI의 허점이 드러남)

<img src="images/fix-chat-1.png" alt="AI의 질문에 사용자가 답한 화면. 사용자는 '서버가 바로 앞 평가를 내린다면 동시에 다른 사람이 보낸 평가를 내릴 수 있는 것 아니냐'고 지적하고, 평가를 보낸 시각을 서버와 브라우저에 기록해 같은 시각의 평가를 찾아 수정하는 방법을 제안한다.">

AI는 ‘서버가 바로 앞 평가를 내리는’ 방법을 내놓았다. 사용자는 같은 시간에 다른 사람이 보낸 평가가 내려갈 수 있다고 지적하고, ‘보낸 시각’으로 내 평가를 찾자는 대안까지 냈다.

**3. “맞다. 지적이 정확하다.”** (인정하고 다시 검토)

<img src="images/fix-chat-2.png" alt="AI가 '맞다. 지적이 정확하다'고 인정하고, 사용자가 제안한 보낸 시각 방법은 방향은 맞지만 시각이 겹칠 수 있고 짐작할 수 있다는 두 가지 구멍이 있다고 설명하는 화면.">

AI는 잘못을 바로 인정했다. 이어서 사용자의 대안도 따져 보았다. 방향은 맞지만, 시각은 서로 겹칠 수 있고 남이 짐작할 수도 있다.

**4. 시각 대신 “보관 번호표”** (바로잡음)

<img src="images/fix-chat-3.png" alt="AI가 더 안전한 방법으로 보관 번호표 방식을 설명하는 화면. 서버가 무작위 열쇠를 만들어 화면에 돌려주고, 브라우저가 기억해 두었다가 수정할 때 함께 보내며, 서버는 열쇠가 맞을 때만 앞 평가를 '수정됨'으로 내린다.">

시각 자리에 서버가 만든 무작위 열쇠를 넣기로 했다. 옷 보관소 번호표처럼, 열쇠를 가진 브라우저만 자기 평가를 고칠 수 있다.
</details>

<details>
<summary><b>아이폰에서만 생기는 문제</b></summary>

- 아이폰 Safari는 키보드가 화면을 덮어 채팅 입력칸이 가려졌다 → 키보드를 뺀 화면 높이를 직접 재서 입력칸을 붙였다 [FE#104](https://github.com/Azik-JJJfour/Azik-FE/pull/104), [FE#243](https://github.com/Azik-JJJfour/Azik-FE/pull/243)
- 헤드리스 브라우저로는 폰 폭(390px)이 재현되지 않아 비교가 같게 나왔다 → 390px 틀 안에 그려 다시 확인했다 [FE#221](https://github.com/Azik-JJJfour/Azik-FE/pull/221)
</details>

## 구조

```mermaid
flowchart LR
  S[학생<br>웹 · 홈 화면 앱] --> FE
  O[식당 대표 폰] --> FE
  AI[Claude · ChatGPT<br>AI 앱] -->|MCP| MCP

  subgraph Vercel
    FE[Azik-FE<br>React + Vite]
  end

  subgraph AWS EC2 · Docker
    CADDY[Caddy<br>HTTPS] --> BE[Azik-BE<br>FastAPI]
    CADDY --> MCP[Azik-MCP<br>MCP 서버]
    MCP --> BE
    BE --> DB[(PostgreSQL)]
  end

  FE -->|/api| CADDY
  BE --> S3[(S3 + CloudFront<br>배식 사진)]
  BE --> LLM[Claude · Gemini<br>식단표 읽기 · 채팅 · 의견 필터]
  BE --> OPS[Discord · Google Sheets<br>운영진 의견 확인]
  BE --> FCM[Firebase<br>푸시 알림]
```

| 저장소 | 하는 일 | 기술 |
|---|---|---|
| [**Azik-FE**](https://github.com/Azik-JJJfour/Azik-FE) | 학생·식당 웹 화면, Claude 대화 속 JBOB 카드 | React 19, Vite, TypeScript |
| [**Azik-BE**](https://github.com/Azik-JJJfour/Azik-BE) | 메뉴·품절·의견 API, AI 연동, 운영 도구, 배포 | Python, FastAPI, PostgreSQL, Docker |
| [**Azik-MCP**](https://github.com/Azik-JJJfour/Azik-MCP) | AI 앱이 JBOB을 부르는 MCP 서버 | Python MCP SDK (Streamable HTTP) |

**운영**
- `main`에 병합되면 자동 배포됩니다. 화면은 Vercel, 서버는 EC2가 1분마다 새 커밋을 확인해 테스트 → DB 백업 → 배포 → 디스코드 알림 순서로 올리고, 실패하면 이전 버전으로 되돌립니다.
- 학생 의견은 욕설 필터를 거쳐 디스코드 카드(반영·보류·차단 버튼)와 구글 시트로 운영진에게 갑니다.
- Google Analytics와 Microsoft Clarity로 어떤 화면을 많이 쓰는지 봅니다.

## 팀 JJJFOUR

<sub>맡은 일은 PR 기록으로 정리한 초안 (팀에서 확인하기)</sub>

| | 이름 | 맡은 일 |
|:---:|---|---|
| <img src="https://github.com/Hwangyerin.png" width="64"> | [@Hwangyerin](https://github.com/Hwangyerin) | 학생·식당 화면 UI, 제밥이 캐릭터·애니메이션, MCP Apps 카드, 식당 리포트, Vercel 배포 |
| <img src="https://github.com/2sseul.png" width="64"> | [@2sseul](https://github.com/2sseul) | MCP 서버, AWS 배포·CI/CD, 식단표 OCR·Claude 전환, 다국어, GA·Clarity, 디스코드·푸시 알림 |
| <img src="https://github.com/Ioveyou-creator.png" width="64"> | [@Ioveyou-creator](https://github.com/Ioveyou-creator) | 프론트엔드 초기 세팅, 홈 화면 추가·채팅 입력 UX, 식당 요청 기능, 시트 정리 |
| <img src="https://github.com/munho-kang.png" width="64"> | [@munho-kang](https://github.com/munho-kang) | API 명세·DB 설계, Gemini 연동, 봇 확인, 배포 롤백, 평가 수정 열쇠, 의견 리포트 |

<p align="center">
  <img src="images/jebap-family.png" alt="식당마다 간판을 든 제밥이들" width="360"><br>
  <sub>JBOB 캐릭터 제밥이. 식당마다 간판을 들고 있어요.</sub>
</p>
