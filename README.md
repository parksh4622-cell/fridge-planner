<div align="center">
  <img src="docs/portfolio/cover.png" alt="원잇 ONE-EAT | 가족에겐 입맛에 맞는 저녁, 아이에겐 새로운 맛 한 입" width="100%" />

  # ONE-EAT · 원잇

  **냉장고부터 식탁까지, 가족의 저녁을 돕는 Vision AI 서비스**

  LG전자 AX School 실전 프로젝트 · 1팀 1호선 · 팀장 / R2 박서현

  [![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](frontend/README.md)
  [![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)](docs/deliverables/AI_Agent_%EC%84%A4%EA%B3%84%EC%84%9C.md)
  [![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](backend/app/api/)
  [![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)](backend/app/worker/)
  [![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)](docs/06_%EB%B0%B0%ED%8F%AC%EC%84%A4%EA%B3%84.md)

  [**프로젝트 소개**](#서비스) · [**나의 기여**](#나의-기여--r2) · [**기여 기록 아카이브**](docs/portfolio/README.md) · [**팀 원본 저장소**](https://github.com/lgaxschool-main-project-team1/fridge-planner)
</div>

> 공동 프로젝트의 개인 포트폴리오 저장소입니다. 원본 팀 소스와 커밋 이력을 그대로 포크했고, 박서현의 협업 기여 기록과 기술 정리를 추가했습니다. 팀 전체 성과는 공동 작업으로 표시합니다.

## 서비스

매일 저녁 메뉴를 결정할 때 급식, 가족의 입맛, 알레르기, 냉장고 재료를 함께 고려해야 합니다. 원잇은 이러한 의사결정을 줄이고 한 번의 조리에서 아이 몫과 어른 몫을 나눌 수 있도록 지원합니다.

| 고객 경험 | 구현 기능 |
| --- | --- |
| 냉장고 재고 확인 | 휴대폰 사진 Vision 인식, 영상 입출고·수량 후보, 부모 확인 후 저장 |
| 맞춤형 저녁 추천 | 급식·가족 조건·보유 재료 기반 후보 및 대체 메뉴 |
| 가족별 조리 | 재료·성분 검증, 부모 승인, 아이 몫 조리 분리, 음성 읽어주기·명령 |
| 식후 기록 | 채소 한 입 도전, 접시 달력, 확인된 끼니의 주간 식품군 균형 |

<img src="docs/diagrams/oneeat-app-screens.webp" alt="원잇 서비스 경험 흐름" width="100%" />

현재 LG 냉장고 내장 카메라 자동 연동은 향후 제안이며, 오븐은 팀 Mock으로 구현했습니다. 월간 리포트는 가상 30일 데이터를 사용한 API 검증과 화면 구현을 수행했습니다.

## 나의 기여 · R2

**박서현 | 팀장, 감독 에이전트 및 통합 검증**

| 담당 영역 | 구현·검증 내용 |
| --- | --- |
| LangGraph A–D | 저녁 계획, 식후 기록, 급식 등록, 월간 리포트 그래프 설계와 구현 |
| 감독 에이전트 | Vision 판독에 따른 A6 다음 행동 선택, 재촬영·부모 질문, A3·A7 계획 조율 AI 구현 |
| 비동기 실행 흐름 | 사용자 응답 대기·중단 및 재개, 작업 상태와 버전 검사, 중복 처리 방지, 진행 이벤트 |
| 통합 검증 | Flutter ↔ API ↔ Worker 연결, AWS 격리·운영 앱 확인, 리뷰와 회귀시험을 통한 개선 |

### GitHub 기여 현황

| [작성 이슈](docs/portfolio/authored-issues.md) | [작성 PR](docs/portfolio/authored-pull-requests.md) | [리뷰 참여 PR](docs/portfolio/reviews.md) | [제출 리뷰](docs/portfolio/reviews.md) | [토론 댓글](docs/portfolio/discussion-comments.md) |
| :---: | :---: | :---: | :---: | :---: |
| **21** | **78** | **160** | **245** | **331** |

2026-12-22 UTC 기준 원본 팀 저장소의 공개 기록만 집계했습니다. 작성일, 승인·수정 요청 여부, 원문 및 GitHub 링크를 보존한 [전체 기여 기록](docs/portfolio/README.md)을 확인할 수 있습니다.

### 대표 구현 PR

- [#334](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/334) — A6 감독 AI 및 A3 계획 판단 도입
- [#356](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/356) — A3 계획·감독 검토와 재정렬
- [#343](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/343) · [#361](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/361) — A7 대안 조율 및 장보기 의견
- [#395](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/395) — AI Agent 설계서 제출본 및 검증 근거 정리
- [#461](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/461) · [#462](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/462) · [#475](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/475) — 후보 재검사, 재고 기반 정렬과 전날 메뉴 처리 개선

## 기술 아키텍처

```mermaid
flowchart LR
  APP[Flutter App] <--> API[FastAPI]
  API --> DB[(MySQL)]
  API --> S3[(AWS S3)]
  API --> REDIS[Redis]
  REDIS --> WORKER[Celery Worker]
  WORKER --> GRAPH[LangGraph]
  GRAPH <--> DB
  GRAPH --> VISION[Vision AI]
  GRAPH --> TOOLS[계획·검증 Rule Tools]
```

사용자 확인이 필요한 노드에서 `interrupt()`로 중단하고 상태를 저장합니다. 응답 수락 후 `thread_id = job_id`와 `Command(resume=...)`를 통해 같은 작업을 재개합니다. 작업 버전 검사를 통해 오래된 응답과 중복 처리를 차단합니다.

| Graph | 역할 | 실행 흐름 |
| --- | --- | --- |
| A | 저녁 계획 | 후보 추천 → 부모 선택 → 재료 확인 → 검증 → 승인 |
| B | 식후 기록 | 식사 확인 → 선택 접시 사진 → 맛봄 확인 → 저장 |
| C | 급식 등록 | 급식 조회 또는 식단표 인식 → 부모 확인 → 저장 |
| D | 월간 리포트 | 집계 → 계획 → 검증 → 리포트 생성 |

자세한 구조와 상태 계약은 [AI Agent 설계서](docs/deliverables/AI_Agent_%EC%84%A4%EA%B3%84%EC%84%9C.md), [API 명세](docs/08_API%EB%AA%85%EC%84%B8.md), [작업 상태 계약](docs/contracts/state.md)에서 확인할 수 있습니다.

## 검증 결과

| 검증 내용 | 측정 결과 | 검증 범위 |
| --- | --- | --- |
| 부모 응답 후 정상 재개 | 4/4건 | 임시 MySQL 시험 |
| Worker 재개 후 완료 | 4/4건 | 임시 MySQL 시험 |
| 재전송 중복 기록 | 0/3건 | 임시 MySQL 시험 |
| 영상 모델 처리 시간 | 26.2초 → 15.0초 (42.7% 감소) | 팀 개발용 입고 영상 9건, 중앙값 |
| 영상 모델 AI 호출 | 41회 → 9회 | 동일 입고 영상 9건 |

실제 서비스 전체 정확도나 출고 인식 성능을 위 수치로 대체할 수 없으며 실기기 검증과 합성·개발용 데이터 시험 범위를 구분했습니다. 상세 근거는 [AI Agent 설계서](docs/deliverables/AI_Agent_%EC%84%A4%EA%B3%84%EC%84%9C.md) 및 [팀 영상 모델 비교 자료](docs/vision/%EC%98%81%EC%83%81%EC%9E%AC%EA%B3%A0_%EB%AA%A8%EB%8D%B8%EA%B0%9C%EC%84%A0_%EC%A0%84%ED%9B%84%EB%B9%84%EA%B5%90.md)입니다.

## 로컬 실행 및 자료

```bash
cd frontend
flutter pub get
flutter run
```

앱의 시연 모드로 서버 없이 예시 데이터를 확인할 수 있습니다. 실제 API·Worker 환경 구성 및 검증 명령은 [팀 원본 README](README.team.md)와 [Flutter README](frontend/README.md)를 참고하세요.

| 디렉터리 | 내용 |
| --- | --- |
| `frontend/` | Flutter 모바일 앱 |
| `backend/` | API, LangGraph, Celery Worker, Vision 및 규칙 Tool |
| `infra/` | 배포·인프라 구성 |
| `docs/` | 기획, 설계, 평가·검증 근거 |
| `docs/portfolio/` | 박서현의 개인 기여 원문 아카이브 |

## Credits

LG전자 AX School 1팀 **1호선** 공동 프로젝트. 팀원별 역할과 협업 기록은 [원본 팀 저장소](https://github.com/lgaxschool-main-project-team1/fridge-planner) 및 [팀 원본 README](README.team.md)를 통해 확인할 수 있습니다. 데이터 수집본은 [원본 태그와 릴리스](https://github.com/parksh4622-cell/fridge-planner/releases/tag/data-2026-11-21-v1)에 보존되어 있습니다.
