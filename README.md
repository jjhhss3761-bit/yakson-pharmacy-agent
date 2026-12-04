
# 💊 약손 — 피지컬 AI 약국 조제 보조 서비스
<img src="web/static/img/landing/feat_rx.jpg" width="400px">
<br><br>
처방전 사진 한 장으로 조제지시서와 트레이 조제 계획을 만들고, 조제한 트레이 사진을 칸마다 검수하는 약사용 AI 조제 보조 서비스

판단이 필요한 곳에서는 AI가 흐름을 멈추고 약사의 확인을 받습니다(Human-in-the-loop).

<br><br>

## 📅 개발 기간

2026.11.02 ~ 2026.12.04 (5주) · 피지컬 AI 서비스 개발 과정 1차 프로젝트 · 2조

<br>

## 📚 팀원 및 역할 분담

| 팀원 | 기능 |
|-----|-------------|
| 신정훈(팀장) | 컴퓨터 비전 — 처방전 OCR(EasyOCR), 트레이 영역 분할(YOLO26n-seg)·원근 보정, 알약 검출(YOLO26n), 칸별 검수 판정 · 요구사항 명세서·기능분석서·UML |
| **신재석** | **Agentic AI — LangGraph 처방 흐름(HITL 2곳), 처방 구조화(규칙 + LLM), 약품 매칭, DUR 위험 대조, RAG 근거 설명(AI Agent), MCP 서버** |
| 최정국 | 웹 — Flask 화면(처방 타임라인·승인 카드·검수 카드·조제 이력), 로그인, PostgreSQL DB, Agent 연결부 |

<br><br>

## 📌 개발 환경 및 기술 스택

| 영역 | 사용 기술 |
|---|---|
| Agent | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square) ![OpenAI](https://img.shields.io/badge/gpt--5--mini-412991?style=flat-square&logo=openai&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-BM25%20%2B%20Embedding-555555?style=flat-square) |
| CV | ![YOLO](https://img.shields.io/badge/YOLO26n-111F68?style=flat-square) ![EasyOCR](https://img.shields.io/badge/EasyOCR-555555?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) |
| Web | ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?style=flat-square&logo=gunicorn&logoColor=white) |
| DB | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2016-4169E1?style=flat-square&logo=postgresql&logoColor=white) (LangGraph 체크포인트 포함) |
| 외부 API | 식약처 의약품 제품 허가정보 · DUR 품목정보 (공공데이터포털) |
| 실행 | ![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white) |

<br><br>

## 📌 주요 기능

**1. 처방전 인식**
 - 사진 속 처방전을 펴서 글자를 읽고, 약품·1회량·복용 시점·일수를 조제지시서로 정리.
 - 규칙(품목코드가 든 줄)으로 먼저 읽고, 실패하면 LLM으로 읽음. LLM으로 읽은 결과에는 "원문과 대조" 경고를 달아 약사가 확인.
 - LLM에는 약품 표만 보내고 개인정보는 가림.

<br>

**2. 약품 매칭**
 - 품목코드 → 이름 유사도(한글 자모) → 식약처 API 순으로 대상 8종 사전과 매칭.
 - 이름·API로 정한 줄, 인식 신뢰도가 낮은 줄은 노란색으로 표시하고 약사 확인을 받음.

<br>

**3. 처방약 위험 대조 + 근거 설명**
 - 식약처 DUR 정보로 병용금기·성분 중복·효능군 중복을 찾아 위험·경고·주의로 분류(단계는 규칙으로만 결정, LLM은 관여하지 않음).
 - AI Agent가 복약 문서(RAG: BM25 + 임베딩)에서 근거를 찾아 항목마다 설명. 근거가 없거나 위험을 낮추는 설명은 버림.

<br>

**4. 조제지시서 승인 (HITL ①)**
 - 약사가 조제지시서와 트레이 칸 배치를 보고 승인하거나 항목을 고침.
 - 고친 항목만 다시 매칭·대조·계획하고, 위험 항목은 수정하거나 사유를 적어야 진행.

<br>

**5. 트레이 검수 (HITL ②)**
 - 4행(아침·점심·저녁·취침 전) × 3열(1~3일) 트레이 사진에서 알약을 찾아 칸마다 일치·불일치·확인 필요로 판정.
 - 모두 일치하면 바로 완료, 아니면 약사가 확인 완료 또는 재조제를 선택.

<br>

**6. 조제 이력**
 - 완료한 처방의 조제지시서·검수 결과·승인 기록을 기간·위험 단계·검수 결과로 조회.

<br>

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
| MCP 서버 | `search_drug` · `check_item_code` · `match_drug` · `check_interaction` · `check_duplicate` · `build_plan` · `search_evidence` 도구 7개 |
| 테스트 | pytest (tests/agent) — 가상 처방전 20장 규칙 경로 구조화 정답 일치, DUR 단계 규칙 등 |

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

LangGraph 체크포인트는 같은 DB의 별도 테이블(PostgresSaver)에 저장하고, thread_id = 처방 ID입니다.

<br><br>

## 시스템 아키텍처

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

## 📌 실행 방법

```bash
cp .env.example .env      # OPENAI_API_KEY, DRUG_API_KEY, FLASK_SECRET_KEY, POSTGRES_PASSWORD 입력
mkdir -p var
docker compose up --build -d
```

http://localhost:5000 접속. API 키 없이 화면 흐름만 보려면 `.env`에서 `AGENT_BACKEND=fake`, `CV_USE_STUB=1`로 둡니다.
모델 가중치(`.pt`)는 저장소에 없습니다 (`models/v2b/weights/last.pt`, `models/seg_v1/weights/best.pt`).

<br>

> 팀 저장소: [Plancard/pharmacy-ai](https://github.com/Plancard/pharmacy-ai)
