# 코드 리뷰 기록 #7–#229

[목록으로 돌아가기](reviews.md)

<a id="review-7"></a>
## #7 ci: validate deployment compose and nginx configuration

### APPROVED · 2026-11-13T07:08:53Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/7#pullrequestreview-5887407871) · 커밋 `bd40b6d`

> good

<a id="review-28"></a>
## #28 feat: R2 저녁 계획 그래프 초안과 작업 상태 계약

### COMMENTED · 2026-11-21T02:50:24Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002373755) · 커밋 `dc82bf2`

_본문 없음_

- [backend/app/graphs/dinner_plan.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650142885) · 2026-11-21T02:50:24Z

> dc82bf2에서 반영했습니다. `build_dinner_plan_graph`가 체크포인터를 필수 인수로 받고 `None`이면 생성 시점에 `ValueError`를 냅니다. 테스트: `test_graph_requires_checkpointer`.

### COMMENTED · 2026-11-21T02:50:26Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002373872) · 커밋 `dc82bf2`

_본문 없음_

- [backend/app/graphs/dinner_plan.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650142994) · 2026-11-21T02:50:26Z

> dc82bf2에서 반영했습니다. 호출 전 알레르기·필수 제외 조건의 깊은 복사 스냅샷을 만들고, Tool에는 조건·선택지의 복사본을 넘깁니다. 결과는 스냅샷 기준으로 비교합니다. 테스트: `test_in_place_allergy_change_is_detected`(제자리 수정 시 작업 실패).

### COMMENTED · 2026-11-21T02:50:27Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002373974) · 커밋 `dc82bf2`

_본문 없음_

- [backend/app/graphs/runner.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650143092) · 2026-11-21T02:50:27Z

> dc82bf2에서 반영했습니다. 원장 저장·반환 경계에서 `pending`·`accepted_input`·`result`를 깊은 복사합니다. 테스트: `test_returned_records_do_not_share_ledger_data`.

### COMMENTED · 2026-11-21T02:50:29Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002374070) · 커밋 `dc82bf2`

_본문 없음_

- [backend/app/graphs/runner.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650143184) · 2026-11-21T02:50:29Z

> dc82bf2에서 반영했습니다. 원장에 잠금 기반 `create_if_absent`를 추가했고, 최초 저장에 성공한 호출만 그래프를 실행합니다. 나머지는 가구 확인 후 기존 레코드를 반환합니다. 테스트: `test_concurrent_start_runs_graph_once`.

### COMMENTED · 2026-11-21T02:50:31Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002374216) · 커밋 `dc82bf2`

_본문 없음_

- [backend/app/graphs/runner.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650143328) · 2026-11-21T02:50:31Z

> dc82bf2에서 반영했습니다. 상태·버전 비교와 선점을 `claim_waiting` 한 연산으로 묶었고, 선점에 성공한 호출만 `_run`을 실행합니다. 이후 저장도 `update_if_version`으로 버전 조건을 겁니다. 테스트: `test_concurrent_resume_runs_graph_once`.

### COMMENTED · 2026-11-21T02:50:33Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002374334) · 커밋 `dc82bf2`

_본문 없음_

- [backend/app/graphs/runner.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650143445) · 2026-11-21T02:50:33Z

> dc82bf2에서 반영했습니다. `image_id`가 비어 있지 않은 문자열이 아니면 선점 전에 `InvalidAnswer`를 내며, 같은 대기 버전으로 다시 제출할 수 있습니다. 테스트: `test_invalid_image_id_keeps_waiting_version`.

### COMMENTED · 2026-11-21T02:50:35Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002374452) · 커밋 `dc82bf2`

_본문 없음_

- [backend/app/graphs/runner.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650143557) · 2026-11-21T02:50:35Z

> dc82bf2에서 반영했습니다. 재고 품목마다 이름(문자열)·값(숫자 또는 null, bool 제외)·단위(문자열 또는 null)·확인 여부(bool)를 선점 전에 검사합니다. 미확인 수량의 null은 유지합니다. 테스트: `test_invalid_inventory_items_are_rejected`, `test_unknown_quantity_stays_null`. 품목 필드명은 08 명세 기준으로 계약서 10절에서 재정의 예정입니다.

### COMMENTED · 2026-11-21T02:50:37Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002374557) · 커밋 `dc82bf2`

_본문 없음_

- [docs/contracts/state.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650143645) · 2026-11-21T02:50:37Z

> dc82bf2에서 반영했습니다. schema_version 변경 시 만료 대상은 `waiting`·`resuming`이고 `running`은 Worker가 옛 형식으로 끝내도록 둡니다. 모든 상태 저장을 `WHERE id=? AND status=? AND version=?` 조건부 UPDATE로 하고, 0행이면 Worker 결과를 버려 만료 상태를 덮어쓰지 않도록 5절에 명시했습니다.

### COMMENTED · 2026-11-21T02:50:38Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002374670) · 커밋 `dc82bf2`

_본문 없음_

- [docs/contracts/state.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650143753) · 2026-11-21T02:50:38Z

> dc82bf2에서 반영했습니다. 4절에 `accepted_input`(선점한 응답 data)·`accepted_version`(대상 대기 버전) 필드를 추가했습니다. 선점 시 함께 저장하고 `pending_type`·`pending_payload`는 다음 저장까지 유지합니다. 재등록은 작업 ID로 원장의 `accepted_input`을 읽고, 되돌리기는 `status='resuming' AND version=?` 조건으로 `waiting`에 복귀합니다. 시간 기준·방식은 미결로 둡니다.

### COMMENTED · 2026-11-21T02:50:40Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002374749) · 커밋 `dc82bf2`

_본문 없음_

- [docs/contracts/state.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650143813) · 2026-11-21T02:50:40Z

> dc82bf2에서 반영했습니다. 10절에 응답 형식 변경(재고 `inventory`→`items`, 대안 거절 `option_id: null` 허용)을 실행기 검사·그래프·테스트와 함께 바꾸도록 추가했습니다.

### COMMENTED · 2026-11-21T02:50:42Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002374855) · 커밋 `dc82bf2`

_본문 없음_

- [backend/app/graphs/runner.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650143901) · 2026-11-21T02:50:42Z

> dc82bf2에서 반영했습니다.
> - 대기 상태·버전 확인과 실행 선점을 원장의 `claim_waiting` 한 연산(잠금 안 비교 후 갱신)으로 묶었습니다. 선점 실패는 `StaleVersion`(409 대응)입니다.
> - `test_concurrent_resume_runs_graph_once`: 두 요청이 사전 검사를 모두 통과한 뒤 동시에 선점하도록 만들어, 그래프 1회 실행·1건 충돌을 확인합니다. 선점을 비원자적으로 바꾸면 이 테스트가 실패하는 것도 로컬에서 확인했습니다.
> - 응답 검증은 선점 전에 해서 잘못된 응답은 같은 버전으로 재전송할 수 있습니다.
> - CI: Backend checks ✓, Docker build and smoke test ✓ (Actions run 44857333871).
> Idempotency-Key 재전송은 말씀대로 API 연결 PR에서 다루겠습니다.

### COMMENTED · 2026-11-21T03:01:37Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002435176) · 커밋 `d4a0efa`

_본문 없음_

- [backend/app/graphs/runner.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650196313) · 2026-11-21T03:01:37Z

> d4a0efa에서 반영했습니다. 수량은 유한한 0 이상 숫자 또는 `null`만 허용하고 `bool` 거부는 유지합니다. 테스트: `-1`·`nan`·`inf` 거부(`test_invalid_inventory_items_are_rejected`), 0 허용(`test_zero_quantity_is_allowed`).

### COMMENTED · 2026-11-21T03:01:40Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002435334) · 커밋 `d4a0efa`

_본문 없음_

- [docs/contracts/state.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650196488) · 2026-11-21T03:01:40Z

> d4a0efa에서 반영했습니다. 거절 형식을 `{"option_id": null}` 하나로 통일해 6절 표와 10절 전환 목록에 같은 값으로 적었습니다. 선택지에 없는 문자열은 `422`로 거부하도록 10절에 명시했고, 실행기 검사·그래프·테스트는 합의 후 이름 변경 때 함께 바꿉니다.

### COMMENTED · 2026-11-21T03:01:41Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#pullrequestreview-6002435422) · 커밋 `d4a0efa`

_본문 없음_

- [docs/contracts/state.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#discussion_r4650196572) · 2026-11-21T03:01:41Z

> d4a0efa에서 반영했습니다. 4절의 `pending_type`·`pending_payload`는 `waiting`·`resuming`에서 유지하고 그 밖에는 `null`로 맞췄습니다. 되돌리기 조건에 `accepted_version=? AND pending_type=?`를 추가하고, `version = accepted_version + 1`이면 선점 이후 다른 저장이 없었으며 `pending_*`는 Worker만 바꾸므로 원래 확인 지점 그대로임을 5절에 명시했습니다.

<a id="review-32"></a>
## #32 docs: 11월 24일 원잇 기획 기준 반영

### CHANGES_REQUESTED · 2026-11-24T05:27:05Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/32#pullrequestreview-6034153772) · 커밋 `4c47fbd`

> R2 검토입니다. `docs/contracts/state.md`와 `docs/04_서비스설계.md` 6절(그래프) 위주로 봤습니다.
>
> ## 수정 요청
> 1. **합의 표기 정리** — 7절 제목이 "R6 제안 → R2 수용(2026-11-21)"으로 남아 있지만 `substitute`·`no_candidate`·`alternative_declined` 추가, `validation_failed`·`condition_change_declined` 등 삭제로 내용이 바뀌었습니다. 9절 "결정됨"도 산문으로 축약되며 `validation_failed` 결정이 빠졌습니다. 바뀐 부분은 **제안**으로 표시해 주세요(R2 확인 후 합의로 전환).
> 2. **7절 내부 불일치** — `held` 사유 목록에서 `validation_failed`가 빠졌는데, 바로 아래 "`validation_failed`는 별도 대기 지점 없이 종료한다" 문장이 남아 있습니다. 둘 중 하나로 맞춰 주세요.
> 3. **`resolve_ingredients` 근거 기록 누락** — 새 형식(`label_checked_ok | exclude`)에서 `basis`(`product_label`/`actual_ingredient`) 필수, `unresolved`, 서버 부여 `confirmed_by`·`confirmed_at`, 재검증 1회 상한이 사라졌습니다. PR #30 코드는 근거·확인자·시각을 기록하는데 10절 차이 목록에 없고, 9절은 "재검증 1회"라 하면서 6절은 상한 없이 "A8 재검사를 다시 실행"합니다. 04 3절의 "확인자·시각·근거 저장" 원칙에 맞게 근거 필드와 1회 상한을 유지해 주세요.
> 4. **기한 초과 409 코드 구분** — 재개 규칙 3은 0행이면 무조건 `409 VERSION_CONFLICT`라서 앱이 기한 초과와 버전 충돌을 구분할 수 없습니다. 0행일 때 행을 다시 읽어 기한 초과면 별도 코드(예: `DEADLINE_PASSED`)를 주도록 하고 08 명세에도 추가하면 좋겠습니다.
> 5. **A10 미응답 처리 vs 5절 전이** — 04 6-3절 제안은 "`choose_followups` 기한 내 미응답 시 `approved`로 종료"인데, 5절 전이상 기한이 지나면 `expired`입니다. `done/approved`로 끝내려면 별도 전이 규칙이 필요합니다.
>
> ## 가벼운 지적
> - `confirm_ingredients`가 `present: true|false`만 받아 "모름" 응답 경로가 없습니다(미상 ≠ 없음 원칙). `null` 허용 또는 별도 값을 제안합니다.
> - 8절 `UNIQUE(household_id, 날짜, 끼니)`는 아이가 둘 이상이면 충돌합니다. 구성원(아이) ID를 포함해 주세요.
> - 3절 `graph`에 `monthly_report`를 넣었는데 9-8절은 D의 원장 사용 여부를 미결로 둡니다. 결정 전이면 enum 추가도 제안으로 표시해 주세요.
> - 9절 1번과 3번(`resuming` 복구 기준)이 중복입니다.
>
> 그래프 흐름 변경(A1~A11) 방향 자체는 동의합니다. 위 항목 반영 후 다시 보겠습니다.

### APPROVED · 2026-11-24T05:41:14Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/32#pullrequestreview-6034259030) · 커밋 `8e9f69a`

> R2 리뷰 9개 항목이 bd497fb·ae00a97에서 모두 반영된 것을 확인했습니다. 승인합니다.
>
> **R2 검토 범위:** `docs/contracts/state.md`, `docs/04_서비스설계.md` 6절(그래프 A~D), `docs/08_API명세.md` 오류 코드. AGENTS.md·CLAUDE.md·02·03·05 등 나머지 문서는 이번 검토 범위에 포함하지 않았습니다.
>
> **후속 제안(비차단):** 5절 재개 규칙 2는 모든 그래프에 적용되는 규칙인데 "해당 끼니는 미확인으로 남아"라는 B 전용 표현이 들어 있습니다. "해당 확인은 미응답으로 남는다(B는 끼니 미확인)" 정도로 일반화하면 좋겠습니다.
>
> `제안`·`확인 필요`로 표시된 항목(DEADLINE_PASSED, 재검증 1회, choose_followups 위치 등)은 병합 후 R2 코드 작업 때 합의해 반영하겠습니다.

<a id="review-39"></a>
## #39 feat: MySQL 작업 원장과 가구별 조회 API 연결

### APPROVED · 2026-11-24T08:10:34Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/39#pullrequestreview-6035707011) · 커밋 `80147c7`

> R2 검토입니다. `80147c7`(develop·#38 병합 반영) 기준으로 확인했고 승인합니다.
>
> ## 확인한 것
> - `001_create_agent_job.sql` 컬럼 22개가 `docs/contracts/state.md` 4절 필드와 모두 일치합니다(타입은 4절대로 R6 결정 영역).
> - `{**payload, "kind": pending_type}` 순서로 컬럼 값이 우선하고 테스트(`test_pending_kind_comes_from_the_column_not_the_payload`)도 있습니다. #38의 `type` 덮어쓰기 방지와 같은 방향입니다.
> - 메모리 원장과 같은 `job_to_api_summary`를 거치므로 #38의 `pending_input`·`result`가 MySQL 조회에도 같은 모양으로 붙습니다.
> - #38과의 `main.py` import 충돌은 `80147c7`에서 `JobSummary`까지 포함해 올바르게 합쳐졌고, 시험 병합에서도 develop과 충돌이 없습니다. 최신 커밋 CI 통과 확인했습니다.
>
> ## 후속 제안 (비차단)
> 1. **`stage`:** 테이블에 `stage` 컬럼이 있는데 조회 SQL이 읽지 않습니다. 08의 `stage`를 채울 수 있는 경로라 `JobRecord`에 `stage`를 추가할지 R2 runner 변경과 함께 정하면 좋겠습니다.
> 2. **`version` 시작값:** 테이블 기본값은 `1`, 메모리 원장(`GraphRunner.start`)은 `0`에서 시작합니다. 버전 비교 기준이므로 하나로 맞추면 좋겠습니다.
> 3. **만료 처리 인덱스:** 기한 지난 작업 조회용 `(status, deadline_at)` 인덱스는 만료 처리 구현 때 추가하면 됩니다.
> 4. **본문·타입 표기(사소):** PR 본문의 "소문자 표준 UUID가 아니면 404"는 `dcf2c2c` 이후 대소문자 무관으로 바뀌었습니다. `read_mysql_job_summary`의 반환 타입도 `JobSummary | None`으로 맞추면 일관됩니다.
>
> 실제 MySQL 연결은 자동 테스트에 없고(가짜 커넥션) 운영에서는 스위치를 켜지 않는다는 점 확인했습니다.

<a id="review-47"></a>
## #47 docs: A2~A4 후보 수·재추천과 manual_ingredients 확인 방식 정리

### APPROVED · 2026-11-26T01:26:30Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/47#pullrequestreview-6067318742) · 커밋 `100ddea`

> 굿! R3 답과 A1~A4 초안 코드(rank_menus 1회 호출, 후보 0개면 no_candidate, 1개도 제시)가 맞습니다. 04_서비스설계.md A3·A4 행은 제 A1~A4 PR에서 같이 고쳤어요.

<a id="review-48"></a>
## #48 feat: R2 그래프 A의 A1 조회와 A4 메뉴 선택 초안 추가

### COMMENTED · 2026-11-26T01:34:29Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/48#pullrequestreview-6067371422) · 커밋 `1b00cb2`

_본문 없음_

- [backend/app/graphs/menu_choice.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/48#discussion_r4702912406) · 2026-11-26T01:34:29Z

> 맞는 지적이에요. 다만 `build_menu_choice_graph`는 A1~A4만 따로 돌려 보는 테스트용 실행기이고, 실제 작업 경로(API·Worker)에는 연결되어 있지 않아요. `fridge_check`의 단독 그래프도 같은 방식입니다.
>
> 다음 A5~A6 연결 작업에서 A1~A6을 하나로 묶는 `graph_a.py`를 만들 때 이렇게 정리할게요.
> - 실제 경로의 `approved`는 A9 부모 승인에서만 반환
> - 단독 실행기의 종료 상태는 계약(`state.md` 7절)에 새 값을 넣지 않고, 테스트 전용 결과로 바꾸거나 단독 실행기를 없애는 쪽으로 처리
>
> 이번 PR에서는 계약을 건드리지 않고 그대로 두겠습니다.

<a id="review-50"></a>
## #50 feat: connect MySQL job persistence to Celery execution

### COMMENTED · 2026-11-26T02:19:04Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/50#pullrequestreview-6067690284) · 커밋 `55db473`

> 현진님, R2 쪽에서 그래프와 맞물리는 부분 위주로 봤어요. 상태 전이(`queued → running → waiting → resuming → running → done/failed`)와 매 단계 `status·version` 조건부 UPDATE, 재개 응답에 서버가 `confirmed_by`(`id`·`role`)·`confirmed_at`(UTC)을 붙이는 방식이 state.md 5절·R2 runner와 같아서 좋았어요. 아래 두 가지는 그래프 A 교체 전에 맞춰야 할 것 같아요.
>
> ### 1. 그래프 시작 입력에 `request_payload`가 빠져 있어요 (`celery_jobs.py` `invoke_graph`)
> - API가 `request_payload`(`meal_date`, 어른 점심·목표)를 저장하지만, 그래프 시작 입력에는 `job_id`·`household_id`·`graph`만 들어가요.
> - 지금은 예전 그래프 `build_dinner_plan_graph`라서 괜찮지만, 새 그래프 A(`build_graph_a`, #49·#51)는 `meal_date`가 필수라 바꾸는 순간 `failed`가 돼요.
> - 제안: 시작 입력에 `**job.request_payload`를 같이 넣어 주세요. 그래프 이름으로 빌더를 찾는 함수는 제가 `app/graphs/`에 만들어 둘게요. 그러면 그래프를 교체할 때 R6 코드는 그대로 둘 수 있어요.
>
> ### 2. 재개 응답 검증을 어디서 할지 (`mysql_job_resume.py` `accept_job_response`)
> - 이 함수는 "검증된 응답"을 받는다고 되어 있는데, 이 PR에는 검증을 부르는 곳이 아직 없어요(재개 API가 다음 작업인 걸로 이해했어요).
> - R2 runner에는 응답 검증 규칙이 있어요: 대기 종류별 응답 가능 역할(현재 부모만), 제시한 선택지만 허용(`choose_menu`·`choose_alternative`), 재료 확인은 확인자 ID 필수, 클라이언트가 `confirmed_by`·`confirmed_at`을 보내면 거부.
> - 이걸 거치지 않으면 제시하지 않은 메뉴나 구성원 응답이 그래프로 들어갈 수 있어요.
> - 제안: 제가 runner에서 공개 함수 `validate_answer(kind, answer, pending, role, actor_id)`를 꺼내 둘게요. 재개 API에서 `accept_job_response` 전에 이걸 불러 주세요. `pending`은 저장된 `pending_type`과 `pending_payload`를 합친 `{"kind": pending_type, **pending_payload}`로 넘기면 돼요.
>
> ### 그 밖에 (머지 막지 않음)
> - `mysql_job_execution.py`에서 그래프 예외를 `failed`로 저장할 때 로그가 남지 않아요. `logger.exception(...)`이 있으면 원인 추적이 쉬울 것 같아요.
> - 새 모듈 11개에 테스트가 없어요. 통합 테스트는 R2 담당이니, 가짜 연결로 `run_pending_job`의 대기·완료·실패·선점 실패 네 경우는 제가 테스트로 추가할게요.
> - `setup_mysql_checkpointer()`(LangGraph 체크포인트 테이블 생성)를 CI·배포에서 언제 실행하는지 알려 주세요. 지금은 CI·문서 어디에서도 부르지 않아요.
>
> R2가 맡을 것: 그래프 빌더 함수, `validate_answer` 공개, `run_pending_job` 테스트. 다른 의견 있으면 편하게 말해 주세요!

### APPROVED · 2026-11-26T02:43:59Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/50#pullrequestreview-6067858483) · 커밋 `56fe5b1`

> CI 통과 확인했어요. 리뷰 반영(`request_payload` 전달, 실패 로그, Worker `oneeat-jobs` 큐, Tool 팩토리 설정 전달) 모두 좋아요. 승인합니다! `running` 작업 회수 규칙(state.md 5절)과 재개 API의 `validate_answer`는 말씀드린 대로 후속으로 같이 정해요. 그래프 A 상태에 `adult_lunch`·`adult_goal` 선언하는 건 R2가 그래프 빌더 함수 만들 때 할게요.

### APPROVED · 2026-11-26T03:37:27Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/50#pullrequestreview-6068220049) · 커밋 `94bd51b`

> 승인 이후 커밋(`28f104a`~`94bd51b`)도 확인했어요. Worker MySQL 연결(`d239727`)은 DML 전용 `fridge_runtime` 계정 + `REQUIRE SSL`, 원격 호스트는 CA 필수로 체인·호스트 검증, 체크포인트 테이블 생성은 마이그레이션 계정으로 분리한 점 좋아요. 그래프 쪽은 `open_mysql` 이름 변경만이라 R2 코드와 충돌 없어요. CI 통과 확인했고 승인합니다! 실제 Tool 팩토리·그래프 빌더를 거친 Celery 실행 검증은 말씀대로 R2 그래프 빌더 작업과 함께 배포 전에 진행해요.

<a id="review-53"></a>
## #53 feat: R3 manual_ingredients에 pantry 표시 추가

### APPROVED · 2026-11-26T02:36:00Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/53#pullrequestreview-6067806865) · 커밋 `4e7d0ba`

> 확인했어요! `pantry` 표시와 "모두 있어요는 `pantry: true`만" 규칙 좋아요. R2 쪽은 #49에서 확인 목록과 `confirm_ingredients` 질문 항목에 `pantry`를 그대로 실을게요(#51 대체 메뉴 재확인도 같은 경로).

<a id="review-58"></a>
## #58 fix: R3 suggest_alternatives가 오래된 메뉴 버전에서 오류 대신 menu_unavailable 반환

### APPROVED · 2026-11-26T05:27:19Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/58#pullrequestreview-6068977995) · 커밋 `4731663`

> 홍주님, 확인했어요. 승인합니다!
>
> - 그래프 A의 A7은 `candidates`·`shopping_ingredients`만 써서, 새 필드를 무시해도 그대로 동작해요. 이제 메뉴 카탈로그가 바뀌어도 그래프가 `failed`로 끝나지 않아요.
> - 그래프는 `pending_presence`를 직접 부르지 않고, 대체 후보의 `pending_presence`는 최신 메뉴로 계산되니 `None`이 나오지 않아요.
> - #59(그래프 레지스트리)와 합친 상태에서 테스트 361개 통과도 확인했어요.
>
> 의견(머지 막지 않음): 메뉴가 바뀌었는데 대체 메뉴도 없으면 사유가 `no_safe_menu`로만 나와요. "메뉴 정보가 바뀌었어요" 안내를 고를 수 있게, A8 만들 때 R2가 보류 결과 `details`에 `menu_unavailable`을 같이 실을게요. 화면 문구는 R4와 정하면 될 것 같아요.

<a id="review-61"></a>
## #61 docs: 기획서를 14:38판(21쪽 알레르기 데이터 적용 기준)으로 교체

### COMMENTED · 2026-11-26T05:49:00Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/61#pullrequestreview-6069150634) · 커밋 `ef7d1eb`

_본문 없음_

- [docs/04_서비스설계.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/61#discussion_r4704375232) · 2026-11-26T05:49:00Z

> 반영했어요(5b3b412). R3 #60 답 기준으로 A8 행을 나눴어요: 부모 확인(`needs_confirmation`)은 성분표 미확인·알레르기 모름·원문 번호/플래그 불일치·미매핑 코드·원재료 미확인, 메뉴만의 문제(`allergen_hit` 포함, 부모 확인으로 해제 불가)는 A7 대안, 조건 자체의 문제(`allergy_status_missing`·`allergy_unresolved`·`exclusion_unresolved`·`conditions_invalid` 등)는 `held(validation_failed)` 후 조건 수정·새 작업이에요. 코드는 A8 구현 PR에서 같은 기준으로 맞춥니다. `rules.py` 모듈 설명은 R3 정리 PR에서 함께 고치기로 했어요.

<a id="review-62"></a>
## #62 chore: R3 예전 R3DinnerTools 삭제, 공통 안전 규칙 테스트 이전

### APPROVED · 2026-11-26T06:04:15Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/62#pullrequestreview-6069271741) · 커밋 `a8a1ff1`

> 홍주님, R2 입장에서 확인했어요. 승인합니다!
>
> **확인한 것**
> - 브랜치를 받아 직접 돌려 보니 테스트 269개 통과, ruff 통과예요. CI(Backend checks·Docker)도 통과했어요.
> - 지운 이름(`R3DinnerTools`·`rules.validate`·`check_inventory`·`MAX_SHOPPING_ITEMS`·`build_core`·`steps`·`r3.plan.v1`)을 앱 코드에서 쓰는 곳이 없어요. 그래프 A가 쓰는 `R3MenuTools`는 `check_combo`·`active_rows`·`merge_amounts`만 가져다 쓰고, 셋 다 그대로예요.
> - `check_combo`는 설명 문장만 바뀌고 규칙은 그대로라, 이번 PR 때문에 A2~A3·A7·A8 판정이 달라지지 않아요.
> - `r3_tools.md` 3절 끝 "`recheck_plan`은 `label_unconfirmed`·`allergy_unknown`만 `needs_confirmation`, 나머지 확인 코드는 `issues`"가 #60에서 정한 A8 분기(`state.md` 6절)와 맞아요. A8은 이 기준으로 구현할게요.
>
> **사소한 것(머지 막지 않음)**
> - `r3_tools.md`에서 `~` 두 개가 짝을 이뤄 취소선으로 보이는 곳이 2군데 있어요. 상단 "1\~5절… 6\~7절", 1절 "A2\~A3 … A8\~A9" 문장이에요. GitHub 렌더링으로 확인했어요. `\~`로 바꾸면 돼요. 이 PR에서 고치셔도 되고, 머지 후 제가 #63 같은 방식으로 고쳐도 돼요.

<a id="review-64"></a>
## #64 feat: R2 그래프 A의 A8 재검사·성분 확인과 A9 부모 승인 추가

### COMMENTED · 2026-11-26T06:50:12Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/64#pullrequestreview-6069689256) · 커밋 `1ee0d51`

_본문 없음_

- [backend/app/graphs/graph_a.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/64#discussion_r4704802646) · 2026-11-26T06:50:12Z

> 맞는 지적이에요. bc044c8에서 새 메뉴 선택 결과에 `shopping_chosen=False`를 넣었어요. 구매 → A8 메뉴 문제 → A7 → 새 메뉴 경로에서 새 재료를 먼저 묻는지 확인하는 회귀 테스트를 추가했고, 고치기 전 코드에서는 실패하는 것도 확인했어요.

<a id="review-65"></a>
## #65 docs: R2 그래프 C(급식 등록) 노드표 제안과 식단표 확인 응답 형식 제안

### COMMENTED · 2026-11-26T06:50:52Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#pullrequestreview-6069695163) · 커밋 `6039412`

_본문 없음_

- [docs/contracts/state.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#discussion_r4704807648) · 2026-11-26T06:50:52Z

> 반영했어요(5bd4282·86cec98). 잘린 범위마다 `issue_id`를 붙이고, 응답 `ranges: [{issue_id, resolved: true}]`가 모든 `issue_id`에 답해야 확인 완료예요. 서버 `validate_answer`도 같은 규칙으로 맞추기로 R6와 합의했어요.

### COMMENTED · 2026-11-26T06:50:54Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#pullrequestreview-6069695449) · 커밋 `6039412`

_본문 없음_

- [docs/04_서비스설계.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#discussion_r4704807886) · 2026-11-26T06:50:54Z

> 반영했어요(6039412). R6 표본 조회(초등 1곳, 중식 5행) 결과로 표시하고, 전체 응답 형식은 구현 전 검증 항목으로 남겼어요.

### COMMENTED · 2026-11-26T06:50:56Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#pullrequestreview-6069695699) · 커밋 `6039412`

_본문 없음_

- [docs/04_서비스설계.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#discussion_r4704808118) · 2026-11-26T06:50:56Z

> 반영했어요(6039412). 판독 불가 보류는 이 작업의 사진(재촬영 전 포함)을 모두 바로 삭제하고, 저장 경로는 저장 성공 뒤 같은 범위를 삭제한다고 C4·C7·삭제 규칙에 적었어요. 삭제 실패 사진의 보존 기간·정리 주기는 R6 결정 사항으로 남겼어요.

### COMMENTED · 2026-11-26T06:50:58Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#pullrequestreview-6069695915) · 커밋 `6039412`

_본문 없음_

- [docs/04_서비스설계.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#discussion_r4704808307) · 2026-11-26T06:50:58Z

> 반영했어요(6039412). C7 삭제는 사진 경로에서만 부르고 NEIS 경로는 사진이 없어 부르지 않는다고 명시했어요.

### COMMENTED · 2026-11-26T06:50:59Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#pullrequestreview-6069696124) · 커밋 `6039412`

_본문 없음_

- [docs/04_서비스설계.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#discussion_r4704808533) · 2026-11-26T06:50:59Z

> 반영했어요(6039412). R3의 `confirmed_no_meal` 처리는 제안·R3 결정 전으로 표시하고, 지금 R3 코드는 빈 `items`를 오류로 처리한다고 적었어요.

### COMMENTED · 2026-11-26T06:51:01Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#pullrequestreview-6069696341) · 커밋 `6039412`

_본문 없음_

- [docs/04_서비스설계.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#discussion_r4704808739) · 2026-11-26T06:51:01Z

> 반영했어요(6039412). `null` 규칙은 사진 경로로 한정하고, NEIS 번호 없는 메뉴는 미결(결정 전 `null`)로 분리했어요.

<a id="review-72"></a>
## #72 fix: product_facts 제품 불일치 시 저장 확인도 불인정 + r3_tools.md R6 입력 조건

### COMMENTED · 2026-11-27T01:17:01Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/72#pullrequestreview-6082220278) · 커밋 `2aeb720`

> 홍주님, R2 쪽에서 #72를 최신 `develop`의 그래프 A와 대조했습니다.
>
> - #73이 이미 병합되어 A8·A9 재검사와 성분표 응답 처리 때 `load_label_context`의 최신 `product_facts`를 전달합니다. 현재 제품에 맞는 원본을 다시 보내 달라는 R6 조건은 그대로 필요합니다.
> - **남은 연결:** `apply_ingredient_resolutions`의 화면 해시 비교는 `choice['label_hash']`가 있을 때만 동작하는데, 현재 그래프 A의 `RESOLUTION_KEYS`에는 `label_hash`가 없어 응답에 실려 와도 R3에 도달하기 전에 빠집니다. 그래서 PR에 추가한 H1/H2 단위 테스트가 실제 그래프 경로까지 보장하지는 않아요.
>
> R2·R6가 부모에게 보여 준 시점의 해시를 서버 증빙에 묶고, 응답에 본 해시를 싣는 방식이면 R2가 형식을 검사한 뒤 R3까지 전달하도록 연결하겠습니다. `부모가 H1을 본 뒤 증빙이 H2로 바뀌면 승인되지 않음`을 그래프 경로의 회귀 테스트로 확인하면 좋겠습니다. #72의 계약에도 현재 해시 전달 연결이 후속 작업이라는 점을 표시해 주세요.

<a id="review-79"></a>
## #79 docs: 과제명 변경 및 기본·조건부 영양 안내 범위 정리

### COMMENTED · 2026-11-27T02:26:32Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/79#pullrequestreview-6082685263) · 커밋 `15bc098`

> 지훈님, R2 관점에서 기획서 4·11·16쪽을 그래프 A·C 계약과 대조했습니다. 이번 PR에서 **발표·구현 범위를 구분**해 주시면 R2 흐름을 확정할 수 있을 것 같아요.
>
> - **4쪽과 11쪽 · 화면에서 무엇을 보완하는지 명확히 해 주세요.** 11쪽은 제공량·영양값을 확인한 경우만 비교한다고 쓰지만, 4쪽의 ‘점심을 분석해 보완이 필요한 영양소’는 아이가 그만큼 섭취했다는 뜻으로도 읽힙니다. 공개 화면에는 ‘제공된 점심 메뉴 기준, 저녁에 더해 볼 식품군’처럼 기준을 함께 표시하고, 하루 기준에서 점심 제공량을 빼서 아이 개인의 저녁 부족량으로 표시하는 방식은 범위에서 빼 주세요.
> - **16쪽 · 수치 비교의 선행 조건을 명시해 주세요.** #65/#75의 그래프 C는 NEIS 제공량·영양값을 저장하거나 A로 전달하는 계약이 없습니다. 이번 시연 요구가 연령별 일반 정보와 식품군 안내라면 그 범위를 명시하고 기존 데이터로 진행하겠습니다. 수치 비교가 필요하다면 R3·R6와 출처, 제공량 단위, 연령 기준, 조회·저장 여부를 별도 합의한 뒤 그래프 A 조회 계약에 반영해야 합니다. 이 작업 전에는 수치가 없을 때 미계산과 식품군 안내만 표시하는지 검증하면 됩니다.
>
> R2에서는 위 안내가 후보 선택이나 A8·A9 안전 판정을 바꾸지 않는 화면 정보라고 보고 있습니다. 후보 필터링까지 바꾸려는 의도라면 그 기준을 따로 합의해 주세요.

### APPROVED · 2026-11-27T05:09:39Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/79#pullrequestreview-6083745195) · 커밋 `5ba82e0`

> 30행 합의 대기 표시(5ba82e0)와 미분류 기준(95afb8a) 확인했어요. #80·#83과 내용이 맞아요. 승인합니다.

<a id="review-80"></a>
## #80 feat: R3 급식 메뉴 식품군 이름 규칙 초안(#79 기본 A)

### COMMENTED · 2026-11-27T03:03:51Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/80#pullrequestreview-6082927137) · 커밋 `8090482`

> R2(박서현) 리뷰예요. #83(A4 점심 식품군 안내)이 이 결과를 그대로 쓰기 때문에, 브랜치(8090482)에서 흔한 급식 메뉴 이름으로 `food_groups_by_rule`을 직접 돌려 봤어요. 테스트 397개 통과도 확인했어요.
>
> ## 1. 맛 이름이 앞에 붙은 우유·요구르트가 과일로 잡혀요 (고쳐 주시면 좋겠어요)
> `startswith("우유"/"요구르트"/"요거트")`만 막고 있어서, 맛이 **앞에** 오는 이름은 과일이 같이 붙어요.
>
> ```text
> 바나나우유   → ('과일', '유제품')
> 딸기우유     → ('과일', '유제품')
> 딸기요거트   → ('과일', '유제품')
> 메론빵       → ('곡류', '과일')
> ```
>
> A4에서는 점심에 과일이 있었다고 보고 '저녁에 더해 볼 식품군'에서 과일을 빼게 돼요. 코드 주석("flavoured milk/yogurt: not a fruit serving")과도 어긋나요.
> **제안:** 유제품 단어(`우유`·`요구르트`·`요거트`·`요플레`)가 들어 있으면 `유제품`만 돌려주기. `빵`이 들어 있으면 과일은 빼기(메론빵·딸기잼빵).
>
> ## 2. `떡갈비` 예외가 정확히 같은 이름일 때만 적용돼요
> `떡갈비(국내산)`은 `('단백질',)`로 잘 나오지만, `떡갈비구이`는 `('곡류', '단백질')`이에요. `콩나물`처럼 이름 안에 `떡갈비`가 들어 있으면 `떡`을 무시하는 처리가 맞을 것 같아요.
>
> ## 3. 사소한 점 (선택)
> - `_GROUP_KEYWORDS[2][1]`이 순서(유제품·곡류·단백질…)에 기대고 있어요. `dict(_GROUP_KEYWORDS)["단백질"]`처럼 이름으로 꺼내면 순서를 바꿔도 깨지지 않아요.
> - `짜장면`·`카레라이스`·`토마토`는 `None`이에요. 추측하지 않는 방향이라 괜찮고, 넣을지는 R5 검수 때 정하면 될 것 같아요.
>
> ## 그대로 좋은 점
> - 규칙 초안을 `food_group_source: "rule"`로 표시하고 `main_category`·`cooking_type`를 비워서 급식 겹침 필터가 바뀌지 않는 점이 좋아요.
> - #83은 홍주님 리뷰대로 `mapping_failed` 점심도 안내에 넣도록 고쳤어요(9087ff8). 그래서 이 PR이 머지되면 사전 밖 메뉴도 A4에 바로 나와요.
>
> 1·2만 고쳐 주시면 승인할게요.

<a id="review-83"></a>
## #83 feat: R2 A4에 확인된 점심 기준 '저녁에 더해 볼 식품군' 전달

### COMMENTED · 2026-11-27T03:03:01Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/83#pullrequestreview-6082922069) · 커밋 `f8e3ef0`

_본문 없음_

- [backend/app/graphs/menu_choice.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/83#discussion_r4715266675) · 2026-11-27T03:03:01Z

> 반영했어요(9087ff8). `state.get("lunch_food_groups") or lunch_food_groups(None)`로 바꿔서, 필드가 생기기 전에 A4에서 대기하던 작업은 일반 안내(`status: "none"`)로 재개해요. 회귀 테스트 `test_a4_without_lunch_field_falls_back_to_general_guide`를 추가했고, 수정 전 코드에서는 실패하는 것을 확인했어요.

### COMMENTED · 2026-11-27T03:09:10Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/83#pullrequestreview-6082957540) · 커밋 `9087ff8`

_본문 없음_

- [backend/app/graphs/menu_choice.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/83#discussion_r4715295666) · 2026-11-27T03:09:10Z

> 확인했어요. 지적하신 대로 지금 `develop`의 `build_school_meal`은 사전 밖 메뉴에 `food_groups: None`을 돌려줘요.
>
> 다만 이름 규칙은 R3 담당이라 R3 #80이 `build_school_meal` 안에서 채우기로 했어요(`food_group_source: "rule"`). 이 PR(R2)에서 규칙을 따로 두면 규칙이 두 곳에 생기므로 여기서는 만들지 않을게요.
>
> 이 PR은 이미 `food_group_source: "rule"`과 `mapping_failed` 점심을 받도록 되어 있어서(9087ff8), #80이 머지되면 코드 수정 없이 A4에 전달돼요. #80 머지 후 실제 `build_school_meal` 결과를 `lunch_food_groups`에 넣는 연결 테스트를 이 PR에 추가할게요.

<a id="review-91"></a>
## #91 fix: R3 후보 정렬의 빠진 식품군 0 처리, 승인 결과에 메뉴 이름·도전 채소·식품군 추가

### APPROVED · 2026-11-27T06:30:06Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/91#pullrequestreview-6084378641) · 커밋 `a30d998`

> 홍주님, R2 관점에서 `a30d998`을 검토했습니다.
>
> - 기록은 있지만 특정 식품군이 빠진 경우 0회로 정렬하고, 기록이 없을 때는 식품군 정렬이 중립인 것을 확인했습니다.
> - `recheck_plan`의 메뉴 이름·도전 채소·식품군을 로컬 A9 연결로 전달한 뒤, 서버 `plan_id`를 테스트 값으로 붙였을 때 #88의 그래프 B가 B1 식후 확인까지 시작했습니다. 메뉴에 없는 도전 채소는 `null`로 반환하는 테스트도 확인했습니다.
>
> #91 브랜치에서 전체 백엔드 테스트 428개와 Ruff 검사·포맷이 통과했습니다. R2의 A9 전달 변경과 R6의 실제 `plan_id` 발급은 별도 연동으로 진행하면 됩니다.

<a id="review-140"></a>
## #140 feat: 가구 상세 조회와 구성원 별칭 추가

### APPROVED · 2026-11-30T06:32:20Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/140#pullrequestreview-6107795299) · 커밋 `c0cfea9`

> R2(박서현) 리뷰예요. 그래프·작업 원장 관점에서 병합을 막을 문제는 없어요. 승인합니다.
>
> **확인한 것**
> - 활성 부모만 목록을 보고, 활성 `member`는 `403`, 철회자·외부인·없는 가구는 `404`로 구분돼요. `ORDER BY roster.created_at, roster.user_id`는 `created_at`이 `DATETIME(6)`라 순서가 안정적이에요.
> - 그래프 B는 B1·B2에 `member` 응답을 허용하지만(#87), 구성원 **목록** 조회를 부모만 하는 것과 충돌하지 않아요. 승인·알레르기 수정은 부모만 한다는 원칙과도 맞아요.
> - 실명 대신 `nickname` 별칭을 쓰는 방향이 개인정보 원칙과 맞아요.
>
> **작은 사항 (선택, 병합 후 해도 돼요)**
> 1. `read_household_detail`은 DB의 `role`을 그대로 돌려줘서, 예상 밖 값이면 응답 모델(`Literal`) 검증에서 `500`이 돼요. `membership_reader`처럼 `parent`/`member`가 아니면 `ValueError`로 바꾸면 지금 `except`에서 `503`으로 정리돼요.
> 2. `except (MySQLError, OSError, KeyError, ValueError)`의 `KeyError`는 코드 오류도 `503 HOUSEHOLD_STORE_UNAVAILABLE`로 덮을 수 있어요. 필요한 경우만 남기면 장애 원인 찾기가 쉬워요.
> 3. 본문에 적으신 대로 `docs/06_배포설계.md` §5 3단계에 마이그레이션 `006` 추가가 필요해요(문서 갱신 필요).

<a id="review-152"></a>
## #152 feat: 접시 사진 달력용 자르기와 원본 정리 추가

### COMMENTED · 2026-12-01T00:22:38Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/152#pullrequestreview-6122954653) · 커밋 `bddb547`

> R2(박서현) 리뷰예요. Tool 자체에서 병합을 막을 문제는 없어요. 다만 그래프 B 연결은 아직 안 돼 있어서, R6 질문에 대한 답과 함께 정리할 점을 남깁니다.
>
> **확인한 것**
> - 업로드 때 `exif_transpose` 뒤 `cv2.imencode`로 메타데이터 없이 다시 저장하므로, R1 계약(`plate_vision.md`)의 "방향 보정된 입력 기준" 좌표와 저장 원본의 좌표계가 같아요. 자른 이미지도 EXIF 없이 저장돼요.
> - `stored → finalizing → finalized`, 달력 키를 DB에 먼저 기록한 뒤 원본 삭제, `IfNoneMatch="*"`로 재업로드 방지, 처리 중 콘텐츠 URL 차단까지 재시도에 안전해 보여요.
>
> **R6 질문 답: 그래프 B 연결은 아직이에요 (R2 후속)**
> - 지금 그래프 B의 Tool은 `finalize_plate_image(image_id)`, 기한 경로는 `cleanup_plate_image(image_id)`로 인자가 하나예요(#126). `household_id`·`s3`·`bucket`은 Worker 어댑터가 묶으면 되지만, `crop`은 그래프가 넘겨야 해요.
> - 그런데 지금 `read_plate_state`는 `{"plate_state"}`만 돌려주고, 그래프 B 상태에 crop을 저장하지 않으며, `deadline_record()`도 crop을 주지 않아요.
> - R2 후속으로 고칠게요: `read_plate_state`가 `calendar_crop`도 돌려주고, 그래프 B가 B3를 통과한 사진에만 저장하고, B6와 기한 경로 모두 `finalize_plate_image(image_id, calendar_crop)`로 넘기게요.
> - 같은 후속에서 R2 쪽 값 이름도 맞출게요. R1 계약은 `remaining_state`가 `unchanged`·`reduced`·`almost_none`·`indeterminate`인데, 그래프 B는 `as_is`·`reduced`·`almost_gone`·`unknown`만 받아서 지금은 `unchanged`·`almost_none`이 `unknown`으로 바뀌어요.
>
> **수정 부탁 (설계 확인): crop이 `null`일 때 원본이 남아요**
> - `finalize_plate_image`는 `CalendarCrop`이 필수라, crop이 `null`(접시 여러 개, Vision 실패)이면 부를 수가 없고 사진이 `stored`로 계속 남아요. #87에서 정한 "원본은 기록 저장 뒤 삭제"와 어긋나요.
> - `crop: CalendarCrop | None`을 받아 `None`이면 달력 이미지 없이 원본만 지우고 `finalized`(달력 키 없음, 달력에 사진 없음)로 끝내는 경로를 제안드려요. 지금은 두 번째 트랜잭션의 `Calendar photo was not recorded` 때문에 이 경로가 막혀 있어요.
> - 형식이 틀린 crop은 `CalendarCrop`에서 `ValueError`가 나서 같은 문제가 생기니, 어댑터(또는 그래프)는 잘못된 crop을 `None`으로 바꿔 넘길게요.
>
> **작은 사항 (선택)**
> - S3 get/put/delete가 `FOR UPDATE` 잠금을 잡은 채 실행돼요. 사진 한 행만 잠그니 시연에는 괜찮아 보여요.

<a id="review-155"></a>
## #155 feat: 식단표 원본 삭제와 접시 사진 자르기 실패 처리

### COMMENTED · 2026-12-01T01:20:09Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/155#pullrequestreview-6123482353) · 커밋 `38a4857`

> R2(박서현) 리뷰예요. 그래프 B·C 연결 관점에서 병합을 막을 문제는 없어요. 최신 develop(#156)과도 충돌 없고 CI 통과 확인했어요.
>
> **확인한 것**
> - **그래프 C 연결과 맞아요:** 그래프 C Protocol은 `delete_schedule_image(image_id) -> {"deleted": bool}`이고, 저장 성공 뒤와 판독 불가 종료 때 불러요. 새 Tool은 `household_id`·`s3`·`bucket`만 어댑터가 묶으면 같은 반환(`{"deleted": True}`)이라 그대로 연결돼요(#100).
> - **식단표 삭제:** `meal_schedule`만 대상으로 하고 `FOR UPDATE` 뒤 `deleting`으로 먼저 커밋해 콘텐츠 URL을 막고, S3 실패 시 같은 ID로 재시도, `deleted`면 S3 호출 없이 끝나는 흐름이 재시도에 안전해요. `original_object_key`가 `NOT NULL`이라 `deleting`에 멈추는 경우도 없어요.
> - **접시 1픽셀 미만 처리(#154 리뷰 후속):** `PlateCropTooSmall`을 따로 잡아 `deleting`을 먼저 기록하고 원본을 지우니, 같은 좌표로 재시도해도 더 이상 `finalizing`에 갇히지 않아요. 두 번째 UPDATE에 `AND status = previous_status`를 넣은 것도 동시 실행에 안전해요.
>
> **작은 사항 (선택, 병합 후 해도 돼요)**
> 1. `_lock_plate`가 `deleting`도 받게 되면서, 부모가 접시 사진 삭제(#151)를 시작했고 달력 키가 이미 있는 경우 `finalize_plate_image`가 `{"status": "deleting"}`을 돌려줘요. #152에서 정한 반환은 `finalized | deleted`라서, 문서에 `deleting`(부모 삭제 진행 중)을 추가하거나 이 경우를 `deleted`로 돌려주면 좋겠어요. 그래프 B는 반환값으로 분기하지 않아서 동작에는 영향이 없어요.
> 2. 자르기 중 `PlateCropTooSmall` 말고 다른 `ValueError`(예: 저장 원본이 JPEG가 아님)가 나면 여전히 `finalizing`에 남아요. 업로드가 JPEG로 다시 저장하니 드물겠지만, `#102` 회수 작업에서 이 상태도 함께 다뤄 주시면 좋겠어요.

<a id="review-162"></a>
## #162 feat: 부모 확인 급식 저장과 중복 방지 추가

### COMMENTED · 2026-12-01T02:21:43Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/162#pullrequestreview-6124044550) · 커밋 `9d66219`

> R2에서 C7 호출을 확인했습니다. `save_school_meals(source_id, rows, job_id)`의 인자와 부모 확인 행 형식이 맞습니다. 최신 커밋에서 같은 작업 재실행 시 중복 저장을 막고, 예전 확인이 늦게 도착해도 최신 확인값을 유지하는 것도 확인했습니다.
>
> **C7의 `saved_count` 의미를 맞추면 좋겠습니다.** 더 최신 확인이 이미 있으면 저장 함수는 기존 값을 유지하고 정상 반환하지만, C7은 요청한 행 수를 그대로 `saved_count`로 반환합니다. 예를 들어 늦게 도착한 행 1개가 모두 건너뛰어져도 `saved_count: 1`이 됩니다. R2·R6에서 이 값을 처리한 입력 행 수로 쓸지 실제 반영 행 수로 쓸지 합의하면 좋겠습니다. 처리한 입력 행 수라면 결과 이름이나 계약에 그 뜻을 명시하고, 실제 반영 행 수라면 저장 Tool에서 적용 건수를 반환해 C7이 사용하도록 맞출 수 있습니다.
>
> PR 본문의 “늦게 저장된 예전 확인이 최신 확인을 덮을 수 있음”과 “011 배포 문서 추가”는 최신 diff에 반영됐으니 체크 항목도 갱신해 주세요.

<a id="review-167"></a>
## #167 feat: NEIS 중식 조회 Tool 추가

### COMMENTED · 2026-12-01T03:37:32Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/167#pullrequestreview-6124711891) · 커밋 `0f444ad`

> R2(박서현) 리뷰예요. 그래프 C 연결 관점에서 병합을 막을 문제는 없어요. CI 통과, 최신 develop(#166)과 충돌 없음 확인했어요.
>
> **확인한 것**
> - **그래프 C와 형식이 맞아요:** C1 `lookup`은 `fetch_neis_meals(source_id, start, end)` → `{"status", "rows"}`를 받아 `ok`·`cached`·`unavailable`로 나누고, 행마다 `source_id`가 요청과 같은지 다시 봐요. 반환 행(`source_id`·`date`·`meal: "lunch"`·`items[{menu, allergy_numbers, raw}]`)이 `draft_from_neis`가 읽는 필드와 같아요. `confirmed`를 붙이지 않아 C6 부모 확인을 거치는 것도 PM 결정(#52)과 맞아요.
> - **알레르기 번호:** `parse_neis_dishes`를 그대로 써서 번호 없음·판독 불가는 `null`(미확인)로 유지돼요(기획서 23쪽, "모름을 없음으로 처리하지 않기").
> - **요청 검사:** 다른 학교·다른 끼니·범위 밖·중복 날짜 행이 섞이면 전체를 `unavailable`로 돌려 다른 학교 급식이 저장될 일이 없어요. `date.fromisoformat`이 `20261201`도 받는 점을 `isoformat()` 비교로 막은 것도 좋아요.
> - **키 보호:** 키는 서버 환경변수에만 있고, 실패 로그는 예외 종류만 남겨 URL 속 키가 로그에 안 남아요(테스트로 고정).
>
> **수정 부탁 (문서 중복)**
> - #166이 먼저 병합돼서 `saved_count` 설명이 state.md 7절에 이미 있어요(0건이면 화면은 "이번 요청으로 변경된 급식이 없어요", R5 지훈님 확인). 이 PR의 12절 추가 문단은 같은 내용이라, "C7 `saved_count`의 뜻과 0건 처리는 7절 C 급식 등록 결과를 따른다" 한 줄로 바꾸거나 빼 주시면 두 곳이 갈라지지 않아요. 본문에 적어 주신 대로 정리 부탁드려요.
>
> **작은 사항 (선택)**
> 1. 메뉴를 읽을 수 없는 날이 **하루만** 있어도(`DDISH_NM`이 비어 있음 등) 기간 전체가 `unavailable`이 돼요. `draft_from_neis`는 메뉴가 없는 행을 `needs_review` 칸으로 부모에게 보여 주도록 이미 되어 있어서, 학교·끼니·날짜가 맞는 행은 `items: []`로 넘기고 부모 확인에 맡기는 편이 한 달 급식을 통째로 잃지 않아요. 학교·끼니 불일치는 지금처럼 전체 거절이 맞아요.
> 2. "제공 데이터 없음(`INFO-200`)"은 `ok` + 빈 목록이라 그래프 C 결과가 `lookup_status: "unavailable"`로 조회 실패와 같아 보여요. 화면(R4)에서 "급식 정보 없음"으로 같이 안내해도 괜찮다면 그대로 두셔도 돼요. 구분이 필요하면 R2가 그래프 C 결과에 `no_data`를 따로 둘게요.
> - 참고: NEIS 실패 시 부모가 확인한 같은 학교·날짜·끼니 저장값을 쓰는 `cached` 경로는 본문대로 #99 후속이죠. 그전까지는 실패하면 '급식 정보 없음'으로 계속돼요.

### COMMENTED · 2026-12-01T03:48:47Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/167#pullrequestreview-6124794132) · 커밋 `8734eb4`

> R2 추가 확인입니다. 최신 커밋에서 NEIS Tool을 그래프 C에 직접 연결하고 `INFO-200`을 모의 응답으로 넣었습니다. Tool은 `{"status":"ok","rows":[]}`를 반환하지만 현재 그래프 결과는 `{"status":"approved","lookup_status":"unavailable"}`입니다.
>
> NEIS Tool의 기존 계약은 유지하고, R2 후속 변경에서 성공한 빈 결과를 `lookup_status: "no_data"`로 전달하겠습니다. 이 경우 부모 확인 대기나 급식 저장은 시작하지 않습니다. 실제 조회 실패는 `unavailable`, 확인된 저장값 대체 조회는 #99의 `cached`로 유지합니다. 메뉴가 빈 개별 날짜를 부모 확인으로 넘기는 수정도 최신 커밋에서 확인했습니다.

<a id="review-170"></a>
## #170 feat: 가족 메뉴 컨텍스트와 급식 대체 조회 추가

### COMMENTED · 2026-12-01T05:45:16Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/170#pullrequestreview-6125791112) · 커밋 `12f94dd`

> R2에서 최신 커밋 `12f94dd`에 대해 CodeRabbit이 지적한 A7 경로를 별도로 재현했습니다.
>
> **[P1] A7 대체 메뉴 검색에도 최신 알레르기 조건을 적용해 주세요.** A1 조회 뒤 달걀 알레르기가 추가됐다고 가정하면, A8은 `allergies: ["egg"]`로 재검사해 `allergen_hit`을 받고 A7로 넘어갑니다. 이때 `suggest_alternatives`에 실제로 전달된 값은 A1의 `allergies: []`였고, 그래프는 `choose_alternative` 대기에 도달했습니다. A9가 최종 승인을 다시 검사하더라도, 그 전에 새로 등록된 알레르기와 충돌하는 메뉴가 대체 후보로 표시될 수 있습니다.
>
> A8을 거쳐 돌아오는 경우와 재료 부족 등으로 A7에 바로 들어오는 경우 모두 같은 검사를 받도록, A7 검색 전에 최신 `allergy_status`와 `allergies`를 조회해 적용해 주세요. 기존 확인 정보는 유지하고, A1 뒤 알레르기가 추가됐을 때 해당 메뉴가 A7 후보에 표시되지 않는 회귀 테스트를 부탁드립니다.
>
> NEIS 정상 빈 응답이 대체 조회를 타지 않는 점과, 실제 실패 시 저장값을 가구·학교·날짜·중식으로 제한하는 경로도 확인했습니다. 관련 로컬 테스트 133개 통과했습니다.

### COMMENTED · 2026-12-01T06:08:25Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/170#pullrequestreview-6126010675) · 커밋 `bd37385`

> @HJin-00 현진님, R2(박서현)입니다. 최신 커밋 `bd37385` 기준으로 다시 확인했어요. **막는 문제는 없고, 병합해도 되는 상태라고 봅니다.**
>
> ## 이전 지적 반영 확인
> - **[P1 해결] A7 대체 메뉴 검색:** `23d34f8`에서 `suggest_alternatives`도 `_with_latest_allergies`를 거쳐요. A8을 거쳐 들어오는 경우와 A7에 바로 들어오는 경우(`through_a8` 두 값)를 모두 테스트하고, 조회 인자(가구·날짜)와 조회 횟수도 단언해요.
> - **A8 라벨 확인:** `bd37385`에서 `resolve_ingredients`도 대기 중 바뀐 알레르기(모름 → `["대두"]`)로 `apply_ingredient_resolutions`를 호출해요.
> - **필드가 빠졌을 때:** `allergy_status`가 없으면 `unknown`으로 처리해서, 모름이 없음으로 바뀌지 않아요(원칙과 일치).
>
> ## 확인한 것
> - `read_profile_menu_conditions`는 구성원 전원이 known일 때만 `known`이고, 아니면 `unknown`이에요. 동의 철회나 미입력이 A7~A9에 모두 반영돼요.
> - 급식 대체 조회는 NEIS가 `unavailable`일 때만 동작해요. 정상인데 비어 있는 응답은 저장값을 보지 않아요. 저장값은 가구·학교·날짜·중식이 모두 같은 행만 읽고, `school_meal`은 `confirmed_at NOT NULL`이라 부모가 확인한 행만 있어요. CLAUDE 원칙("NEIS 실패 시 부모 확인·학교·날짜·끼니 일치 저장값만")과 맞고, 저장값도 없으면 `unavailable`로 돌아가서 '급식 정보 없음'으로 계속돼요.
> - `build_menu_context`의 직전 7일 집계는 오늘 점심과 저녁을 빼고, 다른 아이의 기록도 빼요(테스트 확인).
> - 로컬에서 PR 머리 커밋 기준 `pytest` **809개 통과**(2개 건너뜀), CI의 Backend·Docker 검사도 통과했어요.
>
> ## 병합 뒤 #95에서 같이 보면 좋을 것 (막지 않음, 제안)
> 1. **A7·A8·A9마다 `load_menu_context`를 전부 다시 불러요.** 운영 어댑터가 `build_menu_context`로 이 호출을 처리하면, 재검사마다 급식 7일 조회와 주간 균형 집계를 다시 하게 돼요. 이 시점에 필요한 건 알레르기 두 필드뿐이라, 어댑터에서 프로필 조건만 읽는 가벼운 경로를 두거나 나중에 `load_allergy_conditions` 같은 Tool로 나누는 방법이 있어요. 그래프 쪽에서 나누는 게 필요하면 R2가 맡을게요.
> 2. **함수 형태가 달라요.** 그래프는 `load_menu_context(household_id, meal_date)`로 호출하는데, `build_menu_context`는 `child_id`·`school_source_id`·`dinners`·`favorite_menu_ids`·`recent_menu_ids`·`conditions`를 더 받아요. #95 어댑터가 이 값들을 가구 데이터에서 채운다는 걸 #95 본문에 한 줄 남겨 주시면, 통합 시연(#125) 준비할 때 헷갈리지 않을 것 같아요.
> 3. **여러 날짜 조회에서 일부만 저장돼 있으면** `cached`에 그 날짜들만 담겨요. 그래프 A는 하루만 조회해서 지금은 영향이 없어요. 기간 조회에 쓸 때는 빠진 날을 '급식 정보 없음'으로 다룬다고 적어 두면 좋겠어요.

<a id="review-173"></a>
## #173 feat: R3 대체 상품 검사 check_substitute_product 추가 (#112)

### COMMENTED · 2026-12-01T06:22:47Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/173#pullrequestreview-6126157470) · 커밋 `9abb068`

> **[P1] 빈 알레르기 번호 목록도 미확인으로 처리해 주세요.**
>
> 최신 커밋 `9abb068`에서 대두 알레르기가 등록된 가구에 원본 번호와 플래그가 모두 빈 배열인 상품을 넣으면 A4a 검사 결과가 `ok: true`입니다. 번호를 `null`로 바꾸면 같은 상품이 `label_unconfirmed`로 보류되는 것을 로컬에서 확인했습니다. 계약에서는 빈 값·파싱 실패를 `null`(미확인)로 취급하므로, 어댑터에서 빈 배열이 넘어와도 후보에 올라가지 않게 막아야 합니다.
>
> `allergy_numbers: []`와 `flagged_allergens: []` 조합에서도 `ok: false`와 `label_unconfirmed`를 확인하는 회귀 테스트를 부탁드립니다. 기존 전체 백엔드 테스트는 837개 통과, 2개 건너뜀입니다.

### APPROVED · 2026-12-01T06:29:59Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/173#pullrequestreview-6126227316) · 커밋 `04dc876`

> R2 재검토했습니다. 커밋 `04dc876`에서 대두 알레르기가 등록된 가구에 알레르기 번호와 플래그가 모두 빈 배열인 상품을 다시 넣었습니다. `ok: false`, `label_unconfirmed`, 사유 `allergy_numbers_empty`를 확인했습니다. 추가 회귀 테스트를 포함한 전체 백엔드 테스트 839개 통과, 2개 건너뜀입니다. GitHub 백엔드와 Docker 검사도 통과했습니다. 이전 리뷰에서 요청한 수정이 반영되어 승인합니다.

<a id="review-178"></a>
## #178 feat: 그래프 A·C Worker Tool 어댑터 연결

### COMMENTED · 2026-12-01T07:25:39Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/178#pullrequestreview-6126775439) · 커밋 `9f7a3e0`

> R2 관점에서 최신 커밋 `9f7a3e0`을 검토했습니다. A·C Tool 어댑터를 통합 환경에서 검증하는 범위에서 병합을 막을 문제는 찾지 못했습니다.
>
> - A: 기본 카탈로그에서 검수 후보가 없으면 `held(no_candidate)`로 끝납니다. C001 검수 테스트 자료를 주입한 경우에는 같은 작업이 `choose_menu`까지 도달합니다. #125의 첫 서버 시연에는 격리 환경에 C001 테스트 카탈로그를 넣는 준비가 필요합니다.
> - C: NEIS 대체 조회에 선점된 작업의 가구 ID를 쓰고, 저장 건수 `0`을 C7에 그대로 전달하는 것을 확인했습니다. 식단표 사진은 소유권·Vision 연결 전까지 삭제 완료로 보고하지 않습니다.
> - A4a 상품 조회와 사진 판독은 현재 어댑터에서 비활성입니다. 운영 활성화 전에는 #95의 실제 큐→Worker 검증과 #102 복구 확인이 남아 있습니다.
>
> 로컬 전체 백엔드 898개 통과, 2개 건너뜀. GitHub 백엔드·Docker 검사 통과를 확인했습니다.

<a id="review-180"></a>
## #180 feat: 저녁 계획 인원수 반영 및 Worker NEIS 설정 추가

### COMMENTED · 2026-12-01T08:01:33Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/180#pullrequestreview-6127164448) · 커밋 `add310b`

> **[P2] 승인 화면과 최종 계획에 동일한 가구 인원수를 적용해 주세요.**
>
> #180부터 Worker가 가구 프로필의 인원수를 `conditions.servings`에 전달하면서, 작업 도중 프로필이 변경되면 A8과 A9가 서로 다른 인원수로 계산할 수 있습니다. [A8](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/add310b23d2b51293c7e8c9b8d965d3fd07ff3c6/backend/app/graphs/graph_a.py#L432-L436)은 최초 조건에서 알레르기만 갱신하고, [A9](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/add310b23d2b51293c7e8c9b8d965d3fd07ff3c6/backend/app/graphs/graph_a.py#L525-L552)는 최신 가구 조건으로 다시 계산합니다.
>
> Graph A 테스트 도구에서 최초 조회는 성인 2명·아동 1명, A8과 A9 조회는 성인 1명·아동 2명으로 재현했습니다. 승인 화면에는 2/1이 표시됐고, 승인 후에는 1/2로 `approved`가 반환됐습니다. 부모가 확인한 분량과 최종 재료·장보기 계산이 달라질 수 있습니다.
>
> A8에서 최신 `servings`를 반영하고, A9 재검사에서 화면에 표시한 인원수와 달라지면 갱신한 계획을 다시 확인받도록 부탁드립니다. A8 진입 전 변경과 승인 대기 중 변경을 각각 회귀 테스트로 확인하면 좋겠습니다.

<a id="review-185"></a>
## #185 chore: #125 시연용 Mock 성분표 팩토리 추가

### COMMENTED · 2026-12-02T00:32:16Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/185#pullrequestreview-6142728579) · 커밋 `2de8f2f`

> @HJin-00 현진님, R2(박서현)입니다. 최신 커밋 `2de8f2f` 기준으로 확인했어요. **막는 문제는 없고, 병합해도 되는 상태라고 봅니다.**
>
> ## 직접 돌려 본 것 (Windows, 메모리 원장)
> PR의 `demo_tools_factory.py` + C001 시연 카탈로그로 그래프 A를 끝까지 돌렸어요(가구 조건 조회만 테스트 값).
>
> | 경우 | 결과 |
> | --- | --- |
> | Mock 증빙으로 `resolve_ingredients` 응답 | `approve_plan` → `approved` ✅ |
> | 승인 결과의 `ingredient_resolutions[].product_id` | `mock:soy_sauce`·`mock:oil`·`mock:gochujang` → **결과만 봐도 Mock 경로인지 구분돼요** ✅ |
> | 성분표 확인 대기 중 `밀` 알레르기 등록 후 같은 Mock 증빙으로 응답 | `held(no_safe_menu)`, 승인 0건 ✅ (Mock이 알레르기 재검사를 우회하지 않음) |
> | 기본 팩토리 | 그대로 `held(needs_confirmation)` ✅ |
>
> ## 확인한 것
> - **운영 분리:** 팩토리가 `infra/`에만 있어 백엔드 이미지에 없어요. 운영 Worker가 실수로 이 경로를 가리켜도 import가 실패해 작업이 시작되지 않아요(조용히 Mock으로 승인되지 않음).
> - `MOCK_PRODUCT_ALLERGENS`가 카탈로그 원재료 알레르기를 모두 포함하는지 테스트(4번)로 고정한 점 좋아요. 식용유를 카놀라유로 가정한 것도 README에 적혀 있어요.
>
> ## 제안 (막지 않음)
> 1. **3번 테스트 이름과 검증 범위:** `test_demo_proofs_do_not_open_a_menu_with_a_registered_allergen`은 처음부터 `대두`가 등록돼 A1 `no_candidate`로 끝나서, Mock 증빙까지 가지 않아요. 위 표처럼 **성분표 확인 대기 중 알레르기를 등록한 뒤 Mock 증빙으로 응답해도 승인되지 않는** 경우를 하나 더 두거나, 이름을 "A1에서 제외"로 맞추면 의도가 분명해질 것 같아요.
> 2. **README 예시의 `"expected_version": 0`:** 복사해서 그대로 보내면 `409`가 나요. `<작업 조회의 version>`처럼 자리 표시로 바꾸면 헷갈리지 않을 것 같아요.
>
> ## R2가 이어받을 것 (앱 시연용 `product_id`)
> 본문의 "대기 화면에 `product_id`가 실리지 않는다"는 원인을 확인했어요. 그래프 A는 R3 확인 항목에 `product_id`가 있으면 대기 화면에 그대로 싣도록 이미 돼 있는데(`_resolution_items`), R3 `label_unchecked` 항목에 현재 제품 ID가 들어오지 않아서 비어 있어요(Mock 팩토리가 `current_product_ids`를 채워도 마찬가지).
> - 원칙("A8에서 제품 미지정 시 표시 확인 요청")상으로도 부모가 **어떤 제품의 표시를 확인하는지** 화면에 보여야 해서, 이건 시연만의 문제가 아니라고 봐요.
> - @nahongju1 홍주님과 `label_unchecked`에 현재 `product_id`를 싣는 방향으로 맞춰 볼게요. 이 PR과는 별도로 진행하면 돼요.

<a id="review-187"></a>
## #187 fix: R3 A8 성분표 확인 항목에 현재 product_id 싣기 (#186)

### CHANGES_REQUESTED · 2026-12-02T01:18:39Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/187#pullrequestreview-6143153103) · 커밋 `1e7dec1`

> 홍주님, #186에서 이야기한 제품 ID 예외도 #187에 함께 반영해 주세요.
>
> 현재 `menu_tools.py`에서 `target.get("product_id")`가 우선이라, 현재 제품 ID는 없고 `product_facts`만 남아 있을 때 원본 제품의 ID가 화면에 표시될 수 있습니다. 이때 `label_checked_ok`도 선택할 수 있지만, 제출하면 현재 제품 검증에서 거절됩니다.
>
> `label_unchecked.product_id`는 `current_product_ids`에서만 가져오도록 부탁드립니다. 현재 제품 ID가 없으면 `product_id: null`, `allowed: ["exclude", "unresolved"]`로 반환하고, `facts_doubts`는 그대로 유지하면 됩니다. `product_facts`만 있는 경우에 이 동작을 검증하는 회귀 테스트도 #187에 같이 넣어 주세요.

### APPROVED · 2026-12-02T01:23:02Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/187#pullrequestreview-6143196954) · 커밋 `5a53e79`

> 홍주님, `5a53e79` 반영 확인했습니다. 현재 제품 ID가 없고 `product_facts`만 있는 경우에도 `product_id: null`과 `exclude`·`unresolved`만 내려오고, `facts_doubts`는 유지됩니다. 이 경우를 다루는 회귀 테스트와 시연 팩토리 테스트를 포함해 관련 테스트 41개가 통과했고, 최신 커밋의 백엔드·Docker CI도 모두 통과했습니다.
>
> 수정 요청 건은 해결돼 승인합니다. Squash merge 부탁드립니다. 병합 후 R2가 #186의 그래프 A 대기 데이터 테스트, 다른 제품 ID 응답의 `422` 검사, `state.md` 반영을 한 PR로 이어가겠습니다.

<a id="review-188"></a>
## #188 fix: 가족 프로필 알레르기 검증과 동의 API 후속 정리

### APPROVED · 2026-12-02T01:33:36Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/188#pullrequestreview-6143289163) · 커밋 `cc2af5c`

> 현진님, R2 검토 완료했습니다. 가구 프로필에 등록한 개별 식재료가 계획의 `required_exclusions`로 전달되고, 검수 메뉴 후보에서 제외되는 경로를 확인했습니다. 승인 대기 중 제외 재료를 추가했을 때도 그래프 A가 최신 조건을 읽어 최종 승인을 보류했습니다.
>
> 프로필 API·메뉴 조건·그래프 A·시연 팩토리 관련 로컬 테스트 233개와 승인 대기 중 제외 재료 변경을 다룬 별도 재현 테스트가 통과했습니다. 최신 커밋의 백엔드 검사와 Docker 스모크 테스트도 통과했습니다. R2 쪽 추가 수정 사항 없이 승인합니다.

<a id="review-192"></a>
## #192 feat: 저녁 계획 승인 저장과 아이별 식후 기록 연결

### APPROVED · 2026-12-02T02:17:59Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/192#pullrequestreview-6143706253) · 커밋 `042c5f5`

> 현진님, R2 검토 완료했습니다. A 승인 결과와 아이별 B1 대기가 한 트랜잭션에 저장되고, B1 첫 응답의 `confirm_meal` 대기 종류를 기준으로 체크포인트가 없을 때 저장된 입력으로 그래프 B를 시작한 뒤 응답을 적용하는 흐름을 확인했습니다. 원장 버전이 달라진 경우도 MySQL 스모크에서 검증합니다.
>
> `042c5f5`에서 기존 승인 스모크에 메뉴 이름을 보완했고, 새 CI의 백엔드 검사와 Docker·MySQL 스모크가 통과했습니다. 같은 커밋의 로컬 백엔드 테스트는 918개 통과, 2개 건너뛰었습니다. R2 승인합니다.
>
> #125에서는 실제 브로커를 거쳐 A 승인 결과의 `plan_id`로 아이별 B1 입력을 보내고 식후 기록까지 이어지는 흐름을 확인하면 됩니다.

<a id="review-195"></a>
## #195 feat: 확정 저녁 계획 목록과 상세 조회 API 추가

### APPROVED · 2026-12-02T03:14:57Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/195#pullrequestreview-6144188968) · 커밋 `50f8c52`

> 현진님, R2 승인합니다. A9의 최종 재검사에서 아이 분량이 0이면 승인 화면과 저장 결과의 팁이 모두 null로 유지되고, 아이 분량이 있으면 해당 메뉴의 팁을 전달하는 경로를 확인했습니다. 기존 계획에 팁이 없는 경우도 상세 응답에서 처리됩니다.
>
> 목록은 식사일·계획 ID를 같은 순서로 정렬하고 커서에도 두 값을 함께 사용합니다. 일반 승인과 대체 상품 상세는 가구 범위 안에서 조회하며, 부모 응답에 있던 개별 확인자·증빙·라벨 해시는 공개 응답 모델에서 제외됩니다. 최신 커밋의 백엔드 및 Docker·MySQL 스모크 CI가 통과했습니다.

<a id="review-196"></a>
## #196 fix: 식후 기록 응답의 수동 재발행 지원

### APPROVED · 2026-12-02T03:36:47Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/196#pullrequestreview-6144350662) · 커밋 `35c3031`

> R2 그래프 B 관점에서 확인했습니다. 수동 재발행은 식후 응답이 이미 저장된 resuming 작업만 선택하므로, 아직 응답하지 않은 아이의 waiting 작업은 그대로 유지됩니다. 기존 저녁 계획의 queued·resuming 선택 조건도 유지됩니다. MySQL 스모크에서 같은 작업을 두 번 발행한 뒤 Worker 두 개 중 하나만 saved가 되고 다음 사진 입력 단계로 한 번만 진행하는 것을 검증합니다. 운영 문서의 점검 SQL도 실제 선택 조건과 일치합니다. 백엔드와 Docker 스모크 CI 통과를 확인했고, 이번 수동 복구 범위에서 수정 요청은 없습니다.

<a id="review-200"></a>
## #200 feat: 식후 미응답 만료와 기존 기록 보존

### CHANGES_REQUESTED · 2026-12-02T05:30:52Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/200#pullrequestreview-6145278012) · 커밋 `9c6d5fc`

> **[P2] 만료할 수 없는 작업이 후속 작업의 만료를 막을 수 있습니다.**
>
> expire_meals.py의 조회는 매번 deadline_at, id 순으로 앞쪽 50건만 가져옵니다. 접시 사진이 있는 B5 또는 체크포인트가 누락된 작업은 롤백되어 같은 기한의 waiting으로 계속 남습니다. 이런 작업이 배치를 채우면 타이머를 반복 실행해도 뒤에 있는 정상 B1·B2 작업은 조회되지 않습니다. 사진 정리를 후속으로 두더라도, 이번 실행에서 실패한 행을 지나 다음 페이지까지 처리하거나 재시도 대상을 별도로 관리해 정상 작업이 계속 만료되도록 해 주세요. 작은 limit으로 앞쪽 실패 행과 뒤쪽 정상 행을 함께 넣는 회귀 검증도 부탁드립니다.
>
> 기존 confirmed·not_eaten 기록과 revision을 보존하고 record_preserved로 표시하는 규칙, 체크포인트의 가구·아이·계획·날짜를 확인하고 실패 시 같은 트랜잭션에서 롤백하는 방향은 R2 계약과 맞습니다.

### APPROVED · 2026-12-02T05:42:39Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/200#pullrequestreview-6145381101) · 커밋 `7fa356e`

> 기존 P2 수정 확인했습니다. 만료 실패 행이 첫 페이지를 채워도 deadline_at과 id 커서가 전진해 뒤쪽 정상 작업을 처리합니다. limit=2에서 앞쪽 실패 2건과 뒤쪽 정상 1건을 검증하는 MySQL 스모크가 추가됐고, 백엔드·Docker 스모크·CodeRabbit 검사도 통과했습니다.

<a id="review-216"></a>
## #216 fix: 저녁 계획 승인 계약과 조회 오류 구분

### APPROVED · 2026-12-02T07:33:59Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/216#pullrequestreview-6146470948) · 커밋 `ac734cc`

> R2 확인했습니다. 승인 응답을 접수하면 202, 작업 버전이 달라 접수할 수 없으면 409 VERSION_CONFLICT를 반환한다는 문구가 실제 재개 API와 일치합니다. 최종 재검사에서 보류되면 작업 조회가 completed / held를 반환하고, 규칙 위반 여부에 따라 reason이 validation_failed 또는 needs_confirmation이 되는 것도 A9와 맞습니다.
>
> 확정 계획 조회는 손상된 저장 데이터에 500 DINNER_PLAN_DATA_INVALID, 저장소 장애에 503을 반환하며 원문을 응답과 로그에 노출하지 않는 것을 확인했습니다. 목록에 정상 행과 손상 행이 섞인 경우와 상세 조회 오류를 검증하는 테스트도 확인했습니다. 백엔드와 Docker 스모크 CI가 통과했습니다.

<a id="review-218"></a>
## #218 feat: R3 도전 채소 102종 목록·검색·직접 추가 검사 (#125)

### APPROVED · 2026-12-02T07:47:34Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/218#pullrequestreview-6146615678) · 커밋 `0d394f9`

> ## R2 리뷰 (박서현) · head `0d394f9`
>
> **승인합니다.** R2 의견(#125)이 반영됐고, 그래프 A1 도전 채소 처리(#198)와 맞아요. 아래 두 가지는 병합을 막지 않는 제안이에요.
>
> ### 확인한 것
> - **R2 의견 반영(`0d394f9`):** `selectable`·`reason`(`allergy_unreviewed`·`menu_pending`)으로 보여 주기와 고르기를 나눴고, 직접 추가는 `pending_review`(검수 대기, 선택 불가)로 바뀌었어요. `check_challenge_vegetable`이 `ok`일 때만 저장 → 저장되는 채소는 항상 가구 조건을 통과한 `verified` 메뉴가 있어서, A1의 `suggest_next_challenge`가 `keep`을 낼 수 있는 값만 들어와요.
> - **실행:** PR 브랜치에서 `pytest tests/planning tests/graphs` 707개 통과(로컬). CI Backend checks 통과, Docker는 진행 중이었어요.
> - **직접 호출해 본 결과(실제 카탈로그):**
>   - 알레르기 없음·아이 1명: `ok`, 102종 모두 `selectable: false`. 실제 메뉴가 모두 `candidate`라 맞는 결과예요.
>   - 대두 알레르기 + 검색 "콩": 콩나물·풋콩은 `hidden`, 완두콩은 목록에 남고 `allergy_unreviewed`(선택 불가)
>   - 직접 추가 "고사리": `pending_review`, `custom: true`
>
> ### 제안 (병합 후 처리해도 돼요)
> 1. **읽을 수 없는 알레르기 이름일 때 상태가 함수마다 달라요.** 같은 조건에서 `challenge_vegetables`는 `allergy_unresolved`, `challenge_options`는 `no_option`이에요. 둘 다 아무것도 고르지 못해 안전 문제는 없지만, 첫 사용 화면에서는 "도전 없이 진행"으로 보이고 알레르기 이름을 고쳐야 한다는 안내가 빠져요. `challenge_options`(필요하면 `suggest_next_challenge`)에도 `allergy_unresolved`를 맞춰 주시면 R4 문구가 하나로 정리돼요.
> 2. **`codes_named_in` 설명 정정.** "완두콩 is held for a soybean-allergic family"라고 돼 있지만, 완두콩은 사전에 있어서 이름 검사를 거치지 않고 사전 경로(`not_ready`, `allergy_unreviewed`)로 가요. 이름 검사는 사전에 없는 이름에만 적용돼요. 지금도 선택 불가라 안전 문제는 없고, 설명만 실제 동작에 맞춰 주세요. 콩과 채소의 대두 코드는 추가분 검수 때 같이 봐 주세요.
>
> ### 확인 필요
> - **시연(R2·R6):** 실제 카탈로그는 `verified` 메뉴가 0개라 모두 선택 불가예요. 시연은 #179 격리 카탈로그(C001 `verified`)에서 브로콜리·당근이 `selectable: true`로 나오는지 R2가 #125 시연 때 확인할게요.
> - **R6:** `pending_review` 접수 원문·상태 저장, `check_challenge_vegetable` `ok`일 때만 저장하는 API(PR 설명대로).

<a id="review-220"></a>
## #220 docs: 급식 결과·식단표 검수·도전 한 입 기획 통합

### APPROVED · 2026-12-02T08:09:46Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/220#pullrequestreview-6146896242) · 커밋 `0565588`

> ## R2 리뷰 (박서현) · head `0565588`
>
> 두 기획 브랜치를 PR 하나로 합쳐 주셔서 감사해요. **승인합니다.** 아래 1번 문구만 고쳐 주시면 좋겠어요(병합을 막지는 않아요). 기준 develop `82b44e6`.
>
> ### 확인한 것
> - **브랜치 통합:** `codex/r5-school-meal-result`와 `codex/r5-challenge-policy-125` 이력이 모두 이 PR에 들어 있어요. develop 대비 문서 7개만 바뀌고 CI 통과, 충돌 없음.
> - **`docs/contracts/state.md` 새 절:** "기획 확정·필드 계약 미확정"으로 구분한 것이 맞아요. 당일 쉬기는 시작 요청 선택 값, 저장된 2주 설정 보존, 쉬는 계획은 B 맛봄 질문 없음 모두 R2 의견·#198 동작과 같아요.
> - **04 C7 문구:** `saved_count`(실제 신규·교체 행 수), 0건도 `approved`, 잘못된 반환값은 `failed`, 삭제 실패는 `cleanup_pending_image_ids`로 재시도 — 그래프 C 구현(`graph_c.py` 303~317행)과 `state.md` C 결과 계약에 맞아요.
> - **05 #125 회귀 검증 과제:** 시험 요구로 적고 실행 결과가 아니라고 구분한 것 좋아요. R2가 통합 테스트로 맡을 항목(당일 쉬기 후 맛봄 질문 없음, 아이 2명 분리, 중복 0건, 후보 0개 뒤 새 작업)과 맞아요.
>
> ### 1. A1 "보류" 문구를 구현과 맞춰 주세요 (`challenge-policy.md` 표 A1·미설정 행)
> - 지금 문구: "keep만 반영, **current_invalid·allergy_unconfirmed는 보류**·부모 확인", "invalid_start는 저장값 복구·확인".
> - 실제 그래프 A1(#198, `backend/app/graphs/menu_choice.py` `dinner_conditions`): `keep`이 아니면 **이번 저녁은 도전 채소 없이 계속 진행**하고, 상태값(`challenge_status`)만 `choose_menu` 화면에 실어 부모에게 안내해요. 저녁 계획 작업을 `held`로 끝내지 않아요.
> - "보류"를 저녁 계획 보류로 읽으면 R4 화면이 달라져서, "**도전만 멈추고 이번 저녁은 도전 없이 진행, 화면에서 부모에게 다시 고르기 안내**"로 바꿔 주시면 좋겠어요. 기획서 28~29쪽에 같은 표현이 있으면 같이 맞춰 주세요.
>
> ### 2. 참고
> - **102종 표현:** "R3 확장 초안이며 선택 가능 102종이 아님"은 지금도 맞아요. 다만 #218 `ca7eef6`에서 R3가 94종 알레르기 코드를 확인하고 R2가 22개 표시 대상과 교차 대조했어요. 그래서 남은 선택 불가 사유는 "검수 메뉴 없음"이에요. 다음 개정 때 반영하면 돼요.
> - **PDF:** 로컬에 PDF 읽기 도구가 없어 28~29쪽 본문은 직접 보지 못했어요. Markdown 기준으로 리뷰했어요.

<a id="review-222"></a>
## #222 docs: 업무 API의 OpenAPI 응답 계약 완성

### APPROVED · 2026-12-02T08:28:45Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/222#pullrequestreview-6147142673) · 커밋 `ecc3675`

> ## R2 리뷰 (박서현) · head `ecc3675`
>
> **승인합니다.** 런타임 동작 변경 없이 OpenAPI 선언과 회귀 테스트만 더한 PR이고, 선언한 오류 상태가 코드와 맞아요. 아래 한 가지는 병합을 막지 않는 문구 정리예요.
>
> ### 확인한 것
> - **선언과 실제 오류 대조:** 8개 파일의 `documented_errors(...)`를 각 경로의 `api_error` 상태와 맞춰 봤어요. 동의·프로필 `409`(`expected_version`), 가구 생성 `409`(요청 키), 사진 업로드 `413`·`415`(`tools/images/validation.py`의 `ImageRejected`), 계획 조회 `500`(#216 `DINNER_PLAN_DATA_INVALID`), 인증 경로의 `401`·`503`까지 선언과 실제가 같아요. `422`는 #219 공통 처리로 들어가요.
> - **#221 테스트 이동:** `test_job_openapi.py`를 지운 대신 `test_openapi.py`에 같은 검사(`JobSnapshot` 성공 모델, `pending_input`·`result`의 `null` 허용)가 그대로 있어요.
> - **`expected_version` 대상:** 동의 변경·프로필 수정·작업 재개 세 곳만 쓰는 것과 문서 문구가 맞아요.
> - CI(Backend checks·Docker) 통과.
>
> ### 문구 정리 (08 API 명세, 병합 후 가능)
> - 오류 형식 문단의 "재개 응답 기한 초과는 `DEADLINE_PASSED`, **제안·R2 확인 필요**"는 이제 확정이에요. 재개 API가 실행기의 기한 검사를 `409 DEADLINE_PASSED`로 내고(#175), 메모리 원장 예외 경로 테스트(#172)와 `state.md` §6 응답 검사 순서(기한 409 → 버전·상태 409 → 종류·내용 422)와도 맞아요. "R2 확인 필요"를 빼 주세요.
>
> ### 리뷰 중 올라온 `ecc3675`
> - 오류 응답에 상태별 설명(`ERROR_DESCRIPTIONS`)을 붙이고, 동의 오류 응답이 OpenAPI 선언과 같은지 테스트를 더했어요. 동작 변경은 없고 이 커밋도 확인했어요.
> - 참고(막지 않아요): `documented_errors`가 `ERROR_DESCRIPTIONS[status]`를 바로 읽어서, 나중에 `422`·`429` 같은 상태를 넣으면 `KeyError`가 나요. 지금 쓰는 8개 상태는 모두 들어 있어요. 새 상태를 넣을 때 설명도 같이 추가하면 돼요.
> - 이 커밋의 CI는 확인 시점에 대기 중이었어요.

<a id="review-225"></a>
## #225 feat: 대기 작업 알림 자동 재발행

### APPROVED · 2026-12-02T09:06:58Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/225#pullrequestreview-6147686969) · 커밋 `de384cc`

> ## R2 리뷰 (박서현) · head `de384cc`
>
> **승인합니다.** 재발행 대상과 Worker 선점 계약이 R2 상태 계약(`docs/contracts/state.md` §5)과 맞아요. 아래 제안은 모두 병합을 막지 않아요.
>
> ### 확인한 것
> - **대상:** `queued`·`resuming`만, `waiting`·`running` 제외. §5의 "`resuming` 일정 시간 초과 → 재등록"과 같고, `running` 회수는 #102로 남긴 것도 맞아요. 그래프 D(`monthly_report`)는 지금 작업 생성 경로가 없어 빠져도 돼요. B는 `waiting`으로 생성되니(#192) 실제 대상은 B `resuming`뿐이고, 저장된 응답으로 첫 응답 때 체크포인트를 만드는 경로(`worker/tasks.py`)도 재발행으로 그대로 동작해요.
> - **중복 알림:** Worker는 `take_resuming_job`(상태 `resuming` + 버전 조건)·`take_queued_job`(상태 `queued`)으로만 선점해서, 같은 알림이 두 번 와도 두 번째는 `skipped`예요(`jobs/execution.py`). 예약 UPDATE도 `id`·`version`·같은 필터로 다시 확인해서, 조회와 예약 사이에 Worker가 가져간 작업은 0행으로 건너뛰어요.
> - **상태·버전 불변:** 예약은 `next_dispatch_at`만 바꾸고 `version`·`updated_at`은 그대로라, 앱이 보는 버전과 "마지막 전이 후 2분" 기준이 흔들리지 않아요. `updated_at`은 모든 경로에서 `UTC_TIMESTAMP(6)`(또는 UTC 변환값)로 써서 필터와 시간대가 맞아요.
> - **앞쪽 행에 막힘 없음:** 예약된 행은 5분 동안 필터에서 빠지고 정렬도 `COALESCE(next_dispatch_at, updated_at)`라, #200 P2 같은 "실패 행이 배치를 채우는" 문제가 없어요.
> - **발행 실패:** 예약을 커밋한 뒤 발행해서, 실패해도 5분 뒤 다시 대상이 돼요(스모크로 확인). CI 통과.
>
> ### 제안 (후속, 작게)
> 1. **재발행 횟수 상한·경고:** Worker가 계속 받지 못하는 `queued` 작업(예: 팩토리 미설정)은 5분마다 끝없이 재발행돼요. 시도 횟수나 첫 예약 시각을 남겨 일정 횟수 뒤 경고 로그를 내면 #102 운영 점검에 도움이 돼요.
> 2. **`next_dispatch_at` 정리:** 상태가 바뀌어도 값이 남아서, 예약 직후 작업이 진행돼 다시 `resuming`이 되면 새 재발행이 최대 5분 늦어질 수 있어요. 정상 경로는 재개 API가 바로 발행하니 영향은 작아요. 필요하면 재개 수락(`accept_response`) 때 `NULL`로 비우는 정도면 돼요.
> 3. **계약 문서:** `state.md` §5 복구 절에 "자동 재등록: 마지막 전이 후 2분이 지난 A·B·C `queued`·`resuming`, 5분 간격, 상태·버전 불변"을 한 줄 넣을게요(R2, 별도 문서 PR).

<a id="review-229"></a>
## #229 feat: R3 분리 없는 메뉴(split: null) 지원

### APPROVED · 2026-12-03T00:14:35Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/229#pullrequestreview-6161410598) · 커밋 `32af735`

> ## R2 리뷰 (박서현) · head `32af735`
>
> **승인합니다.** 그래프 A·API에 영향이 없고, 분리 없는 메뉴의 적재 검사와 증빙 기준이 분리 메뉴와 섞이지 않아요. 아래 1번은 작은 수정이라 병합 전에 넣어 주시면 좋겠지만, 지금 분리 없는 메뉴가 없어서 병합을 막지는 않아요.
>
> ### 확인한 것
> - **그래프 A 영향 없음:** `child_tip`은 `menu_choice.py`(`CHOICE_FIELDS`)·`graph_a.py`(`ALTERNATIVE_FIELDS`, 승인 결과 544·619행)·`api/dinner_plans.py`에서 문자열 또는 `null`로 그대로 전달만 해요. 이름·형식이 같아서 R2 쪽 수정은 필요 없어요.
> - **다른 `split` 사용처:** `menu_tools.py`의 두 곳(`rank_menus`, `recheck_plan`) 외에는 `combo["split"]`을 읽는 코드가 없어요. `rules.is_visible`의 `finishes["child"]`는 빈 배열이면 그대로 통과해요.
> - **증빙 기준:** `split_point_works`는 분리 메뉴에만 요구하고, 분리 메뉴에서 빠지면 여전히 `checklist` 문제로 막혀요(`test_split_menu_still_needs_the_split_check`).
> - **테스트:** PR 브랜치에서 `tests/planning` 270개 통과(로컬). CI 통과.
>
> ### 1. 분리 없는 메뉴의 `child_tip`도 "숨김" 문구 검사에 넣어 주세요 (`rules.py` `is_visible`)
> - 지금 `is_visible`은 도전 옵션의 `form`·`prep`·`serve`와 **아이 마무리 단계(`finishes.child`)** 문구에서 숨김 표현을 찾아요.
> - 분리 없는 메뉴는 `finishes.child`가 비어 있고, 아이 몫 안내가 `child_tip` 한 줄로 옮겨 가요. 그래서 `child_tip`에 "브로콜리를 갈아 섞어 담는다" 같은 문구가 있어도 `is_visible`이 그대로 `True`가 돼요. "아이가 알고 맛본 경우만 기록"(핵심 3) 원칙과 어긋날 수 있어요.
> - 제안: `is_visible`에 `not is_hidden_text(combo.get("child_tip") or "")`를 한 줄 넣고, 숨김 문구가 든 `child_tip` 메뉴가 도전 후보에서 빠지는 테스트를 하나 더해 주세요. 같은 이유로 분리 메뉴의 `split.instruction`도 넣으면 좋지만, 이건 기존 동작이라 별도로 해도 돼요.
>
> ### 2. 참고 (막지 않아요)
> - 분리 메뉴에 `child_tip`이 같이 있으면 조용히 무시돼요. 나중에 헷갈리지 않게 적재 때 거절하거나 계약 문서에 "분리 메뉴에서는 쓰지 않음"을 적어 두면 좋아요.
> - `combo.schema.json`의 줄바꿈 변경(한 줄 객체 → 여러 줄)은 동작 변경이 없는 서식 정리로 봤어요.

### APPROVED · 2026-12-03T02:58:39Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/229#pullrequestreview-6162963879) · 커밋 `54891ab`

> @nahongju1 홍주님, 54891ab 반영 확인했고 R2 승인합니다. 분리 없는 메뉴의 child_tip에 도전 채소를 숨기는 조리 안내가 있으면, 아이에게 알리는 방법을 제공하지 않는 경우 도전 후보에서 제외되는 회귀 테스트가 들어갔습니다. 이 커밋의 메뉴 규칙·분리 없는 메뉴 테스트를 다시 실행해 29개 통과를 확인했습니다. 백엔드 CI와 Docker 스모크도 통과했습니다.
>
> 가벼운 후속 의견입니다. 지금 is_visible은 분리 메뉴에도 최상위 child_tip이 있으면 검사하지만, 실제 화면에 내려가는 안내는 그 경우 split.instruction입니다. 기존 메뉴에 최상위 child_tip은 없어 이번 병합을 막는 내용은 아닙니다. 나중에 분리 메뉴의 처리를 정리할 때 각 유형에서 실제로 사용하는 안내만 검사하도록 맞추면 좋겠습니다.
