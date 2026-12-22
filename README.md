<div align="center">

# ONE-EAT · 원잇

### 냉장고에서 식탁까지, 가족의 저녁을 설계하는 Vision AI 서비스

**박서현 | Team Lead · AI Agent Engineering · Backend Integration**

LG전자 AX School 실전 프로젝트 · 1팀 1호선 · R2

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Human-in-the-loop](https://img.shields.io/badge/Human--in--the--loop-276749?style=flat-square)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

<a href="#engineering-highlights"><img src="https://img.shields.io/badge/Engineering-Highlights-E94C3F?style=for-the-badge" alt="핵심 기술 기여" /></a>
<a href="docs/deliverables/AI_Agent_%EC%84%A4%EA%B3%84%EC%84%9C.md"><img src="https://img.shields.io/badge/Agent-Design-245C4E?style=for-the-badge" alt="AI Agent 설계서" /></a>
<a href="docs/portfolio/README.md"><img src="https://img.shields.io/badge/GitHub-Contributions-24292F?style=for-the-badge&logo=github" alt="기여 기록" /></a>

**[빠른 코드 리뷰](#quick-review) · [기술 사례](#03-engineering-case-studies) · [검증 결과](#04-quality--validation)**

<img src="docs/portfolio/cover.png" alt="원잇 ONE-EAT 프로젝트와 앱 화면" width="100%" />

</div>

## At a glance

팀장으로서 6인 팀의 AI 서비스 개발에 참여했습니다. **LangGraph 워크플로 설계·구현부터 비동기 작업 재개, 감독 AI의 판단 품질 개선, 실제 앱 통합 검증까지** 담당하며 서비스의 실행 흐름을 완성했습니다.

| **78** | **160** | **245** | **4** |
| :---: | :---: | :---: | :---: |
| 직접 작성한 PR | 리뷰 참여 PR | 제출 리뷰 | 담당 업무 그래프 A–D |

<sub>원본 팀 저장소의 공개 GitHub 기록 (2026-12-22 UTC). [작성 PR](docs/portfolio/authored-pull-requests.md) · [리뷰](docs/portfolio/reviews.md) · [전체 기록](docs/portfolio/README.md)</sub>

> **개인 포트폴리오** · 원본 팀 프로젝트의 소스와 커밋 이력을 보존하고, R2 박서현의 기술적 기여와 검증 근거를 정리한 저장소입니다. [원본 팀 프로젝트](https://github.com/lgaxschool-main-project-team1/fridge-planner)

## Quick Review

개발 범위와 문제 해결 방식을 코드에서 확인할 수 있도록 대표 구현과 회귀시험을 연결했습니다.

| 검토 순서 | 구현 소스 | 테스트 |
| --- | --- | --- |
| 1. 실행 재개와 장애 복구 | [recovery.py](backend/app/graphs/recovery.py) | [test_recovery_point.py](backend/tests/graphs/runner/test_recovery_point.py) |
| 2. 추천 우선순위와 상태 호환성 | [menu_choice.py](backend/app/graphs/menu_choice.py) | [test_menu_choice.py](backend/tests/graphs/dinner_plan/test_menu_choice.py) |
| 3. 감독 AI 실패 시 규칙 복귀 | [fridge_supervisor.py](backend/app/graphs/fridge_supervisor.py) | [test_r2_supervisor_evaluation.py](backend/tests/test_r2_supervisor_evaluation.py) |

<details>
<summary><b>로컬에서 대표 회귀시험 실행하기</b></summary>

Python 3.12 환경에서 프로젝트를 내려받고 백엔드 의존성을 설치합니다.

```bash
git clone https://github.com/parksh4622-cell/fridge-planner.git
cd fridge-planner/backend
python -m venv .venv
```

가상환경 활성화 후 실행합니다. Windows PowerShell은 `.venv\Scripts\Activate.ps1`, macOS/Linux는 `source .venv/bin/activate`를 사용합니다.

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q tests/graphs/runner/test_recovery_point.py tests/graphs/dinner_plan/test_menu_choice.py tests/test_r2_supervisor_evaluation.py
```

이 시험은 인메모리 체크포인트와 테스트용 Tool을 사용해 서버·API 키 없이 그래프의 핵심 동작을 확인합니다. 실제 API·Worker 통합 시험과 모델 호출 평가에 관한 기록은 [AI Agent 설계서](docs/deliverables/AI_Agent_%EC%84%A4%EA%B3%84%EC%84%9C.md)를 참고하세요.

**재현 결과** · 2026-12-22, Python 3.12 / Windows에서 위 세 파일의 **80개 테스트가 모두 통과**했습니다 (9.49초, 원잇 포트폴리오 커밋 `436460c` 기준).

</details>

## Engineering Highlights

| 핵심 역량 | 실제 구현과 설계 결정 | 확인할 코드·PR |
| --- | --- | --- |
| **Agent Orchestration** | 저녁 계획·식후 기록·급식·월간 리포트의 상태 그래프 A–D 설계 및 구현. 감독 AI가 허용된 분기 안에서 다음 행동 선택 | [그래프 A](backend/app/graphs/graph_a.py) · [레지스트리](backend/app/graphs/registry.py) · [#334](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/334) |
| **Human-in-the-loop** | 사용자 입력을 기다리는 동안 Worker 종료, 체크포인트 기반 실행 재개, 상태·버전·권한 검사와 중복 처리 방지 | [Runner](backend/app/graphs/runner.py) · [Worker](backend/app/worker/tasks.py) · [#156](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/156) |
| **Fault-tolerant Workflow** | Worker 장애 후 작업 원장과 체크포인트를 대조해 안전한 복구 지점 판단 | [Recovery](backend/app/graphs/recovery.py) · [#236](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/236) |
| **AI Reliability & Evaluation** | 고정 시험셋에서 LLM 판단 오류 재현 → 코드로 비교값 계산 → 동일 조건 재평가 | [감독 AI 평가](backend/tests/test_r2_supervisor_evaluation.py) · [#359](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/359) |
| **Product Engineering** | 가족 조건·보유 재고·전날 메뉴를 반영하는 후보 순서, 도전 상태 변화에 대응하는 식후 흐름 개선 | [후보 정렬](backend/app/graphs/menu_choice.py) · [#462](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/462) · [#458](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/458) |

<div align="center">

| 부모 응답 정상 재개 | 재전송 중복 기록 | 감독 AI 오판 개선 |
| :---: | :---: | :---: |
| **4 / 4건** | **0 / 3건** | **2 / 3 → 0 / 3건** |
| 임시 MySQL 시험 | 임시 MySQL 시험 | A3 T11 로컬 실제 호출 |

</div>

<sub>설계서 §9의 개발·시험 환경 결과입니다. 실제 가정 전체의 성공률을 의미하지 않습니다. [검증 원문](docs/deliverables/AI_Agent_%EC%84%A4%EA%B3%84%EC%84%9C.md#9-검증-결과)</sub>

## 01. Product Experience

오늘 무엇을 먹을지 정하려면 가족의 입맛, 급식, 알레르기, 냉장고 재료를 함께 고려해야 합니다. 원잇은 만 4~8세 자녀가 있는 가정의 저녁 준비를 돕고, 아이가 새로운 채소를 자발적으로 맛본 경험을 기록합니다.

<img src="docs/diagrams/oneeat-app-screens.webp" alt="급식 확인, 메뉴 추천, 재료 확인 및 부모 승인, 식후 기록과 도전 달력" width="100%" />

| 맞춤 저녁 추천 | Vision AI 재고 | 식습관 관리 |
| --- | --- | --- |
| 급식·알레르기·가족 조건·보유 재료 기반 추천, 아이 몫 조리 팁, 레시피 음성 안내 | 사진 재료 존재 확인, 휴대폰 영상 입출고·수량 후보, 부모 확인 후 재고 등록 | 채소 한 입 도전, 아이별 접시 달력, 확인된 급식·저녁 기반 주간 식품군 균형 |

유치원·학교 급식 등록, 부족 재료의 대안과 장보기 목록, 가족 공간도 제공합니다. 월간 리포트는 가상 30일 기록을 기반으로 API·Worker 기능을 검증했고 화면을 구현했습니다. LG 오븐 연동은 팀 Mock, 냉장고 내장 카메라 직접 연동은 향후 확장 제안입니다.

**시연 콘텐츠 제작 (R2)** · 실제 앱 화면을 활용한 Remotion 기반 시연 영상의 스토리 구성, 모션그래픽 및 편집에 참여했습니다.

## 02. System Architecture

<img src="docs/diagrams/원잇%20시스템%20아키텍처.png" alt="원잇 Flutter, FastAPI, MySQL, Redis, Celery, LangGraph, 외부 AI 서비스 구성도" width="100%" />

### R2 담당 실행 흐름

```mermaid
flowchart LR
    APP["Flutter 앱"] --> API["FastAPI"]
    API -->|작업 발행| MQ["Redis Broker"]
    MQ --> WK["Celery Worker"]
    WK --> G["LangGraph A–D"]
    G -->|체크포인트| DB[("MySQL")]
    DB --> G
    G --> AI["감독·계획 AI"]
    G --> TOOLS["Vision / Rule Tools"]
    API -->|원장 조회·응답 수락| DB
    API -->|상태·질문·결과| APP
```

MySQL에 작업 원장과 LangGraph 체크포인트를 보존하고 Redis로 Worker 실행을 요청합니다. 그래프 레지스트리가 업무별 그래프를 선택하며, 앱엔 현재 진행 상태와 사용자 입력 요청을 전달합니다. API·DB·배포는 R6, 추천·검증의 도메인 규칙은 R3, Vision 판정 기준은 R1과 협업했습니다.

| Graph | 사용자 흐름 | 대표 구현 PR |
| --- | --- | --- |
| **A · Dinner Plan** | 추천 → 재료 인식·확인 → 대안 → 성분·분량 재검사 → 부모 승인 | [#49](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/49) · [#64](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/64) |
| **B · Meal Record** | 아이별 식사·맛봄 확인 → 중복 방지 저장 → 식품군·도전 기록 | [#88](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/88) · [#126](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/126) |
| **C · School Meal** | NEIS 조회 또는 식단표 사진 → 부모 확인 → 저장 | [#75](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/75) · [#168](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/168) |
| **D · Monthly Report** | 기록 집계 → 계획 → 검증 → 리포트 데이터 | [#89](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/89) · [#142](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/142) |

## 03. Engineering Case Studies

### Case 1 · 부모의 확인을 기다리는 비동기 AI 워크플로

사용자가 재료를 확인하거나 메뉴를 고르는 동안 AI 실행을 멈추고, 앱 사용을 재개하면 이전 작업을 이어 갈 수 있도록 상태 계약과 실행 로직을 설계했습니다.

```mermaid
sequenceDiagram
    participant U as 부모 / Flutter
    participant A as FastAPI
    participant Q as Redis
    participant W as Celery Worker
    participant G as LangGraph
    participant D as MySQL
    U->>A: 저녁 계획 요청
    A->>D: 작업 원장 저장
    A->>Q: 실행 요청
    Q->>W: 작업 실행
    W->>G: 그래프 시작
    G->>D: interrupt 질문·체크포인트 저장
    G-->>W: 대기 상태 반환
    W->>D: waiting 기록
    U->>A: 상태 조회 / 부모 응답
    A->>D: 권한·버전·멱등성 검사, 응답 수락
    A->>Q: 재개 요청
    Q->>W: 작업 재개
    W->>G: Command(resume=...)
    G->>D: 재검사 및 승인 결과 저장
    U->>A: 상태·결과 조회
```

- `interrupt()`에서 질문을 반환하고 Worker 태스크를 종료해 사용자 대기 시간과 서버 실행을 분리했습니다.
- `thread_id = job_id`로 같은 실행 상태를 조회하고 `Command(resume=...)`로 재개하도록 연결했습니다.
- 요청 버전, 응답 권한과 멱등성 키를 다루는 상태·API 계약에 참여했습니다. 만료·중복·오래된 응답을 처리하는 예외 흐름도 검증했습니다.

**장애 복구 설계** — Worker가 중단된 뒤 이전 응답을 그대로 다시 보내면 다음 질문에 그 응답이 적용될 수 있다는 문제를 재현했습니다. `recovery_point()`에서 원장의 대기 질문, 수락 버전과 체크포인트를 대조해 안전한 지점에서만 재개하도록 구현했습니다.

**결과:** 정상 재개 4/4건, Worker 재개 후 완료 4/4건, 재전송 중복 기록 0/3건을 임시 MySQL 시험에서 확인했습니다. [복구 PR #236](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/236) · [상태 계약](docs/contracts/state.md) · [복구 테스트](backend/tests/graphs/runner/test_recovery_point.py)

### Case 2 · 규칙으로 제어하는 멀티 에이전트

LLM의 유연한 판단과 명시적인 안전 규칙을 결합했습니다. A3 후보 계획·감독 검토, A6 Vision 확인 감독, A7 대안 조율을 구현하고 AI 호출 실패 시 규칙 결과를 사용하는 흐름을 만들었습니다.

```mermaid
flowchart TD
    R["규칙 Tool: 후보 사전 검증"] --> P["A3 계획 AI: 후보 정렬"]
    P --> S["A3 감독 검토"]
    S -->|필요 시 한 번| P2["재정렬"]
    S -->|통과| U{"부모 메뉴 선택"}
    P2 --> U
    U --> V["Vision 결과"]
    V --> A6{"A6 감독 AI"}
    A6 -->|불분명| Q["재촬영 또는 질문"]
    Q -->|합산 최대 2회| A6
    Q -->|한도 도달| F["최종 묶음 확인"]
    F -->|확인| C
    F -->|부족·미확인| A7
    A6 -->|재료 부족| A7["A7 대체 메뉴·구매 조율"]
    A6 -->|확인| C["A8 규칙 재검사"]
    A7 --> C
    C -->|통과| A9{"A9 부모 승인"}
    C -->|미확인| H["추가 확인 / 보류"]
```

**LLM 평가와 개선** — 주간 식품군 횟수를 감독 AI가 잘못 읽어 불필요하게 후보 순서를 바꾸는 사례를 발견했습니다. 비교 여부를 Python 코드에서 계산하고 결과를 모델 입력으로 전달하도록 수정한 뒤 같은 고정 시험셋으로 재평가했습니다.

| 비교 지표 | 개선 전 | 개선 후 |
| --- | :---: | :---: |
| 목표 사례 T11의 감독 오판 | **2/3회** | **0/3회** |
| A3 고정 시험셋 감독 재정렬 요청 | 4회 | **0회** |

<sub>A3 고정 시험셋 15건 × 모델별 3회, `luna` 모델의 로컬 실제 호출 비교. 합성 사례 기반 결과이며 운영 전체 품질 지표가 아닙니다.</sub>

[A3 계획·감독 PR #356](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/356) · [평가·개선 PR #359](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/359) · [A6 코드](backend/app/graphs/fridge_supervisor.py) · [A7 코드](backend/app/graphs/alternative_coordinator.py)

### Case 3 · 실제 사용자 흐름을 개선하는 엔지니어링

| 발견한 문제 | 구현한 개선 | 재검증 근거 |
| --- | --- | --- |
| Vision 장애로 재촬영을 반복 | 장애 시 바로 최종 재료 확인으로 전환 | [#245](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/245) |
| AI 정렬로 재고가 적은 메뉴가 상단에 등장 | R3의 `stock_tier`를 그래프에서 안정 정렬하고 AI 설정과 관계없이 우선순위 보존 | [#462](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/462) |
| 전날 먹은 메뉴가 추천 상단에 재등장 | 전날 메뉴 ID를 Tool에 전달, 그래프 재정렬에도 반영 | [#475](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/475) |
| 저녁 승인 후 도전을 시작하면 맛봄 질문 누락 | 승인된 실제 재료와 도전 채소가 일치하는 경우 식후 질문 연결 | [#458](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/458) |

추천 개선 PR #475에서는 이전 작업 상태와 Tool 호환성, 체크포인트 유지, 정렬 우선순위를 포함한 신규 테스트 8개를 추가했습니다. 해당 브랜치의 로컬 백엔드 전체 검사에서 **3,073건 통과 · 2건 건너뜀**을 기록했습니다.

## 04. Quality & Validation

| 검증 항목 | 확인한 결과 | 측정 범위 |
| --- | --- | --- |
| A→B 저녁 계획 및 식후 기록 | 일반 도전·도전 쉬기, 두 아이 식후 기록 분리 | AWS 격리 API·Worker + Android 에뮬레이터, 합성 메뉴·사진 인식 끔 |
| 응답 재개·재전송 | 각각 4/4건, 중복 기록 0/3건 | 임시 MySQL |
| 멀티 에이전트 평가 | 목표 오류 2/3 → 0/3 | 고정 시험셋, 로컬 실제 모델 호출 |
| 급식 식단표 등록·조회 | 저장·적용·조회 78건 일치 | 격리 앱 T-M02 사례 |

팀 공동 성과로는 영상 AI 입력 구조 개선도 있습니다. 동일 입고 영상 9건에서 처리 시간 중앙값 **26.2초 → 15.0초 (42.7% 단축)**, AI 호출 **41회 → 9회**를 확인했습니다. 출고 성능은 별도 검증이 필요합니다. [팀 영상 실험 기록](docs/vision/%EC%98%81%EC%83%81%EC%9E%AC%EA%B3%A0_%EB%AA%A8%EB%8D%B8%EA%B0%9C%EC%84%A0_%EC%A0%84%ED%9B%84%EB%B9%84%EA%B5%90.md)

<details>
<summary><b>시험 및 구현 범위 상세</b></summary>

- 설계서의 자동 시험 기록은 12/14 제출 기준이며, 12/18 이후 PR 수치는 해당 브랜치 실행 기록입니다.
- A6 감독 AI와 A3·A7 계획·조율 AI는 설정으로 활성화할 수 있으며, 규칙 기반 흐름을 유지합니다. 12/14 격리 앱에서 A6 실제 AI 판단을 확인했고 A3·A7 비교는 로컬 시험입니다.
- 가상 월간 리포트는 격리 API·Worker 검증과 Flutter 화면 구현까지 진행했습니다. 자동 발송·결제는 구현 범위에서 제외했습니다.
- 실제 팀 서비스의 API·DB·Vision 처리·Flutter UI·도메인 Tool 구현은 각 담당자의 공동 작업입니다.

[AI Agent 설계서 검증 결과](docs/deliverables/AI_Agent_%EC%84%A4%EA%B3%84%EC%84%9C.md#9-검증-결과) · [통합 검증 이슈 #125](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125)

</details>

## 05. Technology Stack

| Layer | Stack |
| --- | --- |
| **Agent & Backend (주 담당)** | `Python` · `LangGraph` · `Celery` · `Human-in-the-loop` · `pytest` |
| **AI & Vision** | `OpenAI` · `Gemini` · `OpenCV` |
| **API & Data** | `FastAPI` · `MySQL` · `Redis` · `AWS S3` |
| **Application & Infrastructure** | `Flutter` · `Docker` · `AWS` · `Nginx` · `GitHub Actions` |

## 06. Explore the Repository

| 자료 | 내용 |
| --- | --- |
| [AI Agent 설계서](docs/deliverables/AI_Agent_%EC%84%A4%EA%B3%84%EC%84%9C.md) | 노드별 역할, 중단·재개, 평가와 실패 사례 |
| [작업 상태 계약](docs/contracts/state.md) · [API 명세](docs/08_API%EB%AA%85%EC%84%B8.md) | 앱·API·Worker의 데이터 및 응답 규칙 |
| [그래프 소스](backend/app/graphs/) · [그래프 테스트](backend/tests/graphs/) | R2 구현과 회귀시험 코드 |
| [기여 기록 아카이브](docs/portfolio/README.md) | 작성 이슈 21개, PR 78개, 리뷰·토론 원문 |
| [팀 원본 README](README.team.md) · [배포 설계](docs/06_%EB%B0%B0%ED%8F%AC%EC%84%A4%EA%B3%84.md) | 전체 서비스 구성, 팀원 역할 및 실행 환경 |

<details>
<summary><b>로컬 앱 실행 방법</b></summary>

```bash
cd frontend
flutter pub get
flutter run
```

첫 화면의 시연 모드에서 서버 없이 예시 화면을 확인할 수 있습니다. API·Worker 환경 구성은 [팀 원본 README](README.team.md), 앱 설정은 [Flutter README](frontend/README.md)를 참고하세요.

</details>

---

<div align="center">

**LG전자 AX School 1팀 1호선 · ONE-EAT**

[박서현 GitHub 프로필](https://github.com/parksh4622-cell) · [원본 팀 프로젝트](https://github.com/lgaxschool-main-project-team1/fridge-planner) · [전체 팀 기여 기록](README.team.md)

</div>
