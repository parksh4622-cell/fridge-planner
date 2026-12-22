# 토론 댓글 기록 #28–#124

[목록으로 돌아가기](discussion-comments.md)

<a id="discussion-28"></a>
## #28 feat: R2 저녁 계획 그래프 초안과 작업 상태 계약

### 2026-11-21T02:50:49Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/28#issuecomment-7056201582)

> 리뷰 반영 요약 (dc82bf2)
>
> - 인라인 지적 11건은 각 스레드에 반영 내용을 답했습니다.
> - **보류 1건:** `dinner_plan.py` 206행 — 계획 재시도 상한 후 `held` 대신 보호자 조건 확인 대기를 두라는 지적. 새 대기 지점·사유·응답 형식을 정하는 설계 결정이라 `docs/contracts/state.md` 9절 미결 7번으로 올렸고, 계약 합의 후 반영하겠습니다.
>
> 검증: 로컬 pytest 38개·ruff 통과, CI Backend checks·Docker build and smoke test 통과.

<a id="discussion-33"></a>
## #33 feat: R2 확인 종류·역할 이름을 상태 계약 6절 기준으로 변경

### 2026-11-24T07:04:27Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/33#issuecomment-7124585890)

> R6 승인(채팅)을 확인했습니다. R6 리뷰 1·2번(거부 후 재응답을 공개 동작으로 확인, member 거부를 ALLOWED_ROLES 전체로 parametrize)을 dcdc476에 반영했고 CI 통과 후 병합합니다.

<a id="discussion-34"></a>
## #34 docs: 파일별 전체 코드 안내 지침 반영

### 2026-11-24T06:22:46Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/34#issuecomment-7123871773)

> #34 확인했습니다. 지침의 코드 안내 방식 변경은 동의합니다.
>
> 다만 그래프 설계 지침 4번의 NEIS 문구가 #32 이전 표현으로 돌아갔습니다. `CLAUDE.md`·`AGENTS.md` 97행이 "NEIS 실패 시 저장값 또는 '급식 정보 없음'"으로 되어 있는데, #32에서 CodeRabbit 지적으로 "학교·날짜·끼니가 모두 일치하는 저장값만 사용하고, 없으면 '급식 정보 없음'으로 계속"으로 고쳤던 부분입니다. 조건이 없으면 같은 날짜에 저장된 다른 학교·다른 끼니의 급식이 대체값으로 쓰일 수 있습니다.
>
> 최신 develop(`cd9a868`) 기준으로 조건 없는 문구가 남은 곳은 다음과 같습니다.
> - `AGENTS.md`·`CLAUDE.md` 97행
> - `docs/04_서비스설계.md` 121행(C2 NEIS 조회), 141행(6-7 상한)
> - `docs/03_프로젝트현황.md` 120행
>
> `docs/02_도메인규칙.md` 34행, 04 A1(87행), `docs/08_API명세.md` 113행은 이미 엄격한 조건이니 나머지도 이 문구로 맞춰 주시면 좋겠습니다.

<a id="discussion-40"></a>
## #40 docs: R2 냉장고 Vision 출력 계약(R1·R2·R3·R6 합의) 추가와 상태 계약 반영

### 2026-11-24T08:19:27Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/40#issuecomment-7125995117)

> @nahongju1 R3 확인 부탁드립니다. 냉장고 사진 확인 뒤 부모가 재료 유무를 **모름**으로 답하는 경우의 처리입니다.
>
> **배경**
> - 합의안(`docs/contracts/fridge_vision.md` 5절): A8 재검사는 모든 재료의 `presence`가 `true`/`false`일 때만 시작합니다.
> - `docs/02_도메인규칙.md` 1절 2번: 안 보이는 재료는 있어요/없어요 **두 선택** 한 탭으로 확인합니다.
> - `docs/contracts/state.md` 6절 기존 제안은 `confirm_ingredients`에 `present: null`(모름)을 허용해, 모름 재료가 남으면 A8을 시작할 수 없습니다.
>
> **선택지** (state.md 6절에 기록)
> - (a) 모름 불허: 있어요/없어요만 받음
> - (b) 모름이면 한 번 더 묻고, 그래도 모름이면 `held(needs_confirmation)`로 종료 — **R6 제안**. 미상을 있음·없음으로 단정하지 않고 흐름이 끝나는 경로가 있습니다.
> - (c) 모름 재료를 A7 대안(대체 메뉴·장보기)으로 보내기
>
> **R3께 여쭙고 싶은 것**
> 1. (a)·(b)·(c) 중 어느 쪽이 계획·검증 Tool 입장에서 맞을까요?
> 2. (c)라면 A7이 '없음'과 '모름'을 구분해서 받아야 하는지도 알려 주세요.
>
> 답 주시면 이 PR에 결정을 반영하겠습니다.

### 2026-11-24T08:31:57Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/40#issuecomment-7126249204)

> @nahongju1 답 주신 안을 반영했습니다. 생각하신 내용과 맞는지 확인 부탁드립니다.
>
> **반영 내용** (`docs/contracts/state.md` 6절 '모르겠어요' 처리, 제안)
> 1. 한 탭 응답은 있어요/없어요만 받고 `present: null`(모름)은 없앴습니다.
> 2. '모르겠어요'는 응답이 아니라 **확인 위치 안내**입니다. 서버가 대기 정보에 재료별 현재 사진의 `retake_hint`를 넣고, 앱이 "야채칸을 확인해 주세요"처럼 안내합니다. 부모가 보고 고른 답으로 `present`를 확정합니다.
> 3. 바로 확인이 어려우면 **"이 재료 없이 추천받기"**(`{"ingredient_id": "...", "without": true}`, 이름은 제안)를 고릅니다. A7은 그 재료 없는 메뉴만 찾고, 그 재료는 **장보기 후보에 넣지 않습니다**. `presence`는 `null`로 남고 '없음'으로 기록하지 않습니다.
> 4. A8은 **선택한 메뉴의 재료 유무가 모두 확인됐을 때만** 시작합니다.
> 5. 이전 촬영 위치·시각 저장은 후속 논의로 남겼습니다.
>
> **R3께 추가로 확인하고 싶은 것**
> - `not_seen` 재료는 위치 힌트가 항상 `null`이라 '모르겠어요'를 눌러도 안내할 칸이 없습니다. 이때 일반 문구("냉장고를 한 번 더 확인해 주세요")로 둘지 R4와 정할 항목으로 적어 두었습니다. 다른 생각이 있으면 알려 주세요.
> - A7이 `without` 재료를 '없어요' 재료와 구분해서 받아야 합니다(장보기 제외). Tool 입력에 이 구분을 넣는 데 문제가 없을지 봐 주세요.
>
> 함께 반영: CodeRabbit 지적으로 04 A6의 합산 상한도 '제안·미합의'로 표시했고, 05 평가기준 가림 사례 기대값을 "힌트 있으면 재촬영, 힌트·이슈 없으면 질문"으로 나눴습니다.
>
> 생각과 맞으면 승인(Approve) 부탁드립니다.

### 2026-11-24T08:45:20Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/40#issuecomment-7126521932)

> @nahongju1 답 감사합니다. 문서 방향 동의(08:36)를 확인했고, CodeRabbit 지적 2건에 대한 R3 답(08:44)은 **병합 후 후속 PR에서 반영**하겠습니다. 이 PR은 지금 내용으로 승인 부탁드립니다.
>
> ## 후속 PR에서 추가할 항목 (R2)
> 1. **`confirm_ingredients` 본문은 `items` 배열 유지** — 재료가 하나여도 `{"items":[{"ingredient_id":"broccoli","present":true},{"ingredient_id":"tofu","without":true}]}`. 항목마다 `present: true/false` 또는 `without: true` 중 하나만. (CodeRabbit Minor, 이번 변경에서 래퍼를 빠뜨린 것은 제 실수입니다.)
> 2. **A7 입력 `without_ingredient_ids`** — R2가 `without` 응답 ID를 모아 넘기고, R3는 `presence: null`을 유지한 채 그 재료를 쓰는 메뉴와 장보기 후보에서 제외.
> 3. **A7 대체 메뉴의 새 재료 확인 경로 (CodeRabbit Major)** — 대체 메뉴를 고른 뒤 그 메뉴의 `pending_presence`에 남은 재료만 `confirm_ingredients` 한 화면으로 확인. 이미 확인한 재료는 재사용하고 A5 사진 요청으로 돌아가지 않음. 새 '없어요'·'이 재료 없이'가 나오면 A7에서 다시 대안 탐색.
> 4. **확인 기회 소진 `confirmation_budget_exhausted=True`** — 마지막 묶음 확인까지 쓴 뒤에는 R3가 보유 확인된 재료만으로 만들 수 있는 대체 메뉴만 반환하고, 없으면 보류.
> 5. **`held` 사유 `no_safe_menu` 추가** — state.md 7절 사유 목록에 없어 함께 추가합니다.
> 6. **`not_seen`(힌트 없음) 안내 문구** — "냉장고에 브로콜리가 있는지 직접 확인해 주세요"처럼 재료명을 넣는 안(R3 동의)으로 '확인 필요(R4)'를 제안으로 바꿈.
>
> 위 1~6을 `state.md` 6·7절과 `04_서비스설계.md` A7·A8에 같이 적겠습니다. "확인 기회"를 R2가 어떻게 세는지(합산 상한·마지막 묶음 확인·A7 후 재확인)는 후속 PR에서 표로 정리해 다시 확인 요청드리겠습니다.

<a id="discussion-42"></a>
## #42 feat: R2 그래프 A의 A5~A6 냉장고 사진 확인 루프와 #40 후속 문서

### 2026-11-24T09:25:18Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/42#issuecomment-7127389807)

> @HJin-00 3번 반영했습니다(`4032b65`). 이번 PR에서 처리했고, `docs/contracts/state.md` 6절에 'A8 진입 조건은 `fridge_check` 결과의 `unresolved_ingredient_ids == []`'를 추가했습니다. `status`가 `approved`여도 이 목록이 비어 있지 않으면 A8로 가지 않고 A7(`confirmation_budget_exhausted: true`)로 보내며, 대안이 없으면 `held(no_safe_menu)`로 끝냅니다. 단독 그래프의 `status`는 새 보류 사유를 정해야 해서 그대로 두었고, 그래프 A 연결 때 이 조건으로 분기하겠습니다. 처음 답에서 3번을 놓쳤습니다(09:19 수정분을 보기 전에 읽었습니다). 확인 후 승인 부탁드립니다.

<a id="discussion-47"></a>
## #47 docs: A2~A4 후보 수·재추천과 manual_ingredients 확인 방식 정리

### 2026-11-26T01:29:06Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/47#issuecomment-7179817430)

> 홍주님, CodeRabbit 지적 2개 확인했어요. 둘 다 맞아서 문구만 고쳐 주시면 될 것 같아요!
>
> 1. **133행 "필터링으로 충족"**: 기획서가 최우선 기준이라 "충족한 것으로 본다"보다는 "기획서의 재추천 최대 2회와 다름, R5 확인 필요(제안)"로 적는 게 맞아요. 제 PR #48의 `04_서비스설계.md`도 같은 표현이라 그쪽은 제가 고칠게요.
> 2. **134행 "사진을 요청하지 않고 … 코드 기준"**: 지금 `fridge_check`는 첫 방문에서 항상 사진부터 요청하고, `manual_ingredients`를 따로 받는 경로가 없어요. "코드 기준"을 "R2·R3 합의, R2 구현 예정"으로 바꿔 주세요. 사진 없이 한 탭으로 묻는 경로는 A5~A6을 연결할 때 제가 `fridge_check`에 넣을게요.
>
> 수정 올려 주시면 다시 볼게요!

<a id="discussion-50"></a>
## #50 feat: connect MySQL job persistence to Celery execution

### 2026-11-26T02:20:10Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/50#issuecomment-7180703956)

> 현진님, 위 리뷰의 2번 역할 분담을 바꿀게요.
>
> - **`validate_answer`는 현진님이 재개 API 작업에서 같이 꺼내 주세요.** 재개 API가 `accept_job_response` 바로 앞에서 부르는 거라, 호출부와 함께 만드는 게 인자 맞추기 편할 것 같아요. 규칙은 runner에 이미 다 있어요(`ALLOWED_ROLES`, `_check_answer`, 확인자 ID 검사, `runner.py` `resume` 안). 규칙은 바꾸지 말고 공개 함수로 꺼내기만 해 주시면 돼요.
> - 검증 규칙이 그래프 대기 화면 데이터(`options`·`items`)를 기준으로 해서, 그 PR은 제가 리뷰할게요.
> - 그래프 이름으로 빌더를 찾는 함수와 `run_pending_job` 테스트는 그대로 제가 맡을게요.

### 2026-11-26T02:26:36Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/50#issuecomment-7180808399)

> 현진님, `a465eb2` 확인했어요. `request_payload`를 그래프 시작 입력에 넣은 것(서버 ID가 덮어쓰지 못하게 한 순서까지), 실패 로그, 깨진 입력을 `INVALID_STORED_JOB`으로 처리한 것, 테스트 추가 모두 좋아요!
>
> CodeRabbit Major 두 개는 이렇게 나누면 좋겠어요.
>
> 1. **Worker 큐 (이 PR에서 부탁드려요):** 작업은 `oneeat-jobs` 큐로 가는데 `infra/compose.worker.yaml` Worker는 `--queues=fridge-infra`만 받아서, 배포해도 저녁 작업이 `queued`에 남아요. `--queues=fridge-infra,oneeat-jobs`로 한 줄만 바꿔 주세요.
> 2. **Worker가 죽었을 때 `running` 작업 회수 (머지 후 후속으로):** 지적은 맞는데, `state.md` 5절에도 `running`에서 나가는 복구 규칙이 "확인 필요"로 비어 있어요. 이 PR만의 문제가 아니라서 계약(기한·재등록 규칙)부터 R2·R6가 같이 정하고 따로 PR로 하면 될 것 같아요.
>
> 재개 응답 검증(CodeRabbit Minor)은 앞에서 얘기한 대로 재개 API 작업에서 `validate_answer`로 처리하면 될 것 같아요.
>
> 1번 반영되고 CI 통과하면 승인할게요!

<a id="discussion-60"></a>
## #60 chore: R2 예전 저녁 계획 그래프 삭제 + A8 설계 질문(R3·R6)

### 2026-11-26T05:43:14Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/60#issuecomment-7183743875)

> 추가 질문(홍주님): 기획서 14:38판(#61) 13쪽 A8이 "원문 알레르기 번호·플래그 합집합으로 제외 검사, 불일치·미매핑·원재료 미확인은 보류"로 바뀌었어요(21쪽 알레르기 데이터 적용 기준). `recheck_plan`이 이 경우를 `needs_confirmation`(부모 확인 가능)과 `issues`(보류) 중 어느 쪽으로 돌려줄지 알려 주세요. 그래프는 그 구분대로 처리할게요.

### 2026-11-26T05:47:45Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/60#issuecomment-7183812213)

> 홍주님, R6 #59 리뷰 3번 관련 부탁이에요: `backend/app/r3/__init__.py` 설명이 아직 `DinnerPlanTools`(삭제된 예전 그래프) 기준이에요. R3 코드라 이 PR에선 손대지 않았으니, `R3DinnerTools` 유지 여부 정하실 때 같이 `GraphATools`·`R3MenuTools` 기준으로 고쳐 주세요. (`r3_tools.md` 6행은 이 PR에서 고쳤어요.)

### 2026-11-26T05:50:31Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/60#issuecomment-7183853929)

> 홍주님, 현진님 답 감사해요! `state.md` 6절에 반영했어요(최신 커밋).
>
> - **성분 확인 응답(확정):** `label_checked_ok`는 `basis: "product_label"`·`product_id`·`proof_id` 필수
> - **`load_label_context(household_id, ingredient_ids)`(R6, 제안):** 반환 형식·증빙 검증 책임·처음은 Mock까지 현진님 답대로 적었어요
> - **A8 결과 분기(R3 제안):** 부모 확인(`needs_confirmation`) / 메뉴만의 문제(`allergen_hit`·급식 겹침·가전·`menu_unavailable`) → A7 / 조건 자체의 문제 → `held(validation_failed)` / `presence_not_ready` → `failed`. 같은 기준을 #61의 `04_서비스설계.md` A8 행에도 넣었어요
> - **어른 목표:** A9 안내 문구로만(R5 확인 필요로 표시)
> - **`R3DinnerTools`:** 이 PR에서는 그대로 둬요. R3 정리 PR 기다릴게요
> - runner의 `resolve_ingredients` 응답 검사는 A8 구현 PR에서 새 형식으로 바꿀게요.

<a id="discussion-64"></a>
## #64 feat: R2 그래프 A의 A8 재검사·성분 확인과 A9 부모 승인 추가

### 2026-11-26T06:42:20Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/64#issuecomment-7184699279)

> 홍주님 답 반영했어요(1ee0d51). `challenge_unavailable`·`challenge_awareness_missing`·`portion_out_of_range`를 A7로 보내고, 조건 자체의 문제만 `held(validation_failed)`로 둬요. 두 경우를 나누는 테스트를 추가했고(331개 통과), `state.md` 6절과 `04` A8 행 분류도 같이 고쳤어요.

<a id="discussion-65"></a>
## #65 docs: R2 그래프 C(급식 등록) 노드표 제안과 식단표 확인 응답 형식 제안

### 2026-11-26T06:43:22Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#issuecomment-7184716149)

> 홍주님·현진님 답 감사해요! 문서에 반영했어요(최신 커밋).
>
> - **C2 NEIS:** `fetch_neis_meals(source_id="neis:{교육청}:{학교}", start, end)` → `ok`·`cached`·`unavailable`. 조회 성공 시 NEIS도 C6 부모 확인을 거친 뒤 저장해요(PM 확정). 번호는 R3 변환이 메뉴 이름에서 분리, 칼로리·영양값·원산지는 저장 안 함
> - **C4:** `check_schedule_quality` → `{ok, issues}`. 재촬영 2회 뒤 판독 불가면 `held(schedule_unreadable)`(state.md 7절 추가)이고 사진은 바로 삭제
> - **C5 (R3 변환):** 점심·중식 → `lunch`, 오전·오후간식 → `am_snack`·`pm_snack`, 모르는 라벨은 C6에서 질문. 표준 번호 확인이 없으면 `allergy_numbers: null`
> - **C6:** 잘린 범위마다 `issue_id`, 응답 `ranges: [{issue_id, resolved: true}]`. 질문한 칸과 모든 `issue_id`에 답해야 확인 완료(CodeRabbit 지적 반영)
> - **C7:** `save_school_meals(source_id, rows, job_id)`, 삭제 실패는 작업 실패 아님(정리 작업이 재시도)
> - **없음 확인 칸:** `items: []` + `confirmed_empty: true`로 저장하는 형식은 #66에서 `develop`에 반영됐어요. 호환 변경을 배포하기 전에는 이 행이 포함된 C7 저장을 막아요.
>
> **아직 답이 필요한 것 (지훈님·예서님·현진님)**
> 1. **지훈님·예서님(R5·R1)** — 어린이집 알레르기 번호는 C6에서 ‘표준 번호(1~19)를 쓰나요?’라고 물을까요, 아니면 R1이 범례(`allergy_legend`)를 읽을까요?
> 2. **지훈님·예서님(R5·R1)** — NEIS 메뉴에 번호가 없을 때(흰쌀밥 등) ‘해당 번호 없음’으로 볼지 확인 부탁드려요. 결정 전에는 `null`(미확인)을 유지해요.
> 3. **현진님(R6)** — #66 배포 전에 부모가 ‘급식 없음’을 확인하면 **보류 후 새 등록 안내**와 **배포 후 같은 작업을 C7부터 재개** 중 어느 쪽으로 할까요? 원본 사진 삭제 시점도 확인 부탁드려요. [후속 질문](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#issuecomment-7188424129)

### 2026-11-26T09:45:15Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#issuecomment-7188424129)

> @HJin-00 현진님, #66에서 알려주신 대로 NEIS도 C6 부모 확인을 거치도록 #65에 반영했습니다. 병합 전에 배포 전 처리 한 가지 확인 부탁드려요.
>
> #66이 배포되기 전에 부모가 ‘급식 없음’인 칸을 확인하면, 기존 그래프 A가 빈 급식 행을 처리할 수 없어 C7 저장을 막아야 합니다. 이 경우 **(A) 작업을 보류로 종료하고 배포 후 새 등록을 안내**하는 안을 제안드립니다. **(B) 기존 작업을 대기시키고 배포 후 C7부터 재개**해야 한다면, 재개 트리거와 대기 중 사진 보관·정리 기준도 함께 알려주세요. A로 가는 경우에도 보류로 종료한 작업의 원본 사진을 바로 삭제해도 될지 확인 부탁드립니다. 빈 칸이 없는 작업은 기존대로 C7에서 저장합니다.
>
> [CodeRabbit 지적](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/65#discussion_r4706325624)

<a id="discussion-66"></a>
## #66 feat: R3 그래프 C 급식 변환 Tool과 '급식 없음' 확인 날 처리

### 2026-11-26T09:19:17Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/66#issuecomment-7187781224)

> 홍주님, 병합 전에 `backend/app/r3/school_meal.py`의 `parse_allergy_marking()` 두 가지 확인 부탁드려요.
>
> 1. `⑤(6)`처럼 동그라미 숫자와 일반 숫자가 섞이면 현재는 `[5, 6]`으로 합쳐집니다. `docs/contracts/r3_tools.md` 8절에 맞춰 혼합 표기는 `None`(미확인)으로 유지해 주세요.
> 2. CodeRabbit이 짚은 긴 숫자열도 확인 부탁드려요. 변환 전에 숫자 토큰의 길이와 범위를 검사해서, 아주 긴 숫자열이 `ValueError`로 급식표 초안 변환을 중단시키지 않고 `None`으로 처리되면 좋겠습니다.
>
> 혼합 표기와 긴 숫자열의 회귀 테스트를 추가하고, 정상 표기 `⑤⑥`, `(5.6.16)`, `5.6.16.`은 기존대로 파싱되는지도 함께 확인 부탁드려요.

<a id="discussion-68"></a>
## #68 feat: publish tested backend image to AWS ECR

### 2026-11-26T09:20:48Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/68#issuecomment-7187824826)

> 현진님, CodeRabbit이 지적한 자동 배포 경로를 diff와 문서에서 확인했습니다. 이 변경이 `main`에 반영되면 CI는 검증한 이미지를 ECR에 게시하고 `image_ref`를 출력하지만, 기존 `deploy-backend`가 제거되어 이 워크플로에서 운영 서버를 갱신하는 단계가 사라집니다. README와 배포 문서에는 여전히 NCR 게시 후 자동 배포한다고 안내되어 있습니다.
>
> - 자동 배포를 유지할 계획이면 ECR 이미지 다이제스트를 받아 배포하는 경로를 연결하고, 게시부터 서버 갱신까지의 검증 결과를 PR에 남겨 주세요. 별도 워크플로나 외부 배포가 이미 있다면 경로와 실행 조건을 명시해 주세요.
> - 이번 PR을 ECR 게시까지만으로 제한하는 게 의도라면 자동 배포 중단 사유와 전환기 배포 절차를 PR 설명에 적고, README·배포 설계·프로젝트 현황 문서를 함께 갱신해 주세요.
>
> 운영 배포 경로가 확인될 때까지 병합은 보류하겠습니다.

<a id="discussion-74"></a>
## #74 A8·A9 재검사 전 현재 제품 기준 product_facts 갱신 (R2·R6)

### 2026-11-27T01:26:48Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/74#issuecomment-7207294176)

> 홍주님, 최신 `develop`에서 이슈 내용을 확인했습니다. R2의 `product_facts` 갱신은 #73(`8024bce`)에 반영됐습니다. A8·A9의 `recheck_plan` 전에 `load_label_context`를 다시 읽어 최신 `current_product_ids`와 `product_facts`를 함께 전달하고, 성분표 응답 처리 때도 같은 조회를 사용합니다. A9 대기 중 동일 제품의 `label_hash`가 바뀌면 이전 확인으로 승인되지 않는 회귀 테스트도 통과했습니다.
>
> 이슈에 적어 주신 **최초 보류 → 제품 변경·새 증빙 적용 → `ok`** 전체 경로는 기존 테스트와 별개로 남아 있습니다. R6의 Mock에서 현재 제품 ID와 원본을 같은 제품으로 반환하고, 증빙에는 부모가 본 라벨 해시를 묶어 주시면 그 경로를 검증하겠습니다. #72 리뷰에서 적은 그래프 A의 응답 `label_hash` 전달도 후속 작업으로 남아 있어 이슈는 열어 두겠습니다.

### 2026-11-27T02:33:35Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/74#issuecomment-7208235755)

> R2 진행 상황 업데이트입니다. #77(`2a69351`)이 `develop`에 병합됐습니다.
>
> - A8 확인 응답의 `label_hash`를 형식 검사 후 R3까지 전달합니다.
> - 실제 R3 판정과 R6 테스트 대역으로 **제품 변경 → 새 증빙 적용 → 재검사 및 A9 승인**, **부모가 본 해시와 증빙 해시가 다르면 보류**, **제품 원본은 있는데 해시가 누락되면 기존 확인도 불인정**을 검증했습니다. 로컬 백엔드 378개 및 Ruff, GitHub 백엔드·Docker·CodeRabbit 검사가 통과했습니다.
>
> @HJin-00 현진님, 운영 연동에서는 `load_label_context`가 `current_product_ids`와 같은 제품의 `product_facts`를 반환하고, 증빙에는 부모가 확인 화면에서 본 원본 해시를 서버에서 연결하는 부분이 남아 있습니다. **원본이 있던 제품의 조회가 일시적으로 실패하거나 반환에서 빠진 경우**도, 실제 원본 미등록 제품과 구분되는지 확인 부탁드립니다. 운영 연동 결과를 이 이슈에서 확인하면 좋겠습니다.

### 2026-11-30T06:33:49Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/74#issuecomment-7270776771)

> R2(박서현) 정리입니다. 본문 체크리스트의 **R2 항목은 모두 끝났습니다**(체크박스만 갱신되지 않은 상태예요).
>
> - [x] R2 재검사 전 `product_facts` 갱신 — #73(`8024bce`)
> - [x] R2 확인 응답의 `label_hash`를 형식 검사 후 R3 `apply_ingredient_resolutions`까지 전달 — #77(`2a69351`)
> - [x] 테스트: 제품 변경 → 새 증빙 적용 → 재검사·A9 승인 전체 경로, 부모가 본 H1과 증빙 H2가 다르면 보류 — #77
>
> 남은 것은 R6 운영 연동뿐이에요: `load_label_context`가 현재 제품 기준 `product_facts`를 함께 돌려주기, 증빙에 부모가 본 원본 해시 연결, 원본 자료 이용 허락 전까지 Mock 유지(현진님 11-27 댓글). @nahongju1 홍주님, 본문 체크박스 갱신 부탁드려요. R6 항목이 끝나면 닫으면 될 것 같아요.

<a id="discussion-79"></a>
## #79 docs: 과제명 변경 및 기본·조건부 영양 안내 범위 정리

### 2026-11-27T03:23:56Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/79#issuecomment-7208954475)

> 지훈님, CodeRabbit 리뷰 2건이 아직 답글 없이 열려 있어서 정리해 드려요.
>
> **1. 미분류 점심 메뉴 기준 ([스레드](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/79#discussion_r4715168672)) — 이미 반영됨**
> `95afb8a`에서 `nutrition-scope.md` "기본 A의 식품군 추정·미분류 기준"(44\~52행)에 요청 내용이 모두 들어갔어요(미분류 유지·추측 안 함, 0회 제공으로 단정 안 함, 미분류 수 전달, R5 검수). 스레드에 "95afb8a에서 반영"이라고 답글만 달아 주시면 될 것 같아요.
>
> **2. #65 저장 정책 변경 표현 ([스레드](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/79#discussion_r4715168679)) — 수정 부탁**
> 30행이 "#65의 영양값 미저장 결정은 … **한정 변경한다**"로 확정처럼 읽혀요. 그런데 PR 본문과 35\~37행에는 R6·R2·R3 합의가 필요하다고 되어 있어요. R2도 A1 안내 연결 담당이라, 합의 전에는 아래처럼 제안으로 적어 주시면 좋겠어요.
>
> > #65의 영양값 미저장 결정을 조건부 B를 위한 검증된 영양정보 조회·저장으로 한정 변경할 것을 **제안한다(R6·R2·R3 합의 대기)**.
>
> 참고로 #80(R3 급식 식품군 이름 규칙)과 #83(R2 A4 점심 식품군 안내)은 머지됐어요. A4 화면은 이제 확인된 점심 기준 `lunch`·`to_add`·`partial`(미분류 메뉴 있음)·`estimated`(규칙 추정 포함)를 받아요. 그래서 52행의 "#83 실제 화면 검증" 항목은 R4 화면 연결 후에 확인하면 돼요.

<a id="discussion-83"></a>
## #83 feat: R2 A4에 확인된 점심 기준 '저녁에 더해 볼 식품군' 전달

### 2026-11-27T03:03:03Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/83#issuecomment-7208657474)

> 홍주님 리뷰 감사합니다. 반영했어요(9087ff8).
>
> **1. `mapping_failed` 포함:** `LUNCH_FOUND`에 `mapping_failed`를 더해서 R3 `weekly_balance`와 같은 기준으로 맞췄어요. 기록 충돌·급식 없음 확인 날·자료 없음은 그대로 `status: "none"`이에요. 말씀하신 회귀 테스트("사전 밖 메뉴만 있는 점심 → `status: ok`, `estimated: true`")도 추가했고, 수정 전 코드에서 실패하는 것을 확인했어요. `state.md` 6절 문구도 같이 고쳤어요.
>
> **2. `food_group_counts`:** 정렬은 지금처럼 그대로 둘게요. R6 기간 기준(어제까지로 받고 오늘 점심은 그래프에서 더하는 안)은 현진님과 정해 주시면 그에 맞춰 반영할게요.
>
> 테스트 387개 통과, ruff 검사·포맷 통과.

<a id="discussion-87"></a>
## #87 docs: R2 그래프 B(식후 기록) 노드 세부와 확인 질문 제안

### 2026-11-27T05:42:20Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/87#issuecomment-7210869565)

> 홍주님 답 감사합니다. `04_서비스설계.md` 6-4절에 반영했어요(13d792c).
>
> - **기한 초과:** `ate: null`(`unconfirmed`) 1회 기록으로 정하고, 말씀하신 두 조건(이미 기록이 있으면 덮지 않기, 늦은 답은 `revision` +1로 정정)을 R6 저장 규칙 제안으로 적었어요.
> - **시작 입력:** `recheck_plan` 최종 결과에 `name`·`challenge_vegetable`·`food_groups`를 추가해 주시면, 그래프 A 승인 결과에 싣는 건 R2가 이어서 할게요. 그전까지 B는 `food_groups: []`·`challenge_vegetable: null`로 동작해요(#88 d6125dc에 회귀 테스트 추가).
>
> R6 질문은 정리해서 남겼어요. @HJin-00 현진님, 아래 세 가지 봐 주세요.
> 1. 위 기한 초과 기록 규칙을 만료 처리에 적용할 수 있는지, 같은 날 정정 때 `revision`을 `save_meal_record`가 올리는지
> 2. 그래프 A 승인 저장 때 `plan_id`를 붙여 B 시작 입력으로 줄 수 있는지
> 3. `check_plate_photo` 형식·얼굴 거부 사진 즉시 삭제·통과 사진 보관 기간, B 작업 생성 시점과 응답 기한

### 2026-11-27T06:58:17Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/87#issuecomment-7212017443)

> @HJin-00 현진님, 답과 정정 감사합니다. `04_서비스설계.md` 6-4절과 `state.md` 6절에 반영했어요(233a973). develop도 최신으로 병합해 두었습니다.
>
> **병합 전 수정 2건**
> 1. **얼굴 사진 거부 시점:** "업로드 API가 품질·얼굴 검사를 통과한 사진에만 `image_id`를 준다. B3 `check_plate_photo`는 이중 확인이고, 걸리면 `delete_plate_image`로 바로 삭제한다"로 바꿨어요(state.md 6절 B 흐름, 04 B3 행, 기존 B 표 B3 행).
> 2. **B2·B5 기한 초과:** A10처럼 이미 받은 `ate: true`로 기록(사진 없음, `tasted_knowingly: null`)하고 `done`(`approved`)으로 끝내는 규칙을 R2가 수용했어요(제안). B2·B5 행과 state.md 6절에 적었어요. B1 기한 초과만 `expired` + 그날 행이 없을 때 `unconfirmed`입니다.
>
> **작은 사항**
> - 기존 B 표의 "판단 불가 → 부모 확인 대기"를 "질문 없이 B5"로 맞췄어요(6-2절 협업 표도 함께).
> - R6 답(만료·`revision`·`plan_id`·작업 생성 시점·기한 다음 날 12:00 KST·사진 보관)을 "R6 답" 묶음으로 넣었어요. 사진 보관은 정정하신 대로 원본 삭제 + 접시 영역 자른 이미지 비공개 보관, 만료 URL 조회로 적었어요.
> - 확인 필요 표는 남은 질문만 두었어요: R5 자른 이미지 보관 기간, R3·R6 B7 `suggest_next_challenge`의 도전 시작일·이전 채소 출처, R1(추후) 남은 상태 판정.
>
> **R2 후속(이미 병합된 #88 코드, 별도 PR 예정)**
> - B2·B5 기한 초과 기록 경로
> - `MealRecordTools.save_meal_record -> dict`(저장된 기록 반환), 그래프가 넘긴 `revision`은 참고만
> - #91이 병합됐으니 그래프 A 승인 결과에 `name`·`challenge_vegetable`·`food_groups` 싣기
>
> 추가로 고칠 점 있으면 알려 주세요. 없으면 승인 부탁드려요.

### 2026-11-27T07:15:02Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/87#issuecomment-7212289199)

> @HJin-00 현진님, 다시 확인해 주셔서 감사합니다. 말씀하신 내용을 반영했어요(90fb31d). 최신 develop도 병합해 두었습니다.
>
> **병합 전 수정 (state.md 5절)**
> - 전이도에 `waiting(submit_plate_image·confirm_taste) ──(기한 초과)──> done(approved)` 경로를 넣었어요.
> - A10 문단의 "다른 확인 종류는 `expired`"에서 B2·B5를 뺐어요.
> - "B2·B5 미응답" 문단을 새로 넣었어요. 제안해 주신 `UPDATE … SET status='done', result_status='approved', version=version+1 WHERE id=? AND status='waiting' AND pending_type IN ('submit_plate_image','confirm_taste') AND version=? AND deadline_at <= :now`를 그대로 썼고, **같은 트랜잭션에서** 이미 받은 `ate: true`로 기록을 저장한다고 적었어요(사진 없음, `tasted_knowingly: null`). 0행이면 응답이 먼저 선점한 것이라 기록하지 않아요. B1만 `expired` + 그날 행이 없을 때 `unconfirmed`예요.
>
> **작은 사항**
> - B2·B5 기한 초과 때 통과한 사진 원본 삭제와 달력용 자르기는 R6 만료 처리가 하고, 실패하면 정리 작업이 다시 시도한다고 적었어요(state.md 5절, 04 6-4절).
> - 결정 묶음의 알림 문구를 R6 답(저녁 이후 홈 카드, 푸시 범위 밖, 기한 다음 날 12:00 KST)으로 바꿨어요.
> - state.md 8절에 식후 기록은 `UNIQUE(plan_id, 동작)`을 적용하지 않고 `record_key` 한 행을 `revision`으로 갱신한다고 명시했어요.
> - 기존 B 표의 B2·B5 기한 칸과 B7("도전 기간 14일")을 새 세부와 맞췄어요.
>
> 추가로 고칠 점 없으면 승인 부탁드려요.

<a id="discussion-88"></a>
## #88 feat: R2 그래프 B(식후 기록) 뼈대 — 식후 한 탭·선택 접시 사진·맛봄 확인·기록

### 2026-11-27T05:41:58Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/88#issuecomment-7210863579)

> 홍주님 리뷰 감사합니다. 반영했어요(d6125dc).
>
> - **시작 입력:** 말씀대로 그래프 A 결과에 아직 값이 없어서, `food_groups`·`challenge_vegetable`이 없어도 안전하게 기록되게 했어요(식품군 없이 `confirmed`, 맛봄 질문 없음). 회귀 테스트 `test_plan_without_groups_or_vegetable_is_recorded_safely`를 추가했어요. `recheck_plan`에 `name`·`challenge_vegetable`·`food_groups`가 추가되면 그래프 A 승인 결과에 실어서 B로 넘기는 건 R2가 이어서 할게요.
> - **`challenge_vegetable`:** R3 값을 그대로 써요. 메뉴에 그 채소가 실제로 없으면 `null`이라 맛봄을 묻지 않아요. 주석에도 "아이가 받지 않은 채소로 맛봄을 기록하지 않는다"고 적었어요.
> - **`revision`:** 그래프는 지금처럼 1로 만들고, 같은 날 다른 계획·늦은 답은 R6 `save_meal_record`가 `revision`을 올리는 방식을 제안으로 주석에 적었어요. 현진님 답을 보고 확정할게요.
> - **`result.status`:** `approved`로 둘게요. state.md 7절 계약에 "B·C: 기록·저장 완료 = `approved`"로 정해져 있고, 값을 바꾸면 R6 원장의 `result_status` 값도 같이 바꿔야 해요. 화면은 작업의 `graph`(`meal_record`)로 A 결과와 구분할 수 있어요.
>
> 테스트 447개 통과, ruff 검사·포맷 통과.

<a id="discussion-89"></a>
## #89 feat: R2 그래프 D(월간 리포트) 뼈대 — 집계·다음 달 메뉴·검증·화면 데이터

### 2026-11-27T07:09:44Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/89#issuecomment-7212202068)

> @HJin-00 @nahongju1 현진님·홍주님, 리뷰 감사합니다. R2 쪽 세 가지를 반영했어요(60f4b84). 최신 develop도 병합했고, 테스트 484개·ruff 통과입니다.
>
> **반영**
> - **2. D3 형식 검사:** 키뿐 아니라 타입도 봐요. `menu_id`·`name`은 빈 값이 아닌 글자, `version`은 정수(bool 제외), `main_food_group`은 글자 또는 `null`만 통과해요. `name: None`, 리스트 `menu_id`는 버리고 작업은 실패하지 않아요(회귀 테스트 6건).
> - **4. `conditions` 누락:** `{}`로 받아 리포트(집계)는 그대로 만들고, 다음 달 메뉴만 `allergy_unconfirmed`로 비워요. 알레르기 상태가 `known`이 아니면 R3 `suggest_next_month_menus`를 부르지 않아요.
> - **5. `data_source`:** `load_report_data`의 `"mock" | "stored"`를 결과 `data_source`에 그대로 실어요. 그 밖의 값이나 누락은 `null`이에요. 화면(R4)은 `mock`일 때 "가상 30일 데이터"를 표시하면 돼요.
>
> **R3 PR 대기**
> - 1. 빈 추천 이유(빠진 이유별 메뉴 수), 3. 진행 중인 달(`end_date`)은 홍주님 PR이 들어오면 그래프 D 결과에 그대로 싣는 걸 R2가 이어서 할게요.
>
> **R6 답 확인**
> - 작업 원장 실행(`queued → running → done`)과 가구·아이·월 단위 결과 1개 저장 제안에 동의해요.
>
> 추가로 고칠 점 없으면 승인 부탁드려요.

<a id="discussion-95"></a>
## #95 [R6] Tool 팩토리와 그래프 A·C 운영 연결

### 2026-12-01T03:40:25Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/95#issuecomment-7299947060)

> @HJin-00 현진님, R2(박서현)입니다. #125 통합 시연 준비하면서 develop(`0aa4b51`) 기준으로 그래프 Tool Protocol과 실제 구현을 대조해 봤어요. 범위 맞추기용으로 남깁니다.
>
> ## 그래프별 Tool 구현 상태
> | 그래프 | Tool | 구현 | 담당·이슈 |
> | --- | --- | --- | --- |
> | A | `rank_menus`·`build_school_meal`·`suggest_alternatives`·`recheck_plan`·`apply_ingredient_resolutions` | 있음 (`app/planning`) | R3 |
> | A | `load_menu_context` | 없음 | R6 #99 |
> | A | `check_photo_quality`·`recognize_ingredients` | 없음 | R6·R1 #97 |
> | A | `load_label_context` | 없음 | R6 #74 |
> | B | `finalize_plate_image` | 있음 (`tools/images/plate.py`, 어댑터 필요) | R6 |
> | B | `check_plate_photo`·`delete_plate_image`·`read_plate_state` | 없음 | R6 #97 |
> | B | `save_meal_record`·`refresh_balance` | 없음 (R3 `weekly_balance`는 있음) | R6 #101·#114 |
> | C | `save_school_meals`·`delete_schedule_image` | 있음 (어댑터 필요) | R6 |
> | C | `fetch_neis_meals` | #167 리뷰 중 | R6 |
> | C | `check_schedule_quality`·`recognize_schedule` | 없음 | R6·R1 #97 |
> | D | `next_month_menu_plan` | 있음 | R3 |
> | D | `load_report_data` | 없음 | R6 #103 |
>
> API는 저녁 계획 시작·작업 조회만 있고, 재개(#98, `validate_answer`는 #156으로 제공), B·C·D 시작 API는 아직이에요.
>
> ## 범위 확인 부탁
> 1. **B·D도 팩토리 대상에 넣기:** 본문은 A·C만 적혀 있는데, B·D도 같은 Worker(`build_graph(job.graph, tools_for_job(job))`)에서 돌아요. 팩토리가 `job.graph`(`dinner_plan`·`meal_record`·`school_meal`·`monthly_report`)별 Tool 묶음을 돌려주면 돼요.
> 2. **환경변수 이름:** `ONEEAT_DINNER_TOOLS_FACTORY`가 저녁 전용처럼 읽혀요. 이름을 바꿀지, 그대로 두고 README에 "모든 그래프용"이라고 적을지 정해 주세요(운영 설정과 묶여 있어 R6 판단이 맞아요).
> 3. **Mock 표시:** Mock으로 연결하는 Tool은 결과나 로그에 Mock임을 남겨 주세요(CLAUDE.md "실제 호출·팀 Mock 구분").
>
> ## R2 제안: Mock 우선 연결을 도울게요
> 그래프 A만 봐도 Vision(#97)·조건 조회(#99)·라벨 조회(#74)가 없어서, 본문의 "Mock으로 먼저 연결해 실서버에서 `approved` 확인"이 지금 시연의 유일한 경로예요. 원하시면 R2가 **"R6 Mock + 실제 R3"로 그래프 A가 `approved`까지 가는 팩토리**를 만들어 PR로 올릴게요(로컬·CI 전용, 운영 `ONEEAT_JOB_READER=mysql`·팩토리 켜기는 본문 조건대로 R6 판단). R6가 직접 하실 계획이면 그대로 진행해 주세요.

<a id="discussion-98"></a>
## #98 [R6] 재개 API와 `validate_answer`

### 2026-12-01T01:05:33Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/98#issuecomment-7297076440)

> @HJin-00 현진님, R2(박서현)입니다. 이 이슈의 `validate_answer` 추출은 `runner.py`가 R2 파일이라 R2가 맡아 #156으로 올렸어요. 규칙은 그대로 두고 공개 함수로 꺼냈고, `GraphRunner.resume`도 같은 함수를 써요. 재개 API에서 `accept_job_response` 바로 앞에 `validate_answer({"kind": row.pending_type, **row.pending_payload}, data, actor_role=, actor_id=)`로 부르면 되고, `JobForbidden`은 403·`InvalidAnswer`는 422예요. `pending`은 꼭 원장 저장값으로 만들어 주세요(자세한 내용은 #156 본문).

<a id="discussion-100"></a>
## #100 [R6] 그래프 C 운영 Tool과 급식 등록 API

### 2026-12-01T02:27:58Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/100#issuecomment-7298643145)

> #162 병합 후 R2·R6 구현 기준을 남깁니다.
>
> **결정.** C7의 `saved_count`는 이번 작업에서 실제로 추가하거나 최신 확인으로 교체한 급식 행 수입니다. 최신 데이터가 이미 있어 건너뛴 행은 제외합니다. 예전 확인 1건이 전부 건너뛰어졌다면 `saved_count: 0`입니다.
>
> - [ ] **R6** · `save_school_meals(source_id, rows, job_id)`가 반영 건수를 반환하도록 하고, 급식 저장과 같은 트랜잭션에서 작업별 건수를 기록합니다. 동일 작업·동일 응답의 재시도는 처음 확정한 건수를 반환합니다. 같은 작업에 다른 응답이 들어오면 현재처럼 충돌로 처리합니다.
> - [ ] **R2** · C7은 요청 행 수 대신 저장 Tool이 반환한 건수를 `saved_count`에 넣습니다. 전부 반영, 일부 반영, 전부 건너뜀, 동일 작업 재시도에서 건수와 메뉴가 기대대로 유지되는지 검증합니다.
>
> 관련 리뷰: https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/162#pullrequestreview-6124044550

<a id="discussion-102"></a>
## #102 [R6] 작업 원장 복구·만료 주기 작업

### 2026-12-03T00:19:21Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/102#issuecomment-7363056587)

> @HJin-00 현진님, R2(박서현)입니다. 두 가지 모두 **방향에 동의**해요. develop `220ae6d` 코드를 기준으로 조건을 조금 더 구체적으로 적어 볼게요.
>
> ### 1. 회수 시점 — 동의
> - `updated_at`만으로 회수하지 않는 것이 맞아요. Worker가 아직 살아서 그래프를 돌리는 중이면, 회수 뒤에도 체크포인트를 계속 써서 새 실행과 섞여요. 원장의 늦은 저장은 버전 조건으로 막히지만, 체크포인트는 막히지 않아요.
> - 지금 설정은 `acks_late`가 없어서(`worker/config.py`), Worker가 죽어도 Celery가 태스크를 다시 보내지 않아요. 그래서 `running`이 그대로 남는다는 점도 맞아요.
> - **연결 방법(제안):** 선점 UPDATE(`claim_queued_job`, `_CLAIM_RESUMING`)에서 `claimed_by`(Celery `request.hostname`), `claimed_task_id`(`request.id`), `claimed_at`을 같이 기록해요.
> - **종료 확인(1차, 제안):** 운영자가 작업 ID를 지정해 실행해요. 회수 조건은 두 가지예요.
>   - `celery inspect active`에 그 `claimed_task_id`가 없어야 해요.
>   - 그 hostname의 Worker가 `claimed_at` 뒤에 다시 시작됐거나, 운영자가 프로세스 종료를 확인해야 해요.
>   - 둘 다 확인되지 않으면 회수하지 않아요.
>
> ### 2. 재실행 지점 — 동의, 판정 조건 제안
> **어느 쪽으로 되돌릴지는 원장만으로 정할 수 있어요.**
> - `_CLAIM_RESUMING`은 `accepted_input`을 지우지 않고, `save_job_outcome`에서만 `NULL`로 만들어요.
> - 그래서 `running`이면서 `accepted_input IS NULL`이면 처음 시작한 작업이고, 값이 있으면 응답을 수락한 뒤의 작업이에요.
> - 수락 이후 다른 저장이 없었다는 조건은 `version = accepted_version + 2`예요(수락 +1, 선점 +1).
>
> **체크포인트 판정(R2 함수로 제공 제안).** `graph.get_state({"thread_id": job_id})`로 아래처럼 나눠요.
>
> | 체크포인트 | 회수 | 이유 |
> | --- | --- | --- |
> | 응답 후: 마지막 체크포인트에 대기 interrupt가 정확히 1개이고, `kind`·내용이 원장 `pending_type`·`pending_payload`와 같음 | `resuming` | 응답이 아직 반영되지 않았으므로 같은 응답을 한 번 적용 |
> | 응답 후: B `confirm_meal`이고 체크포인트가 비어 있음 | `resuming` | #192 경로. Worker가 첫 응답 때 체크포인트를 만듦(`worker/tasks.py`) |
> | 처음 시작: 체크포인트 없음 | `queued` | 처음부터 다시 실행해도 같음 |
> | 처음 시작: 체크포인트 있음 | 별도 복구 대상 | 입력을 다시 넣으면 첫 노드부터 다시 돌 수 있어, 후보 Tool 1회 원칙과 충돌(LangGraph 동작 **확인 필요**) |
> | 그 밖(체크포인트가 대기 지점을 지났거나, 새 대기·종료에 도달함) | 별도 복구 대상 | 같은 응답을 다시 적용하지 않음 |
>
> - **별도 복구 대상의 끝맺음(제안):** `running`으로 계속 두면 화면이 "처리 중"에 머물러요. 운영자가 확인한 뒤 `failed`(`WORKER_LOST` 제안)로 끝내고, 부모에게는 새 작업 시작을 안내하는 방식을 제안해요. B가 이렇게 끝나면 기록이 없으니, 미확인 끼니로 집계에서 빠지는 원칙과도 맞아요.
> - **2차 후보(1차 범위 밖):** 대기 지점을 지난 체크포인트는 `invoke(None)`으로 마지막 체크포인트부터 이어 갈 수 있어요. 이미 새 대기나 종료에 도달했다면, 체크포인트에서 결과만 다시 만들어 저장할 수도 있어요. 1차는 말씀하신 대로 보수적으로 가는 게 좋아요.
>
> ### 중복 방지 확인 대상
> - **A 승인:** 그래프 밖(`execution.py` → `save_dinner_approval`)에서 선점 버전 조건으로 한 트랜잭션에 저장해요. 회수로 버전이 오르면 옛 Worker의 저장은 0행이 돼요(코드 확인).
> - **B `save_meal_record`:** `record_key` 기준으로 멱등하고, 같은 작업을 다시 실행해도 1회만 반영돼요(`graph_b.py`). 사진 정리도 멱등해요.
> - **C `save_school_meals`:** 멱등 저장이에요(`graph_c.py`). 회수 후 재실행 테스트에서 행 수가 늘지 않는지 같이 봐 주세요.
> - 중단된 노드는 다시 실행되므로 Vision·Tool 호출이 한 번 더 일어날 수 있어요. 비용 문제일 뿐 결과는 같아요.
>
> ### 역할(제안)
> - **R2:** 위 표의 체크포인트 판정 함수(`recovery_point(job)` 형태), 메모리 원장 기반 통합 테스트(경우별 1개)
> - **R6:** 선점 기록 컬럼, 운영 회수 명령, `running`·`version` 조건 UPDATE, MySQL 스모크
> - **§5 문구:** 합의되면 #225 자동 재등록 한 줄과 함께 R2가 문서 PR로 올릴게요. R6가 같이 올려도 괜찮아요.

### 2026-12-03T00:26:03Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/102#issuecomment-7363185576)

> @HJin-00 위 댓글에서 "확인 필요"로 남긴 LangGraph 동작을 확인했어요. 우리 저장소 venv의 LangGraph 1.2.24와 `MemorySaver`로 작은 그래프를 만들어 Worker 중단을 예외로 흉내 냈어요. 앞서 제안한 판정 표가 그대로 맞아요.
>
> | 경우 | 다시 실행한 방법 | 결과 |
> | --- | --- | --- |
> | 처음 시작하다 2번째 노드에서 중단 | 같은 입력으로 `invoke(input)` | **첫 노드부터 다시 실행**. 누적 필드에 첫 노드 기록이 2번 들어감 |
> | 같은 경우 | `invoke(None)` | 중단된 노드부터 이어서 실행, 중복 없음 |
> | 응답을 받은 노드 안에서 중단 | 같은 응답으로 `Command(resume)` | 체크포인트가 그 대기에 그대로 있어서 응답이 한 번만 정상 반영 |
> | 응답 반영 뒤 다음 노드에서 중단 | `Command(resume=다른 값)` | 새 값은 무시되고 남은 노드만 실행(앞 응답 유지) |
> | 응답 반영 뒤 **다음 대기까지 갔지만** 원장 저장 전에 중단 | 같은 응답으로 `Command(resume)` | **옛 응답이 새 질문의 답으로 들어감** |
>
> ### 정리
> - 처음 시작한 작업에 체크포인트가 있으면 `queued`로 돌리면 안 돼요. 노드가 다시 실행돼 후보 Tool이 다시 불리고 상태가 중복돼요. 별도 복구 대상으로 두는 게 맞아요.
> - `resuming`으로 되돌리는 것은 체크포인트의 대기 `kind`·내용이 원장 `pending_type`·`pending_payload`와 같을 때만 해야 해요. 마지막 경우처럼 체크포인트가 이미 새 대기에 있으면, 같은 응답이 다음 질문(예: A9 승인)에 그대로 들어가요. 이 비교가 반드시 필요해요.
> - 2차 후보였던 "`invoke(None)`으로 이어 가기"는 응답 반영 뒤 다음 노드에서 중단된 경우에만 안전해요. 새 대기나 종료에 도달한 경우는 체크포인트에서 결과를 다시 만들어 저장하는 쪽이에요.
> - **남은 확인:** MySQL 체크포인터(`open_mysql_checkpointer`)도 같은 의미로 동작하는지는 회수 통합 테스트에서 함께 확인할게요.

### 2026-12-03T01:46:57Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/102#issuecomment-7364728230)

> @HJin-00 현진님, R2(박서현)입니다. 답이 늦어 죄송해요. 제안하신 호출 형식에 **동의**해요. 입력 타입 이름만 조금 바꿔서 R2 쪽 함수와 테스트를 만들었어요. R2 PR로 곧 올릴게요.
>
> ### 확정 형식
> ```python
> from app.graphs.recovery import RunningJob, recovery_point
>
> recovery_point(job: RunningJob, *, checkpointer) -> RecoveryPoint
> # RecoveryPoint = {"action": "queued" | "resuming" | "manual", "reason": str}
>
> @dataclass(frozen=True)
> class RunningJob:  # R6가 원장 행에서 채움
>     job_id: str
>     graph: str
>     status: str
>     version: int
>     accepted_input: dict | None
>     accepted_version: int | None
>     pending_type: str | None
>     pending_payload: dict | None
> ```
> - **입력 타입:** `JobRecord` 대신 `RunningJob`을 새로 뒀어요. 메모리 원장의 `JobRecord`에는 `accepted_version`이 없고, 대기 정보가 `pending` 하나로 묶여 있어서 MySQL 행과 모양이 달라요. 제안하신 8개 필드를 그대로 담았어요.
> - **체크포인터:** `open_mysql_checkpointer()`로 연 저장소를 그대로 넘기면 돼요. 함수 안에서 `build_graph(job.graph, None, checkpointer=...)`로 그래프만 컴파일하고 `get_state`로 읽어요. Tool은 부르지 않아서 Tool 팩토리가 필요 없어요.
> - **읽기 전용:** 원장과 체크포인트 모두 쓰지 않아요(테스트로 확인). 원장 변경은 말씀하신 대로 R6 명령만 해요.
>
> ### `reason` (로그·운영 확인용)
> | `action` | `reason` | 뜻 |
> | --- | --- | --- |
> | `queued` | `not_started` | 처음 시작, 체크포인트 없음 |
> | `resuming` | `pending_matches` | 체크포인트의 대기 1개가 원장 `pending_type`·`pending_payload`와 같음 |
> | `resuming` | `meal_no_checkpoint` | B `confirm_meal` 첫 응답, 체크포인트 없음(#192) |
> | `manual` | `checkpoint_after_start` | 처음 시작인데 체크포인트 있음 |
> | `manual` | `checkpoint_advanced` | 대기 지점을 지났거나 다른 질문(같은 종류라도 내용이 다르면 포함) |
> | `manual` | `version_moved` | `version ≠ accepted_version + 2` |
> | `manual` | `checkpoint_missing` | 응답 수락 후인데 체크포인트 없음(B1 제외) |
> | `manual` | `not_running` · `unknown_graph` · `ledger_inconsistent` | `status`가 `running`이 아님 · 알 수 없는 그래프 · `accepted_input`/`accepted_version`/`pending_type`이 서로 맞지 않음 |
>
> - 제안하신 6개 이름은 그대로 썼고, 마지막 줄의 3개와 `checkpoint_missing`을 더했어요.
> - **B1 비교 예외:** #192 승인 트랜잭션이 B1 `pending_payload`에 `child_id`·`plan_id`를 넣는데, 그래프 B의 `confirm_meal` 질문에는 이 둘이 없어요(입력으로 들고 있어요). 그래서 B1만 이 두 키를 빼고 비교해요. 다른 대기는 JSON 정규화 값으로 정확히 같은지 봐요.
>
> ### 회수 명령 동작 — 동의
> - `manual`이면 바로 실패 처리하지 않고 이유만 출력, `--fail`일 때만 `failed`·`WORKER_LOST`로 처리하는 방식에 동의해요.
> - `queued`·`resuming`으로 되돌린 뒤 알림은 #225 자동 재발행이 보내는 흐름도 좋아요. `resuming`으로 되돌릴 때 `accepted_input`·`accepted_version`·`pending_type`·`pending_payload`는 그대로 두셔야 Worker가 같은 응답으로 재개해요.
>
> ### R2 진행
> - 함수·테스트 14개(실제 그래프 A·B + 메모리 체크포인터): 처음 시작 2경우, 같은 대기·대기 지점 지남·같은 종류 다른 내용, 버전 이동, 체크포인트 없음, B1 2경우, 예외 행 4개, 읽기 전용 확인.
> - `state.md` §5에 #225 자동 재등록과 `running` 회수 규칙(위 표), §7에 #231 공개 형식을 같은 PR로 올릴게요.
> - MySQL 체크포인터(`PyMySQLSaver`)로 같은 판정이 나오는지는 R6 MySQL 스모크에서 함께 확인 부탁드려요.

### 2026-12-03T02:38:48Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/102#issuecomment-7365701424)

> @HJin-00 현진님, R2(박서현)입니다. `recovery_point`와 상태 계약이 #236으로 병합됐어요(`21597cf`). 이어서 #102의 남은 항목을 정리해 둘게요.
>
> - **R6 남은 일:** 선점 기록 컬럼(`claimed_by`·`claimed_task_id`·`claimed_at`), 회수 명령, MySQL 스모크
> - **스모크 결과를 #102에 남겨 주세요:** 아래 두 가지와 실행 기록 링크예요.
>   1. 원장과 `PyMySQLSaver`가 같은 대기를 가리킬 때 A(`choose_menu`·`resolve_ingredients`·`approve_plan`)와 B2·B5, B1이 `resuming`(`pending_matches`·`meal_no_checkpoint`)으로 판정되는지
>   2. 체크포인트가 다음 질문으로 넘어간 경우 `manual`(`checkpoint_advanced`)로 판정하고, 이전 응답을 다시 적용하거나 원장을 바꾸지 않는지(`--fail`일 때만 `failed`·`WORKER_LOST`)
> - 결과가 합의와 다르면 어느 필드가 저장 경로에서 바뀌었는지(원장 `pending_payload`와 interrupt 값) 알려 주세요. R2가 `recovery_point` 비교 규칙을 맞출게요.
> - R2는 그 결과를 확인한 뒤 #125 체크리스트의 MySQL 검증 항목을 완료 처리할게요.

<a id="discussion-112"></a>
## #112 [R6] 장보기 API와 제휴몰 연결(모의)

### 2026-11-30T06:40:08Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/112#issuecomment-7270884565)

> @HJin-00 현진님, R2(박서현)입니다. A10 후속 선택 위치를 **2안(그래프 밖, 승인 후 별도 API)**으로 정하자고 제안드려요. 이 이슈의 "A10 장보기 외부 연결 요청을 이 API와 잇는 담당" 항목에 대한 답이에요.
>
> ## 제안 (R2, R6 확인 필요)
> - **그래프 A는 A9 승인에서 `done(approved)`로 끝납니다.** `choose_followups` 대기는 만들지 않아요. 장보기 연결은 AI 판단이 없는 조회·기록이라 그래프 대기보다 API가 맞다고 봤어요("계산·조회·기록은 Tool").
> - **장보기 목록의 출처:** 승인 결과의 `to_buy`(A9 승인 직후 재검사 기준, R3 `recheck_plan`의 부족량)예요. 승인 저장(#111) 때 `plan_id`로 장보기 항목을 만들면 돼요. 부족량은 R3 값만 쓰고 서버에서 다시 계산하지 않아요.
> - **외부 연결:** 이 이슈의 `POST .../shopping-list/{item_id}/partner-link`(부모)를 그대로 쓰고, 부모가 누른 경우에만 연결해요. 누르지 않으면 아무것도 하지 않아요(지금 문서의 "기한 내 미응답 → 실행 없음"과 같은 결과).
> - **이유:** A9 뒤에 대기를 두면 작업이 `waiting`으로 남아, #101의 "A9 승인 저장과 같은 트랜잭션에서 `plan_id` 발급·B 작업 생성"과 시점이 꼬이고 기한 처리 경로가 하나 더 생겨요.
>
> ## 문서 반영 (R2 후속, #124)
> - `04_서비스설계.md` 6-3절 A10·A11 행과 100행, `state.md` 5절 `waiting(choose_followups)` 전이·A10 미응답 문단·6절 `choose_followups` 행·9절 5번을 2안으로 바꿀게요.
> - `08_API명세.md` A절의 장보기·오븐 API 경로는 R6가 정해 주시면 문서에서 그 경로를 가리킬게요.
>
> 동의하시면 이 방향으로 문서 PR 올릴게요.

### 2026-11-30T06:57:43Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/112#issuecomment-7271197496)

> @HJin-00 @nahongju1 현진님·홍주님, R2(박서현)입니다. #124의 남은 범위인 **A4a "오늘은 요리 못 해요" 대체 상품** 그래프를 만들기 전에, 대체 상품 후보와 성분 정보를 받을 형식을 제안드려요. 모두 **제안**이고 R6·R3 확인이 필요해요.
>
> ## 그래프 A4a 흐름 (기획서 13·20쪽, 04 §6-3 A4a 행)
> | 순서 | 노드 | 입력 → 출력 | 분기 | 담당 |
> | --- | --- | --- | --- | --- |
> | A4a-1 | 후보 조회 | R6 `load_substitute_candidates(household_id, meal_date)` | 제휴 표시 동의 꺼짐·후보 0개 → `held(no_substitute)` | R6 Tool |
> | A4a-2 | 사전 검증 | R3 `check_substitute_product(conditions, product)` 후보마다 | 통과한 **첫 1개만** 제시. 통과 0개 → `held(no_substitute)` | R3 Tool |
> | A4a-3 | **[중단] 부모 선택** `choose_substitute` | 상품 1개 → `{"accepted": bool}` | `false` → `rejected` 종료 | 감독(R2)·R4 |
> | A4a-4 | 최신 성분 재검사 | R6가 같은 `product_id`의 최신 원본을 다시 주고 R3 재검사 | 통과 → A4a-5 / 라벨 해시 변경·미확인·불일치 → `held(needs_confirmation)` / 등록 알레르기 → `held(validation_failed)` | R3·R6 |
> | A4a-5 | **[중단] 최종 부모 승인** `approve_substitute` | `{"approved": bool}` | 승인 → `done(substitute)` / 거절 → `rejected` | 감독(R2)·R4 |
>
> - 단순 선택으로 끝내지 않고(A4a-3 뒤에 재검사·최종 승인), 미확인·알레르기 모름 상품은 **부모 확인으로도 통과시키지 않고 후보에서 뺍니다**(state.md 6절 `choose_substitute` 행). A4a 안에서 성분 확인 질문은 만들지 않아요.
> - 동일 입력 재추천 없음: A4a-2는 1회만 하고, 거절하면 다른 상품을 다시 찾지 않아요(제안).
>
> ## R6 질문 1: `load_substitute_candidates` 반환 형식 (제안)
> ```json
> {
>   "partner_display": true,
>   "candidates": [
>     {
>       "product_id": "partner-mock-001",
>       "name": "두부 채소 덮밥 도시락",
>       "is_partner": true,
>       "source": "partner_mock",
>       "product_facts": {
>         "product_id": "partner-mock-001",
>         "label_hash": "sha256:...",
>         "allergy_numbers": [5, 6],
>         "flagged_allergens": ["soybean", "wheat"],
>         "unknown_components": [],
>         "cross_contact": ["egg"]
>       },
>       "food_groups": ["곡류", "단백질", "채소"]
>     }
>   ]
> }
> ```
> - `product_facts`는 지금 재료용 `product_facts`(#52, r3_tools.md 2절)와 **같은 모양**으로 주시면 R3 판정 규칙(원문 번호·플래그 합집합, 미매핑·불일치·미확인 보류, 해시 비교)을 그대로 쓸 수 있어요.
> - `partner_display: false`(제휴 표시 동의 끔, #106)면 `candidates`는 빈 목록으로 주세요. 그래프는 아무것도 노출하지 않고 보류해요.
> - `cross_contact`(혼입 우려)는 실제 함유와 따로 주세요(CLAUDE.md 알레르기 데이터 원칙).
> - 원본 자료 이용 허락 전에는 **Mock만**(`source: "partner_mock"`), 화면에 Mock 표시(R4).
> - 정렬 기준(가격·거리 등)은 R6가 정해서 순서대로 주시면, 그래프는 R3를 통과한 첫 상품만 씁니다.
> - A4a-4용으로 `load_substitute_candidates`를 다시 부를지, `load_product_facts(product_id)` 같은 단건 조회를 둘지 정해 주세요(제안: 단건 조회).
>
> ## R3 질문 2: `check_substitute_product(conditions, product)` (신규 Tool 제안)
> - 반환: `recheck_plan`과 같은 모양 `{"ok", "issues", "needs_confirmation"}` + 그래프 B 시작 입력용 `name`·`food_groups`(검수 정보만, 모르면 `[]`)·`challenge_vegetable: null`
> - 규칙: 등록 알레르기 합집합에 걸리면 `issues`(`allergen_hit`), 원문 번호·플래그 불일치·미매핑·미확인 원재료·알레르기 모름·혼입 우려는 `needs_confirmation`. A4a-2에서는 **`ok`만** 후보로 써요.
> - `food_groups`를 상품 원본에서 받을지, R3가 정할지 의견 부탁드려요(B 식후 기록 집계에 들어가요).
>
> ## 결과 형식 (R2 제안, state.md 7절 `substitute`)
> ```json
> {"status": "substitute", "accepted": true,
>  "product": {"product_id", "name", "is_partner", "source", "label_hash"},
>  "menu": {"name"}, "food_groups": [...], "challenge_vegetable": null}
> ```
> - B 식후 기록은 이 결과로 시작해요(`plan_id`는 R6 승인 저장 때, #101·#111). 구매·결제는 외부 연결만 하고 자체 결제·배송은 만들지 않아요(제외 범위).
> - 새 대기 종류 `approve_substitute`(`{"approved": bool}`, 부모만)를 state.md 6절과 runner에 추가할게요.
>
> 형식이 정해지면 그래프 A4a를 R6 Mock·R3 Tool 대역으로 먼저 구현하고 테스트를 붙일게요.

### 2026-12-01T06:33:21Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/112#issuecomment-7303007493)

> @HJin-00 현진님, A4a 대체 상품 연결 전에 두 가지만 확인 부탁드려요. R3의 상품 판정 Tool은 #173으로 병합됐어요.
>
> 1. **후보 조회** · `load_substitute_candidates(household_id, meal_date)`가 `{partner_display, candidates}`를 반환하고, 제휴 표시 동의가 꺼져 있으면 `partner_display: false`와 빈 후보 목록을 주는 형식으로 진행해도 될까요? 후보별 필드는 [기존 제안](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/112#issuecomment-7271197496)에 적어 뒀어요.
> 2. **최신 성분표 재조회** · 부모가 상품을 선택하면, 같은 `product_id`로 최신 `product_facts`와 `label_hash`를 조회하는 단건 Tool을 쓸 수 있을까요?
>
> 둘 다 가능하면 “1번 형식 OK, 2번 단건 조회 OK”라고 답해 주세요. 바꿀 부분이 있으면 해당 번호와 변경 사항만 알려주세요.

<a id="discussion-113"></a>
## #113 [R6] LG 가상 오븐: ThinQ 지원·토큰 확인과 팀 Mock

### 2026-11-30T06:40:09Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/113#issuecomment-7270885036)

> @HJin-00 현진님, R2(박서현)입니다. 이 이슈의 "그래프 밖 별도 경로로 둘지 R2와 결정" 항목에 대한 답으로 **2안(그래프 밖, 승인 후 별도 API)**을 제안드려요. 장보기 쪽은 #112에 같은 내용을 남겼어요.
>
> ## 제안 (R2, R6 확인 필요)
> - **그래프 A는 A9 승인에서 `done(approved)`로 끝나고, A10·A11 대기는 만들지 않아요.** 예열은 AI 판단이 없는 외부 호출이라 그래프 노드보다 API가 맞다고 봤어요.
> - **예열 API(제안):** 부모만 호출하는 예열 요청 API(예: `POST /v1/households/{hid}/dinner-plans/{plan_id}/oven-preheat`). 경로와 이름은 R6가 정해 주세요. 승인된 계획(`approved`)에만 허용하고, 서버가 ThinQ 가상 오븐 또는 팀 Mock을 호출해요.
> - **표시 원칙(CLAUDE.md LG 연계):** 응답의 `source`(`thinq_virtual`·`team_mock`)로 실제 호출과 Mock을 구분하고, 화면(R4)도 그대로 표시해요. 토큰은 서버에만 두고 응답·로그에 남기지 않아요.
> - **미응답:** 부모가 누르지 않으면 호출하지 않아요. 지금 문서의 "기한 내 미응답이면 오븐 호출 없이 `done(approved)`"과 결과가 같고, 기한 처리가 필요 없어요.
> - **멱등성:** 같은 계획의 예열 요청은 `Idempotency-Key`로 1회만 호출해 주세요(state.md 8절).
>
> ## 문서 반영 (R2 후속, #124)
> - `04_서비스설계.md` 6-3절 A10·A11 행과 100행, `state.md` 5·6·9절의 `choose_followups` 관련 내용을 2안으로 바꿀게요.
>
> 동의하시면 이 방향으로 문서 PR 올릴게요.

<a id="discussion-118"></a>
## #118 [R6] 인프라 남은 검증과 비용 관리

### 2026-12-14T06:05:15Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7689341726)

> @HJin-00 @ChoiJiHun39 R2 박서현입니다. 12/14 운영 재배포(`main` `f95885a`) 뒤 운영 앱 확인 결과를 공유합니다. @swhy4322 제출용 APK도 같은 운영 서버를 보므로 함께 공유드립니다.
>
> **환경**
> - 앱: develop `b603614` 디버그 빌드, API 기본값 `https://oneeat.duckdns.org/api`(운영). 앱 쪽 실험 스위치(`ONEEAT_STOCK_SCAN`, `ONEEAT_RECIPE_SEARCH`, `ONEEAT_MENU_MORE_LIVE`)는 모두 끔(기본값)
> - 서버: 운영 Worker A6 켬, A3·A7 끔(현진님 #395 공유 기준)
> - Android 에뮬레이터, 카카오 로그인
>
> **결과**
>
> | 단계 | 결과 |
> | --- | --- |
> | 카카오 로그인 | 통과 |
> | 가족 만들기 | 통과. 시연용 별칭 아이 1명(만 5세·유치원), 보호자 1명 |
> | 홈 | 오늘 점심 급식 카드(서버 연동, 급식 미연결 안내), 저녁 추천 카드, 한 입 도전 카드 표시 |
> | 오늘 저녁 추천 받기 | 503 없이 작업이 돌았고 **"오늘 계획을 보류했어요 · 조건에 맞는 메뉴를 찾지 못했어요"** 표시(후보 0개). A5→A6까지 가지 못함 |
> | 도전 달력(알레르기 "모름") | 채소 목록이 비고 "도전할 채소 고르기" 비활성. 서버 `allergy_unconfirmed` 안전장치로 의도된 동작 |
> | 도전 달력(민감정보 동의 + 아이·보호자 알레르기 "없음" 저장 후) | 채소 목록은 표시되지만 가지·갓·겨자잎·단호박·달래·당근·대추방울토마토·더덕 등 모두 **"메뉴 준비 중"(`menu_pending`)**이라 고를 수 없음 |
>
> **해석**
> - 저녁 추천 보류와 도전 채소 "메뉴 준비 중"은 같은 원인으로 보입니다. 현진님 말씀대로 운영에 검수 완료 저녁 메뉴가 0건이라서, 앱·서버 오류는 아닙니다.
> - 그래서 운영 앱에서는 지금 A6(냉장고 사진 → 다시 찍기/질문)까지 진입할 수 없습니다.
>
> **확인 부탁드릴 점**
> 1. 운영에 검수 메뉴가 들어가는 시점(현진님): 들어가면 같은 시연용 가구로 도전 채소 고르기 → 저녁 추천 → A5→A6를 이어서 확인하겠습니다.
> 2. 시연에서 이 상태를 어떻게 보여 줄지(지훈님): 검수 메뉴가 준비되기 전이면 운영 앱의 저녁 추천·도전 채소는 "보류"와 "준비 중"으로 보입니다. 이 화면을 안전장치 장면으로 쓸지, A6는 격리 서버로 보여 줄지 정해 주시면 좋겠습니다.
>
> 운영 DB에 생긴 것은 시연용 가구 1개(민감정보 동의, 알레르기 없음)와 보류된 저녁 작업 1건입니다. 시연 뒤 정리가 필요하면 말씀 주세요.

### 2026-12-14T06:22:46Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7689675136)

> @HJin-00 현진님, 지훈님 결정(검수 메뉴가 없으면 A6는 격리 서버에서 확인 후 시연)에 따라 격리 서버 A6 확인을 준비하고 있습니다. 세 가지 확인 부탁드립니다.
>
> **준비한 것**
> - 격리 API 터널(`127.0.0.1:8125` → 격리 `8126`) 재연결, `/health` ok
> - 격리 API를 보는 앱 빌드(develop `b603614`, `ONEEAT_API_BASE=http://10.0.2.2:8125`) 설치, 카카오 로그인 완료
>
> **확인 부탁드릴 것**
> 1. **격리 Worker의 A6 설정:** `ONEEAT_SUPERVISOR_AI=on`, `ONEEAT_SUPERVISOR_AI_MODEL`, Vision 키 파일이 격리 Worker에 설정돼 있는지 봐 주세요(A3·A7은 끔). 서버 설정과 키는 제가 열어 보지 않았습니다.
> 2. **AI 판단 여부 확인:** 앱 화면에서는 A6가 AI로 골랐는지 규칙으로 골랐는지 구분되지 않습니다. 제가 앱에서 냉장고 사진 단계를 진행할 때 Worker 로그나 `agent_messages`에서 `source=ai` 여부를 같이 봐 주실 수 있을까요? 진행 시각은 이 이슈에 남기겠습니다.
> 3. **격리 서버 버전:** 마지막으로 확인된 격리 API·Worker는 12/11 `4836002`입니다(A6 코드 #334 포함). 앱은 `b603614`라 #392의 `family_confirmed`가 빠져 모든 후보가 "확인 필요 후보"로 보일 수 있습니다. 시연 전에 격리도 `b603614`(운영과 같은 코드)로 맞추실지 정해 주세요.
>
> 설정이 끝났다고 알려 주시면 바로 저녁 추천 → 직접 조리 → 냉장고 사진(A5) → A6 분기를 진행하고 결과를 여기에 올리겠습니다.

### 2026-12-14T06:34:50Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7689914221)

> @HJin-00 R2 박서현입니다. 답변 확인했습니다.
>
> - **시작 시점:** 현진님 확인 댓글(격리 Worker A6 설정, 격리 서버 버전 맞춤, 마이그레이션 결과)이 올라온 뒤에 시작하겠습니다. 시작할 때 진행 시각을 이 이슈에 먼저 남기겠습니다.
> - **현재 격리 앱 상태:** 격리 API(`4836002`)에서 12/17 저녁 추천을 받아 1순위 칠곡석류국수를 고르고, 재료 확인 화면의 냉장고 사진 요청 단계(A5)에서 멈춰 두었습니다. 사진은 아직 찍지 않았습니다. 이때 후보 3개가 모두 '조리 확인 전'으로 보였는데, 말씀하신 대로 격리 서버에 `family_confirmed`가 없어서인 것으로 보입니다.
> - **버전을 올린 뒤:** 12/17 진행 상태가 유지되는지 먼저 보고, 바뀌었으면 저녁 추천부터 다시 진행하겠습니다.
> - **운영:** 시연 전 검수 메뉴 미반영, 시연 방식(운영 보류 화면 + 격리 A6) 확인했습니다. 시연용 가구 정리는 시연 뒤 필요할 때 부탁드리겠습니다.

### 2026-12-14T06:39:40Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7690009412)

> @HJin-00 R2 박서현입니다. 정리해 주신 내용 확인했습니다.
>
> **정정**
> - 앞 댓글에서 '조리 확인 전'이 `family_confirmed`가 없어서라고 쓴 것은 제 잘못입니다. develop 코드에서도 이 표시는 `cooking_confirmed == false`일 때만 붙고(`today_screen.dart`), 앱에는 아직 `family_confirmed`를 쓰는 곳이 없음을 확인했습니다.
>
> **진행 계획**
> - 12/17 작업은 이어서 하지 않고, 격리 버전을 올린 뒤 **12/18 새 날짜로 저녁 추천부터** 다시 시작하겠습니다. 에뮬레이터 날짜는 12/18로 바꿔 두었습니다.
> - 시작 직전에 진행 시각을 이 이슈에 남기겠습니다.
>
> **답변 부탁드립니다**
> 격리 Worker A6 설정 확인과 버전 맞춤(커밋·마이그레이션 035 적용 결과)이 끝나면 이 이슈에 답 남겨 주세요. 그 댓글을 보고 시작하겠습니다.

### 2026-12-14T07:05:51Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7690540876)

> @HJin-00 R2 박서현입니다. 준비 확인 감사합니다. 격리 A6 확인을 지금 시작합니다.
>
> - **시작:** 12/14 16:06 KST (에뮬레이터 날짜 12/18, 새 날짜로 저녁 추천부터)
> - **가구:** 격리 가구(아이 sunny·달이), 도전 채소 당근(가구 공통)
> - **진행:** 저녁 추천 → 메뉴 선택 → 재료 확인 → 냉장고 사진(A5) → A6
> - 냉장고 사진을 올리는 시각은 끝난 뒤 결과와 함께 남기겠습니다. 그 시각의 Worker 로그에서 `source` 확인 부탁드립니다.

### 2026-12-14T07:11:47Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7690661945)

> @HJin-00 R2 박서현입니다. 격리 앱에서 A5→A6까지 진행했습니다. Worker 로그와 `agent_messages`에서 `source` 확인 부탁드립니다.
>
> **시각 (KST, 12/14)**
> - 16:08:50 첫 사진(에뮬레이터 가상 카메라): 업로드 단계에서 `IMAGE_BLURRY`로 거절. 작업에는 전달되지 않았습니다.
> - **16:10:55 냉장고 사진 제출** ← 이 시각 이후 A6 판단을 봐 주세요.
>
> **입력**
> - 메뉴: 칠곡석류국수(12/18), 등록 재고 확인 화면에서 "냉장고 사진으로 확인하기"로 사진 단계 진입
> - 사진: 제가 만든 합성 냉장고 그림(얼굴·개인 정보 없음). 사진 확인 대상 6개 중 소면·식초·저염소금만 넣고 석류·잣·아몬드는 뺐습니다.
>
> **앱 결과**
> - 소면·저염소금·식초: "사진에서 확인했어요 · 있어요"
> - 석류 등: "사진에서 찾지 못했어요 · 확인 필요"
> - 재촬영 요청 없이 **부모 질문 화면**(있어요/없어요)으로 넘어왔습니다. 확인된 재료 3/11, 8개 확인 필요.
>
> 앱 화면만으로는 이 판단이 AI(`ask`)인지 규칙인지 구분되지 않아, 로그 확인 결과를 기다리겠습니다. 부모 질문 단계에서 멈춰 두었습니다.

### 2026-12-14T07:20:30Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7690838649)

> @HJin-00 R2 박서현입니다. 안내해 주신 방식으로 새 작업에서 다시 진행했습니다. `source` 확인 부탁드립니다.
>
> **시각 (KST, 12/14)**
> - **16:19:38 냉장고 사진 제출** (에뮬레이터 날짜 12/19, 새 저녁 작업)
>
> **입력**
> - 메뉴: 새우 두부 계란찜. 사진 확인 대상 6개: 연두부·칵테일새우·달걀·생크림·무염버터·시금치
> - 사진: 합성 냉장고 그림(얼굴·개인 정보 없음). 칸 이름(위 칸·가운데 칸·아래 칸·야채칸)을 표시했습니다.
>   - 또렷하게: 연두부·달걀(위 칸), 무염버터(가운데 칸)
>   - **일부만 보이게: 생크림 — 가운데 칸에서 반찬통 뒤로 글자 반쯤 가림**
>   - 흐릿하게: 시금치로 보이는 잎채소 — 야채칸 불투명 서랍 너머
>   - 없음: 칵테일새우
>
> **앱 결과**
> - 연두부·달걀·무염버터 확인, 남은 3개(칵테일새우·생크림·시금치)
> - **재촬영 요청:** "사진을 한 번 더 찍어 주세요 · 다른 물건에 가려졌어요. 가운데 칸이 잘 보이게 다시 찍어 주세요. (재촬영·질문은 합쳐서 최대 2번이에요)"
>
> 재촬영 화면에서 멈춰 두었습니다. 이번 판단이 `source=ai`인지, 선택지가 무엇이었는지 봐 주시면 감사하겠습니다.

### 2026-12-14T07:27:21Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7690986225)

> @HJin-00 R2 박서현입니다. 확인 감사합니다. 재촬영 화면에서 두 번째 사진을 올렸습니다. `source` 확인 부탁드립니다.
>
> **시각 (KST, 12/14)**
> - **16:26:32 재촬영 사진 제출** (같은 작업, 12/19 새우 두부 계란찜)
>
> **입력**
> - 첫 사진과 같은 합성 냉장고 그림에서 반찬통만 오른쪽으로 옮겨 **생크림이 가운데 칸에 또렷하게** 보이게 했습니다.
> - 그대로 둔 것: 야채칸 불투명 서랍 너머 흐릿한 잎채소(시금치), 칵테일새우 없음
>
> **앱 결과**
> - 생크림 확인, 남은 2개(칵테일새우·시금치)
> - **재촬영 요청:** "그 부분이 잘 안 보였어요. 야채칸이 잘 보이게 다시 찍어 주세요. (재촬영·질문은 합쳐서 최대 2번이에요)"
>
> 재촬영 2회째 요청으로 보입니다. 이번 판단의 `source`·선택지·남은 횟수를 봐 주시면, 다음 사진 뒤에 마지막 묶음 질문으로 넘어가는지까지 이어서 확인하겠습니다. 지금은 이 화면에서 멈춰 두었습니다.

### 2026-12-14T07:35:08Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7691151576)

> @HJin-00 현진님, 세 번째 사진(두 번을 다 쓴 뒤)도 올렸습니다. 이번에는 `source=rule`이 맞는지 로그로 확인 부탁드립니다.
>
> **올린 시각:** 12/14 **16:34:19 KST** (Done을 누른 시각, 에뮬레이터 날짜는 12/19)
> - 같은 작업입니다: 새우 두부 계란찜, `7d07392a`
> - 사진: 직접 만든 합성 사진. 두 번째 사진에서 흐리게 처리했던 야채칸 시금치를 또렷하게 바꾸고 "시금치" 라벨을 붙였습니다. 칵테일새우는 이번에도 넣지 않았습니다.
>
> **앱 화면**
> - 상단: "마지막 확인이에요. 사진으로 찾지 못한 재료를 직접 골라 주세요." 재촬영 안내는 더 나오지 않았습니다.
> - 시금치: "사진에서 확인했어요 · 있어요"
> - 칵테일새우: "확인 필요 · 사진에서 찾지 못했어요"
> - 당근: "사진 없이 확인해요" (원래 사진 확인 대상이 아닌 재료)
> - 기본 양념(설탕)은 따로 묶여 있습니다.
> - 확인된 재료는 1/4입니다.
>
> **확인 부탁드리는 것**
> 1. 이번 판단이 마지막 묶음 질문(`final: true`)이고 `source=rule`로 남았는지 알려 주세요. 선택지가 하나뿐이라 규칙으로 기록되는 정상 동작인지도 함께 봐 주세요.
> 2. Vision 결과에서 시금치가 확인되고 칵테일새우만 `not_seen`으로 남았는지 알려 주세요.
> 3. 경고나 오류가 없었는지 알려 주세요.
>
> **참고 (작은 관찰):** 기본 양념 칸에 "설탕 · 모두 있어요" 줄과 "설탕 · 확인 필요" 줄이 함께 보입니다. 같은 재료가 두 번 나오는 것인지는 앱 쪽에서 따로 확인해 보겠습니다. A6 판단과는 관계없습니다.
>
> 이 결과가 맞으면 오늘 격리 앱에서 A6를 세 경우(규칙 질문, AI 재촬영 2회) 모두 확인하고, 횟수를 다 쓴 뒤 마지막 질문으로 넘어가는 것까지 확인한 셈입니다.

### 2026-12-14T07:38:11Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7691216087)

> @HJin-00 현진님, 로그 확인 감사합니다. 오늘 격리 앱 A6 확인은 여기까지 마치겠습니다.
>
> **12/14 격리 앱 A6 결과** (운영과 같은 이미지 `b603614`, 에뮬레이터 날짜 12/17~12/19)
>
> | 시각 (KST) | 상황 | 판단 | source |
> | --- | --- | --- | --- |
> | 16:10:55 | 재료를 아예 그리지 않음 (위치 힌트 없음) | 부모에게 질문 | rule (선택지 1개) |
> | 16:19:38 | 생크림이 반쯤 가려짐 | 가운데 칸 오른쪽 위 다시 찍기 | **ai** (2.5초, 규칙 판단과 같음) |
> | 16:26:32 | 야채칸 시금치가 흐림 | 야채칸 왼쪽 아래 다시 찍기 | **ai** (1.9초, 규칙 판단과 같음) |
> | 16:34:19 | 2회를 다 쓴 뒤 | 마지막 묶음 질문 (`ask_final`) | rule (정상) |
>
> - 감독 AI는 규칙이 허용한 선택지 안에서만 골랐습니다. 두 번 모두 일부러 가리거나 흐리게 만든 곳을 정확히 짚었고, 응답은 정해 둔 상한 8초보다 훨씬 빨랐습니다.
> - "재촬영·질문 합산 2회, 이후 묶음 질문 1회"가 실제 앱에서 그대로 동작했습니다.
> - 경고나 오류는 없었습니다.
> - 테스트 사진은 모두 직접 만든 합성 사진입니다.
>
> **남은 것**
> - 설탕이 두 줄로 보이는 문제는 데이터 중복이 아니라 화면 배치 문제로 확인됐습니다. 앱 코드를 확인한 뒤 동현님께 따로 알리겠습니다.
> - 12/19 새우 두부 계란찜 작업은 마지막 질문 단계에 그대로 둡니다. 정리가 필요하면 말씀해 주세요.

### 2026-12-14T07:50:37Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/118#issuecomment-7691479802)

> @HJin-00 현진님, 설탕이 두 줄로 보이는 문제는 #401로 만들어 동현님께 넘겼습니다. 원인은 `dinner_flow_screen.dart`의 기본 양념 카드가 묶음 줄과 재료별 줄을 늘 함께 그리는 것입니다.

<a id="discussion-119"></a>
## #119 [R6] 평가 자동화: 안전·기록·재개 지표

### 2026-12-05T08:29:16Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/119#issuecomment-7434920774)

> ### 12/14 제출용 R2 백엔드 회귀 지표
>
> @ChoiJiHun39 지훈님, #274가 `develop`에 병합돼 제출 자료에 넣을 수 있는 검증 수치를 정리했습니다.
>
> | 지표 | 결과 | 검증 범위 |
> | --- | --- | --- |
> | 알레르기·미확인 성분 승인 위반 | **0/765건** | 합성 카탈로그 개발셋 396건·시험셋 369건 |
> | 재개 응답 수락 | **4/4건** | 임시 MySQL CI에서 정상 응답 사례 |
> | Worker 재개 후 전진·완료 | **4/4건** | 임시 MySQL과 테스트 프로세스 내 Worker를 연결한 스모크 |
> | 잘못된 응답·재전송 처리 | **4/4건** | 거절·재전송 회귀 사례 |
> | 같은 작업 재전송 시 중복·변경 기록 | **0/3건** | 임시 MySQL 기록 재시도 사례 |
>
> 표 제목에 **백엔드 회귀 검증**을 쓰고, #125의 AWS 후보 Tool 호출 실측과 Flutter 통합 시연은 실제 실행 결과가 올라오면 별도로 추가하면 됩니다.
>
> 근거: [#274 안전 평가 CI](https://github.com/lgaxschool-main-project-team1/fridge-planner/actions/runs/47489121013/job/145577572391) · [MySQL·Worker 스모크 CI](https://github.com/lgaxschool-main-project-team1/fridge-planner/actions/runs/47489121013/job/145577798078)

<a id="discussion-121"></a>
## #121 feat: R2 그래프 A 승인 결과에 메뉴 이름·도전 채소·식품군 추가(그래프 B 시작 입력)

### 2026-11-27T07:39:05Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/121#issuecomment-7212681792)

> @HJin-00 현진님, 확인 감사합니다. 선택 사항을 반영했어요(18ba530). 최신 develop(#87·#89)도 병합했고, 로컬 테스트 491개·ruff 통과입니다.
>
> 1. **이름이 끝내 없을 때:** 그래프 A에서도 막았어요. 마지막 재검사와 선택한 메뉴 모두에 이름이 없으면 `approved`가 아니라 `held(validation_failed)`로 끝나고, `details.issues`에 `menu_name_missing`이 들어가요. 그래서 B 작업을 만들 계획이 승인되는 일은 없어요(회귀 테스트 2건: `None`, 공백). R6에서 B 작업을 만들지 않는 방어는 그대로 두셔도 돼요.
> 2. **`plan.version`:** 말씀대로 R6가 승인 저장 때 `plan_id`와 함께 붙여 주세요. 그래프 A 결과는 메뉴 버전(`menu.version`)만 그대로 둘게요.
> 3. **테스트 의존:** 그래프 A 테스트 대역(R6/R3 stand-in `Tools`, `plan_ok`·`at_approval` 등)을 `backend/tests/graph_a_fakes.py`로 옮겼어요. `test_graph_a.py`·`test_graph_a_recheck.py`·`test_graph_b.py`가 모두 여기서 가져오고, 테스트 모듈끼리 직접 import하는 곳은 없어요.
>
> 추가로 고칠 점 없으면 **Approve** 부탁드려요(지금은 댓글만 있어서 GitHub 승인 상태가 비어 있어요).

<a id="discussion-124"></a>
## #124 [R2] 그래프 A: A4a 대체 상품·A10 후속 선택(장보기·오븐)

### 2026-12-07T07:30:06Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/124#issuecomment-7475052226)

> ### R2 통합 확인 · A4a 대체 상품 승인 → 아이별 식후 기록
>
> #297(`813016b`)과 #303(`40f4a1f`)이 `develop`에 병합됐습니다. 격리 시연용 상품 연결과 앱의 Mock 표시는 코드·테스트로 확인했고, 다음 순서로 앱에서 연결을 확인하려고 합니다. [#297 병합 CI](https://github.com/lgaxschool-main-project-team1/fridge-planner/actions/runs/47771504986)
>
> 1. 부모 계정으로 저녁 계획을 시작하고 ‘요리 못 해요’를 선택합니다. 상품 선택·최종 승인 화면 모두 **시연용 제휴 상품(Mock)** 배지가 보이는지 확인합니다.
> 2. 부모가 최종 승인하면 계획 ID가 발급되고, 등록된 아이마다 식후 확인 작업이 하나씩 생성되는지 봅니다. 이 승인으로 새 장보기 항목이 생기지 않는지도 확인합니다.
> 3. 아이별로 ‘먹었어요’에 답하고 접시 사진을 건너뜁니다. 맛봄 질문 없이 각각의 식사 기록이 저장되는지 확인합니다.
>
> **준비 조건:** R6는 #297 반영본, DB 마이그레이션 025, 격리 시연 Worker와 제휴 표시 동의가 있는 시연 가구를 확인합니다. R4는 #303 반영 앱을 같은 격리 환경에 연결합니다.
>
> 실행 날짜와 같은 날에 이 경로를 확인할 수 있는지는 [#125 일정 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7470680046)에서 맞춥니다. R2는 앱 결과와 아이별 작업·저장 결과를 대조해 기록합니다.

### 2026-12-07T08:12:29Z · [원본 댓글](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/124#issuecomment-7475921066)

> @swhy4322 동현님, @ChoiJiHun39 지훈님, **장보기·오븐 앱 화면을 12/14 제출(예정) 전 범위에 넣을지** 정해 주세요.
>
> **현재 상태**
> - 장보기 API(#297)와 오븐 팀 Mock API(#294)는 `develop`에 병합됐습니다.
> - 앱은 두 API를 아직 부르지 않고 "장보기 연결은 준비 중", "예열은 연동 준비 중"으로 안내합니다.
>
> **선택지**
> 1. **둘 다 제출 전 연결:** 시연에서 승인 → 장보기 → 예열까지 보여 줄 수 있습니다. R4 화면 작업과 앱 검증이 늘어납니다.
> 2. **장보기만 연결:** 승인 뒤 사야 할 재료 목록과 구매 상태까지 보여 줍니다. 오븐은 "준비 중"으로 둡니다.
> 3. **둘 다 제출 후로:** 발표에서는 "서버 API 구현, 앱 연결 전"으로 구분해 설명합니다.
>
> R2 의견은 **3번 또는 2번**입니다. 먼저 남은 앱 검증(#125의 급식 등록·식후 미응답 종료, 이 이슈의 대체 상품 → 식후 기록)을 마치는 편이 좋겠습니다. 시간이 남으면 장보기를 연결하는 순서를 제안합니다. 어느 쪽이든 실제 ThinQ 호출은 없으므로 오븐은 팀 Mock으로 표시합니다.
