<img src="https://capsule-render.vercel.app/api?type=waving&height=300&color=gradient&text=Yakson&desc=약손%20—%20피지컬%20AI%20약국%20조제%20보조%20서비스&fontAlign=50&fontAlignY=40&descAlignY=58&descSize=20">

처방전 사진 한 장으로 조제지시서와 트레이 조제 계획을 만들고, 조제한 트레이 사진을 칸마다 검수하는 약사용 AI 조제 보조 서비스입니다.
판단이 필요한 곳에서는 AI가 흐름을 멈추고 약사의 확인을 받습니다(Human-in-the-loop).

<br>

## 📅 개발 기간

2026.11.02 ~ 2026.12.04 (5주) · 피지컬 AI 서비스 개발 과정 1차 프로젝트 · 2조

<br>

## 📚 팀원 및 역할 분담

| 팀원 | 기능 |
|-----|-------------|
| 신정훈(팀장) | 컴퓨터 비전(처방전 OCR, 트레이 영역 분할·원근 보정, 알약 검출, 칸별 검수 판정), 요구사항 명세서·기능분석서·UML |
| **신재석** | **Agentic AI(LangGraph 처방 흐름·HITL, 처방 구조화, 약품 매칭, DUR 위험 대조, RAG 근거 설명, MCP 서버)** |
| 최정국 | 웹(Flask 화면·로그인·조제 이력, PostgreSQL DB, Agent 연결부) |

<br><br>

## 📌 개발 환경 및 기술 스택

<!-- Language -->
<img src="https://img.shields.io/badge/Language-065F46?style=for-the-badge"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"><img src="https://img.shields.io/badge/3.12-9CA3AF?style=for-the-badge">

<!-- Agent -->
<img src="https://img.shields.io/badge/Agent-6B21A8?style=for-the-badge"><img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"><img src="https://img.shields.io/badge/1.2-9CA3AF?style=for-the-badge">
<img src="https://img.shields.io/badge/Tool_Protocol-6B21A8?style=for-the-badge"><img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=anthropic&logoColor=white"><img src="https://img.shields.io/badge/7_tools-9CA3AF?style=for-the-badge">

<!-- LLM -->
<img src="https://img.shields.io/badge/LLM-1E3A8A?style=for-the-badge"><img src="https://img.shields.io/badge/gpt--5--mini-412991?style=for-the-badge&logo=openai&logoColor=white">
<img src="https://img.shields.io/badge/Embedding-1E3A8A?style=for-the-badge"><img src="https://img.shields.io/badge/text--embedding--3--small-412991?style=for-the-badge&logo=openai&logoColor=white">

<!-- RAG -->
<img src="https://img.shields.io/badge/RAG-B45309?style=for-the-badge"><img src="https://img.shields.io/badge/BM25_+_Embedding_(RRF)-F59E0B?style=for-the-badge"><img src="https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">

<!-- External API -->
<img src="https://img.shields.io/badge/External_API-0369A1?style=for-the-badge"><img src="https://img.shields.io/badge/식약처_의약품·DUR_API-0096C7?style=for-the-badge">

<!-- CV -->
<img src="https://img.shields.io/badge/Vision-B91C1C?style=for-the-badge"><img src="https://img.shields.io/badge/YOLO26n-111F68?style=for-the-badge"><img src="https://img.shields.io/badge/EasyOCR-DC382D?style=for-the-badge"><img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white">

<!-- Web -->
<img src="https://img.shields.io/badge/Web-4B5563?style=for-the-badge"><img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white"><img src="https://img.shields.io/badge/3.1-9CA3AF?style=for-the-badge">
<img src="https://img.shields.io/badge/WSGI-4B5563?style=for-the-badge"><img src="https://img.shields.io/badge/Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white">

<!-- Database -->
<img src="https://img.shields.io/badge/Database-1E3A8A?style=for-the-badge"><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"><img src="https://img.shields.io/badge/16-9CA3AF?style=for-the-badge">

<!-- Infra -->
<img src="https://img.shields.io/badge/Infra-0db7ed?style=for-the-badge"><img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white">

<!-- Test -->
<img src="https://img.shields.io/badge/TestTool-F59E0B?style=for-the-badge"><img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"><img src="https://img.shields.io/badge/9.1-9CA3AF?style=for-the-badge">

<!-- VCS -->
<img src="https://img.shields.io/badge/VCS-1F2937?style=for-the-badge"><img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white">

<br><br>

## 📌 주요 기능

1. **처방전 인식** — 처방전을 펴서 글자를 읽고 약품·1회량·복용 시점·일수를 조제지시서로 정리. 규칙(품목코드가 든 줄)으로 먼저 읽고, 실패하면 LLM으로 읽어 "원문과 대조" 경고를 단다.
2. **약품 매칭** — 품목코드 → 이름 유사도(한글 자모) → 식약처 API 순으로 대상 8종 사전과 매칭, 확신이 낮은 줄은 약사 확인 표시.
3. **처방약 위험 대조** — DUR로 병용금기·성분 중복·효능군 중복을 찾아 위험·경고·주의로 분류(단계는 규칙으로만 결정).
4. **근거 기반 설명** — AI Agent(ReAct)가 복약 문서(RAG)에서 근거를 찾아 항목마다 설명, 근거가 없거나 위험을 낮추는 설명은 버림.
5. **조제지시서 승인(HITL ①)** — 약사가 조제지시서와 트레이 칸 배치를 보고 승인·수정, 고친 항목만 다시 검사.
6. **트레이 검수(HITL ②)** — 4행 × 3열 트레이 사진에서 알약을 찾아 칸마다 일치·불일치·확인 필요로 판정.
7. **조제 이력** — 조제지시서·검수 결과·승인 기록을 기간·위험 단계·검수 결과로 조회.

<br><br>

## 📌 화면

| 처방전 인식 | 위험 대조 | 트레이 검수 |
|---|---|---|
| <img src="web/static/img/landing/rx_after.jpg" width="260"> | <img src="web/static/img/landing/risk_after.jpg" width="260"> | <img src="web/static/img/landing/tray_after.jpg" width="260"> |

<br><br>

## 📌 Agent 설계 (담당: 신재석)

처방 1건이 LangGraph thread 1개이며, 약사 확인이 필요한 두 곳에서 `interrupt`로 멈춘 뒤 PostgreSQL 체크포인트에서 이어 갑니다.

```mermaid
flowchart LR
    U([사진 업로드]) --> R{라우터<br/>웹이 정한 사진 종류}
    R -- 처방전 --> S[structure<br/>규칙 → LLM]
    S --> M[match<br/>코드·이름·API]
    M --> K[risk<br/>DUR 대조 + RAG 근거]
    K --> P[make_plan<br/>칸별 조제 계획]
    P --> H1{{HITL ①<br/>조제지시서 승인}}
    H1 -- edit --> M
    H1 -- approve / manual --> W([트레이 대기])
    R -- 트레이 --> T[tray<br/>CV 검수 결과 확인]
    T -- 불일치 있음 --> H2{{HITL ②<br/>검수 확인}}
    T -- 전 칸 일치 --> D([완료])
    H2 -- confirm --> D
    H2 -- redo --> W
```

| 구성 | 내용 |
|---|---|
| 처방 구조화 | 규칙 경로 우선, 실패 시 gpt-5-mini(20초 제한, 스키마 거절 시 1회 재시도). 실패한 줄은 `failed_line_ids`로 돌려 화면에 빨간 박스로 표시 |
| 위험 대조 | 성분 중복은 약품 사전, 병용금기·효능군 중복은 DUR 품목정보 API(30초, 동시 8개). API가 실패해도 멈추지 않고 "대조하지 못함" 경고 |
| 근거 설명 | AI Agent(ReAct, LLM 4회·도구 6회 제한)가 근거 검색 도구로 설명 작성. 끝내지 못하면 근거 발췌로 LLM 1회 호출 |
| MCP 서버 | `search_drug` · `check_item_code` · `match_drug` · `check_interaction` · `check_duplicate` · `build_plan` · `search_evidence` |

<br><br>

## 📌 ERD

```mermaid
erDiagram
    direction LR
    pharmacies ||--o{ users : ""
    pharmacies ||--o{ prescriptions : ""
    users ||--o{ prescriptions : "올림"
    prescriptions ||--o{ images : ""
    prescriptions ||--o{ approvals : "HITL 응답"
    users ||--o{ approvals : ""
    prescriptions ||--o{ inspections : ""
    images ||--o{ inspections : ""
    prescriptions ||--|| dispense_records : ""
    users ||--o{ dispense_records : ""
```

<br><br>

## 📌 시스템 아키텍처

```mermaid
flowchart LR
    Ph([약사 · 브라우저]) <--> Web[Flask 웹<br/>Gunicorn]
    Web <--> DB[(PostgreSQL 16<br/>업무 데이터 + 체크포인트)]
    Web --> CV[CV 모듈<br/>EasyOCR · YOLO26n · YOLO26n-seg]
    Web <--> AG[Agent<br/>LangGraph]
    AG <--> MCP[MCP 서버<br/>도구 7개]
    MCP --> API[식약처 의약품 · DUR API]
    MCP --> RAG[RAG 색인<br/>BM25 + 임베딩]
    AG --> LLM[gpt-5-mini]
```

<br><br>

## 📌 Git Commit Message Convention

* feat : 새로운 기능 추가
* fix : 버그 수정
* refactor : 코드 리팩토링(동일 기능 내 코드 개선)
* test : 테스트 추가·수정
* docs : 문서와 관련된 모든 것
* chore : 빌드 설정 변경 및 기타 환경설정

괄호 안에 파트를 적습니다. 예) `fix(agent): ...`, `feat(web): ...`

<br><br>

## 📌 트러블슈팅

<details>
<summary> 도커에서만 DUR 대조가 꺼지는 이슈 (MCP 하위 프로세스 환경변수) </summary>
<div markdown="1">
<br>

```
## 문제 상황
- 로컬 PC에서는 DUR 대조가 잘 됐는데, 도커 리허설(11/24)에서는 모든 처방이 "대조하지 못함"으로 나옴.

## 원인 분석
- MCP 서버를 하위 프로세스(stdio)로 띄울 때 StdioServerParameters에 env를 넘기면
  PATH · HOME 같은 기본 몇 개만 전달되고 나머지 환경변수는 빠짐.
- 로컬 PC는 서버가 저장소의 .env를 직접 읽어서 문제가 드러나지 않았고,
  .env 없이 환경변수로만 키를 넣는 컨테이너에서는 DRUG_API_KEY가 서버에 전달되지 않았음.

## 해결 방법
- 하위 프로세스에 부모의 환경변수 전체(os.environ)를 넘기도록 수정.
- 같은 상황을 재현하는 테스트(test_mcp_client)를 추가.

💡 "내 PC에서는 된다"는 .env 같은 숨은 설정 때문일 수 있다. 배포 환경과 같은 조건에서 리허설해야 드러난다.
```

</div>
</details>

<details>
<summary> DUR API 첫 조회가 25초씩 걸려 처방 처리가 느려지는 이슈 </summary>
<div markdown="1">
<br>

```
## 문제 상황
- 같은 요청이라도 DUR API의 첫 조회는 25초 안팎, 두 번째는 3초 정도 걸림.
- 의약품 API와 같은 제한 시간(10초)을 쓰자 시간 초과가 반복되고, 재시도까지 하면서 처방 1건 처리가 크게 늘어남.

## 원인 분석
- DUR API의 첫 응답이 느린 특성을 고려하지 않고 의약품 API와 같은 제한 시간·재시도를 적용함.
- 처방약을 한 개씩 차례로 조회해 느린 응답 시간이 약 개수만큼 쌓임.

## 해결 방법
- DUR 전용 제한 시간 30초, 재시도 0회로 분리 (DUR_API_TIMEOUT_SECONDS · DUR_API_RETRIES).
- 처방약마다 동시에 조회(최대 8개)해서 DUR 단계는 가장 느린 한 번만큼만 걸리게 함.
- 그래도 실패하면 멈추지 않고 "대조하지 못함" 경고를 남겨 '해당 없음'이 '안전함'으로 읽히지 않게 함.

💡 외부 API마다 응답 특성이 다르므로 제한 시간·재시도는 API별로 따로 실측해서 정한다.
```

</div>
</details>

<details>
<summary> MCP 서버가 꺼져 있으면 웹 컨테이너가 시작하다 죽는 이슈 </summary>
<div markdown="1">
<br>

```
## 문제 상황
- 따로 띄운 MCP 서버(AGENT_MCP_URL)가 꺼져 있으면 웹 컨테이너가 시작 단계에서 종료됨.
- 약사 화면에는 anyio ExceptionGroup 원문이 그대로 노출됨.

## 원인 분석
- Agent 시작 시 MCP 연결 실패(McpToolError)를 잡지 않아 앱 전체가 함께 죽음.
- 오류 문구를 만들 때 ExceptionGroup의 안쪽 예외를 꺼내지 않고 통째로 문자열로 바꿈.

## 해결 방법
- MCP 연결에 실패하면 같은 함수를 직접 부르는 방식으로 시작하고 원인은 로그에 남김.
- 화면 문구는 "MCP 서버와 연결이 끊겼습니다."처럼 짧게, 자세한 원인은 로그로 분리.

💡 부가 구성 요소가 실패해도 서비스 전체가 멈추지 않게 대체 경로를 둔다 (REQ-NF-06 장애 처리).
```

</div>
</details>

<details>
<summary> AI Agent(ReAct)의 위험 설명이 근거 검사를 통과해 버리는 이슈 </summary>
<div markdown="1">
<br>

```
## 문제 상황
- "근거 내용이 없는 설명은 버린다" 기준을 넣었는데, ReAct 경로로 만든 설명은 근거가 없어도 화면에 나옴.

## 원인 분석
- 거르는 기준이 LLM을 한 번 부르는 설명 경로에만 들어가 있었음.
- ReAct 경로는 근거를 붙이기 전에 검사해서 "근거를 썼는지" 검사가 언제나 통과됨.

## 해결 방법
- ReAct 경로도 인용한 근거를 붙인 뒤 같은 기준으로 거르도록 순서를 바꿈.
- 노드에서 근거를 다 붙인 뒤 한 번 더 검사(recheck).
- 프롬프트에 규칙 문장 되풀이 금지, 근거의 구체적 사실 포함, 150자 안팎 규칙을 맞춤.

💡 같은 결과를 만드는 경로가 둘 이상이면 검증도 모든 경로의 마지막에 같은 기준으로 둔다.
```

</div>
</details>

<details>
<summary> OCR이 약품명을 잘못 읽어 화면에 틀린 이름이 보이는 이슈 </summary>
<div markdown="1">
<br>

```
## 문제 상황
- 처방전 OCR이 "500mg"을 "5oOmg", "mg"를 "rng"로 읽는 등 약품명이 틀린 채로 승인 카드에 표시됨.

## 원인 분석
- OCR이 읽은 글자를 그대로 약품명으로 사용함.
- 품목코드로 약을 확정한 경우에도 이름은 OCR 글자를 따라감.

## 해결 방법
- 사전으로 약을 정한 줄은 사전의 표준 이름으로 표시하고, OCR이 읽은 원래 글자는 printed_name에 보존해 "인식한 글자"로 함께 보여 줌.
- 함량 단위 오독(rn → m)을 보정하고, 숫자 칸 신뢰도 0.6 미만인 줄은 약사 확인 표시.

💡 AI가 고친 값과 원본을 함께 보여 줘야 약사가 무엇이 바뀌었는지 확인할 수 있다.
```

</div>
</details>

<br>

## 📌 실행 방법

```bash
cp .env.example .env      # OPENAI_API_KEY, DRUG_API_KEY, FLASK_SECRET_KEY, POSTGRES_PASSWORD 입력
mkdir -p var
docker compose up --build -d
```

http://localhost:5000 접속. API 키 없이 화면 흐름만 보려면 `.env`에서 `AGENT_BACKEND=fake`, `CV_USE_STUB=1`로 둡니다.
모델 가중치(`.pt`)는 저장소에 없습니다 (`models/v2b/weights/last.pt`, `models/seg_v1/weights/best.pt`).

> 1차 팀 제출본은 [`v1-team-final`](../../tree/v1-team-final) 브랜치, 팀 저장소는 [Plancard/pharmacy-ai](https://github.com/Plancard/pharmacy-ai)
