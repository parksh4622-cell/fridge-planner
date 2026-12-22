# 토론 댓글 기록 #125–#235

[목록으로 돌아가기](discussion-comments.md)

<a id="discussion-125"></a>
## #125 [R2] 통합 시연: 앱→API→Worker→재개→승인

### 2026-12-01T02:21:49Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7298531387)

> ## 앱 없이 확인하는 A → B 시연 체크리스트 (R2)
>
> **기준** develop `3a8dd0a` (2026-12-07 갱신, 실행 근거의 커밋은 항목별로 표시) · **준비** 활성 부모 계정이 있는 테스트 가구(아이 등록), 합성 식재료·급식 자료, MySQL 작업 원장(`ONEEAT_JOB_READER=mysql`), Redis와 Worker. 마이그레이션 013(#192)·014(#201)·015(#233)·016(#203) 적용. Tool 대역(C001 합성 검수 카탈로그, Mock 성분표)을 쓴 경우 결과에 표시합니다. 기획 기준은 기획서 29쪽 통합판과 [도전 정책](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/develop/docs/planning-review/challenge-policy.md)(#220)입니다.
>
> ### 0. 로컬 격리 환경 첫 검증
>
> - [x] **API 구현 병합** · 부모 응답 재개 #175(`fafbe2a`), 저녁 계획 시작 후 큐 발행 #177(`d9e5430`). 두 API는 새 작업·응답을 DB에 커밋한 뒤 큐에 발행합니다.
> - [x] **첫 시연용 메뉴 준비** · #179 격리 시연 카탈로그로 `choose_menu`에 C001(닭고기 채소볶음) 표시. 시연용 합성 검수 데이터입니다.
> - [x] **Worker가 새 작업을 받는지 확인** · 실제 FastAPI·TLS Redis·Celery Worker·MySQL·LangGraph 체크포인트에서 시작 API `202` → `needs_input` · `choose_menu`.
> - [x] **부모 응답으로 한 단계 재개** · C001 선택 `202` → `submit_fridge_image`. 시작·응답 재전송은 각각 기존 응답을 반환.
>
> ### 1. A 저녁 계획 기본 경로
>
> - [x] **시작·재전송** · `POST /v1/households/{hid}/dinner-plans` `202`, 같은 키 재전송은 기존 응답과 같음(로컬·AWS, [R6 기록](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7331398844)). 남은 확인: 같은 키·다른 입력 `409`를 시연 서버에서 기록.
> - [x] **조회 → 응답** · 작업 조회의 최신 `version`을 `expected_version`으로 넣어 응답. 응답 형식은 OpenAPI `JobSnapshot`(#221), 오류는 공통 `ErrorResponse`(#219). 버전 숫자는 시연에서 고정하지 않습니다.
> - [x] **C001 선택 → 재료 확인 → 성분표 → 승인** · 사진 판독 미연결 상태에서 재촬영 2회 뒤 수동 재료 확인(당시 동작·검증 기록. #245 반영 뒤에는 Vision 미설정·장애를 재촬영 없이 바로 최종 수동 확인 1회로 묻고, 재촬영은 흐림·어두움·얼굴 감지 같은 사진 문제에만 씁니다. `photo_unavailable`은 재촬영을 아직 안 썼을 때만 1회, 이미 썼으면 바로 최종 질문), Mock 성분표로 `resolve_ingredients → approve_plan → approved`(로컬·AWS). 성분표 응답은 화면의 `checks[].product_id`와 `label_hash`를 그대로 보냅니다(#187·#189·#230, `infra/worker/README.md`). 화면을 띄운 뒤 Mock 원본이 바뀌면 이전 해시로는 승인되지 않고 `needs_confirmation`으로 보류됩니다(#230). 다른 제품 ID는 `422`, 같은 버전으로 재제출 가능(#191 MySQL 스모크). 승인 응답 `202`는 접수일 뿐이고 최종 보류는 작업 조회의 `result_status`·`result.reason`으로 확인합니다(#216).
> - [ ] 후보 최대 3개, 사진 대상 최대 6개, 양념 묶음 `pantry: true`만, 마지막 묶음 질문 1회를 시연 서버에서 기록(메모리 원장 테스트는 통과). #121 · #163
> - [ ] **냉장고 Vision 연결 확인** · #244(`69a98b8`) 병합: Worker가 가구의 `fridge`·`stored` 사진을 비공개 S3에서 읽어 OpenCV 품질·YuNet 얼굴 검사 뒤 Vision을 호출하고(호출 직전마다 사진 상태·동의 문구 버전 재확인), `confirmed`만 "있음"으로 반영, `not_seen`·`uncertain`은 미확인으로 부모 확인에 넘깁니다. 동의·문구 버전 불일치는 `vision_unavailable`. R1 개발 사진 F01 예비 채점은 R6 기록(재료 9건, TP 1·FP 0·FN 0)이며 평가셋 측정이 아닙니다. 남은 것: 격리 환경에서 실제 냉장고 사진 → 재료 확인 → 승인, 키 파일·`ONEEAT_FRIDGE_VISION_POLICY_VERSION` 설정 확인.
> - [ ] **Vision 장애 질문(#245 병합 `8a919c9`, 시연 서버 확인 남음)** · Vision이 꺼진 시연 Worker에서 사진 1장 제출 → 재촬영 없이 `confirm_ingredients`(`final: true`, `reason: vision_unavailable`) → 한 탭 응답 → 승인. 재촬영 횟수 0회 기록. 12/7 [로컬 격리](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7467807766)에서는 바로 최종 묶음 질문으로 진행. [AWS 실행](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7467892370)은 Vision 꺼짐으로 통과했지만 질문 내용(`final`·`reason`·재촬영 0회)은 기록에 없어 확인 필요.
>
> ### 2. 예외와 복구
>
> - [ ] 시연 서버에서 `403`(권한 없는 승인), `422`(잘못된 응답·후보), `409 VERSION_CONFLICT`, `409 DEADLINE_PASSED`를 기록. 메모리 원장(#172)과 MySQL 재개 스모크(#191, `422` 뒤 같은 버전 재제출)는 통과. 거절 순서는 #284(`e7cce39`)로 바뀌었습니다: `expired`·대기 중 기한 초과는 `DEADLINE_PASSED`, `done` 등 대기를 벗어난 작업과 버전 불일치는 `VERSION_CONFLICT`.
> - [ ] 후보 없음, 미해결 재료, 승인 직전 알레르기 조건 변경의 보류 결과. A4a는 #176 병합, 상품 조회는 #95 연결 뒤 부모 선택·최종 승인과 동의 철회·성분표 변경 시 보류 확인. #124
> - [x] **인원 변경 후 재승인** · `approve_plan` 재표시, 최종 분량 = 마지막 승인 화면(#181, 로컬·AWS).
> - [x] **입력 대기 중 재시작** · Worker 재기동 후 같은 작업 ID·버전 유지, 부모 응답으로 한 번만 전진, 재전송 후 상태·버전 유지.
> - [x] **응답 처리 중 복구** · 판정 함수 `recovery_point` #236(`21597cf`), R6 회수 명령 #241(`9225094`) 병합. 격리 MySQL에서 `pending_matches`·`meal_no_checkpoint`·`checkpoint_advanced` 판정 확인. 12/3 AWS Agent 격리 환경에서 테스트 Worker 종료·재기동 → `pending_matches` 회수, 재발행 1건, 승인 1회와 계획·아이별 후속 작업 각 1건 확인(#243 배포 기록, #102). 대기 알림 자동 재발행은 #225. 운영 AWS 업무 큐 확인은 남아 있습니다.
>
> ### 3. A 승인 → B 식후 기록
>
> - [x] **승인 저장과 아이별 B 생성** · A9 승인에서 계획 1건(`plan_id`, 버전 1)과 아이별 B1 `confirm_meal` 작업을 같은 트랜잭션으로 생성(#192). 확정 계획 목록·상세 API(#195·#216)에서 아이별 작업 ID 조회.
> - [x] **아이별 식후 응답** · 한 아이가 `{"ate": true}`, 사진 건너뛰기 뒤에도 다른 아이는 대기 유지. 두 아이 기록이 `confirmed`·`not_eaten`으로 분리 저장, 같은 계획 참조(로컬 [기록](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7332954345), AWS [기록](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7333067366)). 도전 채소 없는 계획이라 맛봄 질문은 없었습니다.
> - [ ] **맛봄 확인(핵심 3)** · 도전 채소가 있는 계획에서 `confirm_taste` 표시 → 부모 응답 → `confirmed` 기록 → 같은 응답 재전송 시 중복 0건. 저장 API는 #233 병합. 아래 4절 서버 시연(R6 시연 데이터 스크립트) 뒤 진행합니다. 12/7 [AWS](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7467892370) 일반 도전에서 맛봄 응답 저장 확인. 같은 응답 재전송 시 중복 0건은 로컬만 확인. 12/7 앱 → AWS 격리(`04c18c3`)에서도 아이별 `tasted_knowingly` `true`·`false` 분리 저장 확인([R6 앱 실행 공유](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/119#issuecomment-7469279448)).
> - [ ] **미응답 만료(시연 서버)** · 늦은 정정은 #273(`2c479d2`)으로 종료된 B를 같은 계획·아이·식사일의 새 B1로 다시 받고, 정정 중 B2·B5 만료는 같은 계획의 식사를 확인으로 기록(맛봄 미확인, 다른 계획 기록은 보존, #275 `5ade781`). · #200·#201·#203 병합. B1 미응답은 `expired` + `unconfirmed`, B2·B5는 확인된 식사로 `done/approved`(맛봄 `null`), 기존 `confirmed`·`not_eaten`은 유지(`record_preserved`). 접시 사진은 정리 요청 후 자르기·원본 삭제·재시도. R6가 임시 MySQL·S3 대역에서 검증했고, 시연 서버의 수동 실행과 systemd 타이머·실제 S3는 남았습니다.
>
> ### 4. 도전 채소 연결 (PM 결정 확정, 기획서 28~29쪽 · #220)
>
> 기준: 부모 선택, 가구 공통 1개, 맛봄은 아이별. 알레르기 매핑 검수 + 가구 조건 통과 + `verified` 메뉴 1개 이상일 때만 선택·저장(메뉴 없는 채소는 "준비 중"). 목록 밖 채소는 검수 대기로 접수만. 도전 중에는 그 채소가 옵션에 있는 메뉴만 후보. 당일 쉬기는 부모가 새 계획 시작 때 선택.
>
> - [x] **R3 Tool** · 첫 사용 후보 `challenge_options`, 2주 판정 `suggest_next_challenge`(#194). 목록·검색·더 보기 `challenge_vegetables`(`selectable`·`reason`), 저장 직전 재검사 `check_challenge_vegetable`(`ok`일 때만 저장), 직접 추가 `check_custom_vegetable`(`pending_review`)(#218). 102종 알레르기 코드는 R3 확인 + R2 교차 대조. #179 시연 카탈로그 기준 실제 응답 예시 확인: 당근·브로콜리 `selectable: true`, 시금치 `menu_pending`(저장 직전 `not_ready`), 목록 밖 "고수" `pending_review`([R3 기록](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7363121815)).
> - [x] **R2 그래프 A1** · `load_menu_context`의 `household_challenge`를 읽어 `keep`일 때만 이번 저녁 도전 채소로 반영. 그 외 상태는 도전만 멈추고 저녁은 도전 없이 진행하며 `choose_menu`에 상태 표시(#198).
> - [x] **PM 결정·기획서 반영** · 메뉴 없는 채소 선택·저장 불가, 직접 추가는 검수 대기, 당일 쉬기는 새 계획(#125 [PM 결정](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7338624040), #220).
> - [x] **R6 저장·변경 API** · #233(`fdbbfb5`) 병합. 부모용 `GET`·`PUT /v1/households/{hid}/challenge`(최신 조건 재검사, KST 시작일·이전 채소·버전 저장, 기대 버전·Idempotency-Key), 마이그레이션 015, Worker가 `load_menu_context` 최상위에 `household_challenge` 전달. 운영 API는 운영 카탈로그 기준이라 검수 메뉴가 없는 지금은 저장 가능한 채소가 없습니다(정상).
> - [x] **당일 쉬기 필드** · **R2·R6 합의 완료**([R6](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7363298088)·[R2](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7363442090)): 저녁 계획 시작 본문의 선택 필드 `skip_challenge_today`(boolean). 생략·`false`는 기본 요청(기존 요청 지문 유지), `true`는 해당 가구의 부모만(일반 구성원은 `403 FORBIDDEN`). 같은 키에서 쉬기 값만 바꾸면 `409 IDEMPOTENCY_CONFLICT`, 쉬기로 새 계획을 시작할 때는 새 키. R6 요청·전달은 #233 병합. R2 그래프 A 반영과 회귀 테스트(A1 후보 1회, A9 결과 `challenge_vegetable` null, B 맛봄 질문 없음, `true` 외 값은 일반 계획)는 #235(`d5ea43a`) 병합. 같은 PR에서 A9 대기 중 가구 채소가 바뀌면 이번 저녁은 도전 없이 승인하도록 정했고 R6 저장 API는 바꿀 것이 없습니다. 운영 배포는 #233과 #235를 함께 내보냅니다(R6, #101). 쉬기 통합 검증(서버)은 #235가 포함된 이미지에서 진행합니다.
> - [ ] **R4 설정 화면(#213)** · 설정 조회·저장과 당일 쉬기 연결 #267(`04c18c3`) 병합. 12/7 앱 → AWS 격리에서 브로콜리 검색·저장, 당일 쉬기(맛봄 질문 생략·설정 유지) 확인([R6 앱 실행 공유](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/119#issuecomment-7469279448)). 남은 확인: `selectable: false` "준비 중" 표시, 14일 이내 `current_invalid` 교체, "나중에" 처리, 도전 달력의 서버 기록 표시.
> - [x] **서버 시연** · R6 시드 스크립트 #238(`d6d4bf7`) 병합: 격리 시연 Worker·합성 C001 카탈로그·대상 MySQL 서버 UUID를 확인한 뒤 브로콜리 또는 당근(R3 검사 통과)만 `household_challenge`에 최초 저장하고 "합성 검수 시연 데이터"를 표시합니다(`infra/worker/README.md`). 남은 것: AWS 격리 환경에서 실제 실행. → 다음 A 승인 `keep` → B 맛봄 질문 → 아이별 기록 → 새 키로 쉬기 계획 시작 시 `challenge_status: skipped`, 승인 결과 `challenge_vegetable: null`, 맛봄 질문 없음(#235 이미지). 실행 결과는 합성 데이터로 표시해 #125에 남깁니다. **12/7 AWS 통과**([R2 대조](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7468077052)).
>
> ### 남은 범위
>
> 앱 연동의 남은 것(급식 C #269 병합 전, 식후 미응답 종료, 도전 달력의 서버 기록 표시, Vision을 켠 앱 실행), 실제 NEIS 호출, 사진 판독 운영 검증(#97, 코드는 #244 병합·얼굴 검사 범위는 #96 결정 대기), 기본 Worker의 제품 근거 연동(#74·#95), 검수 메뉴 확대(PM 12/3 확정: 팀 데이터 검수 + 가족별 확인, 대표 메뉴 1~2개 조리 확인. 코드 반영 남음. 현재 `verified` 메뉴는 0개이며 12/14·12/22(예정)는 합성 시연 카탈로그로 진행), 삭제에 실패한 식단표 사진의 자동 재삭제(구현 전). 시연은 C001 합성 검수 카탈로그와 Mock 성분표를 쓰며 결과에 표시합니다.
>
> **실행 기록** · 기준 커밋, 작업 ID, HTTP 상태와 `X-Request-ID`, 마지막 원장 상태·버전, 실패한 단계(API·MySQL·Redis·Worker·Tool), Tool 대역 사용 여부.
>
> ### 검증 결과
>
> - [x] **메모리 원장 A → B** · #169(`cf6f854`), 예외 경로 #172(`fd33cf5`).
> - [x] **로컬·AWS 그래프 A(Mock 성분표)** · #185 병합본 `3c2d34f`, 작업 ID `d9168bf5-…`(로컬)·`f0a3bd7f-…`(AWS), 최종 버전 27.
> - [x] **성분표 제품 일치** · #187(R3, `7119275`), #189(R2, `e176694`), #191 MySQL 스모크(`66e953c`).
> - [x] **로컬·AWS A → B** · #192 병합본 `e83e184`, 계획 1건 + 아이별 B, 기록 분리 저장(R6).
> - [x] **식후 미응답 만료·사진 정리** · #200(`9d08120`)·#201(`03e4895`)·#203(`76ed66b`), R6 임시 MySQL·S3 대역 스모크. 시연 서버 실행은 3절.
> - [x] **평가 자동화·정정 API(R6)** · 백엔드 안전·기록·재개 평가 #274(`e394b28`, 합성 카탈로그 R3 판정 개발 396·시험 369건 위반 0, MySQL 기록 재시도·재개 수락·그래프 B 재개 사례별 출력), 늦은 식후 기록 정정 API #273(`2c479d2`). 임시 환경 회귀 결과이며 Vision 고정 시험셋·AWS 호출 횟수는 #119.
> - [x] **API 계약 정리** · 승인 접수·최종 보류 구분 #216(`1a45433`), 공통 422 #219(`82b44e6`), 작업 API OpenAPI #221(`0bd5144`).
> - [x] **도전 채소 서버 경로** · 4절. 12/7 [AWS 격리](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7467892370) 통과. 그래프 쪽 메모리 원장 A→B 쉬기 회귀 테스트는 #235로 병합됐습니다.
>
> ### 5. 12/7(월) AWS 격리 재실행 (R6 실행 · R2 검증·기록)
>
> - **시연 범위 확정(R5, [#125](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7433176466)):** 필수는 저녁 추천·부모 승인(A) → 아이별 식후 기록·맛봄(B)의 **일반 도전·당일 쉬기** 두 경로. 급식 등록(C)은 #269 병합 뒤 Flutter에서 사진 등록 → 칸 확인 → 저장 결과 조회까지 검증되면 추가 시연에 포함. 합성 C001·Mock 성분표 사용 여부와 실제 확인 범위를 구분해 기록합니다.
> - **일정([R6](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7433202027)):** AWS 격리 재실행 **12/7(월, KST) 예정**. 두 작업의 최초 `rank_menus` 호출 수를 임시 계측으로 기록하고, 실행 커밋·작업 ID·버전·HTTP 상태·결과 코드를 #125에 공유합니다. 추천 조건·알레르기·사진·키는 기록하지 않습니다.
> - **판정 기준:** R2 [실행 기록표](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7432723243)의 기대값과 대조합니다. 기대와 다르면 의도한 변경(#244·#245·#249·#258)인지 먼저 보고, `rank_menus`가 1회가 아니면 `recovery_point`부터 봅니다.
> - [x] 일반 도전 A→B(최초 `rank_menus` 1회, 아이별 B 2건, 맛봄 저장)
> - [x] 당일 쉬기 A→B(1회, 아이별 B 2건, 맛봄 질문 생략)
> - [x] 쉬기 뒤 도전 설정 유지(12/7 앱 → AWS 격리 `04c18c3`, 앱 화면 확인)
> - [ ] AWS 확인 필요(로컬 통과): 같은 응답 재전송 시 기록 불변, 쉬기 값 변경 `409`·구성원 쉬기 `403`
> - [ ] 예외(`409 VERSION_CONFLICT`·`409 DEADLINE_PASSED`)를 AWS에서 기록(Worker 재기동 회수는 12/3 확인, 2절)
>
> 실행본 `5ade781`, [R6 결과](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7467892370) · [R2 대조](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7468077052). R6가 공유한 기록 기준이며 R2가 서버에서 직접 실행하지는 않았습니다.
> - [x] **Flutter A→B** · 12/7 Android 에뮬레이터 → AWS Agent 격리 API → Worker(`04c18c3`), 일반 도전·당일 쉬기 두 경로. 합성 C001·Mock 성분표, Vision 비활성화. [R6 앱 실행 공유](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/119#issuecomment-7469279448) 기준이며 R2가 서버 작업과 직접 대조하지는 않았습니다.
> - [ ] 급식(C) 앱 검증 · #269는 승인됐고 병합 전입니다.

### 2026-12-01T09:10:22Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7306317462)

> @HJin-00 현진님, R2(박서현)입니다. 서버 시연 전에 develop `adadaca` 기준으로 **Worker 실제 Tool 어댑터(`DinnerPlanTools`, R3 규칙 포함) + C001 시연 카탈로그(#179)**로 그래프 A를 메모리 원장에서 끝까지 돌려 봤어요. 가구 조건 DB 조회(`build_menu_context`)만 테스트 값(알레르기 known·없음, 어른 2·아이 1)으로 바꿨어요.
>
> ## 결론
> **지금 어댑터로는 A9 승인까지 못 가고, A8 성분표 확인에서 보류로 끝나요.** 버그가 아니라 "미확인 성분은 승인 전 부모 확인" 원칙대로 막힌 거예요.
>
> ## 단계별 결과
> | 단계 | 결과 |
> | --- | --- |
> | A1~A3 `choose_menu` | C001 "닭고기 채소볶음" 1개만 표시 ✅ |
> | A5 `submit_fridge_image` (닭다리살·양파·애호박) | Vision 미연결 → `vision_unavailable`로 재촬영 2회 → `confirm_ingredients` 묶음 질문 1회 ✅ (재촬영·질문 합산 2회 규칙대로) |
> | A6 `confirm_ingredients` | 모두 `present: true` → A8 ✅ |
> | **A8 `resolve_ingredients`** | 진간장·식용유·고추장 3개 `label_unchecked` |
>
> `resolve_ingredients` 응답별 결과:
> - `label_checked_ok`(증빙 포함) → 서버 증빙이 없어 거부 → `held(needs_confirmation)`
> - `unresolved` → `held(needs_confirmation)`
> - `exclude` → 다른 대체 메뉴가 없어 `held(no_safe_menu)`
>
> **원인:** `DinnerPlanTools.load_label_context`가 `current_product_ids`·`label_proofs`를 빈 값으로 돌려줘요(#74·#95 범위). 성분표를 확인할 근거가 없어서 승인이 막혀요.
>
> ## 그 밖의 서버 시연 조건
> - API `ONEEAT_JOB_READER=mysql`, Worker `compose.worker.demo.yaml`(팩토리 켬)로 실행해야 해요. 운영 기본값은 둘 다 꺼져 있어요.
> - 팩토리는 그래프 A·C만 등록돼 있어요. A→B 넘김은 #101·#111 이후라, **이번 서버 시연 범위는 그래프 A까지**예요.
> - "오늘은 요리 못 해요"는 후보가 없어 `held(no_substitute)` → 예외 경로로 보여 줄 수 있어요.
>
> ## 제안 (R6 확인 필요)
> 1. **(추천) 시연 전용 성분표 증빙:** #179 C001 카탈로그처럼 시연 환경에서만 진간장·식용유·고추장의 제품 ID와 확인 증빙을 넣는 방법이에요. 결과에는 **Mock**으로 표시하고, 운영 어댑터는 그대로 둬요. 이러면 A9 승인까지의 정상 경로를 서버에서 보여 줄 수 있어요.
> 2. 실제 성분표 저장 구현(#74): 정공법이지만 12/14 산출물 제출(예정) 전에 끝나기 어려울 수 있어요.
> 3. 보류를 그대로 시연: "미확인 성분 승인 0건"을 보여 주는 예외 시연으로 쓰고, 승인 경로는 메모리 원장 테스트(#169·#172)로 대신 보여 줘요.
>
> 1번으로 가면 증빙을 넣는 위치(시연용 어댑터 덮어쓰기 vs. 시연 DB 데이터)를 정해 주시면 R2가 그래프 쪽 확인과 테스트를 맡을게요.

### 2026-12-01T09:14:11Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7306407532)

> @HJin-00 현진님, R2(박서현)입니다. 바로 위 제 댓글 정정이에요. 올리기 전에 현진님의 [로컬 격리 환경 검증](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7305843570)을 확인하지 못했어요.
>
> ## 정정
> - **결과는 같아요.** 현진님 실서버 검증("기본 Worker는 `resolve_ingredients`에서 대기")과 제 메모리 원장 재현(A8 성분표 확인에서 보류)이 같은 지점을 가리켜요. 그래서 새로 막힌 문제는 아니에요.
> - **제안 1번(시연 전용 성분표)은 현진님이 이미 로컬 승인 검증에 쓰셨어요.** 위 댓글의 선택지 1~3은 무시해 주세요.
>
> ## 남은 질문 하나
> 합성 성분표가 저장소에는 없어서, 다른 사람이 같은 승인 경로를 다시 돌릴 수 없어요. #179 C001 카탈로그처럼 **시연 전용 파일(생성기 + Compose 덮어쓰기, 결과에 Mock 표시)로 저장소에 넣을지** 정해 주시면 좋겠어요. 넣기로 하면 R2가 그래프 A 승인까지의 확인 테스트를 붙일게요.
>
> ## 현진님 검증으로 #125에서 확인된 것
> - 로컬 실서버(FastAPI·TLS Redis·Celery·MySQL·체크포인트)에서 A 시작 → C001 선택 → 재료 수동 확인 → 합성 성분표 → 인원 변경 재승인(#181) → 승인 (작업 `55215b79…`, 버전 24)
> - 입력 대기 중 Worker 재시작 후 같은 상태·버전 유지
>
> 남은 것: Flutter·AWS 시연 서버, A→B 넘김(#101·#111), 처리 중 Worker 중단 복구(#102), 실제 NEIS 호출.

### 2026-12-02T02:41:08Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7333091189)

> ## A→B 시연 시나리오와 도전 채소 R3 Tool 연결 (R2 안건)
>
> 기준: develop `e83e184`(#192 병합). 표시: **[확인]** 코드·실행으로 확인한 사실 / **[제안]** R2 제안 / **[확인 필요]** 담당자 답이 필요한 것.
>
> ### 1. 현황
> **[확인]** #192로 A→B 서버 경로가 이어졌어요.
> - A9 승인 → `dinner_plan` 1건 저장, `plan_id`·버전 1 발급 → 같은 트랜잭션에서 등록된 아이마다 B `confirm_meal` 대기 작업 생성 → A 결과 `meal_record_jobs`에 아이별 작업 ID (`backend/app/jobs/dinner_approval.py` 15~106행)
> - B 작업은 대기로만 저장되고, 첫 응답 때 Worker가 저장된 입력으로 그래프를 시작한 뒤 응답을 적용 (`backend/app/worker/tasks.py` 37~42행)
> - 아이별 기록은 가구·아이·날짜당 1행, 같은 작업 재실행은 저장 결과 재사용 (`backend/app/db/meal_records.py`)
>
> 검증 수준
> - **[확인] 시뮬레이션:** 실제 그래프 A(C001 시연 카탈로그·Mock 성분표) 승인 결과로 아이 2명의 B를 돌려 `confirm_meal` → `ate: true` → 사진 건너뛰기 → `approved`, 아이별 기록 1건(`confirmed`, 같은 `plan_id`). A4a 대체 상품(`status: substitute`, `accepted: true`)도 B가 시작돼요.
> - **[확인] 실서버(R6):** R6가 AWS 격리 환경에서 FastAPI → TLS Redis → Celery Worker → MySQL로 A→B를 검증했어요. 계획 1건과 아이별 B1 작업 2건이 생성됐고, 두 아이 기록이 `confirmed`·`not_eaten`으로 따로 저장됐어요. 도전 채소가 없는 계획이라 맛봄 질문이 없는 경로였어요. ([R6 검증 기록](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7333067366)) R2는 시뮬레이션만 했고, #192의 CI Docker 스모크(`dinner_approval.py`)도 같은 흐름을 확인해요.
>
> ### 2. 문제
> **[확인]** 서버의 가족 조건에 도전 채소(`challenge.vegetable`)가 들어가지 않아, A9 결과 `challenge_vegetable`이 `null`이고 B가 맛봄 확인을 건너뛰어요(`graph_b.py` 341행, 채소가 있을 때만 질문). → **기획서 핵심 3(채소 한 입)을 서버에서 시연할 수 없어요.**
>
> 빠지는 지점(A1 조회 → C001 입력)
> - `backend/app/worker/tools_factory.py` 51~63행: `load_menu_context`가 `build_menu_context(..., child_id="", conditions={})`로 호출 ("history readers are not wired yet" 주석)
> - `backend/app/tools/menu_context.py` 43행: `{**conditions, **allergy_conditions}` — 프로필 조건만 더함
> - `backend/app/db/households/profiles.py` 178~190행: 프로필 조건은 `allergy_status`·`allergies`·`required_exclusions`·`servings`뿐
> - `backend/app/graphs/menu_choice.py` 163~164행: A1이 이 조건을 그대로 R3에 넘김
>
> 참고 **[확인]**: 같은 조건에 `challenge: {"vegetable": "브로콜리"}`를 넣으면 C001(도전 옵션 브로콜리·당근 등)이 브로콜리를 반영해 `food_groups: ["단백질", "채소"]`를 돌려주고, B가 맛봄을 물어요(시뮬레이션).
>
> ### 3. 결정 **[제안]**
> 도전 채소는 **R3 다음 도전 제안 Tool을 연결**해서 정해요. 시연용 고정값은 Tool 실패·미연결 때만 대체값으로 쓰고, 화면·발표에 **"대체값"**으로 표시해요.
>
> R3 Tool 현황 **[확인]** — `R3MenuTools.suggest_next_challenge` (`backend/app/planning/menu_tools.py` 699~721행, 테스트 `tests/planning/menus/test_oneit_contract.py` 462행)
> - 입력: `conditions`, `start_date`(지금 도전 시작일), `as_of`, `previous_vegetables`
> - 출력: `{"vegetable", "menu_id"}` 또는 `None`
> - `None`이 되는 경우: `as_of < start_date + 14일`(2주 안 끝남), `allergy_status`가 `known`이 아님, 아이 0명, 고를 채소 없음
> - 알레르기 검사: 후보마다 `check_combo`로 확인 항목·위반이 없는 것만 반환 → 알레르기 '모름'이면 자동 선정하지 않음
> - 대상: `verified` 메뉴의 `challenge_slot.options`, 지금 채소와 `previous_vegetables`는 제외
> - **아직 호출하는 곳이 없어요**(앱·Worker 어디에서도 사용 안 함)
> - **[확인 필요]** 이력이 없는 첫 사용: `start_date`가 필요해서 "지금 도전이 없는" 경우를 Tool이 따로 다루지 않아요.
>
> ### 4. 연결 계획
> | 할 일 | 담당 | 상태 | 근거 |
> | --- | --- | --- | --- |
> | Tool 입출력 확정(첫 사용·아이별 여부 포함) | R3 나홍주 | Tool 있음, 첫 사용 미정 | `menu_tools.py` 699~721 |
> | 지금 도전(채소·시작일) 저장과 맛봄 이력 조회 | R6 김현진 | **없음** — 도전 저장 테이블·조회 함수 없음, `meal_records.py`는 주간 균형용 조회(80~95행)만 있음 | `meal_records.py`, `migrations/` |
> | A1에서 Tool 결과(또는 저장값)를 `challenge.vegetable`로 넣어 C001에 전달 | R2 박서현 | 대기(R3·R6 뒤) | `tools_factory.py` 51~63, `menu_choice.py` 163 |
> | 이번 2주 도전 채소 표시·부모 변경 화면 | R4 손동현 | 미착수 | — |
>
> ### 5. 지켜야 할 규칙
> - **[확인 필요·팀 결정]** 첫 사용(이력 없음) 때 반환값: 부모가 고르게 할지, Tool 기본 목록에서 줄지
> - 도전 채소도 알레르기 검사 통과. 알레르기 '모름'이면 자동 선정하지 않고 부모 확인 (Tool은 이미 `None` 반환)
> - 2주 동안 저장값 재사용, 2주가 끝났을 때만 새 제안 (Tool의 `start_date + 14일` 조건과 같음)
> - 변경은 부모만. 강요·벌점 표현 금지
> - 맛봄은 아이가 **알고 자발적으로** 맛본 경우만, 부모 확인(`confirm_taste`)으로 기록
> - **[확인 필요]** 가구 계획은 1건인데 아이가 여럿이면 도전 채소를 가구 공통 1개로 할지, 아이별로 할지 (지금 `challenge_vegetable`은 계획당 1개)
>
> ### 6. 시연 시나리오 (도전 채소 연결 뒤)
> - [ ] A 승인 → 결과에 `plan_id`와 아이별 `meal_record_jobs`
> - [ ] B1 한 탭 `{"ate": true}` (구성원도 가능)
> - [ ] 사진 건너뛰기 `{"image_id": null}`
> - [ ] 맛봄 확인 질문 표시(`confirm_taste`, 도전 채소 이름)
> - [ ] 부모가 맛봄 응답 → 기록 저장(`confirmed`)
> - [ ] 같은 응답 재전송 → 중복 기록 0건
> - 결과 표시: 시험 카탈로그(C001 합성 검수)·Mock 성분표, 도전 채소가 대체값이면 "대체값"
>
> ### 7. 병합·시연 전 확인
> - 마이그레이션 013 적용(시연 DB·main 배포 전) — R6
> - 시연 가구 프로필에 아이 등록
> - 범위 밖: #102 미응답 만료·처리 중 복구, 접시 사진 판독
>
> ### 8. 담당자께 질문
> - @nahongju1 R3 나홍주: ① 첫 사용(지금 도전 없음)일 때 `suggest_next_challenge`를 어떻게 부르면 될까요(예: `start_date` 생략 시 바로 제안)? ② 아이가 여럿일 때 아이별 제안이 필요한가요?
> - @HJin-00 R6 김현진: ① 지금 도전(채소·시작일·이전 채소)을 저장할 테이블과 조회 함수를 맡아 주실 수 있을까요? ② 그전 시연은 대체값(브로콜리)을 시연 Compose의 가족 조건에만 넣는 방식이 괜찮을까요?
> - R4 손동현: ① "이번 2주 도전 채소" 표시와 부모 변경 버튼을 어느 화면에 둘지 정해 주세요.
> - R5 최지훈: ① 첫 사용 때 부모 선택 vs 기본 목록, 아이별 vs 가구 공통 중 PM 결정 부탁드려요.

### 2026-12-02T03:14:18Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7333679202)

> @nahongju1 @HJin-00 R2 계약 의견입니다. R5의 부모 선택·가구 공통 채소 1개·아이별 맛봄 기록 결정과 R3의 첫 사용 후보 조회/2주 도전 평가 분리에 동의합니다.
>
> - 부모 선택은 그래프 밖 R4 설정 화면과 R6 API에서 처리하는 것을 제안합니다. R6가 부모 권한과 최신 조건을 확인하고 채소·시작일·선택자·선택 시각과 변경 이력을 저장하면, R2는 A1에서 저장된 채소와 시작일이 모두 있을 때만 `suggest_next_challenge`를 호출하겠습니다. 2주 판정 기준일은 계획 날짜를 제안합니다.
> - `keep`일 때만 이번 저녁에 채소를 반영합니다. 미설정·건너뜀은 도전 없이 진행하고, `current_invalid`는 부모 재선택, `suggest`는 부모 확인 전까지 새 도전 미확정으로 처리합니다. R4와 메뉴 선택 화면 안내를 맞추겠습니다. 시연도 같은 부모 선택 API를 사용하고 고정 채소를 대입하지 않는 방향입니다.
>
> **R3·R5에 확인하고 싶은 두 가지**
>
> 1. 가구의 브로콜리 도전은 유효하지만 오늘 가능한 메뉴에는 브로콜리 옵션이 없다면, 그 메뉴도 ‘이번 저녁은 도전 없이’로 보여 줄까요? C001에 시금치를 직접 지정한 실험은 메뉴 필터의 동작만 보여 줍니다. R5가 정책을 정하고 R3가 한 번의 후보 계산에 반영하면 R2도 같은 기준을 쓰겠습니다.
> 2. 성분표 미확인만 남은 메뉴의 채소를 후보로 보여 줄 때, 부모가 채소 설정까지 저장하고 해당 메뉴의 성분표는 A8에서 확인해도 될까요? R3·R5가 후보 표시와 저장 가능 범위를 정해 주시면 R6 저장 검증과 맞추겠습니다. 메뉴 승인 때는 기존 성분표 검사를 유지합니다.
>
> #194의 `d853d6c`에는 마지막 `no_option` 반환 뒤에 실행되지 않는 예전 반복문이 남아 있어 정리를 부탁드립니다.
>
> 도전 없는 A→B는 AWS에서 확인했습니다. 다음 서버 시연은 **부모 선택 저장 → A1에서 keep → 사진 건너뛰기 → B에서 confirm_taste → 아이별 기록과 재전송 시 중복 없음 확인** 순서로 제안합니다. 이 경로는 Flutter 화면 완성 전에 API로 먼저 확인할 수 있습니다.

### 2026-12-02T07:05:30Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7337762544)

> ### 도전 한입 시연 후보와 검색 정책 확인
>
> @nahongju1 홍주님, #194 답변 기준으로 기본 카탈로그에는 당근·브로콜리·시금치·애호박·파프리카 5종이 등록돼 있고, 연결된 메뉴가 모두 조리 검수 전이라 현재 기본 카탈로그에서 고를 수 있는 후보는 0개입니다. R4 화면을 연결하기 전에 시연 후보부터 정하면 좋겠어요.
>
> 1. **R3·R5 시연 데이터 확인.** 기존 #179 격리 시연 카탈로그의 C001과 도전 채소 브로콜리·당근을 첫 시연 범위로 제안합니다. 이 조합으로 부모 선택·저장 → A1 추천 → A9 승인 → B 맛봄 질문을 확인해도 될까요? 이 데이터를 쓰면 화면이나 발표에 합성 검수 시연 데이터로 표시하겠습니다. 실제 조리 검수 메뉴로 시연할 계획이면 메뉴 ID와 채소를 알려 주세요.
> 2. **R4·R5 검색 정책 결정.** 상단 검색과 하단 더 보기는 가구별 `challenge_options`를 사용하고, 부모가 선택을 확정하면 저장하는 흐름입니다. 목록 밖에서 검색한 채소는 **‘아직 준비 중’ 안내까지만 할지**, **‘추가 요청’도 접수할지** 정해 주세요. 추가 요청을 받는 경우에는 재료 등록과 메뉴 조리 검수를 마친 뒤 선택 가능해지는 흐름입니다. R4 화면에서 제외 이유를 표시하려면 필요한 문구도 같이 알려 주세요. ‘알레르기 제외’ 표시는 서버가 알레르기 사유를 확인해 줄 때 사용할 수 있습니다.
>
> [R3 구현 범위와 상세 답변](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/194#issuecomment-7337368725)

### 2026-12-02T07:27:35Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7338208235)

> ### 도전 한입 시연 범위
>
> @nahongju1 홍주님(R3), @swhy4322 동현님(R4), 아래 기준으로 시연 데이터와 화면을 맞춰 주세요.
>
> - **R3 · 시연 후보:** R5와 브로콜리·당근 중 하나를 골라 C001 닭고기 채소볶음의 해당 조합을 실제로 조리 검수하고, 검수 완료한 채소와 메뉴를 알려 주세요.
> - **R4 · 화면 표시:** 검수를 마치고 가구 조건을 통과한 시연 채소는 선택할 수 있게 표시해 주세요. 시연 화면의 나머지 채소는 검색이나 더 보기에서도 **‘준비 중’**으로 표시하고, 선택·확정 버튼은 비활성화해 주세요.
>
> 검수한 조합으로 부모의 도전 채소 선택·저장 → 그래프 A 저녁 추천·승인 → 그래프 B 맛봄 질문까지 확인합니다. 가구별 알레르기·필수 제외 조건과 성분표 확인은 기존 기준을 적용합니다.
>
> 다른 메뉴와 도전 채소의 추가 검수는 **운영 확대 과제**로 남깁니다. 운영 확대 때 R3·R5가 레시피 검토와 실제 조리 검수의 적용 범위, 추천 허용 기준을 정합니다.

### 2026-12-02T07:38:50Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7338434764)

> @nahongju1 홍주님, R2(박서현)입니다. [07:36 답변](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7338385775)과 [#194 답변 2번](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/194#issuecomment-7337368725) 기준 R2 의견이에요. 새 Tool은 브랜치 PR 전이라 **설명 기준**으로 봤어요. 기준 develop `1a45433`. 표시: **[확인]** 코드로 확인 / **[제안]** R2 제안 / **[확인 필요]** 답이 필요한 것.
>
> ### 1. 동의
> - **시연 데이터:** C001 + 브로콜리·당근, "합성 검수 시연 데이터" 표시로 진행할게요.
> - **①번 철회:** 도전 기간에는 도전 채소가 들어간 메뉴만 후보(`challenge_unavailable`) 유지에 동의해요. R2 A1은 그대로 두고, 그래서 후보가 0개면 기존 규칙대로 `no_candidate` 보류로 끝나요(동일 입력 재추천 없음).
>
> ### 2. 직접 추가(`check_custom_vegetable`) — 부모 확인만으로 `ok`는 반대 **[제안]**
> - 알레르기 정보가 없는 채소를 부모의 "가족 알레르기 없음" 한 번으로 통과시키면, "미매핑·미확인 원재료는 보류" 원칙과 맞지 않아요. 알레르기 '모름'은 승인 전 확인을 받는 것이지 매핑을 대신하지 않아요.
> - R5의 [#207 결정](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/207)(자유 입력 접수 → **검수 대기·자동 판정 미지원** → R3 검수 후 지원 목록 추가)과 같은 방식을 제안해요: 직접 추가는 **요청 접수(검수 대기)**까지만, 도전 채소로 선택·저장은 R3 매핑 검수 뒤에.
> - 실무적으로도 직접 추가한 채소는 메뉴가 없어서(`menu_ids: []`) 저장해도 매 저녁 후보 0개 → 보류가 돼요.
> - 이름에 알레르기·제외 단어가 있으면 `blocked`는 좋은 추가 방어라 유지해 주세요.
>
> ### 3. 102종 목록 — 보여 주기와 고를 수 있기를 나눠 주세요 **[제안]**
> - 검색·더 보기에 102종을 보여 주는 건 좋아요. 다만 **선택 가능**은 아래 둘을 모두 만족할 때만 제안해요.
>   1. 그 채소의 알레르기 코드가 **검수 완료**(추가분은 "R3 초안·검수 필요"라고 하셨으니 검수 전엔 선택 불가)
>   2. 가구 조건을 통과한 **`verified` 메뉴가 1개 이상**(`menu_ids`가 비지 않음)
> - 나머지는 "준비 중"으로 보이고 선택·확정 버튼 비활성(제 [07:27 시연 범위](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7338208235)와 같은 기준). 응답 항목에 `selectable`(또는 `reason: menu_pending | allergy_unreviewed`)을 주시면 R4가 그대로 쓸 수 있어요.
> - **[확인 필요]** 가족 알레르기가 '모름'(`allergy_status: unknown`)일 때 `challenge_vegetables`는 무엇을 반환하나요? `challenge_options`·`suggest_next_challenge`처럼 `allergy_unconfirmed`로 선택을 막는 게 맞다고 봐요.
>
> ### 4. "오늘은 도전 쉬기"(`skip_challenge_today`) 입력 위치 **[확인 + 확인 필요]**
> - **[확인]** R3 조건 처리에는 있어요(`backend/app/planning/conditions.py` 220행, `preferences.skip_challenge_today`면 도전 채소 없음). 그런데 그래프 A·Worker·API 어디에서도 `preferences`를 넣지 않아서 지금은 켤 방법이 없어요.
> - **[제안]** 그래프 A에 새 대기를 만들지 않고, **저녁 계획 시작 요청의 선택 값**(부모)으로 받아 R6가 `load_menu_context` 조건의 `preferences`에 넣는 방식을 제안해요. 대기를 늘리지 않고, 후보 Tool 1회 호출 규칙도 그대로예요. 도전 중 후보 0개로 보류된 날엔 앱이 "오늘은 도전 쉬고 다시 추천받기"로 새 계획을 시작하면 돼요.
> - @HJin-00 현진님, 시작 API에 이 값을 받는 것과 저장 API의 허용 기준(위 3번: `check_challenge_vegetable` 통과 + `verified` 메뉴 있음)을 같이 봐 주세요.
>
> ### 5. R5 결정 요청
> @ChoiJiHun39 지훈님, 메뉴가 없는 채소(`menu_ids: []`)를 도전 채소로 **저장 허용할지**만 정해 주세요. R2 제안은 레시피가 생길 때까지 "준비 중"(선택 불가)이에요. 저장을 허용하면 그 2주 동안 저녁 후보가 계속 0개(보류)가 돼요.
>
> R2 질문은 3번 확인 필요(알레르기 '모름'일 때 반환값)예요. PR 올라오면 그래프 A1 연결 쪽 테스트로 같이 확인할게요.

### 2026-12-02T07:53:03Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7338729020)

> @ChoiJiHun39 지훈님, @nahongju1 홍주님, R2(박서현)입니다. [07:48 PM 결정](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7338624040) 확인했어요. "메뉴 없는 채소는 준비 중, 선택·저장 불가"와 당일 쉬기를 새 계획 시작 때 선택하는 방식 모두 R2 의견과 같아요. 기준 develop `e6ab3a3`.
>
> ### 1. R5 · 기획서 수정본을 develop PR로 올려 주세요 **[확인 + 요청]**
> - **[확인]** `codex/r5-challenge-policy-125`(`1fa2131`)와 그 전 `codex/r5-school-meal-result`(12-01, 26·27쪽 급식 결과) 둘 다 **develop에 들어가지 않았고 PR도 없어요.** 지금 develop의 기획서 PDF는 두 수정 전 판이에요.
> - 두 브랜치가 같은 파일(기획서 PDF, `docs/planning-review/README.md`, 04 서비스설계, 05 평가기준)을 고쳐서 따로 올리면 충돌해요. 새 PDF에 26·27쪽은 보존하셨다고 했는데, 급식 브랜치의 Markdown 변경(04·05·README)까지 들어갔는지는 확인되지 않았어요.
> - **요청:** 급식 브랜치 내용을 도전 브랜치에 합쳐 **develop 대상 PR 1개**로 올리거나, 급식 → 도전 순서로 PR 2개를 올려 주세요. 기획서가 팀 최우선 기준이라 develop에 들어가야 다른 문서·코드가 같은 판을 근거로 삼을 수 있어요.
> - `docs/contracts/state.md`의 "#125 도전 채소 정책 연결" 절은 R2 계약 문서라서 **리뷰어로 R2를 지정**해 주세요. 내용(필드·저장 구조·멱등성은 R2·R3·R6 합의 후 명세)은 지금 읽어 봐도 맞아요.
>
> ### 2. R3 · #218 문구를 "PM 결정 확정"으로 바꿔 주세요 **[확인 + 요청]**
> - **[확인]** #218 코드는 이미 PM 결정대로예요(`menu_pending`이면 `selectable: false`, `check_challenge_vegetable`은 `not_ready`).
> - 그런데 `docs/contracts/planning_tools.md`와 PR 본문에는 아직 "R5 결정 대기(지금은 막음)"로 남아 있어요. "**#125 PM 결정(2026-12-02)으로 확정**: 메뉴 없는 채소는 준비 중, 선택·저장 불가"로 바꿔 주세요. 코드 변경은 필요 없어요.
> - `2476c4c`(페이지 값 bool 거절, 안전 평가에 도전 채소 노출 지표 추가)도 확인했어요. 동작 변경은 bool 거절뿐이라 R2 승인은 그대로예요.
>
> ### 3. 남은 R2·R6 합의 **[확인 필요]**
> - 당일 쉬기 요청 필드: 저녁 계획 시작 요청의 선택 값(예: `skip_challenge_today`, 부모만) → R6가 `load_menu_context` 조건의 `preferences`에 넣기. 같은 날짜에 쉬기 값만 다른 시작 요청이 오면 기존 멱등성 규칙대로 **새 키·새 작업**으로 받는지 @HJin-00 현진님과 정할게요.

### 2026-12-02T09:11:14Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7340508042)

> ### #218 도전 채소 시연 응답 예시 요청
>
> @nahongju1 홍주님(R3), 기존 #179 합성 시연 카탈로그(C001)와 시연 가구 조건으로 #218 Tool을 실행해 아래 세 가지의 실제 JSON 응답을 이 이슈에 공유해 주세요.
>
> 1. **선택 가능:** 브로콜리나 당근을 조회했을 때 목록의 selectable, menu_ids와 저장 직전 검사 결과(ok).
> 2. **준비 중:** 재료 사전에는 있지만 시연 카탈로그에 연결된 검수 메뉴가 없는 채소를 조회했을 때 목록의 selectable: false, reason: menu_pending과 저장 직전 검사 결과(not_ready).
> 3. **검수 대기:** 사전에 없는 채소 이름을 입력했을 때 check_custom_vegetable의 pending_review 응답. 화면에서는 검수 대기로 표시하고 도전 채소 선택·확정은 비활성화하는 경우입니다.
>
> 사용한 카탈로그와 가구 조건도 짧게 적어 주세요. @swhy4322 동현님(R4)은 화면 표시·버튼 상태를, @HJin-00 현진님(R6)은 조회 응답·저장 직전 재검사를 맞추는 데 이 예시를 참고해 주세요. 이번 확인은 합성 시연 데이터로 진행하고, 실제 조리 검수는 일정이 잡히면 이어서 진행합니다.

### 2026-12-03T00:28:07Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7363225166)

> ### R2 리뷰 · 도전 채소 시연 응답과 당일 쉬기 계약
>
> @nahongju1 홍주님, #218 실행 예시 3개 확인했어요. #179 합성 C001과 시연 가구 조건이 명시돼 있고, 세 응답 모두 현재 계약과 맞습니다.
>
> - **당근·브로콜리:** 목록에서는 항목의 selectable: true로 선택을 엽니다. 저장 API는 부모가 확정할 때 최신 조건으로 다시 검사해 status: ok인 경우에 저장합니다.
> - **시금치:** 검색 응답이 status: ok여도 항목은 selectable: false, reason: menu_pending입니다. 화면은 ‘준비 중’으로 표시하고 선택·확정을 비활성화합니다. 저장 검사도 not_ready입니다.
> - **고수:** pending_review는 검수 대기 상태입니다. 화면에서도 검수 대기로 표시하고 도전 채소 확정은 비활성화합니다. 요청 원문·상태 저장은 별도 연동 범위입니다.
>
> @swhy4322 동현님(R4)은 목록 전체의 status와 항목별 selectable을 구분해 위 표시를 적용해 주세요. 더 보기는 응답의 next_offset을 사용하면 됩니다. 예시로 사용한 C001은 합성 검수 자료로 표시합니다.
>
> ### R6 확인 요청 · 오늘은 도전 쉬기
>
> @HJin-00 현진님, 저녁 계획 시작 요청(POST /v1/households/{hid}/dinner-plans)에 선택적 boolean skip_challenge_today를 받는 안입니다. 부모가 true를 보낸 작업에만 적용해 주세요.
>
> - 값 생략과 false는 같은 기본 요청으로 처리하고, 기존 요청 키가 계속 재시도될 수 있도록 기본 요청의 지문은 기존과 맞춥니다. 동일 키·동일 입력은 기존 작업을 반환하고, 같은 키에서 쉬기 값만 바꾸면 409 IDEMPOTENCY_CONFLICT입니다. 같은 날짜에 쉬기로 새 계획을 시작하려면 새 키를 씁니다.
> - R6가 작업 요청 값을 보관하고, Worker의 A1·A9 컨텍스트 조회 모두에서 해당 작업의 preferences.skip_challenge_today를 전달하는 안입니다. 가구의 2주 채소·시작일·이력은 보존합니다.
> - R2는 쉬기 작업에서 도전 없이 후보를 한 번 계산하고, A9 승인 결과의 challenge_vegetable이 null이라 B 맛봄 질문이 생기지 않는 경로를 확인하겠습니다. 기존 도전으로 후보가 0개라면 보류하고, 부모가 쉬기를 명시한 새 시작 요청을 받습니다.
>
> 요청 필드명, 부모 권한 확인, 기본값의 요청 지문 처리와 A1·A9 전달 위치가 위 방향으로 맞는지 확인 부탁드립니다.
>
> [R3 시연 응답 예시](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7363121815)

### 2026-12-03T00:39:36Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7363442090)

> @HJin-00 현진님, R2도 권한 기준에 동의합니다. skip_challenge_today: true는 해당 가구의 부모만 허용하고, 일반 구성원이 true를 보내면 403 FORBIDDEN으로 처리해 주세요. 생략·false는 일반 저녁 계획으로 처리하므로 활성 구성원도 시작할 수 있습니다. 기본 요청의 기존 지문을 보존하고, 같은 키에서 쉬기 값만 변경하면 409, 쉬기로 새 계획을 시작할 때는 새 키를 쓰는 것도 동의합니다.
>
> A1·A9 연결에서는 Worker가 load_menu_context 최상위에 작업별 preferences.skip_challenge_today를 넘겨 주면, R2가 그래프 A의 공통 조건 처리에서 conditions.preferences에 반영하겠습니다. 쉬기 작업은 저장된 도전 채소를 추천 조건에 적용하지 않고 후보를 한 번 계산합니다. 가구의 2주 채소·시작일·이력은 보존합니다.
>
> R2는 회귀 테스트에서 쉬기 작업의 A1 후보 계산이 한 번만 이뤄지고, A9에서 조건을 다시 읽어도 승인 결과의 challenge_vegetable이 null이며, 그래프 B가 맛봄 질문을 생략하는지 확인하겠습니다. 후보 0개로 보류된 기존 계획은 부모가 쉬기를 선택해 새 계획을 시작하는 흐름으로 유지합니다.

### 2026-12-03T02:10:47Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7365172746)

> ### R2 의견 · 레시피 확대와 그래프 A 연결
>
> @ChoiJiHun39 지훈님, @nahongju1 홍주님, R5가 제안한 **제공할 메뉴별 데이터 검수 + 대표 메뉴 실제 조리 확인** 방향에 동의합니다. 팀이 검수 결과를 기록하고, 부모는 본인 가구의 실제 제품 표시를 확인하는 역할을 맡습니다.
>
> 1. **추천 자격과 검수 상태.** 데이터 검수 완료와 실제 조리 확인을 구분합니다. PM이 데이터 검수 메뉴의 추천 범위를 확정하면 R3의 최초 후보(A2~A3), 대체 후보(A7), 재검사·최종 승인(A8·A9)이 같은 허용 기준과 메뉴 버전을 사용해야 합니다. 아이 몫 분량·시간에 추정값이 있으면 화면에서 확인할 수 있게 표시합니다.
> 2. **후보 화면.** 그래프 A는 후보 Tool 1회, 최대 3개, 0개면 보류를 유지하는 쪽입니다. 데이터 검수 전 메뉴를 추가로 노출하는 안은 이번 추천 범위에서 제외하자는 의견입니다. 재료 매핑과 알레르기 근거가 부족한 메뉴는 팀 검수 순서로 돌립니다.
> 3. **도전 채소와 재료 제외.** 도전 채소를 선택·저장할 수 있는 기준은 PM이 확정할 때까지 #125의 검수 메뉴 조건을 따릅니다. 알레르기·제외 재료를 빼고 제공하는 변형은 재료 목록과 관련 조리 단계까지 함께 검토한 별도 레시피 버전으로 관리하자는 의견입니다. 추천과 A8·A9 재검사는 그 변형 버전의 재료와 최신 가구 조건을 기준으로 적용합니다.
>
> R5가 결정해 주실 항목은 **데이터 검수 메뉴를 일반 저녁 추천과 도전 채소 연결에 각각 허용할 범위**입니다. 확정되면 R2가 그래프 A 계약과 회귀 검증 범위를 맞추겠습니다.
>
> [R5 제안](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7364355038) · [R3 검토](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7364853649)

### 2026-12-03T02:34:37Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7365619901)

> ### R2 확인 · #239 메뉴 검수 정책 개정
>
> @ChoiJiHun39 지훈님, #239 리뷰를 올렸어요. **R2는 승인**이에요. PM 결정과 R2 의견이 그대로 반영됐고, 그래프 A·B의 현재 구조와 충돌하지 않아요.
> - 같은 메뉴 ID·버전이 후보(A2~A3)부터 A8·A9까지 이어지고, 변형은 별도 ID·버전이라 원본과 섞이지 않아요.
> - 변형에서 도전 채소가 빠지면 B 맛봄 질문이 없어요.
>
> 계약 단계에서 **PM 결정이 필요한 2가지**가 있어요.
> 1. **확인한 메뉴가 0개인 새 가구:** 저녁 추천이 `no_candidate` 보류가 되는데, 지금 안내("같은 조건으로 다시 추천하지 않아요")와 맞지 않아요. 별도 보류 사유 + 사전 확인 화면 안내로 할지, 첫 사용에서 사전 확인을 먼저 거치게 할지 정해 주세요.
> 2. **A9 대기 중 조건 변경으로 가족별 확인이 "재확인 필요"가 된 경우:** R2 제안은 확인 유효성은 후보 단계에서만 요구하고, A9는 최신 조건 재검사 + 부모 승인으로 판단하는 거예요(실제 함유 위반은 항상 차단).
>
> R2 제안 1건도 있어요. 가족별 사전 확인은 AI 판단이 없으니, 그래프 대기가 아니라 **R6 API + R3 검사 Tool**로 두자는 거예요(#143과 같은 기준). 그러면 그래프 A는 `load_menu_context`로 받은 허용 집합을 쓰기만 해요.
>
> 일정상 12/14·12/22(예정)는 현재 `verified` 필터와 #179 합성 시연 카탈로그로 진행하고, 이 정책은 "목표 정책·구현 예정"으로 표시하자는 의견도 남겼어요. 자세한 내용은 [#239 R2 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/239)를 봐 주세요.

### 2026-12-03T02:48:35Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7365883866)

> ### #239 후속 · 그래프 A 입력과 승인 계약 초안
>
> @nahongju1 홍주님(R3), @HJin-00 현진님(R6), #239 PM 결정에 맞춰 아래 세 가지 접점부터 합의 부탁드립니다.
>
> 1. **A1 입력과 첫 사용 분기.** R6 일반 API에서 가족별 사전 확인을 저장하고, Worker의 load_menu_context에서 현재 가구 조건과 유효한 (menu_id, version) 목록을 전달하는 안입니다. 팀 검수 메뉴 자체가 0개인 경우에는 준비 중, 유효한 가족 확인이 0개인 경우에는 사전 확인 안내, 확인 메뉴를 최신 조건으로 걸러 0개인 경우에는 기존 no_candidate로 구분합니다. 사전 확인 API는 그래프 작업을 만들지 않습니다. API 오류 코드와 컨텍스트 필드명은 함께 확정하면 됩니다.
> 2. **최초 후보와 A7 대안.** 일반 추천과 대체 후보에 같은 메뉴 ID·버전 허용 기준을 적용합니다. 최초 후보 계산은 1회, 최대 3개입니다. 변형 레시피는 검수된 별도 ID·버전을 A8·A9까지 유지합니다. R3는 검수 자격과 최신 버전 판정, R6는 최신 가족별 확인 목록의 조회 기준을 확인해 주세요.
> 3. **A9와 최종 저장.** 승인 대기 중 조건 변경으로 이전 확인이 무효화되면 최신 가구 조건으로 검사한 뒤, 현재 메뉴·버전과 변경 내용을 보여 주고 부모에게 명시 재확인을 받습니다. 재확인과 최종 승인의 근거는 각각 기록합니다. R6와 최종 저장 트랜잭션에서 재확인 때 사용한 메뉴·조건 버전이 여전히 유효한지 검사하는 방법을 정하고 싶습니다. 저장 직전 다시 바뀌면 재검사·재확인하며, 실제 알레르기 위반이나 미해결 성분은 승인하지 않습니다.
>
> **R2 회귀 범위:** 첫 사용 분기 3종, 최초/대체 후보의 미확인·이전 버전 제외, 변형 ID·버전 유지, A9 변경 고지·재확인, 재확인 뒤 조건 재변경, 승인·아이별 B 작업 중복 방지, 도전 채소 없는 승인에서 B 맛봄 질문 생략을 확인하겠습니다.
>
> [R5의 #239 결정](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/239#issuecomment-7365791589)

### 2026-12-03T07:26:14Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7370995247)

> ### R2 확인 · AWS 후보 호출 기록과 Flutter 실연동
>
> 기존 AWS 격리 실행 기록에서 C001 추천과 A→B까지는 확인했습니다. 다만 작업 ID별 `rank_menus` 호출 횟수는 기록에 없었습니다. 현재 `develop`에서 #235 일반 도전·당일 쉬기 회귀 테스트 7개를 다시 실행해 통과했고, AWS 실측 항목은 확인 전으로 남겨 둡니다.
>
> - @HJin-00 현진님, 기존 격리 환경에서 최초 조회의 `rank_menus` 호출 횟수를 작업 ID와 연결해 확인할 수 있는 로그나 트레이스가 있으면 공유 부탁드립니다. 기본 로그에 없다면 그 점만 알려 주세요. 기존 AWS 검증 결과와 별도로 기록하겠습니다.
> - @swhy4322 동현님, [#213에 전달한 일반 도전·당일 쉬기 시나리오](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/213#issuecomment-7366043088)를 실연동으로 확인하려고 합니다. `GET/PUT /challenge` 설정 연결이 준비되면 앱 브랜치 또는 PR을 알려 주세요. 같은 격리 가구에서 설정 저장 → A 승인 → 아이별 B 맛봄을 함께 검증하겠습니다.

### 2026-12-03T07:36:29Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7371202798)

> @HJin-00 현진님, 기존 AWS 기록에 호출 횟수가 없다는 답변 확인했습니다. 다음 격리 실행에서 최초 조회의 `rank_menus` 호출 수가 나오면 작업 ID와 결과 링크를 공유 부탁드립니다.
>
> @swhy4322 동현님, [#213 도전 채소 설정 시나리오](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/213#issuecomment-7366043088)를 이어서 확인하려고 합니다. Flutter의 `GET/PUT /challenge` 연결이 준비되면 브랜치나 PR을 알려 주세요. R2가 격리 가구에서 도전 채소 저장 → 저녁 승인 → 아이별 맛봄 질문까지 검증하겠습니다.

### 2026-12-05T05:34:14Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7432723243)

> ### R2 확인 · 격리 서버 A→B 재실행 기록표 (최신 develop 기준)
>
> @HJin-00 현진님, 다음 AWS 격리 실행에서 쓸 기대 결과와 기록 칸을 정리했어요. 마지막 AWS PASS(`dfcfe3d`)는 그 뒤 #244·#245(Vision), #249(점수 정렬), #258(급식 출처), #260~#262(메뉴 목록), #272(단골)가 들어오기 전 기준이라, 같은 가구로 한 번 더 확인하려고 해요. **실행은 R6, 기대값 제시와 결과 검증·기록은 R2**로 이해하고 있어요. 다르면 알려 주세요.
>
> 기록에는 작업 ID·HTTP 상태·호출 수·결과 코드만 남기고, 추천 조건·알레르기·사진 내용·키는 넣지 않아요. 합성 검수 시연 데이터(C001)와 Mock 성분표를 쓴 경우 그렇게 표시해 주세요.
>
> **실행 정보**
> | 항목 | 값 |
> | --- | --- |
> | 실행 커밋 / 이미지 | |
> | 실행일·실행자 | |
> | 시연 가구 · 아이 수 | |
> | 냉장고 Vision 설정 | 꺼짐 / 켜짐(키 파일·문구 버전 설정) ← 둘 중 하나 표시 |
> | 도전 설정 주입 | #238 CLI, 채소: |
>
> ### 경로 1 · 일반 도전 (서버만 사용)
> | 단계 | 기대 결과 (develop `f0364af`) | 작업 ID / 버전 | HTTP | 실제 결과 | 통과 |
> | --- | --- | --- | --- | --- | --- |
> | 저녁 계획 시작 | `202`, `queued` → `needs_input` · `choose_menu`, 후보 C001, `challenge_status.status = keep` | | | | |
> | 최초 조회 `rank_menus` 호출 수 | **1회** (R6 임시 계측) | | – | | |
> | C001 선택 | `submit_fridge_image` | | | | |
> | 재료 사진 제출 | Vision **꺼짐**: 재촬영 없이 바로 최종 `confirm_ingredients`(`final: true`, `reason: vision_unavailable`). Vision **켜짐**: 인식 결과에 따라 재촬영·질문(합산 최대 2회 + 최종 묶음 1회) | | | | |
> | 재료 확인 응답 | `resolve_ingredients` (Mock 성분표, 화면의 `product_id`·`label_hash` 그대로) | | | | |
> | 성분 확인 → 승인 대기 | `approve_plan` | | | | |
> | 부모 승인 | 접수 `202` → `done`/`approved`, `challenge_vegetable` = 주입한 채소 | | | | |
> | 계획 1건 + 아이별 B1 | 계획 `plan_id` 1건, 아이 수만큼 B1 `confirm_meal` 작업 | 아이별: | | | |
> | B 식후 응답(아이 A) | `ate: true` → 사진 건너뛰기 → **`confirm_taste` 표시** → `tasted_knowingly` → `done`/`approved`, 기록 `confirmed` | | | | |
> | B 응답(아이 B, 다른 답) | 아이 A와 독립 저장, 같은 계획 참조 | | | | |
> | 같은 응답 재전송 | 기록 중복 0건(revision 증가 없음) | | | | |
>
> ### 경로 2 · 오늘은 도전 쉬기 (같은 가구)
> | 단계 | 기대 결과 | 작업 ID / 버전 | HTTP | 실제 결과 | 통과 |
> | --- | --- | --- | --- | --- | --- |
> | 쉬기 계획 시작 (**새 요청 키**, `skip_challenge_today: true`, 부모 계정) | `202`, `choose_menu`, `challenge_status.status = skipped` | | | | |
> | 같은 키에서 쉬기 값만 변경 | `409 IDEMPOTENCY_CONFLICT` | | | | |
> | 구성원 계정으로 `skip_challenge_today: true` | `403 FORBIDDEN` | | | | |
> | 최초 조회 `rank_menus` 호출 수 | **1회** | | – | | |
> | 승인 | `done`/`approved`, **`challenge_vegetable: null`** | | | | |
> | 아이별 B | **`confirm_taste` 질문 없음**, `tasted_knowingly: null`로 기록 | | | | |
> | 설정 재조회 `GET /challenge` | 채소·시작일·버전 **그대로**(저장 설정 보존) | | | | |
>
> ### 경로 3 · 예외·복구 (이 실행에서 가능하면)
> | 항목 | 기대 결과 | 작업 ID | 실제 결과 | 통과 |
> | --- | --- | --- | --- | --- |
> | 오래된 대기 버전으로 응답 | `409 VERSION_CONFLICT` | | | |
> | 기한 지난 B 응답 | `409 DEADLINE_PASSED` | | | |
> | 권한 없는 승인(구성원) | `403` | | | |
> | 대기 중 Worker 재기동 | 같은 작업 ID·버전 유지, 응답 한 번만 전진 | | | |
>
> ### 경로 4 · Flutter 연동 (#267 병합 뒤)
> 위 경로 1·2를 앱에서 같은 가구로 다시 진행하고, 앱 화면 결과와 서버 작업 ID를 대조해요. 어긋나면 어느 단계부터인지(앱↔API↔Redis↔Worker↔Storage) 한 줄로 적어요.
>
> **실패 경계 기록 (실패한 단계가 있을 때만)**
> | 단계 | 앱 ↔ API | API ↔ Redis | Redis ↔ Worker | Worker ↔ DB·Storage·Vision | 비고 (`X-Request-ID`) |
> | --- | --- | --- | --- | --- | --- |
>
> **R2가 판정에 쓰는 기준**
> - 위 기대값과 다르면, 먼저 **의도한 변경인지**(#244·#245의 Vision 장애 처리, #249 정렬, #258 급식 출처) 확인하고 그다음에 오류로 분류해요.
> - `rank_menus` 호출 수가 1이 아니면 중단된 노드가 다시 실행됐는지(`recovery_point`)부터 봐요.
> - 통과/실패 요약은 이 기록표를 R2가 #125 본문 체크리스트에 옮겨요.
>
> **일정 질문:** 이 실행을 12/14 제출(예정) 전 언제 할 수 있을까요? 아직 R6의 임시 계측이 붙은 실행 결과가 #125에 없어서, 날짜를 정해 두면 R2가 그에 맞춰 준비할게요.

### 2026-12-05T05:40:56Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7432805390)

> @ChoiJiHun39 지훈님, #125 통합 시연 범위를 확인 부탁드려요.
>
> - **필수 시연:** 저녁 추천·부모 승인(A) → 아이별 식후 기록과 맛봄 확인(B). 일반 도전과 당일 쉬기를 확인합니다.
> - **추가 시연 제안:** 급식 등록(C)은 #269 병합 후 Flutter에서 사진 등록 → 식단표 칸 확인 → 저장 결과 조회까지 검증되면 시연에 포함합니다.
>
> A→B를 필수로 두고, 그래프 C는 앱 검증이 끝나면 추가하는 범위로 잡아도 될까요?

### 2026-12-07T00:35:21Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7468077052)

> ### R2 대조 · 12/7 AWS 격리 A→B
>
> @HJin-00 현진님, [실행 결과](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7467892370)를 [R2 기록표](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7432723243)와 대조했어요. **서버 필수 경로 두 가지는 통과로 판정합니다.** R6가 공유한 기록을 기준으로 봤고, R2가 서버에서 직접 실행하지는 않았어요.
>
> | 항목 | 일반 도전 | 당일 쉬기 | AWS 판정 |
> | --- | --- | --- | --- |
> | 최초 `rank_menus` | 1회 | 1회 | 통과 |
> | 승인 → 계획 1건 → 아이별 B 2건 | 확인 | 확인 | 통과 |
> | 아이별 독립 기록 | 확인 | 확인 | 통과 |
> | 맛봄 | 응답 저장 | 질문 생략 | 통과 |
> | 쉬기 후 도전 설정 유지 | – | AWS 기록에 없음 | 확인 필요(로컬 통과) |
> | 같은 응답 재전송 시 기록 불변 | AWS 기록에 없음 | AWS 기록에 없음 | 확인 필요(로컬 통과) |
> | 쉬기 값 변경 `409`, 구성원 쉬기 `403` | – | AWS 기록에 없음 | 확인 필요(로컬 통과) |
>
> 합성 C001·Mock 성분표·Vision 꺼짐, 실행본 `5ade781` 기준이에요.
>
> **다음 우선순위**
> 1. **Flutter A→B 실연동(필수):** #267이 병합됐어요(`04c18c3`). @HJin-00 현진님은 앱이 접속할 격리 API와 시연 가구를 언제 열 수 있는지, @swhy4322 동현님은 시연 앱을 언제 실행할 수 있는지 알려 주세요. 두 분 일정에 맞춰 R2가 앱 결과와 서버 작업을 대조할게요.
> 2. **AWS 확인 필요 3건:** 이번 실행 출력에 결과가 남아 있으면 공유해 주세요. 없으면 1번 실행 때 함께 확인해요.
> 3. **급식 등록(C, 추가 시연):** @swhy4322 동현님, #269의 R6 수정 요청 두 가지를 반영해 주시면 이어서 확인할게요.

### 2026-12-07T03:19:47Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7470680046)

> @HJin-00 현진님, @swhy4322 동현님, #125에 남은 **앱 식후 미응답 종료 검증** 일정을 맞추고 싶어요. 12/14 제출 전에 가능한 날짜를 한두 개씩 이 댓글에 알려 주실 수 있을까요?
>
> - **R6 현진님:** AWS 격리 환경과 시연 가구를 열 수 있는 날짜와 B1과 B2·B5에서 기한이 지나는 테스트 작업을 준비할 수 있는지 알려 주세요.
> - **R4 동현님:** 앱 실행이 가능한 날짜를 알려 주세요. 검증 때 앱에서 B1은 ‘미확인’, B2·B5는 ‘이미 저장된 식사’로 표시되는지 확인 부탁드려요.
>
> 저는 작업 ID별 화면과 서버 결과를 체크리스트의 기대값과 대조해 #125에 남길게요.
>
> **추가 확인:** 같은 격리 환경을 여는 날에 [#124의 A4a 대체 상품 승인 → 아이별 식후 기록](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/124#issuecomment-7475052226)도 이어서 실행할 수 있는지 알려 주세요. 이 경로는 #297 반영 Worker·DB 마이그레이션 025, 제휴 표시 동의가 있는 시연 가구와 #303 반영 앱이 필요합니다.

### 2026-12-07T08:15:14Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7475981444)

> @swhy4322 동현님, #269 병합 뒤 확인해 보니 홈 화면의 급식 카드는 실연동에서 저장된 급식을 불러오지 않습니다(`today_screen.dart` 205줄, 시연 모드에서만 값을 넣음). 급식을 저장해도 홈에는 "급식 정보 없음 · 급식 연동 준비 중이에요"가 나옵니다. 급식 화면의 월별 조회는 정상 연결돼 있습니다. 12/14 제출(예정) 전에 홈에도 연결할 수 있을까요? 어렵다면 시연에서는 급식 화면으로 확인하겠습니다.

### 2026-12-07T08:17:52Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7476039828)

> @HJin-00 현진님, 앱은 제 PC의 Android 에뮬레이터로 확인할 수 있습니다. 지금 열어 주실 수 있으면 격리 API 주소와 시연 가구 접속 방법을 알려 주세요. 카카오 네이티브 앱 키는 GitHub 말고 비공개로 부탁드립니다. B1·B2·B5 기한 종료를 먼저 보고, 가능하면 #124의 대체 상품 → 식후 기록도 이어서 확인하겠습니다.
>
> **12/8 접속 확인:** 카카오 네이티브 앱 키는 비공개로 받았고, 제 PC의 Android 에뮬레이터에서 #125 시연용 앱을 실행해 둔 상태입니다. 기존 원잇 SSH 키로 제 계정이 격리 Agent에 접속할 수 있는지 확인 부탁드려요. 가능하면 MobaXterm에서 사용할 Agent 주소·SSH 사용자명·경유 서버 설정을 비공개로 공유해 주실 수 있을까요? 제 계정에 Agent 접속 권한이 없다면, 제 PC의 앱에서 격리 API를 사용할 수 있는 팀원용 접속 방법을 알려 주세요.

### 2026-12-11T07:25:58Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7613295803)

> **12/11 격리 앱 회귀 확인 (R2)**
>
> 환경: Android 에뮬레이터 → AWS 격리 API·Worker `4836002`(Demo Tool 팩토리), 기기 날짜 12/15로 변경해 실행(서버 시각은 실제 12/11). 12/8 확인 항목의 회귀 확인이며 체크 상태는 바꾸지 않습니다.
>
> | 항목 | 기대 | 실제 | 판정 |
> | --- | --- | --- | --- |
> | A4a | Mock 대체 상품 1개 → 승인 → 아이별 식후 작업 2건, 장보기 0건 | "시연용 두부 채소 도시락"·시연용 제휴 상품(Mock) 배지 → 성분 재확인 → 승인. 홈에 sunny·달이 식후 카드 2개, 재료 확인 없음 | 통과 |
> | B1 | 미응답 `expired`, 앱 미확인, 집계 제외 | 12/10 sunny 달력 "확인하지 못한 끼니예요", 식단 분석 "미확인 1끼" 제외 | 통과 |
> | B2 | 기한 경과 후 식사 확인 유지·맛봄 미확인 | 12/11 sunny 달력 "식사 확인 · 맛봄 미확인", 도장 0/8, 식단 분석 확인된 저녁 1끼 | 통과 |
> | B5 | 맛봄 질문 미응답 만료 | 별도 만료 작업에서 확인 예정(#328에 요청) | 미확인 |
>
> - A4a 전제: 이 가구의 `partner_display` 동의를 서버에서 켠 뒤 확인했습니다. 앱에서 켜는 화면은 #387.
> - 서버 결과(B1 `expired`, B2 `done/approved`·`deadline_passed=true`·`tasted_knowingly=null`): [#328 R6 확인](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/328#issuecomment-7612377613)
> - 화면 메모: A4a 승인 결과 화면에는 Mock 배지가 없고 승인 시각이 서버 기준(12/11)으로 표시됩니다.

### 2026-12-11T08:26:38Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7614580180)

> **12/11 격리 앱 확인: 냉장고 사진 재고 등록(#370)**
>
> 환경: 격리 `4836002`(API `ONEEAT_STOCK_SCAN=on`, Worker Vision 모델 설정, `ONEEAT_STOCK_RANKING` 꺼짐) + v1.1-beta 확인용 빌드(앱 스위치 `ONEEAT_STOCK_SCAN` 켬). 에뮬레이터 기기 날짜 12/16.
>
> | 단계 | 결과 |
> | --- | --- |
> | 사진 1장 | 공개 도메인 냉장고 사진 `docs/vision/f01-smoke/images/F01.jpg`(사람 없음)를 앨범에서 선택 → 통과 |
> | 재료 제안 | "사진에서 재료를 찾고 있어요" 후 결과 화면 표시(30초 이내). Vision이 "우유"·"버터"를 읽음 → 통과 |
> | 목록 재료 연결 | 두 이름 모두 "목록에 없는 이름"으로 표시. 바로 고를 수 있는 후보 0개, 비슷한 이름 제안도 0개 → **문제** |
> | 고른 재료만 저장 | 재료 직접 추가에서 "우유"만 골라 "고른 재료 1개 등록" → 우유만 저장, 버터는 저장 안 됨 → 통과 |
> | 목록 재조회 | 재고 화면을 나갔다 다시 열어도 우유 유지 → 통과 |
>
> **확인 필요**
> 1. 직접 추가 검색에서는 "우유"가 정확히 같은 이름으로 나오는데, 사진 결과는 연결되지 않았습니다. `backend/app/tools/stock_scan_names.py`는 정확히 같은 이름만 연결하고 비슷한 이름을 최대 3개 제안하는데, 제안도 0개였습니다. 사진 결과 연결에 쓰는 재료 사전과 직접 추가 검색의 재료 목록이 다른 것으로 추정합니다(가설). 이대로면 사진 결과가 모두 직접 검색으로 넘어갑니다.
> 2. 직접 추가 검색 결과에 "마늘다진것 2g 리코타치즈:우유"처럼 정리되지 않은 이름이 섞여 나옵니다.
> 3. 재고 항목에 "5일 전 확인"이 표시됩니다. 기기 날짜를 12/16으로 옮긴 영향으로 보이며, 실제 날짜에서 다시 확인하겠습니다.
>
> 다음 저녁 추천 순서 반영(`ONEEAT_STOCK_RANKING`)은 기존 결정대로 제출 이후 따로 검증합니다.

### 2026-12-11T08:40:32Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7614937972)

> **12/11 격리 앱 확인: B5 맛봄 미응답 만료**
>
> 환경: 격리 `4836002` + v1.1-beta 확인용 빌드, 에뮬레이터 기기 날짜 12/16. 저녁은 닭고기 채소볶음 — 어른 매콤 / 아이 간장(C001, 도전 채소 당근). R6가 sunny의 맛봄 기한을 12/11 17:35:23 KST로 줄였습니다(#328).
>
> | 단계 | 결과 |
> | --- | --- |
> | 맛봄 질문에서 멈춤 | sunny: 먹었어요 → 접시 사진 건너뛰기 → "sunny가 당근을 알고 스스로 맛봤나요?"에서 응답 안 함 |
> | 기한 경과 후 기록 | 도전 달력 12/16: "식사 확인 · 맛봄 미확인" → 통과 |
> | 늦은 "맛봤어요" | 토스트 "다른 곳에서 먼저 바뀌었어요. 최신 상태를 불러왔어요."(`VERSION_CONFLICT`, `409`) → 카드가 "기록했어요 · 기한이 지나 먹은 것까지만 기록했어요(맛봄은 미확인)"로 갱신 → 통과 |
> | 도장 | sunny 도장판 0/8 유지(잘못된 도장 없음) → 통과 |
> | 다른 아이 | 달이 카드 "먹었나요?" 그대로 → 통과 |
>
> **확인 필요**
> 1. 앱이 받은 오류 코드는 `VERSION_CONFLICT`입니다. `docs/08_API명세.md`는 기한이 지난 재개에 `DEADLINE_PASSED`를 쓴다고 적고 있습니다(둘 다 `409`). HTTP 응답은 직접 보지 못했고 앱 문구로 판단했습니다.
> 2. 만료 뒤 다시 로그인했을 때 오늘 화면 카드가 처음에는 맛봄 질문을 그대로 보여 줬고, 버튼을 누른 뒤에야 최신 상태로 바뀌었습니다.
> 3. 만료 뒤에도 "기록 고치기"(내일 낮 12시까지)가 열려 있습니다. 맛봄을 이 경로로 다시 고칠 수 있는지 정책 확인이 필요합니다.
> 4. 기다리는 동안 "로그인이 만료됐어요"가 떠서 다시 로그인했습니다. 기기 날짜 변경 영향으로 봅니다.

### 2026-12-14T02:10:55Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7685276778)

> 현진님, 사진 경로와 직접 검색의 재료 사전 차이 확인했습니다. 제출용 A0는 끄고 사전 보완은 #329에서 추적하는 것으로 체크리스트에 반영했습니다.

### 2026-12-15T01:11:17Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7719611638)

> @HJin-00 현진님, R2 박서현입니다. 12/15 운영 앱에서 **A5→A6(냉장고 사진 → 재료 판단)** 을 확인했습니다. 앱 화면 기준으로는 통과입니다.
>
> **환경**
> - 앱: main `c466015`(#402 병합, #399·#404 포함) 운영 API 빌드. `ONEEAT_MENU_MORE_LIVE`·`ONEEAT_RECIPE_SEARCH` 켬, `ONEEAT_STOCK_SCAN` 끔
> - Android 에뮬레이터, 서현 계정으로 로그인. 이 계정에 새 가족을 만들었습니다(아이 별칭 '테스트아이' 만 7세, 기관 없음, 알레르기 '없어요').
> - 운영 서버가 오전에 응답하지 않던 시간이 있어(22·80·443 연결 불가), 다시 켜진 뒤 진행했습니다.
>
> **결과 (12/15 10:08~10:10 KST)**
> 1. 저녁 추천: 후보 2개가 '확인 필요 후보'로 구분되어 표시됐습니다. 12/14 `b603614`에서 기록된 '후보 0개 → 보류'와 달리 A4 선택까지 진행됐습니다.
> 2. A4: 1번 '새우 두부 계란찜' 선택 → 재료 확인 화면(필요 재료 7개)
> 3. A5: '냉장고 사진으로 확인하기' → 앨범에서 합성 사진 1장 업로드. 직접 만든 그림이며 연두부·계란·무염버터·생크림·시금치만 넣고 **칵테일새우는 일부러 뺐습니다.**
> 4. A6: 약 10초 안에 결과 표시
>
> | 재료 | 앱 표시 |
> | --- | --- |
> | 연두부·달걀·생크림·무염버터·시금치 | 사진에서 확인했어요 · 있어요 |
> | 칵테일새우 | 확인 필요 · 사진에서 찾지 못했어요 |
> | 설탕(기본 양념) | 사진 대상 아님, '모두 있어요'로 별도 확인 |
>
> - 확인된 재료 5/7, 하단 버튼은 '확인이 필요한 재료가 남았어요'로 다음 단계가 막혀 있습니다.
> - 새우 '없어요' 응답과 최종 승인은 하지 않았습니다(#400 전까지 최종 승인 보류).
>
> **요청**
> 앱 화면만으로는 이 판단이 A6 모델(`gpt-6.2-sol`) 호출로 처리됐는지 구분할 수 없습니다. 10:08~10:10 KST 사이 이 업로드 건의 A6 호출 기록(모델·성공 여부)을 운영 로그에서 확인해 주실 수 있을까요?

### 2026-12-15T01:16:49Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7719724522)

> R2 박서현입니다. 12/15 운영 앱에서 **홈 '오늘 점심'** 을 확인했습니다. 승인 전 확인은 통과했고, 승인 후 확인은 최종 승인 보류(#400)로 이번에 하지 못했습니다.
>
> **환경:** main `c466015` 운영 API 빌드, 위 A5→A6 확인과 같은 테스트 가족(테스트아이, 만 7세). 10:14~10:20 KST.
>
> | 단계 | 결과 |
> | --- | --- |
> | 학교 연결 전 홈 | '오늘 점심 급식' 카드 표시 · "급식 정보 없음 · 눌러서 급식을 연결해 주세요" |
> | 급식 출처 연결 | 카드 → 급식 출처 '초등학교' → 서울초당초등학교 검색·선택 |
> | 급식 저장 | NEIS 12월 급식 가져오기 → 확인 화면 → 17끼 저장 |
> | 승인 전 홈 카드 | 저녁 재료 확인 '진행 중' 상태에서 테스트아이의 12/15 점심 표시: 보리밥 · 순두부찌개 · 허니버터연근칩 · 임연수오븐구이 · 배추김치 · 우유(급식) · 적포도(크림슨) |
> | 카드 누름 | 급식 탭이 열리고 같은 아이(테스트아이)·같은 날짜('12월 15일 화요일 · 오늘')의 메뉴와 알레르기 번호가 표시됨 |
>
> - 보리밥·적포도는 '알레르기 번호 미확인'으로 표시됩니다. NEIS 원본에 번호가 없는 메뉴로 보고 앱 오류로 판정하지 않았습니다.
> - **남은 확인:** 저녁 승인 후 홈 카드. 운영에서는 #400 구현 전까지 최종 승인을 하지 않으므로, 격리 서버에서 확인할지 #400 이후로 미룰지 R5 판단이 필요합니다.

### 2026-12-15T01:34:32Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7720078265)

> @HJin-00 현진님, R2 박서현입니다. 지훈님 요청(위 댓글, 승인 후 '오늘 점심' 격리 확인)을 진행하려고 격리 서버에 접속해 봤는데, 10:02 KST쯤 재부팅된 뒤 격리 API(8126)가 올라오지 않았습니다. 지금 열린 포트는 SSH(22)뿐입니다.
>
> 격리 환경을 다시 켜 주실 수 있을까요? 켜지면 `c466015` 격리 빌드로 저녁 승인 후 홈 '오늘 점심' 유지와 급식 탭 연결을 확인하고 결과를 이 이슈에 남기겠습니다.

### 2026-12-15T03:03:01Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7721835590)

> @ChoiJiHun39 지훈님, R2 박서현입니다. 요청하신 **승인 후 '오늘 점심'을 격리 서버에서 확인했고, 식후 기록까지 통과**했습니다. @HJin-00 현진님, 격리 복구와 운영 로그 확인 감사합니다.
>
> **환경**
> - 앱: main `c466015` 격리 API 디버그 빌드(SSH 터널 → 격리 Agent 8126), `ONEEAT_MENU_MORE_LIVE`·`ONEEAT_RECIPE_SEARCH` 켬, Android 에뮬레이터
> - 서버: 격리 API·Worker `c466015` 이미지(현진님 11:31 복구), C001 합성 메뉴·Mock 성분표
> - 격리 가족(sunny·달이)에는 12/15·12/16 저녁이 12/11 시험 때 이미 승인돼 있어서, **기기 날짜를 12/17로 옮겨 새로 승인**했습니다. 확인 후 기기 날짜는 되돌렸습니다.
>
> **결과 (11:46~11:52 KST)**
>
> | 단계 | 결과 |
> | --- | --- |
> | 승인 전 | 12/17 홈에 '오늘 점심'(sunny) 표시 |
> | 추천 → 승인 | C001 '닭고기 채소볶음'('확인 필요 후보', '오늘 점심 반영') → 재료 9/9 → A8 Mock 성분표 3개 → 부모 승인(서버 시각 11:49) |
> | 승인 후 홈 | '오늘 점심' 유지. 카드 → sunny·달이 각각 같은 아이·같은 날짜(12/17 오늘) 급식 탭 열림(학교가 달라도 각자 학교로 열림) |
> | 식후 기록 sunny | 먹었어요 → 접시 사진 건너뛰기 → 당근 맛봤어요 → '도전 달력에 도장을 찍었어요', 도장판 1/8, 달력 12/17 '한 입 맛봤어요' |
> | 식후 기록 달이 | 안 먹었어요 → '괜찮아요. 다음에 또 기회가 있어요', 달력 12/17 '저녁을 먹지 않은 날' |
>
> - 12/11에 승인된 12/15 저녁 상태에서도 두 아이 점심 카드·급식 탭 연결이 같게 동작했습니다.
> - **관찰(확인 필요):** 도전 달력 상단에 "가족 조건이 바뀌어 당근을 넣은 메뉴를 고를 수 없어요" 안내가 보였는데, 같은 날 당근 메뉴가 추천·승인됐습니다. 안내가 이전 상태로 남은 것인지 확인이 필요해 보입니다.
>
> **운영 사진 건 정정:** 현진님 로그대로 10:09 KST 업로드는 **Vision 판독 성공(`gpt-6-luna`, 약 7.4초)** 으로 기록합니다. A6 감독(`gpt-6.2-sol`) 호출은 없었고 AI 판단은 0회였습니다. 앞서 제가 'A6 판단'으로 쓴 표현은 본문에서 바로잡았습니다. 11:26 KST 흐린 사진(재촬영 요청 표시) 건은 로그 확인 범위 밖입니다.

### 2026-12-15T03:09:07Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7721954913)

> R2 박서현입니다. 위 격리 확인에 이어 **'기록 고치기'와 '안 맛봤어요'** 경로도 확인했습니다(같은 `c466015` 격리 앱·C001, 기기 날짜 12/17, 12:06~12:08 KST). 모두 통과입니다.
>
> | 단계 | 결과 |
> | --- | --- |
> | 기록 고치기 | sunny의 12/17 기록(맛봤어요)에서 '기록 고치기' → 질문을 처음('sunny가 저녁을 먹었나요?')부터 다시 받음. 다시 답하기 전 도장은 1/8 유지 |
> | 안 맛봤어요 | 먹었어요 → 접시 사진 건너뛰기 → '안 맛봤어요' → "먹은 것만 기록했어요. 다음에 또 한 입 도전해 봐요." |
> | 도장·달력 반영 | 도장판 1/8 → **0/8**, 달력 12/17 '한 입 맛봤어요' → **'이날은 맛보지 않았어요'** |
>
> - 참고: 답을 누른 직후 카드가 위로 밀려 버튼 위치가 바뀌는 순간이 있어, 바로 이어 누르면 다른 곳을 누를 수 있었습니다. 결과에는 영향이 없었습니다.
> - 확인 후 기기 날짜는 되돌렸습니다.

### 2026-12-15T05:25:43Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7724609363)

> @HJin-00 현진님, 운영 앱을 다시 설치한 뒤 아침 작업이 이어지는지 확인했습니다. 서버 기록 확인을 부탁드립니다.
>
> **환경**
> - 운영 앱 main `c466015` 디버그 빌드(`ONEEAT_MENU_MORE_LIVE=true`), Android 에뮬레이터
> - 격리 앱에서 운영 앱으로 바꿔 설치하면서 앱 데이터를 지우고 다시 로그인했습니다. 가족은 아침과 같은 '테스트아이'입니다.
>
> **결과**
> - 홈과 '오늘 저녁' 탭에는 진행 중인 저녁 작업을 이어서 하라는 표시가 없었습니다.
> - '오늘 저녁 추천 받기'를 누르면 아침 작업이 이어지지 않고 새 후보 화면이 열렸습니다(**14:14** KST쯤). 후보는 새우 두부 계란찜, 청국장 두부 검은깨 냉스프 2개이고, 둘 다 '확인 필요 후보'입니다. 제목이 'TOP 3'인 것은 #411과 같은 장면입니다.
> - 메뉴는 고르지 않았습니다.
>
> **확인 부탁**
> 1. 아침 두 번째 작업(청국장 두부 검은깨 냉스프, 11:26 KST쯤 흐린 사진을 올리고 재촬영 대기)은 지금 서버에서 어떤 상태인가요? 만료됐는지, 아직 대기 중인데 앱이 보여 주지 않는지 궁금합니다.
> 2. 방금 누른 '오늘 저녁 추천 받기'로 새 작업이 생겼는지, AI 호출이 있었는지도 확인 부탁드립니다.
>
> 대기 중인데 앱에서 다시 들어갈 길이 없다면, 베타에서 부모가 앱을 다시 열었을 때도 같은 일이 생길 수 있어 기록해 둡니다.

### 2026-12-15T05:52:53Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7725129953)

> @HJin-00 현진님, 서버 기록 확인 감사합니다.
>
> - 후보 3개 맞습니다. 화면을 내려 보니 세 번째 '호박 고구마 스프'가 스크롤 아래에 있었습니다. 앱 표시 문제는 아닙니다.
> - 두 대기 작업은 시험 데이터라 그대로 두셔도 됩니다.
> - 앱 데이터를 지우거나 다시 설치하면 진행 중인 저녁 작업이 이어지지 않는 점은 베타 관찰 항목으로 기록해 두겠습니다. 홈 '이어 하기'(R4)와 대기 작업 만료 규칙(R6, #102) 제안에 찬성합니다. 같은 날짜에 새 작업을 만들 때 기존 대기 작업을 어떻게 다룰지는 그래프 쪽(R2)과도 맞춰야 하니, 정할 때 불러 주세요.

### 2026-12-15T06:01:56Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7725309924)

> @HJin-00 현진님, 운영 추천에 냉장고 재고가 반영되는지 여쭙니다.
>
> **배경**
> - 테스트아이 가족 추천 후보가 10:07(사진 올리기 전)과 14:14 모두 같았습니다(새우 두부 계란찜, 청국장 두부 검은깨 냉스프 / 14:14에는 호박 고구마 스프 추가).
> - 코드상 추천 순서에 재고를 쓰는 경로는 `tools_factory.py`의 `load_ranking_stock` → `menu_choice.py`이고, `ONEEAT_STOCK_RANKING=on`일 때만 켜집니다. 켜져도 부모가 24시간 안에 확인한(`origin: parent`, `recent`) 재고만 쓰고, 후보는 그대로 두고 순서만 바꾸는 것(`stock_mode: bonus`)으로 읽었습니다.
>
> **확인 부탁**
> 1. 운영 API·Worker에 `ONEEAT_STOCK_RANKING`이 켜져 있나요?
> 2. 저녁 재료 확인에서 사진으로 확인한 재료나 부모가 '있어요/없어요'로 답한 재료가 '냉장고' 재고(`read_stock`이 읽는 곳)에도 저장되나요? 저장된다면 오전 작업의 확인 결과가 14:14 추천 순서에 쓰였는지도 궁금합니다.
>
> 베타 참가자가 "냉장고 사진을 올렸는데 추천이 그대로"라고 느낄 수 있어, 현재 동작을 기록표에 정확히 적어 두려 합니다.

### 2026-12-15T06:16:29Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7725646966)

> @ChoiJiHun39 지훈님, 냉장고 재고를 추천에 반영하는 운영 스위치를 베타에 넣을지 결정 부탁드립니다.
>
> **상황**
> - 현진님께 말로 확인하니, 지금 추천에 냉장고 재고가 반영되지 않는 것은 운영 스위치 `ONEEAT_STOCK_RANKING`이 꺼져 있어서이고, 켜면 반영된다고 하셨습니다(바로 위 질문 1번 관련).
> - 코드상 켜도 **후보 메뉴는 그대로이고 순서만** 바뀝니다(#351 `bonus`). 부모가 24시간 안에 '있어요/없어요'로 확인한 재고만 쓰므로, 참가자가 냉장고 재료를 확인해 두지 않으면 결과는 지금과 같습니다.
> - 오늘 팀 테스트는 이 스위치를 끈 상태로만 확인했고, 켠 상태는 아무도 보지 않았습니다.
>
> **선택지**
> - (가) 12/16 베타는 지금처럼 끈 채 진행하고, 베타 이후 격리에서 켜서 확인
> - (나) 오늘 격리에서 켜서 순서가 바뀌는지 확인한 뒤, 베타에 켤지 결정
>
> R2 의견은 (나)입니다. 냉장고 재고가 추천 순서에 반영되는 것을 베타에서 보면 좋겠고, 켜도 후보는 그대로이고 순서만 바뀌어 위험이 크지 않다고 봅니다. 다만 오늘 켠 상태를 확인한 사람이 없으니 격리에서 먼저 확인하고, 저녁 재료 확인 결과가 '냉장고' 재고로도 저장되는지(위 질문 2번)도 함께 보겠습니다. (나)로 정하시면 격리 확인은 R2가 같이 하겠습니다. @HJin-00 현진님 참고 부탁드립니다.

### 2026-12-15T06:28:58Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7725947224)

> @HJin-00 현진님, 격리에서 `ONEEAT_STOCK_RANKING`을 켜 주신 뒤 확인한 결과입니다(지훈님 (나) 결정 관련). 화면만으로는 판정이 어려워 서버 기록 확인을 부탁드립니다.
>
> **환경:** 앱 main `c466015` 격리 API 디버그 빌드(SSH 터널), Android 에뮬레이터, 격리 sunny·달이 가족(당근 도전 중). 12/15~12/17은 승인된 저녁이 있어 기기 날짜를 옮겨 진행했고, 끝난 뒤 실제 날짜로 되돌렸습니다.
>
> **결과**
>
> | 시점 | 재고 | 추천 |
> | --- | --- | --- |
> | 기기 12/18(금) | 우유 1개(7일 전 확인, 24시간 기준 밖) | C001 닭고기 채소볶음 1개 |
> | 기기 12/19(토) | 같음 | C001 1개 |
> | 가상 재고 등록(15:2x KST) | '냉장고 > 재고 관리'에서 양파·당근·애호박·브로콜리·닭다리살 '있어요' (모두 C001 재료) | — |
> | 기기 12/20(일), **15:27:59 KST 추천 요청** | 위 5개 + 우유 | C001 1개 (화면 변화 없음) |
>
> - 이 가족은 당근 도전과 가족 조건 때문에 합성 메뉴 10개 중 후보가 처음부터 1개라, **'같은 후보의 순서가 바뀌는지'는 확인할 수 없었습니다.**
> - 앱(`c466015`)은 `stock`·`stock_ready`를 화면에 표시하지 않아, 스위치 동작 여부를 화면으로는 알 수 없습니다.
> - 지훈님 질문 2번(저녁 재료 확인 결과가 냉장고 재고에 저장되는지): 코드상 저장되지 않습니다. 재고는 '냉장고' 탭(`stock_screen.dart`)과 사진 재고(`stock_scan.dart`)의 `PUT /stock/{재료}`로만 저장되고, 저녁 재료 확인의 답은 그 작업 안에만 남습니다. 오늘 격리 재고 목록에도 직접 등록한 것만 있었습니다.
>
> **확인 부탁**
> 1. 12/20 15:27:59 KST에 시작된 격리 작업의 `pending_payload`에서 C001 후보에 `stock`(have 5개)과 `stock_ready: true`가 붙어 있는지 봐 주실 수 있을까요? 붙어 있으면 스위치가 동작한 것으로 보겠습니다.
> 2. 순서 변화까지 보려면 후보가 2개 이상 나오는 조건이 필요합니다. 당근 도전이 없는 격리 가족을 쓰는 방법 등 어떤 조건이 좋을지 알려 주시면 이어서 확인하겠습니다.
>
> 가상 재고 5개와 대기 작업(12/18·12/19·12/20)은 격리 시험 데이터라 그대로 두었습니다.

### 2026-12-15T06:32:13Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7726014287)

> @ChoiJiHun39 지훈님, @HJin-00 현진님, 운영 스위치를 켤지 정하시기 전에 짚어 둘 점이 있어 남깁니다.
>
> **`ONEEAT_STOCK_RANKING`을 켜도 '냉장고 재료로 만들 수 있는 메뉴 추천'은 되지 않습니다.** (main `c466015` 코드 기준)
> - 지금 방식(`stock_mode: bonus`, #351)은 가족 조건으로 먼저 정해진 후보 **안에서 순서만** 바꿉니다. 재고가 후보를 새로 넣거나 빼지 않습니다.
> - 재고는 부모가 24시간 안에 '있어요/없어요'로 확인한 것만 씁니다. 그보다 오래된 재고는 '모름'으로 보고 쓰지 않습니다.
> - 위 격리 시험에서 재고를 우유(7일 전)만 두었을 때와 닭고기 채소볶음 재료 5개를 넣었을 때 모두 같은 후보 1개(C001)가 나온 것도 이 때문입니다. 후보가 1~2개인 가족은 재고를 넣어도 화면이 그대로입니다.
> - 코드에는 '재고가 모두 있는 메뉴만 후보로'(`ready_only`) 방식도 있지만, 지금은 비교 시험용입니다.
>
> **정해 주실 것 (지훈님)**
> - 베타에서 기대하는 동작이 '같은 후보의 순서 조정'(지금 `bonus`)인지, '냉장고 재료로 만들 수 있는 메뉴 위주 추천'인지 정해 주시면 좋겠습니다. 후자라면 스위치를 켜는 것만으로는 안 되고 `ready_only` 같은 방식 변경이 필요합니다.
> - 참가자 안내도 이에 맞춰야 합니다. 예: "냉장고에 등록한 재료가 있으면 추천 순서에 반영돼요(최근 하루 안에 확인한 재료만)"
>
> **R2 다음 확인**
> - 순서가 실제로 바뀌는지는 **후보가 2개 이상 나오는 조건**에서 비교해야 합니다. 격리에서 당근 도전이 없는 가족(또는 도전을 끈 상태)으로 같은 날짜 조건에서 재고 전·후를 비교하겠습니다. 현진님, 격리에서 쓰기 좋은 가족·조건이 있으면 알려 주세요.

### 2026-12-15T06:36:29Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7726102093)

> @HJin-00 현진님, 재고 순서 비교를 이어 가려다 막혀서 여쭙니다.
>
> **막힌 점: 격리 sunny·달이 가족은 후보가 항상 1개(C001)입니다**
> - 기기 12/18·12/19·12/20 추천 모두 C001 닭고기 채소볶음 1개였습니다.
> - 당근 도전 때문인 줄 알았는데, 도전 달력에는 "가족 조건이 바뀌어 당근을 넣은 메뉴를 고를 수 없어요. **오늘은 도전 없이 추천해요.**"가 떠 있어 도전은 이미 적용되지 않는 상태입니다.
> - '내 가족'에서는 보호자·sunny(만 6세)·달이(만 5세) 모두 '알레르기 없음'입니다.
> - 그래서 C002~C010이 왜 빠지는지 앱 화면으로는 알 수 없습니다.
>
> **확인 부탁**
> 1. 이 가족에서 C002~C010이 후보에서 빠지는 이유(가족 제외 재료, 조리 도구, 최근 먹은 메뉴, 검수 상태 등)를 서버 계산으로 봐 주실 수 있을까요?
> 2. 후보가 2개 이상 나오는 격리 가족·조건을 알려 주시면, 같은 조건에서 재고 전·후 순서를 비교하겠습니다.
>
> **함께 본 어긋남 (오전 관찰과 같은 문제)**
> - 도전 달력은 "당근을 넣은 메뉴를 고를 수 없어요"라고 하는데, 추천된 C001에는 당근이 들어 있고 홈 추천 카드에도 "도전 채소 당근을 넣을 수 있는 메뉴예요"가 표시됩니다. 두 화면의 판단 기준이 다른 것으로 보입니다. 원인 확인 뒤 필요하면 따로 이슈로 올리겠습니다.

### 2026-12-15T07:04:35Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7726694941)

> @ChoiJiHun39 지훈님, @HJin-00 현진님, 격리에 검수 메뉴를 넣어 주신 뒤 `ONEEAT_STOCK_RANKING` 켠 상태로 재고 전·후 순서를 비교했습니다. **재고에 맞춰 1위가 바뀌었습니다.** 다만 3번째 후보도 바뀌어 원인 확인을 부탁드립니다.
>
> **조건:** 앱 main `c466015` 격리 디버그 빌드, 같은 가족(sunny·달이, 알레르기 없음), 급식이 없는 주말 이틀(기기 12/26 토 → 12/27 일), 그 사이 승인 없음. 끝난 뒤 기기 날짜는 실제 날짜로 되돌렸습니다.
>
> | 순위 | 12/26 15:44:01 KST 요청 · 재고 A | 12/27 15:48:09 KST 요청 · 재고 B |
> | --- | --- | --- |
> | 1 | 닭고기 채소볶음 — 어른 매콤 / 아이 간장 | **알파벳 스프** (3위 → 1위) |
> | 2 | 찬밥이용닭죽 | 닭고기 채소볶음 (1위 → 2위) |
> | 3 | 알파벳 스프 | **새우살을 채운 두부 스프(미네스트로네)** (새로 들어옴) |
>
> - 재고 A: 양파·당근·애호박·브로콜리·닭다리살 '있어요'(닭고기 채소볶음 재료)
> - 재고 B: 양파·당근·셀러리·다진 마늘·닭육수·알파벳파스타 '있어요'(알파벳 스프 재료), 닭다리살·애호박·브로콜리 '없어요'
> - 우유(15일 전 확인)는 두 번 모두 24시간 기준 밖
> - 모든 후보는 '확인 필요 후보'로 표시됨. 12/26 첫 요청(15:42:52 KST)은 '연결이 원활하지 않아요'로 실패했고, 다시 눌러 15:44:01에 받았습니다(그 사이 한 번은 버튼을 빗나가 요청이 갔는지 불확실).
>
> **판단**
> - 재고가 순서에 반영된 것으로 보입니다(지훈님 질문 1번).
> - 그런데 `bonus` 방식이면 후보는 그대로이고 순서만 바뀌어야 하는데, 찬밥이용닭죽이 빠지고 새 메뉴가 들어왔습니다. 재고 B에서 닭다리살을 '없어요'로 둔 영향인지, 날짜가 바뀌어 다른 조건이 달라진 영향인지 화면만으로는 구분할 수 없습니다.
>
> **확인 부탁 (현진님)**
> 1. 두 작업의 `pending_payload`에서 후보별 `stock`·`stock_ready`와 순위 근거를 봐 주실 수 있을까요?
> 2. 찬밥이용닭죽이 12/27 후보에서 빠진 이유(재고 '없어요' 때문인지, 날짜 조건 때문인지)
>
> 질문 2번(저녁 재료 확인 결과가 냉장고 재고로 저장되는지)은 위 댓글대로 **저장되지 않습니다**(코드 확인, 오전 격리 저녁에서 확인한 재료 9개도 재고 목록에 없었음).
>
> 지훈님, 위 확인이 끝나면 베타용 운영 스위치 결정에 참고해 주세요. 켠다면 참가자 안내는 "최근 하루 안에 냉장고 탭에서 확인한 재료가 추천 순서에 반영돼요" 정도가 맞을 것 같습니다.
>
> 참고로 도전 달력과 홈 추천 카드의 도전 판단이 엇갈린 문제는 #418로 따로 올렸습니다.

### 2026-12-15T07:13:08Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7726879926)

> @ChoiJiHun39 지훈님, @HJin-00 현진님, 바로 위 비교에서 3번째 후보가 바뀐 원인을 가리려고 **같은 날짜(기기 12/27)에서 재고만 바꿔** 다시 비교했습니다. **날짜가 아니라 재고 때문이었습니다.**
>
> | 순위 | 재고 B · 12/27 15:48:09 KST | 재고 C · 12/27 16:11:16 KST |
> | --- | --- | --- |
> | 1 | 알파벳 스프 | **닭고기 채소볶음** |
> | 2 | 닭고기 채소볶음 | 알파벳 스프 |
> | 3 | 새우살을 채운 두부 스프(미네스트로네) | **찬밥이용닭죽** |
>
> - 재고 B와 C의 차이는 닭다리살·애호박·브로콜리 3개뿐입니다(B '없어요' → C '있어요'). 나머지 재고와 가족·날짜·승인 이력은 같습니다.
> - 같은 날짜에 새 작업을 만들려고 앱 데이터를 지우고 다시 로그인했습니다. 끝난 뒤 기기 날짜는 실제 날짜로 되돌렸습니다.
>
> **정리**
> - 재고가 추천 **순서**에 반영됩니다. '있어요'로 확인한 재료가 많은 메뉴가 위로 옵니다.
> - 검수 메뉴가 들어와 후보가 3개보다 많아지면서, 순서가 바뀌면 **화면의 TOP 3 구성도 바뀝니다.** 닭다리살을 '없어요'로 두면 닭다리살이 들어가는 찬밥이용닭죽이 TOP 3에서 빠졌고, '있어요'로 되돌리면 다시 들어왔습니다.
> - 그래서 참가자에게는 "냉장고에 있다고 한 재료의 메뉴가 위로 오고, 없다고 한 재료의 메뉴는 TOP 3에서 밀릴 수 있다"로 보일 것 같습니다.
>
> **확인 부탁 (현진님)**
> - 재고 B에서 찬밥이용닭죽이 4위 아래로 밀린 것인지, 후보에서 아예 빠진 것인지 `pending_payload`로 확인 부탁드립니다. 밀린 것이라면 `bonus` 설명(후보는 그대로, 순서만)과 맞습니다.
>
> 지훈님, 베타용 운영 스위치를 켠다면 안내는 "최근 하루 안에 냉장고 탭에서 '있어요/없어요'로 확인한 재료가 추천 순서에 반영돼요. '없어요'로 둔 재료가 들어간 메뉴는 뒤로 밀릴 수 있어요" 정도가 맞을 것 같습니다.

### 2026-12-15T07:43:38Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7727548211)

> 현진님, 순위 계산 확인 감사합니다. 안내 문구는 **“최근 하루 안에 냉장고 탭에서 ‘있어요’로 확인한 재료를 많이 쓰는 메뉴가 먼저 나와요. 상위 추천 메뉴가 바뀔 수 있어요.”**가 현재 동작과 맞겠습니다.
>
> 같은 가족·날짜에서 재고만 바꿔 앱의 TOP 3가 달라진 결과까지 본문 체크리스트에 반영했습니다. 지훈님, 12/16 베타에서 운영 추천 스위치를 켤지 결정 부탁드립니다. 켜는 경우에는 말씀하신 24시간 기준을 유지하는 것으로 이해했습니다.

### 2026-12-15T08:00:36Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7727927541)

> @ChoiJiHun39 지훈님, 결정 감사합니다. 베타 중 재고와 추천 변화에 대한 참가자 반응은 R2가 기록하겠습니다. 기록표에 아래 항목을 넣으려고 하는데, 빠진 것이 있으면 말씀해 주세요.
>
> | 항목 | 기록 방법 |
> | --- | --- |
> | 추천 요청 전 24시간 안에 냉장고 탭에서 재고를 확인했는지 | 참가자 답 + 재고 화면 캡처 |
> | TOP 3 메뉴와 고른 메뉴 | 화면 캡처 |
> | 고른 메뉴가 '있어요'로 둔 재료를 많이 쓰는지 | R2가 메뉴 재료와 대조 |
> | 안내 문구를 보고 순서 변화를 알아챘는지, 도움이 됐는지 | 참가자 한 줄 의견 |
> | 재고를 확인하지 않은 참가자의 추천 | 같은 방식으로 비교용 기록 |
>
> - 같은 참가자의 재고 전후 비교는 베타에서 따로 만들지 않습니다. 화면에서 본 그대로만 적겠습니다.
>
> @HJin-00 현진님, 운영 스위치를 켠 뒤 **테스트아이 가족**으로 확인하실 때 참고해 주세요. 이 가족에는 오늘(12/15) 날짜로 기다리는 저녁 작업이 3개 있습니다.
>
> | 작업 | 만든 시각(KST) | 멈춘 단계 |
> | --- | --- | --- |
> | `ab3c0c04` | 12/15 오전 | 대기 중(위 댓글의 이어 하기 안 된 작업) |
> | `b32c9e4c` | 14:14 | 대기 중 |
> | ID 미기록 | 16:31 | A8 성분 확인(#419 운영 재현, 새우 두부 계란찜) |
>
> - 새 추천이 이 대기 작업에 이어지는지, 새 작업으로 나오는지에 따라 확인 결과가 달라 보일 수 있습니다. 확인에는 대기 작업이 없는 테스트 가구를 쓰거나, 날짜를 12/16으로 해서 보시는 게 안전할 것 같습니다.
> - 16:31 작업은 #415 배포 후 같은 메뉴로 다시 확인할 때 비교용이라, 정리 여부는 현진님 판단에 맡기겠습니다.

### 2026-12-15T08:17:12Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7728315851)

> @ChoiJiHun39 지훈님, 정정 확인했습니다. 24시간 제한 해제에 맞춰 R2 쪽을 아래처럼 바꾸겠습니다.
>
> **참가자 안내 문구**
> - 현진님이 베타 빌드 포함 여부와 운영 스위치 값을 확인해 주시면, 안내를 **"냉장고 탭에서 '있어요'로 확인한 재료를 많이 쓰는 메뉴가 먼저 나와요."**로 바꾸겠습니다.
> - 해제가 베타에 들어가지 않으면 지금 문구("최근 하루 안에…")를 그대로 둡니다.
>
> **베타 기록 항목 (위 댓글 수정)**
>
> | 항목 | 기록 방법 |
> | --- | --- |
> | 추천 요청 전에 냉장고 탭에서 재고를 확인했는지, 마지막 확인이 언제였는지 | 참가자 답 + 재고 화면 캡처 |
> | TOP 3 메뉴와 고른 메뉴 | 화면 캡처 |
> | 고른 메뉴가 '있어요'로 둔 재료를 많이 쓰는지 | R2가 메뉴 재료와 대조 |
> | 안내 문구를 보고 순서 변화를 알아챘는지, 도움이 됐는지 | 참가자 한 줄 의견 |
> | 재고를 확인하지 않은 참가자의 추천 | 같은 방식으로 비교용 기록 |
> | **(추가)** 오래전에 '있어요'로 둔 재료가 실제로는 없었는지 | 저녁 재료 확인(A5)이 생략된 경우 참가자 답 |
>
> - 마지막 줄은 기간 해제로 A5 재료 확인이 생략될 때를 보려는 항목입니다. 휴대폰 영상·사진 방식에서는 꺼낸 재료가 재고에 늦게 반영될 수 있어서입니다(#420 리뷰).
>
> **배포 뒤 R2 확인**
> @HJin-00 현진님이 말씀하신 세 곳(냉장고 재고 화면, A5 재료 확인, 추천 정렬)은 배포 뒤 운영 앱에서도 같이 보겠습니다. 오래된 '있어요' 재고가 있는 가족으로 A5가 생략되는지, '없어요' 재고는 여전히 묻는지를 확인하겠습니다.

### 2026-12-16T04:45:18Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7759549438)

> @HJin-00 현진님, 재고 추천과 24시간 제한 해제는 #429 배포 때 켜고, 영상은 끈 상태로 둔다는 정정 확인했습니다. 운영에 적용된 값과 결과가 이 이슈에 올라오면 참가자 안내 문구를 갱신하겠습니다.
>
> 운영 앱에서는 같은 가구에서 후보가 두 개 이상 나오는 조건을 잡아 재고 확인 전후 순서를 비교하고, 오래전에 ‘있어요’로 둔 재료와 ‘없어요’로 둔 재료가 저녁 재료 확인에서 각각 어떻게 처리되는지 보겠습니다.

### 2026-12-17T03:00:16Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7793453825)

> R2 박서현입니다. 운영에서 재고 정렬과 A5를 확인했습니다(어른 2명, 알레르기 '없음').
>
> - 단호박·고구마 등록 뒤 호박 고구마 스프가 3위에서 1위로 올라왔습니다. 로컬에서 재고만 바꿔도 순서가 같습니다.
> - 재료 확인에서 두 재료가 '있어요'로 표시됐습니다.
> - 이미 나온 추천은 재고를 등록해도 바뀌지 않습니다. 재고를 먼저 등록해야 합니다.

### 2026-12-17T06:28:37Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7797357892)

> @ChoiJiHun39 지훈님, #418은 당시 격리 API와 Worker의 카탈로그가 달랐던 원인까지 확인했습니다. [현진님 확인 기록](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/418#issuecomment-7728400080)에 컨테이너 설정과 저녁 작업 결과가 있습니다.
>
> 카탈로그를 맞춘 뒤 같은 가족·같은 KST 날짜로 도전 달력과 홈 추천 화면을 다시 비교한 증빙은 확인되지 않았습니다. 취합표에는 **원인 확인 완료 / 환경을 맞춘 뒤 화면 재비교 미확인**으로 적어 주세요.

### 2026-12-18T07:41:31Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7833798025)

> **12/18 R2 정리 (#476 운영 릴리스 뒤)**
>
> 현진님 [#476 운영 검증](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/476#issuecomment-7833121093)을 반영해, 확인이 끝난 3개 항목을 본문에서 체크했습니다.
>
> - A5 재료 확인과 재고에 따른 추천 정렬: #462·#464·#471·#473·#475 병합, #476 배포. 재고 9/9 메뉴가 1위였고, 다음 날 전날 메뉴가 빠졌습니다.
> - 알레르기 '없음'·등록·'모름' 세 경로: 12/17 운영 확인([#419](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/419#issuecomment-7796544379)).
> - #449 릴리스 운영 확인: #476 검증으로 대체했습니다.
>
> **R2 추가 확인: 새 APK `oneeat-release-476-f88b8ba`, Android 에뮬레이터, 운영 서버, 기존 시험 가족**
>
> - [x] 덮어 설치: 기존 로그인이 유지되고 새 코치마크(1/6)가 표시됩니다(#463).
> - [x] 저녁 추천: 후보 3개. 등록 재고가 없으면 재고 요약이 나오지 않습니다(정상).
> - [x] **#458 맛봄 → 도전 달력:** 도전 채소 브로콜리가 들어간 메뉴를 승인했습니다. 식후 기록에서 먹었어요 → 사진 건너뛰기 → "브로콜리를 알고 스스로 맛봤나요?" → 맛봤어요 순으로 답하자, 도장판이 1/8이 되고 접시 달력 12/18 칸이 '한 입 맛봤어요'로 바뀌었습니다.
> - [x] **어제 메뉴(#473·#475·#474):** 기기 날짜를 12/19로 바꾸고 다시 추천받자, 전날 승인하고 먹은 메뉴가 TOP 3에서 빠졌습니다. 다만 이 메뉴가 최근 메뉴가 된 영향과 토요일 급식 정보가 바뀐 영향을 따로 가려내지는 못했습니다. 현진님 검증과 같은 결과입니다.
> - [ ] 재고 순서·재고 요약 카드(#462·#471), 땅콩+브로콜리 제외 재료(#444): 에뮬레이터에서 명령으로 한글을 입력할 수 없어 아직 확인하지 못했습니다. 직접 입력해서 이어서 확인하겠습니다.
> - [ ] 온보딩 '나중에'(#463): 새 사용자로 확인해야 해서 남았습니다.
>
> **남은 항목**
>
> | 항목 | 담당 |
> |---|---|
> | 19종이 아닌 제외 재료: 땅콩+브로콜리 가족으로 운영 확인(#444) | R2 |
> | 재고 요약 카드 실제 화면(#471) | R2 |
> | 검수 메뉴 표시(12/17에는 추천 0개라 미확인) | R6 |
> | 영상 개수 반영·재료 바꾸기(#445, 달걀판·중복 교체) | R6 |
> | 실제 휴대폰 음성 명령·카카오 로그인·공유 수신 | R6 |

### 2026-12-18T07:57:09Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7834205529)

> **12/18 R2 추가 확인 (앞 댓글 후속)**
>
> 앞 댓글에서 남겨 둔 R2 항목 두 개를 마저 확인했습니다. 같은 새 APK `oneeat-release-476-f88b8ba`, Android 에뮬레이터, 운영 서버로 확인했습니다. 한글은 Gboard 한국어 자판으로 입력했습니다.
>
> - [x] **재고 순서·재고 요약 카드(#462·#471):** 기존 시험 가족의 냉장고에 두부·전분·흑임자를 '있어요'로 등록하고, 기기 날짜를 12/20으로 바꿔 새로 추천받았습니다.
>
>   | 순위 | 메뉴 | 카드 표시 |
>   |---|---|---|
>   | 1 | 바나나를 감싼 일본식 달걀말이 | 냉장고 재료 2/4 · 확인 안 한 재료 2개 |
>   | 2 | 불고기 소스를 곁들인 두부구이 | 냉장고 재료 3/7 · 확인 안 한 재료 4개 |
>   | 3 | 새우 두부 계란찜 | 냉장고 재료 2/7 · 확인 안 한 재료 5개 |
>
>   보유율이 높은 순서(50% → 43% → 29%)로 나왔습니다. 재고 등록 전 3위였던 두부구이는 2위로 올라왔고, 재고가 맞지 않는 메뉴는 빠졌습니다.
> - [x] **19종이 아닌 제외 재료(#444):** 새 합성 계정으로 가족을 만들었습니다. 보호자는 알레르기 없음, 아이는 땅콩(19종 중 하나)과 브로콜리(직접 입력)입니다. 저녁 추천이 보류 없이 후보 3개로 나왔습니다(새우 두부 계란찜, 청국장 두부 검은깨 냉스프, 호박 고구마 스프). 카탈로그 재료와 맞춰 보니 땅콩·브로콜리가 든 메뉴는 없었습니다. 세 후보 모두 '확인 필요 후보'로 표시됐는데, 땅콩 알레르기 때문에 제품 표시를 확인해야 해서 나오는 것으로 정상입니다.
> - [ ] **온보딩 '나중에'(#463):** 새 계정 가입 흐름(약관 → 아이 등록 → 준비 완료 → 코치마크)은 확인했습니다. 아이 등록을 미루는 버튼은 확인하지 못했습니다.
>
> **확인이 필요한 관찰: 달걀 재고 자동 등록**
>
> 기존 시험 가족에서 오늘 새우 두부 계란찜을 승인한 뒤 냉장고 화면을 열자, 직접 등록한 적 없는 **달걀**이 '오늘 확인'으로 들어 있었습니다. 12/15 확인 때는 저녁 재료 확인 결과가 냉장고에 저장되지 않았습니다. 게다가 이 메뉴에서 '있어요'로 확인한 다른 재료 7개는 냉장고에 없어서, 원인을 모르겠습니다. @HJin-00 현진님, 서버에서 이 가족의 달걀 재고가 어디서 기록됐는지 봐 주실 수 있을까요?
>
> **남은 항목 갱신**
>
> | 항목 | 담당 | 상태 |
> |---|---|---|
> | 19종이 아닌 제외 재료(#444) | R2 | 완료 |
> | 재고 요약 카드 실제 화면(#471) | R2 | 완료 |
> | 온보딩 '나중에'(#463) | R2 | 미확인 |
> | 검수 메뉴 표시 | R6 | 남음 |
> | 영상 개수 반영·재료 바꾸기(#445) | R6 | 남음 |
> | 실제 휴대폰 음성 명령·카카오 로그인·공유 수신 | R6 | 남음 |

### 2026-12-18T08:36:28Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7835145603)

> @HJin-00 현진님, 운영 기록 확인 감사합니다. 정정합니다.
>
> 07:41~07:42(UTC)는 R2가 에뮬레이터에서 한글 입력을 시험하려고 냉장고 → 재고 추가로 들어가던 시각입니다. 이때 '직접 추가하기' 대신 **'사진 찍어 추가'를 잘못 눌러** 에뮬레이터 가상 카메라 장면이 찍혔고, 다음 터치가 '저장'에 들어간 것으로 보입니다. 그래서 앞 댓글의 "달걀 재고 자동 등록"은 **앱 버그가 아니라 R2 조작 실수**입니다. 저녁 재료 확인 결과가 냉장고에 저장되지 않는 동작도 12/15 확인과 같습니다.
>
> - 그 결과 이 시험 가족의 재고에 달걀·시금치가 들어갔습니다. 시험 가족이라 그대로 두겠습니다.
> - 앞 댓글의 재고 순서 결과(1위 달걀말이 2/4)에도 이 달걀이 함께 계산됐습니다. 그래도 순서는 보유율대로 나와서 확인 결과는 그대로 유효합니다.
> - "체크한 재료 N개 저장"처럼 개수를 보여 주자는 제안에 동의합니다. 실제로 R2도 미리 체크된 재료가 저장되는 걸 놓쳤습니다.

### 2026-12-19T01:06:11Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7858027759)

> **#477 처음 설정 흐름 — 새 계정 실기기 확인 (R2)**
>
> - 빌드: `app-release.apk`(12/18 18:09 KST 빌드, #479 릴리스로 보임). 에뮬레이터에서 앱 데이터를 지우고 처음 실행 상태로 확인했습니다.
> - 계정: 이번 확인용으로 새로 만든 합성 계정
>
> | 단계 | 결과 |
> |---|---|
> | 첫 화면 | 로그인 화면이 먼저 나옴(그 앞에 권한 안내 없음) ✅ |
> | 환영해요 | '다른 계정으로 로그인'이 펼치지 않아도 보임 ✅ |
> | 약관 | 3단계 표시, 전체 동의·민감정보 동의 후 다음 단계로 넘어감 ✅ |
> | 보호자 | 나이 칸 없음. '알레르기 없어요'로 등록됨. '이전 단계'로 돌아가도 입력 유지 ✅ |
> | 아이 | 만 6세 선택. 갑각류 분류 칩 → '새우'를 고르면 "고른 재료 1개"로 표시 ✅ |
> | 완료 → 권한 안내 | "준비가 끝났어요!" 다음, 홈에 들어가기 전에 권한 안내가 나옴(필수 없음, 카메라·사진·마이크는 선택) ✅ |
> | 코치마크 1/5 | "…마지막 확정은 부모님이 해요." 문장 있음 ✅ |
> | 코치마크 3/5 | '나중에 고를게요' → "도전 채소는 도전 달력 탭에서 언제든 고를 수 있어요" 토스트가 뜨고 4/5로 넘어감 ✅ |
> | 코치마크 5/5 | "아이별로 이번 주 식품군 균형을 보여 드려요. 급식과 확인된 저녁, 기록된 끼니 기준이에요." ✅ |
> | 종료 | 오늘 저녁 탭으로 돌아옴 ✅ |
> | 내 가족 | 보호자는 알레르기 없음, 아이는 만 6세·새우 알레르기로 저장됨 ✅ |
>
> **확인하지 않은 것**
> - 코치마크 4/5 문구
> - 알레르기 직접 입력(칩 선택만 확인)
> - 새 계정으로 추천 받기. 운영 서버에 대기 작업이 생기지 않도록 누르지 않았습니다. 알레르기 제외 추천은 #444 확인(땅콩·브로콜리 계정)으로 대신합니다.
>
> 이번 확인으로 운영 서버에 남은 데이터는 합성 계정의 가족·아이 등록뿐입니다.

<a id="discussion-126"></a>
## #126 feat: R2 그래프 B2·B5 기한 초과 시 ate: true로 기록하고 done(approved)으로 종료

### 2026-11-30T06:27:39Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/126#issuecomment-7270671647)

> @HJin-00 @nahongju1 현진님·홍주님, 리뷰 감사합니다. 반영했어요(8f4e844). 최신 develop(#127~#139)도 병합했고, 로컬 테스트 543개(2개 건너뜀)·ruff 통과입니다.
>
> **R6 답 반영**
> - **트랜잭션 순서:** 말씀하신 MySQL 구현(한 연결·한 트랜잭션에서 조건부 UPDATE → 1행일 때만 `save_meal_record` → 커밋, 저장은 그 연결을 쓰는 클로저)에 동의해요. state.md 5절 "R2 구현(#122)"에 그대로 적었어요.
> - **기한 검사 주체:** "호출자가 아니라 원장 UPDATE가 `deadline_at <= :now`(UTC)를 검사한다"를 state.md 5절과 `close_on_deadline` docstring에 남겼어요.
>
> **확인 부탁에 대한 R2 결정: 정상 B6 경로 사진 정리는 그래프가 부릅니다**
> - `MealRecordTools.finalize_plate_image(image_id)`를 추가했어요(원본 삭제, 달력용 자르기만 보관, 멱등). 그래프가 `save_meal_record` 뒤에 **B3를 통과한 사진**에만 불러요. 거부된 사진은 B3에서 이미 지워져 `image_id`가 비어 있어서 부르지 않아요.
> - 실패하면 기록은 그대로 `done(approved)`이고 로그만 남겨요(R6 정리 작업이 재시도).
> - 기한 경로도 같은 Tool을 `cleanup_plate_image` 자리에 넘겨 주시면 돼요. 그래서 두 경로가 같은 정리 함수를 써요.
> - 테스트: 정상 경로에서 `plate-1` 정리, 거부·건너뛴 사진은 정리 안 함, 정리 실패해도 기록 완료.
>
> **작은 사항**
> - `balance: null`이면 R6가 기록에서 계산한다는 방향 좋아요(#114).
> - registry에 그래프별 기한 처리 함수를 등록하는 방식은 A10 기한 종료를 붙일 때(#124) 같이 바꿀게요. 지금은 B만 있어서 그대로 둘게요.
>
> **R3 답 확인 (홍주님)**
> - 기한 초과 기록이 저녁 1끼·맛봄 0으로 집계되는 것 확인 감사해요. 접시 달력에서 `tasted_knowingly: null`은 "한 입 성공"이 아니라 **"맛봄 미확인"**으로 보여야 한다는 점은 R4 화면 작업에 전달할게요.
>
> 추가로 고칠 점 없으면 Approve 부탁드려요.

### 2026-11-30T06:40:48Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/126#issuecomment-7270896243)

> @HJin-00 현진님, 지난 리뷰(트랜잭션 순서·기한 검사 주체·정상 B6 사진 정리)를 8f4e844에 반영했고, #121 병합 뒤 생긴 `test_graph_b.py` 충돌도 9efb058에서 풀었어요(테스트 550개·CI 통과). 확인해 주시고 이상 없으면 Approve 부탁드려요.

### 2026-11-30T06:52:36Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/126#issuecomment-7271106655)

> @HJin-00 @nahongju1 승인과 확인 감사합니다. 선택 사항 반영했어요(94ec540): 정상 B6 결과에도 `deadline_passed: false`를 항상 넣고(기한 경로는 `true`), state.md 5절에도 적었어요. 최신 develop(#141·#142)도 병합해서 충돌은 없어요(홍주님이 보신 CONFLICTING은 9efb058에서 풀렸어요). 로컬 테스트 573개(2개 건너뜀)·ruff 통과, CI 확인 후 병합할게요. #143은 이 PR 병합 뒤 develop을 받아 §5 A10 문단을 정리할게요.

<a id="discussion-142"></a>
## #142 feat: R2 그래프 D 다음 달 메뉴 빈 이유·진행 중인 달 end_date 반영

### 2026-11-30T06:40:50Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/142#issuecomment-7270896772)

> @HJin-00 @nahongju1 현진님·홍주님, #128 연결(다음 달 메뉴 빈 이유·진행 중인 달 `as_of`·`end_date`) PR이에요. CI 통과했어요. R3는 `next_month_menu_plan`·`monthly_report(as_of=)` 사용 방식, R6는 서버가 시작 입력 `as_of`(오늘, KST)를 넣는 방식 확인 부탁드려요. 이상 없으면 Approve 부탁드려요.

### 2026-11-30T06:46:16Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/142#issuecomment-7270993756)

> @HJin-00 @nahongju1 현진님·홍주님, 리뷰 감사합니다. 반영했어요(1235c23). 최신 develop(#141)도 병합했고, 로컬 테스트 555개(2개 건너뜀)·ruff 통과입니다.
>
> **수정 부탁 (R6)**
> - **`as_of`가 대상 월보다 앞이면 실패:** `_as_of`에서 `as_of < 월 시작`이면 `ValueError`로 작업이 `failed`가 돼요. 빈 "0일 리포트"와 `end_date: null`이 화면으로 나가지 않아요. 회귀 테스트(`2026-11` + `as_of: 2026-10-15`)를 넣었어요. 홍주님 참고 사항(`end_date: null`)도 이걸로 그래프 단계에서 막혀요.
>
> **작은 사항**
> - 주석 `# screen: "가상 30일 데이터" for mock`을 `DATA_SOURCES` 줄로 되돌렸어요.
> - `test_malformed_menu_plan_is_safe`를 경우별 (메뉴, 이유, 보류 수) 정확 비교로 바꾸고 `in (0,)`을 없앴어요. 경우도 하나 늘렸어요(보류 수가 글자일 때 0).
> - `docs/contracts/state.md` 7절에 그래프 D 계약을 적었어요: 시작 입력 `as_of`(**서버만 정함**, 이번 달은 오늘 KST, 지난 달은 없음, 다음 달은 API `422` + 그래프 `failed`), 결과 `end_date`·`complete`·`data_source`·`next_month_note`·`next_month_held`. 9절 7번의 "D 원장 사용 여부"는 R6 #89 동의로 결정 표시했어요.
>
> **R3 참고**
> - 병합 뒤 `suggest_next_month_menus` 정리는 홍주님 PR로 진행해 주세요. 그래프 D는 `next_month_menu_plan`만 써요.

<a id="discussion-143"></a>
## #143 docs: R2 A10·A11을 그래프 밖 승인 후 별도 API로 정리(2안, R6 확인 필요)

### 2026-11-30T06:57:01Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/143#issuecomment-7271184766)

> @HJin-00 현진님, 2안 동의와 API 경로 감사합니다. 말씀하신 대로 정리했어요(82a514f). #126 병합분(develop `6e81faa`)도 받아서 §5 충돌은 없어요. 로컬 테스트 573개(2개 건너뜀)·ruff 통과입니다.
>
> **확정 표시:** "R6 확인 필요"를 "확정: 2026-11-30 R2 결정·2안, R6 동의 #143"으로 바꿨어요(04 §6-3, 08, state.md §5·§6·§9-5 다섯 곳).
>
> **정리 부탁 3건**
> 1. **`409 DEADLINE_PASSED` 문장:** A10 문단에서 빼고, 바로 아래에 "**기한 공통 규칙:** 모든 대기에서 `deadline_at` 뒤에 도착한 응답은 `409 DEADLINE_PASSED`다(재개 단계 3)"로 한 번만 적었어요. B2·B5 외 기한 초과는 `expired`라는 문장도 이 공통 규칙 쪽으로 옮겼어요.
> 2. **장보기 항목 생성 시점:** 04 A10 행을 "**목록은 승인 저장 때 `plan_id`별 한 번 생성**(서버 재계산 없음), **외부 연결만 부모가 누를 때**"로 나눴고, state.md §5 A10 문단과 `graph_a.py` 설명 주석도 같은 뜻으로 맞췄어요.
> 3. **08 A 표 예열 행:** `POST /households/{hid}/dinner-plans/{plan_id}/oven-preheat`(부모, `Idempotency-Key` 필수, `approved` 계획만·아니면 `409`, 응답 예열 상태·`source`)를 `appliances` 행 아래에 넣고, 본문 문장은 이 행을 가리키게 했어요.
>
> 다시 확인 부탁드려요. 이상 없으면 Approve 부탁드려요.

<a id="discussion-153"></a>
## #153 [R2] 그래프 B: 접시 calendar_crop 전달과 남은 상태 값 이름을 R1 계약에 맞추기

### 2026-12-01T01:19:24Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/153#issuecomment-7297369281)

> R1 확인 부탁드려요. #154에서 달력용 자르기 좌표 전달은 병합됐고, 이 이슈에는 **사진에 보이는 도전 채소의 남은 상태를 어떤 이름으로 주고받을지**가 남아 있어요.
>
> | 사진에서 보이는 상태 | R1 문서의 값 (공통값으로 제안) | 현재 그래프 B에서 같은 뜻인 값 |
> |---|---|---|
> | 거의 그대로 남아 있음 | `unchanged` | `as_is` |
> | 줄어든 것으로 보임 | `reduced` | `reduced` |
> | 거의 남아 있지 않음 | `almost_none` | `almost_gone` |
> | 가림 등으로 판단하기 어려움 | `indeterminate` | `unknown` |
>
> 지금은 `unchanged`와 `almost_none`을 그대로 보내면 그래프 B에서 둘 다 `unknown`으로 처리돼요.
>
> 아래는 R1 응답에서 두 필드만 발췌한 예시예요. `calendar_crop`은 방향을 바로잡은 원본 사진에서 달력에 쓸 영역이에요. 왼쪽 20%, 위 25% 지점부터 너비 50%, 높이 40%를 사용한다는 뜻이에요.
>
> ```json
> {"remaining_state":"reduced","calendar_crop":{"x":0.2,"y":0.25,"width":0.5,"height":0.4}}
> ```
>
> 남은 상태는 읽을 수 있어도 달력에 쓸 영역이 없으면 다음처럼 보낼 수 있어요.
>
> ```json
> {"remaining_state":"reduced","calendar_crop":null}
> ```
>
> **R1께 질문 하나예요. 표의 두 번째 열에 있는 네 값을 공통으로 써도 될까요?** 맞으면 “네, 네 값으로 진행해 주세요”라고 답해 주세요. 바꿀 항목이 있다면 해당 줄만 알려주세요. 답을 받으면 R2가 R4와 화면 영향을 확인하고 그래프 B에 반영할게요.

### 2026-12-01T01:25:42Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/153#issuecomment-7297486391)

> R2 박서현입니다. 접시 상태는 R1 문서에 정의된 unchanged, reduced, almost_none, indeterminate 네 값으로 진행하겠습니다. R4 화면에 미치는 영향을 확인한 뒤 그래프 B에 반영하겠습니다.

<a id="discussion-166"></a>
## #166 docs: R2 그래프 C saved_count 계약과 저장 반환값 검사 테스트(#165 후속)

### 2026-12-01T03:13:08Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/166#issuecomment-7299466684)

> @ChoiJiHun39 지훈님, R5 기획 관점에서 급식 등록 결과 안내를 확인해 주세요.
>
> - **0건일 때** · 부모 확인은 정상 처리됐고, 이번 요청으로 추가하거나 바꾼 급식 행이 없어요. 작업은 완료로 표시하고, 화면에는 **“이번 요청으로 변경된 급식이 없어요”**라고 안내하려고 합니다. 이 문구와 완료 처리가 사용자에게 자연스러운지 봐 주세요.
> - **일부만 반영됐을 때** · 예를 들어 부모가 2칸을 확인했지만 1칸만 실제로 바뀌면, 결과는 **“급식 1건을 반영했어요”**로 안내하는 방향입니다. 확인한 총 건수도 함께 보여줄 필요가 있는지 의견 부탁드려요.
>
> 두 항목 모두 괜찮으면 **“0건 문구와 실제 반영 건수 표시로 진행해 주세요”**라고 답해 주시면 됩니다. 바꿀 부분이 있으면 항목과 원하는 문구만 남겨 주세요.

<a id="discussion-171"></a>
## #171 docs: R1 비전 AI 실행 체크리스트 추가

### 2026-12-01T06:05:44Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/171#issuecomment-7302474229)

> @yc999lab 예서님, R1 실행 체크리스트를 올렸어요. **오늘은 1번 ‘사진 없이 시작하기’부터** 진행해 주세요.
>
> 1. F02는 라벨을 읽기 어려운 두부·치즈, F03은 보이는 당근과 보이지 않는 두부의 예상 답과 근거를 실습표에 적어 주세요. 사진을 확보할 때까지 예상 답은 초안으로 두면 됩니다.
> 2. 식단표 원본을 볼 수 있으면 R5와 한 장만 먼저 대조해 주세요. 확인한 행 수와 날짜·끼니·메뉴·알레르기 표기에서 발견한 차이를 검수표에 적으면 됩니다.
>
> 이미 진행한 항목이 있다면 검수표나 결과 링크를 남겨 주세요. 진행 중 막히는 항목이 있으면 체크리스트 번호와 필요한 자료를 알려주세요.
>
> [체크리스트 바로 열기](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/docs/r1-vision-checklist/docs/vision/checklist.md)

<a id="discussion-176"></a>
## #176 feat: 그래프 A4a 대체 상품 선택과 최종 승인

### 2026-12-01T06:43:16Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/176#issuecomment-7303195089)

> @HJin-00 현진님, #112에서 확정한 계약을 기준으로 A4a를 구현했어요. Worker에 연결하기 전에 아래 두 가지를 확인해 주세요.
>
> 1. 후보 조회는 `load_substitute_candidates(household_id, meal_date)`에서 `{partner_display, candidates}`를 받고, R3 검사를 통과한 첫 상품만 표시합니다. 단건 조회는 `load_product_facts(household_id, product_id)`에서 후보와 같은 형태 또는 `None`을 받습니다.
> 2. 부모가 상품을 선택한 직후와 최종 승인한 직후에 모두 단건 조회를 호출합니다. 두 번 모두 제휴 동의를 다시 확인하고, 해시가 달라지거나 조회가 `None`이면 보류합니다. 이 호출 시점과 반환값이 #95 어댑터에서 제공할 계약과 맞는지 확인 부탁드립니다.
>
> 최종 결과 `status: substitute`를 승인 저장에서 처리하고 `plan_id`를 발급해 B를 만드는 연결은 #101·#111에 남아 있습니다.

### 2026-12-01T06:45:12Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/176#issuecomment-7303230873)

> @coderabbitai review

<a id="discussion-180"></a>
## #180 feat: 저녁 계획 인원수 반영 및 Worker NEIS 설정 추가

### 2026-12-01T08:07:16Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/180#issuecomment-7304900098)

> @HJin-00 현진님, R2(박서현)입니다. 제안하신 방향에 동의하고, **그래프 A 수정과 회귀 테스트는 R2가 맡을게요.**
>
> ## 동의하는 이유
> - 04 §6-3 A8 행이 "최신 조건으로 분량·부족량 재검사"라서, A8에서 최신 인원수를 쓰는 게 설계와 맞아요.
> - R3 `recheck_plan`은 `merge_amounts(…, cond.servings)`로 필요량을 인원수에 맞춰 계산하고, 아이 0명이면 도전 채소도 건너뛰어요. 그래서 A9에서 인원수가 바뀌면 부모가 승인한 화면과 다른 재료량·`to_buy`가 확정될 수 있어요. 승인한 화면 그대로 확정하는 게 맞다고 봐요.
> - 인원수는 안전 조건이 아니라서, 대기 중 변경을 다음 계획부터 적용해도 원칙과 충돌하지 않아요. 반면 알레르기는 안전 조건이라 A9 최신 재검사는 그대로 유지할게요.
>
> ## R2 구현 계획 (제안)
> | 노드 | 인원수 | 알레르기 |
> | --- | --- | --- |
> | A7 대체 메뉴 | 최신 | 최신 (#170 그대로) |
> | A8 재검사·라벨 확인 뒤 재검사 | 최신, 이때 쓴 값을 상태에 저장 | 최신 |
> | A9 승인 재검사 | **A8에서 화면에 보여 준 값으로 고정** | 최신 |
>
> - 지금 `_with_latest_allergies`를 인원수까지 갱신하도록 넓히고, A8이 쓴 인원수를 상태에 남겨 A9 재검사에 그대로 넣을게요. A9는 그 외 조건(알레르기·제외 재료 등)은 지금처럼 최신을 읽어요.
> - 회귀 테스트 2개:
>   1. A8 진입 전 인원 변경(2/1 → 1/2): 승인 화면 `basis_servings`가 1/2
>   2. 승인 대기 중 인원 변경(2/1 → 1/2): 승인 결과의 `basis_servings`·재료·`to_buy`가 화면에 보여 준 2/1 기준과 같음
> - `docs/contracts/state.md` A8·A9 문단에 "인원수는 A8 기준으로 확정, 대기 중 변경은 다음 계획부터"를 한 줄 넣을게요.
>
> ## 병합 순서
> 그래프 수정은 테스트 대역으로 확인할 수 있어서 #180과 별도 PR로 develop에 올릴게요. **R2 PR을 먼저 병합하고 #180을 그 뒤에 병합**하면, 운영 Worker가 가구 인원수를 넘기기 시작하는 시점에 A8·A9 불일치가 생기지 않아요.
>
> ## #180 나머지 확인
> - 아이만 등록한 가구에서 어른 0명 → 기본 2명, 구성원이 없으면 `servings`를 넣지 않아 R3 기본값 {2, 1} 사용: 문서(`planning_tools.md` 기본값)와 맞아요.
> - `ONEEAT_NEIS_API_KEY`를 선택 설정으로 넘기고 `config --quiet`로 검증하는 방식, `demo-worker.env` Git 제외도 좋아요.
> - 승인 대기 중 인원이 바뀌었다는 안내("다음 계획부터 반영돼요")를 화면에 보여 줄지는 R4·R5와 정할 일이라 이번 범위에서는 빼 둘게요.

<a id="discussion-183"></a>
## #183 test: Windows에서 infra 테스트가 깨지지 않게 건너뛰기 추가

### 2026-12-01T08:42:11Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/183#issuecomment-7305665800)

> @HJin-00 현진님, R2(박서현)입니다. 실제 Windows에서 돌려 봤어요. **7건 모두 해결됐어요.**
>
> 환경: Windows 11, Python 3.12.10, 커밋 `1a9fad9`
>
> | 실행 방법 | #183 전 | #183 후 |
> | --- | --- | --- |
> | `backend`에서 `python -m unittest discover -s ../infra/tests -v` (CI 방식) | 27개 중 실패 2·오류 5 | **OK**, 27개 실행, 5개 건너뜀 |
> | 저장소 루트에서 `python -m pytest infra/tests` | 수집 오류 5 | **22개 통과, 5개 건너뜀** |
>
> - 건너뛴 5개: `test_deploy_backend`·`test_deploy_front`·`test_deploy_worker`·`test_scheduled_backup`·`test_scheduled_backup_aws`. 모두 import 단계에서 오류 없이 모듈째 건너뛰어요.
> - `test_init_data_secrets`·`test_mysql_backup`은 권한 확인 줄만 빠지고 나머지 검증은 Windows에서도 통과했어요.
> - 참고: 콘솔 인코딩이 cp949라 건너뛰기 사유의 한글이 깨져 보이지만 결과에는 영향이 없어요.
> - 범위 밖: 저장소 루트에서 인자 없이 `pytest`를 실행하면 `backend/tests`의 `No module named 'app'`은 그대로예요. 본문 안내대로 `cd backend`에서 실행하면 되고요.
>
> 병합해도 괜찮아 보여요.

<a id="discussion-186"></a>
## #186 [R3] A8 성분표 확인 항목에 현재 product_id 싣기 (label_unchecked)

### 2026-12-02T01:12:13Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/186#issuecomment-7331430899)

> @nahongju1 홍주님, R2(박서현)입니다. #187 빠르게 올려 주셔서 감사해요. 방향(현재 제품 ID 항상 싣기, 없으면 `null` + `label_checked_ok` 빼기)에 동의하고, 그래프 쪽은 `_resolution_items`가 `product_id`를 그대로 옮겨서 **그래프 코드 변경 없이** 대기 화면에 실려요.
>
> ## #187 확인 사항 1개 (작음, 계약과 구현 맞추기)
> `menu_tools.py`의 새 줄이 `target.get("product_id") or current.get(ingredient_id)` 순서라, **원본 값(`product_facts`)이 있으면 그 제품 ID가 먼저** 쓰여요. 보통은 둘이 같지만 아래 경우가 달라요.
> - 현재 제품 ID가 없고 `product_facts`만 있는 경우: 같은 파일 위쪽(약 108~118행)의 불일치 처리에서 `product_id=current.get(...) or fact.product_id`라 **원본 쪽 제품 ID**가 `target`에 들어가요. 그러면 화면에 그 제품이 표시되고 `label_checked_ok`도 열리는데, 응답하면 `apply_ingredient_resolutions`의 현재 제품 검사에서 거절돼 결국 보류돼요.
> - 계약 문구는 "`current_product_ids` 값이 항상 있다, 없으면 `null`"이라서, `current.get(ingredient_id)`만 쓰면(원본 값과 무관하게) 계약과 그대로 맞아요. 이 경우 `facts_doubts`는 지금처럼 같이 주면 돼요.
>
> 코드 읽기로 확인한 거라, 맞는지 한 번 봐 주세요. 막는 문제는 아니라서 #187에 같이 넣으셔도 되고 후속으로 해도 돼요.
>
> ## R2가 붙일 것 (#187 병합 뒤 별도 PR)
> 1. **그래프 A 대기 데이터 테스트:** `resolve_ingredients` 항목의 `checks[].product_id`가 R3 값 그대로 실리는지, `null`이면 `allowed`에 `label_checked_ok`가 없는지
> 2. **응답 검사 강화(제안):** 지금 `validate_answer`는 `label_checked_ok`에 `product_id`가 있는지만 봐요. 화면에 보여 준 `product_id`와 **다른 제품으로 답하면 `422`**로 바로 거절하도록 넣을게요. 지금도 R3 적용 단계에서 거절되지만, 그때는 응답이 받아들여진 뒤 보류로 끝나서 부모가 다시 고칠 기회가 없어요. `422`면 같은 버전으로 다시 보낼 수 있어요.
> 3. `state.md` §6 `resolve_ingredients` 행에 `product_id`(없으면 `null`) 한 줄
>
> ## R4·R6 참고
> - 앱은 항목의 `product_id`를 그대로 응답에 담으면 돼요. `null`이면 "확인함" 버튼 없이 "빼기/모르겠어요"만 보여 주면 돼요.
> - #185 README의 `mock:<재료ID>` 직접 입력 안내는 #187 병합 뒤 "화면의 `product_id`를 그대로 보낸다"로 줄일 수 있어요(R6).

### 2026-12-02T01:47:44Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/186#issuecomment-7332114890)

> ### R2·R3 완료 보고
>
> - [x] **R3 #187 (`7119275`)** · `label_unchecked`에 현재 제품의 `product_id`를 전달합니다. 원본 제품 정보만 있고 현재 제품이 없으면 `null`과 `exclude`·`unresolved`만 제공하며, 계약과 회귀 테스트를 반영했습니다.
> - [x] **R2 #189 (`e176694`)** · 그래프 A의 `resolve_ingredients` 대기 데이터에 제품 ID와 허용 선택지가 전달되는지 테스트했습니다. 화면에 표시된 제품과 다른 ID로 응답하면 작업을 진행하기 전에 `422 INVALID_JOB_RESPONSE`로 거절합니다. 같은 버전으로 올바른 제품을 다시 제출할 수 있으며, `state.md` §6에 계약을 반영했습니다.
> - [x] **R2 MySQL 스모크 #191 (`66e953c`)** · 재개 경로의 MySQL 스모크에 다른 제품으로 답하면 거절되고, 같은 버전·같은 요청 키로 화면의 제품을 다시 보내면 한 번만 받아들이는 경우를 추가했습니다. CI의 실제 MySQL(Docker 스모크)에서 통과했습니다.
> - [x] **R6 시연 README #188 (`8074d00`)** · `mock:<재료ID>`를 직접 구성하던 안내를 화면의 `checks[].product_id`를 그대로 보내는 방식으로 갱신했습니다.
>
> #187과 #189의 백엔드·Docker CI가 통과했습니다. [R6 검증](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/189#issuecomment-7332068034)에서 잘못된 제품 응답 후 같은 버전·같은 요청 키로 다시 제출할 수 있는 것도 확인했습니다.
>
> ### 남은 작업
>
> - [ ] **R6** · 화면에 표시할 제품 이름·성분표 정보를 어떤 필드로 내려줄지 R4와 정하고, 실제 성분표 확인에 필요한 `proof_id` 발급·저장 흐름을 #74·#52와 연결합니다. Worker의 데이터 전달은 #95에서 확인합니다.
> - [ ] **R4** · `resolve_ingredients`에서 확인할 제품을 표시하고, 확인할 때 대기 데이터의 `checks[].product_id`를 응답에 그대로 담습니다. `product_id: null`이면 `allowed`에 따라 **빼기**와 **모르겠어요**만 표시합니다. 잘못된 제품 응답으로 `422`가 오면 같은 버전으로 고쳐 제출할 수 있는지 확인합니다. Flutter 시연 결과는 #125에 연결합니다.
>
> R6·R4의 제품 표시와 화면 연결이 남아 있어 #186은 열린 상태로 둡니다.

<a id="discussion-198"></a>
## #198 feat: 그래프 A에 가구 도전 채소 상태 반영

### 2026-12-02T03:39:55Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/198#issuecomment-7334113942)

> @HJin-00 현진님, 첫 사용과 14일 후 교체 모두 부모의 선택을 저장할 경로가 필요하다는 데 동의합니다. R2는 두 경우를 같은 가구 설정 화면과 R6 API에서 처리하는 안을 제안합니다.
>
> - 첫 사용에는 R4가 설정 화면에 R3의 안전 검사를 통과한 후보를 보여 줍니다. 부모가 채소를 고르면 R6가 최신 가구 조건으로 다시 검사한 뒤 저장하고, ‘나중에’를 고르면 미설정으로 둡니다.
> - 14일 후에는 다음 채소를 제안하고, 부모가 수락할 때만 R6가 이전 채소를 이력에 추가하고 새 채소와 시작일을 저장합니다. 거절하거나 보류하면 새 값을 저장하지 않고 이번 저녁은 도전 없이 진행합니다.
> - 그래프 A는 A1에서 저장값을 읽고 A9에서 다시 확인합니다. 부모가 설정에서 확정한 뒤에는 저녁 계획을 취소해도 그 선택은 유지됩니다. A9 결과의 challenge_vegetable은 이번 저녁에 실제 적용한 채소를 B로 넘기는 데 씁니다.
>
> **R6 확인 부탁드립니다.** #101 B7의 저장 시점을 ‘저녁 계획 승인 시’에서 ‘부모가 설정에서 첫 선택 또는 교체를 확정한 시점’으로 맞추고, 그 날짜를 start_date로 저장해도 될까요? 동의하시면 R2는 #198에 A9 대기 중 조건이 바뀌는 테스트와 상태 계약 문서를 보완하겠습니다.

### 2026-12-02T03:43:01Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/198#issuecomment-7334167046)

> 테스트 확인이 끝날 때까지 이 PR 병합을 보류해 주세요. A1에서 유효했던 도전 채소가 승인 대기 중 부적합해지면 A9 결과에서 제외되는 회귀 테스트를 추가했습니다. 결과를 확인한 뒤 공유하겠습니다.

### 2026-12-02T05:33:34Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/198#issuecomment-7336059094)

> R2도 14일 이내 current_invalid일 때 설정에서 교체를 허용하고, 첫 사용에서 ‘나중에’를 선택하면 행 없이 no_current로 유지하는 데 동의합니다. 부모 확정일(KST) 저장과 A9 결과의 B 전달 용도를 계약 문서에 반영했습니다.
>
> A1에서 keep이던 채소가 승인 대기 중 current_invalid가 되면 A9 결과에서 제외되는 회귀 테스트를 포함해 그래프 A 테스트 159개가 통과했습니다. 테스트 커밋의 백엔드 CI와 Docker 스모크도 통과했습니다. 문서 커밋의 최종 검사와 병합 상태를 확인하겠습니다.

<a id="discussion-213"></a>
## #213 [R4] 도전 채소 설정 화면 (#198·#101 후속)

### 2026-12-03T02:57:29Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/213#issuecomment-7366043088)

> ### R2 통합 시연 시나리오 · 도전 채소 설정과 당일 쉬기
>
> @swhy4322 동현님(R4), #233 도전 채소 API와 #235 그래프 적용은 develop에 들어갔습니다. 앱에서 연결하실 때 아래 두 경로를 기준으로 확인해 주세요.
>
> 1. **부모 설정 → 일반 저녁.** 격리 시연 가구에서 GET /v1/households/{hid}/challenge의 목록·검색·더 보기 결과를 표시합니다. C001 합성 시연 자료의 당근 또는 브로콜리를 선택·확정하면 PUT에 vegetable, expected_version과 Idempotency-Key를 보내고, 재조회에서 저장값을 확인합니다. 일반 저녁을 시작하면 choose_menu에서 keep, 승인 후 해당 채소와 아이별 B 맛봄 질문을 확인합니다. menu_pending은 준비 중으로 표시하고 선택을 비활성화해 주세요.
> 2. **같은 가구 → 오늘은 도전 쉬기.** 부모가 쉬기를 선택하면 새 Idempotency-Key로 POST /v1/households/{hid}/dinner-plans에 skip_challenge_today: true를 보냅니다. choose_menu에는 skipped 안내를 표시합니다. A9 승인 결과의 challenge_vegetable은 null이고 B는 맛봄 질문을 건너뜁니다. 설정 재조회에서 2주 도전 채소·시작일이 그대로인지 확인합니다.
>
> #125의 AWS 검증은 #238 CLI로 도전 값을 주입해 A→B 경로를 확인했습니다. 이번에는 부모가 Flutter에서 설정을 저장하는 경로까지 확인하려고 합니다. 앱 연결 커밋이나 PR을 알려 주시면 R2가 A→B 결과를 확인해 #125에 남기겠습니다.

<a id="discussion-218"></a>
## #218 feat: R3 도전 채소 102종 목록·검색·직접 추가 검사 (#125)

### 2026-12-02T08:07:49Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/218#issuecomment-7339040177)

> @nahongju1 홍주님, R2(박서현)입니다. 승인 뒤 올라온 `ca7eef6` 확인했어요. **R2 승인 유지**예요.
>
> ### 확인한 것
> - `ingredients.json` 변경은 94종의 `allergens_reviewed`·`note`뿐이고, 재료 ID와 알레르기 코드(`allergens`)는 그대로예요.
> - 도전 채소 102종을 22개 알레르기 표시 대상과 R2가 따로 대조했어요. 코드가 붙은 6종(토마토류 4종 → 토마토, 콩나물·풋콩 → 대두) 외에 빠진 것은 찾지 못했어요. 완두콩·그린빈·숙주는 대두가 아니어서 코드 없음이 맞고, 아황산류는 생채소 해당이 없어요.
> - 미확인 경로 테스트를 가상의 미확인 채소로 남겨 둔 것도 좋아요.
> - 이제 선택을 막는 이유는 `menu_pending`뿐이에요. 실제 카탈로그에서는 선택 가능 0종, #179 시연 카탈로그에서는 당근·브로콜리만이라 위험이 늘지 않아요.
>
> ### 요청
> 1. **문구:** `docs/contracts/planning_tools.md` 끝의 "**확인 필요(R5):** … R5 결정을 기다린다"를 "**#125 PM 결정(2026-12-02)으로 확정**: 메뉴 없는 채소는 준비 중, 선택·저장 불가"로 바꿔 주세요([PM 결정](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7338624040)). PR 본문의 "R5 결정 대기"도 같이요.
> 2. **앞으로 채소를 추가할 때(제안):** 알레르기 코드는 추가한 사람 외에 R5 또는 R2가 한 번 더 대조한 기록을 남겨 주세요. 이번에는 R2 대조로 갈음할게요.

<a id="discussion-220"></a>
## #220 docs: 급식 결과·식단표 검수·도전 한 입 기획 통합

### 2026-12-02T08:19:38Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/220#issuecomment-7339297303)

> 지훈님, R2(박서현)입니다. `c31ce01` 다시 확인했어요. **승인 그대로 유지**예요.
>
> - `challenge-policy.md` A1·미설정/오류 행과 `state.md` 보완 절이 실제 A1(`menu_choice.py` `dinner_conditions`) 동작과 맞아요. `keep`이 아니면 도전만 멈추고 이번 저녁은 도전 없이 진행하고, 상태는 `choose_menu` 화면에 안내돼요. 이 상태만으로는 `held`가 되지 않아요. 후보 0개면 `no_candidate` 보류, A8·A9 알레르기·미확인 성분 차단은 그대로예요.
> - 작은 것 하나: #218은 08:16에 병합됐어요. `challenge-policy.md`의 "(아직 열린 PR의 검토 결과)"는 다음 개정 때 "#218 병합(`558d051`)"으로 바꾸면 돼요. 병합을 막지는 않아요.
> - PDF 28·29쪽은 로컬에 PDF 도구가 없어 직접 보지 못했어요. Markdown 기준으로 확인했어요.

<a id="discussion-235"></a>
## #235 feat: 그래프 A1 당일 도전 쉬기 반영과 A→B 회귀 테스트 (#125)

### 2026-12-03T02:07:09Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/235#issuecomment-7365105665)

> @HJin-00 현진님, 리뷰 확인했어요. #233의 작업별 쉬기 값이 A1·A9에 전달되고, 쉬기 또는 승인 대기 중 채소가 바뀐 작업에서 A9의 challenge_vegetable이 null이라 B 맛봄 질문을 생략하는 기준으로 맞췄습니다. #213에는 R4가 challenge_status.status의 skipped를 표시하도록 남겨 주세요. 운영 반영은 #233과 이 PR을 같은 main 배포에 넣는 방향에 동의합니다.
