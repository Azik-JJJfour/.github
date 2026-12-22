<p align="center">
  <img src="images/hero.png" alt="JBOB, 제주대 학식 메뉴와 실시간 품절 확인" width="720">
</p>

<p align="center">
  <b>제주대 학생식당 4곳의 오늘 메뉴와 품절 여부를 출발 전, 줄 서기 전 확인하는 서비스</b><br>
  메뉴와 품절은 식당이 직접 관리하기 때문에, 학생은 웹이나 Claude·ChatGPT에서 쉽게 확인할 수 있습니다.
</p>

<p align="center">
  <a href="https://www.jbob.site"><b>jbob.site</b></a>
  &nbsp;·&nbsp; 2026.12.15 공개 &nbsp;·&nbsp; 첫 6일 사용자 552명
</p>

---

## 문제 정의

> 식당 안에서만 알던 품절 정보를, 학생이 줄을 서기 전에 웹이나 AI 대화에서 처음 볼 수 있게 했습니다.

제주대 학생식당은 현재 교수회관, 학생생활관 6호관·1호관, 학생회관 백두관 4곳이 운영중 입니다.

식당마다 학생이 미리 알 수 있는 정보가 달라 정작 식당에 가기 전에 궁금한 건 알 수 없었습니다.

<table>
  <tr>
    <td width="45%"><img src="images/soldout-sign.jpg" alt="배식대에 꺼내 두는 품절·대체 메뉴 안내판"></td>
    <td>

- **품절**: 메뉴가 떨어지면 배식대에 "금일 준비한 ○○ 품절되어 △△로 대체하여 제공드립니다" 안내판을 꺼내 둡니다. 품절 여부와 대체 메뉴는 식당에 와서 이 안내판을 봐야만 알 수 있었습니다.

- **배식 사진**: 메뉴 이름은 미리 알 수 있어도, 실제로 식판에 어떻게 나오는지는 따로 찾아야 했습니다. 1호관·6호관은 식당 인스타그램에만 사진이 올라오고, 백두관은 키오스크 앞에 가야 볼 수 있었습니다.

- **흩어진 정보**: 식당 4곳의 메뉴가 올라오는 곳이 제각각이라, 어디서 먹을지 고르려면 여러 곳을 돌아봐야 했습니다.

<sub>왼쪽: 식당 배식대에서 쓰던 품절 안내판</sub>
    </td>
  </tr>
</table>

| 본 적 없던 것 | JBOB에서 |
|---|---|
| 식당 안에서만 알던 품절·대체 메뉴 | 식당이 대표 폰에서 버튼 한 번으로 올리고, 학생 화면·채팅·AI 앱 답변에 바로 반영 |
| 인스타그램이나 키오스크에서만 보던 배식 사진 | 식당이 그날 찍어 올리면 오늘 화면과 식당 상세에 바로 표시, 푸시 알림도 발송 |
| 종이 식단표와 벽에 붙은 메뉴판 | 식당은 사진만 찍어 올리면 AI가 날짜·끼니별로 읽어 메뉴 초안을 만들어 채워줌 |
| 학식을 '앱을 열어서' 찾는 방식 | 홈 화면 바로가기 추가를 통해 앱처럼 활용 가능함(PWA)과 동시에, 평소 쓰는 Claude·ChatGPT에 JBOB을 연결해 대화 속에서 JBOB 카드로 확인 가능 (MCP) |
| 식당에 닿지 않던 학생의 한마디 | 메뉴별 평가·의견이 JBOB 운영팀의 확인을 거쳐 식당 리포트로 전달 |

12월 18일 교수회관에서 실제로 올라온 품절 공지입니다.

13:01에 식당이 돌담아래순두부 품절을 누르자 학생 화면 곳곳에 바로 공지가 떴습니다. 안내판 대신 식당에 오기 전에 볼 수 있습니다.

<table>
  <tr>
    <td width="56%"><img src="images/soldout-web.jpg" alt="웹 오늘 화면: 교수회관 카드에 13:01 돌담아래순두부 품절 공지"><br><sub>웹 · 오늘 화면</sub></td>
    <td width="22%"><img src="images/soldout-detail.jpg" alt="모바일 교수회관 상세: 돌담아래순두부에 취소선과 품절 표시"><br><sub>모바일 · 식당 상세</sub></td>
    <td width="22%"><img src="images/soldout-mobile.jpg" alt="모바일 오늘 화면: 교수회관 카드에 품절 공지"><br><sub>모바일 · 오늘 화면</sub></td>
  </tr>
</table>

### 사전 설문

서비스를 공개하기 전, 학식 이용자 64명(학생 59명)에게 설문을 받았습니다.

가장 많이 꼽힌 불편은 메뉴를 여러 곳에서 찾아야 한다는 것(45%)과 사진이 없어 실제 음식을 모른다는 것(41%)이었고, 있으면 좋겠는 기능도 여러 식당 메뉴를 한 화면에서 보기(70%), 당일 음식 사진(52%), 실시간 품절과 대체 메뉴(47%) 순이었습니다.

JBOB의 핵심 기능은 이 세 가지입니다.

<table>
  <tr>
    <td width="50%"><img src="images/survey-pain.png" alt="설문: 학식을 이용하며 겪어 본 불편"></td>
    <td width="50%"><img src="images/survey-need.png" alt="설문: 있다면 가장 필요한 기능"></td>
  </tr>
</table>

- 응답자가 평소 쓰는 AI는 ChatGPT(44명), Claude(37명), Gemini(16명) 순이었습니다. JBOB MCP는 이 두 앱 모두에서 쓸 수 있습니다.
- "인스타를 안 하는데 메뉴가 인스타에만 올라온다(1호관)", "학생의 의견을 받는 기능이 있었으면 좋겠다" 같은 주관식 답도 있었습니다.

## 식당과 함께 만든 과정

학생 설문과 별도로 식당마다 찾아가 미팅을 하고 식당용 설문도 받았습니다.

품절을 직접 입력할 수 있는지, 지금 쓰는 키오스크는 무엇인지, 메뉴 사진을 언제 어디에 올리는지, 테스트 기간에 협조할 수 있는지를 물었고, 식당마다 답이 달라 그에 맞춰 기능과 운영 방식을 정했습니다.

<p align="center">
  <img src="images/onsite-survey-forms.jpg" alt="식당별로 받은 식당용 설문지" width="720"><br>
  <sub>식당별로 받은 식당용 설문지</sub>
</p>

식당 4곳은 식단표 양식이 모두 다릅니다. 그래서 식당마다 실제로 쓰는 식단표를 받아 와서, AI가 그 양식을 날짜·끼니별로 읽도록 식당별로 맞췄습니다.

그리고 식당을 직접 찾아가 담당자분께 대표 폰 사용법을 설명하고, 종이 안내서도 만들어 드렸습니다.

<table>
  <tr>
    <td width="33%"><img src="images/onsite-baekdu-team.jpg" alt="백두관 담당자에게 JBOB 사용법을 교육하는 모습"><br><sub>백두관 담당자 교육</sub></td>
    <td width="33%"><img src="images/onsite-bldg6.jpg" alt="6호관에서 사용법 안내서를 보며 설명하는 모습"><br><sub>6호관 사용법 전달 미팅</sub></td>
    <td width="33%"><img src="images/onsite-bldg1.jpg" alt="1호관에 전달한 JBOB 사용 설명서"><br><sub>1호관 교육과 사용 설명서</sub></td>
  </tr>
</table>

팀 회의는 주로 디스코드 음성 채널에서 했습니다. 길어질 때는 한 번에 3시간 가까이 이어졌습니다.

<table>
  <tr>
    <td width="70%"><img src="images/team-meeting.jpg" alt="디스코드 화상 회의 중인 팀원 4명"></td>
    <td width="30%"><img src="images/team-meeting-time.jpg" alt="디스코드 회의실 접속 시간 2시간 54분"><br><sub>회의실 접속 2시간 54분</sub></td>
  </tr>
</table>

## 운영 결과

2026년 12월 15일에 공개하고 에브리타임·인스타그램에 알렸습니다. 아래는 12월 15일~20일 수치입니다.

| 지표 | 값 | 출처 |
|---|---|---|
| 활성 사용자 | **552명** | GA4 |
| 세션 / 페이지 조회 | 1,007회 / 5,441회 | GA4 |
| 참여 세션 비율 | 93% | GA4 |
| 사용자당 평균 참여 시간 | 1분 4초 | GA4 |
| 다시 방문한 사용자의 세션 | 38% | Clarity |
| 분노 클릭(같은 곳 연타) | 0% | Clarity |
| LCP / 성능 점수 | 1.7초 / 88점 | Clarity |

- **유입**: 직접 방문 66%, 에브리타임 등 외부 링크 15%, 인스타그램 10%, 검색 8%.
- **많이 본 화면**: 오늘(55%) 다음이 주간 메뉴(15%)였습니다. 주간 메뉴는 머무는 시간도 47초로 가장 길었고, 홈 히트맵에서도 하단 '주간 메뉴' 탭이 가장 많이 눌렸습니다(64회). 오늘 메뉴만큼 이번 주 식단을 미리 보려는 수요가 컸습니다.
- **식당별 관심**: 식당 상세 조회는 1호관(387) > 6호관(243) > 백두관(110) > 교수회관(97) 순이었습니다.

### 첫 학생 의견

공개 사흘째인 12월 17일, 메뉴 평가와 함께 첫 의견이 들어왔습니다.

학생이 메뉴마다 좋아요·아쉬워요를 누르고 하고 싶은 말을 남기면, 운영진 확인을 거쳐 식당 화면에 이렇게 전달됩니다.

<p align="center">
  <img src="images/first-review.jpg" alt="식당 화면에 전달된 첫 학생 의견: 메뉴별 좋아요·아쉬워요와 감사 인사" width="520">
</p>

식당은 그동안 학생 의견을 종이에 직접 받거나, 인스타그램 프로필 링크에 걸어 둔 구글 폼으로 받아 왔습니다. 이걸 JBOB에서 꼭 받고 싶다고 식당에서 먼저 요청해 와서 도입한 기능입니다.

이제 식당은 메뉴별 반응과 학생이 먹고 싶은 메뉴를 끼니마다 모아 보고, 학생들의 의견을 리포트로 저장할 수 있습니다.

### GA · Clarity 화면

<table>
  <tr>
    <td width="50%"><img src="images/ga-pages.jpg" alt="GA4 페이지별 조회수와 활성 사용자"><br><sub>GA4 · 화면별 조회수 (12.15~12.20)</sub></td>
    <td width="50%"><img src="images/clarity-dashboard.jpg" alt="Clarity 대시보드: 세션, 스크롤 깊이, 분노 클릭"><br><sub>Clarity · 최근 7일 대시보드</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="images/clarity-heatmap.jpg" alt="Clarity 홈 화면 탭 히트맵"><br><sub>Clarity · 모바일 홈 화면 탭 히트맵. 상단 날짜·끼니 선택과 하단 '주간 메뉴'에 탭이 몰렸습니다.</sub></td>
  </tr>
</table>

## 화면

> 화면 설계와 디자인 시스템(컬러·아이콘·제밥이 캐릭터)은 [Figma JBOB 파일](https://www.figma.com/design/HWiG10GZgaE5vmyFFPnnLY/JBOB?node-id=70-1032)에 있습니다.

<p align="center">
  <img src="images/design-system.png" alt="Figma의 JBOB 디자인 시스템: 타이포그래피, 브랜드·그레이·시스템 컬러, 아이콘, 버튼·하단 내비·칩·입력·배지·토스트·헤더 컴포넌트와 상태, 제밥이 캐릭터, 그림자" width="600">
</p>

### 학생

| 오늘 | 식당 상세 | 주간 메뉴 | JBOB 채팅 |
|:---:|:---:|:---:|:---:|
| <img src="images/student-home.jpg" width="200"> | <img src="images/student-detail.jpg" width="200"> | <img src="images/student-week.jpg" width="200"> | <img src="images/student-ask.jpg" width="200"> |
| 사진이 먼저 올라온 식당이 위로 | 끼니별 사진·메뉴·품절, 평가하기 | 이번 주·다음 주 메뉴, 쉬는 날 안내 | 하루 2번 AI에게 학식 질문 |

| 식당 룰렛 | 메뉴 평가 | AI 앱에서 JBOB 쓰기 | 영어 화면 |
|:---:|:---:|:---:|:---:|
| <img src="images/student-roulette.jpg" width="200"> | <img src="images/student-rate.jpg" width="200"> | <img src="images/student-guide.jpg" width="200"> | <img src="images/i18n-en.jpg" width="200"> |
| 지금 여는 식당 중 하나를 무작위로 | 메뉴마다 좋아요·아쉬워요 | Claude·ChatGPT에 JBOB 연결 | 1호관 요청으로 영·중·일 지원 |

### 식당 (대표 폰)

| 품절 | 오늘 메뉴 | 주간 식단표 | 학생 의견 |
|:---:|:---:|:---:|:---:|
| <img src="images/owner-soldout.jpg" width="200"> | <img src="images/owner-menu.jpg" width="200"> | <img src="images/owner-week.jpg" width="200"> | <img src="images/owner-feedback.jpg" width="200"> |
| 누르면 바로 품절, 대체 메뉴까지 | 배식 사진과 메뉴 확인 | 식단표 사진을 올리면 AI가 읽어 채움 | 오늘·최근 7일 평가와 리포트 |

### 웹 화면

<img src="images/web-home.jpg" alt="노트북에서 본 JBOB 오늘 화면">

### 사용 설명서

학생용 1부와, 식당마다 화면과 운영 방식이 달라 식당별로 따로 만든 4부를 전달했습니다.

표지를 누르면 PDF가 열립니다.

| 학생 | 1호관 | 6호관 | 교수회관 | 백두관 |
|:---:|:---:|:---:|:---:|:---:|
| <a href="https://github.com/Azik-JJJfour/.github/blob/main/profile/manuals/manual-student.pdf"><img src="images/manual-student.jpg" alt="JBOB 사용 설명서 학생용 표지" width="150"></a> | <a href="https://github.com/Azik-JJJfour/.github/blob/main/profile/manuals/manual-hall1.pdf"><img src="images/manual-hall1.jpg" alt="JBOB 사용 설명서 1호관 식당용 표지" width="150"></a> | <a href="https://github.com/Azik-JJJfour/.github/blob/main/profile/manuals/manual-hall6.pdf"><img src="images/manual-hall6.jpg" alt="JBOB 사용 설명서 6호관 식당용 표지" width="150"></a> | <a href="https://github.com/Azik-JJJfour/.github/blob/main/profile/manuals/manual-faculty.pdf"><img src="images/manual-faculty.jpg" alt="JBOB 사용 설명서 교수회관 식당용 표지" width="150"></a> | <a href="https://github.com/Azik-JJJfour/.github/blob/main/profile/manuals/manual-baekdu.pdf"><img src="images/manual-baekdu.jpg" alt="JBOB 사용 설명서 백두관 식당용 표지" width="150"></a> |
| [PDF 보기](https://github.com/Azik-JJJfour/.github/blob/main/profile/manuals/manual-student.pdf) | [PDF 보기](https://github.com/Azik-JJJfour/.github/blob/main/profile/manuals/manual-hall1.pdf) | [PDF 보기](https://github.com/Azik-JJJfour/.github/blob/main/profile/manuals/manual-hall6.pdf) | [PDF 보기](https://github.com/Azik-JJJfour/.github/blob/main/profile/manuals/manual-faculty.pdf) | [PDF 보기](https://github.com/Azik-JJJfour/.github/blob/main/profile/manuals/manual-baekdu.pdf) |

## 주요 기능

- **실시간 품절과 대체 메뉴**: 식당이 품절 버튼을 누르면 학생 화면, 채팅, AI 앱 답변에 바로 반영됩니다.
- **AI가 읽는 식단표**: 식당은 주간 식단표나 메뉴판 사진만 올리면 됩니다. AI가 날짜·끼니별로 읽어 초안을 만들고, 식당이 확인한 뒤 올립니다.
- **JBOB 채팅**: "2시에 수업 끝나는데 점심 먹을 데 있어?" 같은 질문에 지금 메뉴·품절·운영 시간을 근거로 답합니다. 하루 2번까지 쓸 수 있습니다.
- **AI 앱 연결 (MCP)**: Claude, ChatGPT에 JBOB을 연결하면 평소 대화 중에 메뉴·품절을 묻고, 의견도 식당에 보낼 수 있습니다. Claude에서는 답이 JBOB 카드로 보입니다.
- **평가와 리포트**: 학생 평가와 의견은 운영진이 확인한 뒤 식당에 전달되고, 식당은 끼니·메뉴별로 모아 보고 리포트를 PDF로 저장합니다.
- **4개 언어**: 한국어, English, 中文, 日本語 (1호관 요청). 메뉴 이름은 AI로 번역하고 한국어 발음과 설명을 같이 표시합니다.
- **PWA**: 홈 화면에 추가하면 앱처럼 열리고, 고른 식당의 첫 배식 사진·품절·공지를 푸시 알림으로 받습니다.

## AI 활용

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

<p align="center">
  <img src="images/mcp-claude.jpg" alt="Claude에서 1호관 점심 메뉴를 묻자 뜬 JBOB 카드: 배식 사진, 메뉴, 운영 시간" width="720"><br>
  <sub>Claude에서 "1호관 점심 메뉴"라고 물으면 JBOB 카드로 배식 사진·메뉴·운영 시간이 뜨고, 품절 여부까지 답합니다.</sub>
</p>

### 우리가 쓴 스킬 (Skill)

#### 사용한 스킬

| 스킬 | 설명 |
|---|---|
| [superpowers](https://github.com/obra/superpowers) | 바로 코드를 쓰지 않고 요구사항 정리 → 설계 → 계획 → 구현·테스트 순서로 일하게 함 |
| ponytail | 꼭 필요한 만큼만 고쳐 코드를 짧고 단순하게 유지 |
| [problem-report](https://github.com/munho-kang/problem-report) | 앱을 직접 써 보고 불편한 점을 사진 보고서로 정리 (직접 만든 스킬) |
| ui-ux-pro-max | 정보 위계·색 대비 같은 화면 디자인 규칙 검토 |
| impeccable | 화면의 배치·글꼴·색·문구를 점검하고 다듬기 |
| claude-api | Claude API·SDK의 최신 사용법 확인 |
| dataviz | 그래프와 통계 화면을 읽기 쉽게 설계 |
| claude-in-chrome | 크롬 브라우저를 직접 조작해 화면 확인과 웹사이트 작업 |
| computer-use | 화면을 보며 컴퓨터의 앱을 직접 조작 |
| pdf | PDF 파일 읽기와 만들기 |
| google-workspace | 구글 문서·시트·슬라이드 만들기와 수정 |

아래는 학교 홈페이지의 식단표를 하루 두 번 자동으로 가져오는 기능 [BE#93](https://github.com/Azik-JJJfour/Azik-BE/issues/93)을 만들 때 superpowers가 남긴 설계서(`specs`)와 작업 계획서(`plans`)입니다.

<p align="center">
  <img src="images/skill-superpowers.png" alt="Azik-BE docs/superpowers 폴더: plans와 specs에 각각 2026-12-18-weekly-menu-import 문서가 있다"><br>
  <sub>스킬이 남긴 문서 두 장. 집을 짓기 전의 설계도(specs)와 공정표(plans)에 해당합니다.</sub>
</p>

#### problem-report: 앱을 직접 써 보고 불편한 점을 사진 보고서로 만든다 (직접 만든 스킬)

[munho-kang/problem-report](https://github.com/munho-kang/problem-report)는 팀이 직접 만들어 공개한 스킬입니다.

<p align="center">
  <img src="images/skill-problem-report-repo.jpg" alt="GitHub munho-kang/problem-report 저장소 화면: SKILL.md, embed_images.py, example.html 파일과 JBOB 불편한 점 조사 보고서 미리보기" width="720">
</p>

"불편한 점 조사해줘"라고 하면 AI가 앱을 휴대폰 크기로 직접 써 보고, 불편한 곳에 빨간 번호를 얹은 보고서를 만듭니다.

JBOB에 써서 사진과 함께 14가지, 사진 없이 19가지 불편을 찾았고, 보고서의 4번·5번을 할 일로 옮겨 그날 밤 고쳤습니다 [FE#274](https://github.com/Azik-JJJfour/Azik-FE/issues/274) → [FE#275](https://github.com/Azik-JJJfour/Azik-FE/pull/275), [FE#276](https://github.com/Azik-JJJfour/Azik-FE/issues/276) → [FE#277](https://github.com/Azik-JJJfour/Azik-FE/pull/277).

<p align="center">
  <img src="images/skill-problem-report.jpg" alt="problem-report 보고서의 4번 불편 '메뉴를 다시 올리면 품절 표시가 전부 풀린다': 식당 화면 세 장에 빨간 번호 1~4를 달고, 오른쪽에 번호별 설명과 고칠 방향, 코드 위치를 붙였다" width="720"><br>
  <sub>보고서의 4번 "메뉴를 다시 올리면 품절 표시가 전부 풀린다". 누르는 순서대로 화면을 놓고 빨간 번호로 짚은 뒤, 고칠 방향과 코드 위치까지 붙입니다.</sub>
</p>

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
<summary><b>AI가 제안한 방법이 틀렸을 때</b></summary>

평가를 보내면 식당 화면의 버튼이 ‘평가 남김, 수정하기’로 바뀐다. 그런데 이 버튼으로 다시 보내면 이전 평가가 고쳐지지 않고 새 평가가 하나 더 쌓였다.

AI는 "서버가 그 식당·끼니의 바로 앞 평가를 내린다"는 방법을 추천했다. 이 방법으로는 같은 시각에 다른 학생이 보낸 평가가 대신 내려갈 수 있었다.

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

### 서비스 아키텍처

<p align="center">
  <img src="images/architecture.png" alt="JBOB 서비스 아키텍처: 학생 웹(Vercel)과 식당 대표 폰, Claude·ChatGPT가 AWS EC2의 Caddy를 거쳐 FastAPI 백엔드·MCP 서버·PostgreSQL에 닿고, 사진은 S3·CloudFront, 알림은 Firebase·Discord·Google Sheets로 가며, main 병합 시 GitHub Actions와 EC2 cron으로 자동 배포되는 구조">
</p>

### 저장소

| 저장소 | 하는 일 | 기술 |
|---|---|---|
| [**Azik-FE**](https://github.com/Azik-JJJfour/Azik-FE) | 학생·식당 웹 화면, Claude 대화 속 JBOB 카드 | React 19, Vite, TypeScript |
| [**Azik-BE**](https://github.com/Azik-JJJfour/Azik-BE) | 메뉴·품절·의견 API, AI 연동, 운영 도구, 배포 | Python, FastAPI, PostgreSQL, Docker |
| [**Azik-MCP**](https://github.com/Azik-JJJfour/Azik-MCP) | AI 앱이 JBOB을 부르는 MCP 서버 | Python MCP SDK (Streamable HTTP) |

로컬 실행 방법과 환경 변수는 각 저장소 README에 있습니다.

**운영**
- `main`에 병합되면 자동 배포됩니다. 화면은 Vercel, 서버는 EC2가 1분마다 새 커밋을 확인해 테스트 → DB 백업 → 배포 → 디스코드 알림 순서로 올리고, 실패하면 이전 버전으로 되돌립니다.
- 학생 의견은 욕설 필터를 거쳐 디스코드 카드(반영·보류·차단 버튼)와 구글 시트로 운영진에게 갑니다.
- Google Analytics와 Microsoft Clarity로 어떤 화면을 많이 쓰는지 봅니다.

**디스코드로 받는 알림**

운영팀은 관리자 화면을 따로 열지 않고 디스코드에서 알림을 받아 바로 처리합니다.

| 알림 | 언제 오나 | 디스코드에서 하는 일 |
|---|---|---|
| 식당 평가 | 학생이 메뉴 평가와 의견을 남기면 (욕설 필터 통과 후) | 반영·보류·차단 버튼. 결과는 구글 시트에 기록되고, 반영한 의견만 식당 화면에 보임 |
| 서비스 건의 | 학생이 웹이나 AI 앱(MCP)에서 건의·오류 신고를 보내면 | 반영·보류·차단 버튼. 카드에 들어온 경로(web·mcp)가 표시됨 |
| 식당 요청 | 식당이 대표 폰에서 요청을 보내면 | 접수·처리 중·완료 버튼으로 진행 상황 표시 |
| 배포 | `main` 병합 후 FE·BE·MCP 배포가 끝났을 때, 테스트가 실패해 배포를 멈췄을 때, 배포에 실패해 이전 버전으로 되돌렸을 때 | 어떤 PR이 배포됐는지 확인 |
| GitHub | 세 저장소에서 PR이 열리거나 닫힐 때 | 리뷰할 PR 확인 |

<table>
  <tr>
    <td width="50%"><img src="images/discord-feedback.png" alt="식당 평가 카드: 메뉴별 평가와 반영·보류·차단 버튼"><br><sub>식당 평가</sub></td>
    <td width="50%"><img src="images/discord-service-web.png" alt="웹에서 들어온 서비스 건의 카드: 1호관 아침밥 분리 오류 신고"><br><img src="images/discord-service-mcp.png" alt="MCP로 들어온 서비스 건의 카드: 사진 미등록 표시 요청"><br><sub>서비스 건의 (위: 웹, 아래: AI 앱)</sub></td>
  </tr>
  <tr>
    <td><img src="images/discord-deploy.png" alt="CI/CD 배포 완료 알림"><br><sub>배포 알림. 커밋 제목과 PR 번호가 함께 옵니다.</sub></td>
    <td><img src="images/discord-github-pr.png" alt="GitHub PR 열림·닫힘 알림"><br><sub>GitHub PR 알림</sub></td>
  </tr>
</table>

## 협업 방식

| 단계 | 규칙 |
|---|---|
| 이슈 | 할 일이 생기면 GitHub 이슈를 먼저 만들고, 노션의 할 일에 이슈 링크를 붙입니다. |
| 브랜치 | `main`에는 직접 커밋하지 않고 `feat/이슈번호-설명`, `fix/…`, `docs/…` 브랜치에서 작업합니다. |
| 커밋 | 한 커밋에 한 가지 변경만 담고, `type: 무엇을 했는지 (#이슈번호)` 형식으로 씁니다. AI가 쓴 코드도 작업자가 확인한 뒤 커밋합니다. |
| PR | 변경 내용, 관련 이슈, 화면을 바꿨다면 스크린샷, 그리고 'AI 활용' 칸에 어떤 도구를 썼고 AI가 틀린 부분을 어떻게 바로잡았는지 적습니다. |
| 리뷰·병합 | 작성자가 PR을 올리자마자 병합하지 않습니다. 다른 팀원 1명 이상이 리뷰하고 승인한 뒤 병합하고, 연결된 이슈와 노션 할 일을 닫습니다. |
| 배포 | `main`에 병합되면 자동 배포되고, 결과가 디스코드로 옵니다. |

## 팀 JJJFOUR

| | 이름 | 맡은 일 |
|:---:|---|---|
| <img src="https://github.com/Hwangyerin.png" width="64"> | [@Hwangyerin](https://github.com/Hwangyerin) | 학생·식당 화면 UI, 제밥이 캐릭터·애니메이션, MCP Apps 카드, 식당 리포트, Vercel 배포 |
| <img src="https://github.com/2sseul.png" width="64"> | [@2sseul](https://github.com/2sseul) | MCP 서버, AWS 배포·CI/CD, 식단표 OCR·Claude 전환, 다국어, GA·Clarity, 디스코드·푸시 알림 |
| <img src="https://github.com/Ioveyou-creator.png" width="64"> | [@Ioveyou-creator](https://github.com/Ioveyou-creator) | 프론트엔드 초기 세팅, 홈 화면 추가·채팅 입력 UX, 식당 요청 기능, 시트 정리 |
| <img src="https://github.com/munho-kang.png" width="64"> | [@munho-kang](https://github.com/munho-kang) | API 명세·DB 설계, Gemini 연동, 봇 확인, 배포 롤백, 평가 수정 열쇠, 의견 리포트 |
