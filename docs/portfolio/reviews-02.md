# 코드 리뷰 기록 #230–#303

[목록으로 돌아가기](reviews.md)

<a id="review-230"></a>
## #230 feat: 시연 제품 근거와 성분표 확인 해시 연결

### APPROVED · 2026-12-03T00:20:05Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/230#pullrequestreview-6161467242) · 커밋 `8752e5e`

> R2 확인했습니다. A8 대기에 저장한 label_hash를 응답과 먼저 비교하고, 이어서 현재 제품·원본·증빙을 재검사하는 흐름이 상태 계약과 맞습니다. 화면에 H1을 보여 준 뒤 원본이 H2로 바뀌면 H1 응답과 H2 응답을 모두 보류하고, 화면 해시를 생략해도 보류하는 회귀 테스트를 확인했습니다. 해시가 없는 이전 대기에서는 기존 제품·증빙 검사를 사용합니다.
>
> R4 연동 시 label_checked_ok 응답에는 해당 확인 항목에 표시된 label_hash를 그대로 포함하면 됩니다. 시연 Mock의 원본과 증빙도 같은 해시를 사용합니다. 수정 요청 없습니다.

<a id="review-231"></a>
## #231 feat: 가구 작업 이력과 공개 진행 상태 계약

### CHANGES_REQUESTED · 2026-12-03T00:39:10Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/231#pullrequestreview-6161649247) · 커밋 `3104923`

> ## R2 리뷰 (박서현) · head `3104923`
>
> 요청하신 "공개 스냅샷 제외 필드와 그래프 확인 화면 계약"을 확인했어요. **`confirmed_by` 제외는 문제없어요.** 다만 **`details.issues` 제외는 그래프 A 보류 화면 계약과 충돌**해서 변경을 요청할게요. 작업 이력 목록 API는 문제없어요.
>
> ### 1. `details.issues`를 통째로 숨기면 보류 사유를 보여 줄 수 없어요 (변경 요청)
> - `details.issues`는 그래프 A `held` 결과에서만 나와요(`graph_a.py`의 A8 재검사 보류, `hold` 노드의 `validation_failed`·`needs_confirmation`).
> - `state.md` §7은 "`validation_failed`는 `result.details`에 실패 사유와 확인할 조건(검증 결과의 `issues`)을 담아 **보호자에게 보여준다**. 보호자는 조건을 수정한 뒤 새 작업을 시작한다"예요.
> - `issues` 항목은 R3 `rules._entry` 형식(`code`·`rule`·`target`·`message`)이에요. 예를 들어 `allergen_hit`은 "OO: 가족 알레르기·제외 재료", `appliance_unavailable`은 "필요한 가전 없음"이에요. 이 값이 빠지면 화면은 "검증 실패"만 보여 줄 수 있고, 부모가 무엇을 고쳐야 할지 알 수 없어요. #216에서 정리한 "승인 202 뒤 최종 보류는 작업 조회의 `result.reason`·`result.details`로 확인"도 근거가 비게 돼요.
> - 숨긴 이유가 **비부모 구성원에게 알레르기 정보를 보이지 않기 위해서**라면 취지에는 동의해요. 다만 지금 방식으로는 그 목적도 다 이루지 못해요. `details.needs_confirmation`은 남아 있고, 그 안의 `allergy_unknown` 항목에 같은 `allergens` 코드가 들어 있어요.
> - **제안(둘 중 하나):**
>   1. `issues`는 유지하고 공개 형식만 줄이기: 항목마다 `code`·`message`·`target.ingredient_id`만 남기고 `rule`·`combination_version` 같은 내부 값은 빼기
>   2. 역할별 필터: 부모에게는 그대로, 비부모 구성원에게는 `issues`·`needs_confirmation`의 알레르기 항목을 빼기. 이 경우 `public_job_snapshot`에 역할 인자가 필요해요.
> - 어느 쪽이든 `state.md` §7과 08 명세의 보류 결과 문구를 같이 맞추면 돼요. 숨김 규칙이 계약으로 정해지면 R2가 §7을 갱신할게요.
>
> ### 2. `confirmed_by` 제외 — 문제없어요
> - `confirmed_by`는 원장 응답과 그래프 상태의 확인 이력(`ingredient_resolutions`, `fridge_check.py`)에만 들어 있어요. 화면이 읽는 대기 정보(`pending_input`)에는 없어서, 확인 화면 계약과 충돌하지 않아요. 원장·영수증 원본을 바꾸지 않는 것도 테스트로 확인했어요.
> - `product_id`·`label_hash`·`allowed` 유지도 맞아요. `resolve_ingredients`·`approve_plan` 응답 검사에 필요한 값이에요(#187·#189).
>
> ### 3. 작업 이력 API — 문제없어요
> - `running` 필터에 `resuming` 포함, `created_at`·`id` 내림차순 커서, `limit + 1`로 다음 페이지 판정, 가구 밖 404 모두 §5 상태 대응과 맞아요.
> - `stage`를 예시에서 뺀 것도 맞아요(§5 "08의 `stage`는 원장에 없어 아직 반환하지 않는다").
>
> ### 참고 (막지 않아요)
> - 08 명세 표에 `GET /households/{hid}/jobs` 행이 두 개가 됐어요(기존 "그래프·상태·페이지 → 작업 목록"과 새 행). 기존 행을 지워 주세요.

<a id="review-233"></a>
## #233 feat: 도전 채소 설정과 당일 쉬기 요청 연결

### APPROVED · 2026-12-03T01:31:45Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/233#pullrequestreview-6162154355) · 커밋 `0783a00`

> ## R2 리뷰 (박서현) · head `0783a00`
>
> **승인합니다.** 요청하신 전달 위치가 #125 합의와 R2 그래프 A1 입력 형식과 맞아요. 아래 1번은 R2 쪽 후속 작업이에요. 2번은 시연 경로 문제라 병합 전후 어느 쪽이든 정해 주시면 돼요.
>
> ### 확인한 것 (전달 위치)
> - **`household_challenge`:** `load_menu_context` 최상위로 와요(`build_menu_context(include_challenge=True)`). 행이 없으면 `None`이에요.
>   - R2 `dinner_conditions`(`menu_choice.py`)는 키가 있으면(`None` 포함) 이 값을 우선하고, `vegetable`·`start_date`·`previous_vegetables`를 읽어요. `read_challenge`의 반환 형식과 그대로 맞아요.
>   - 행이 없으면 `no_current`, `start_date`가 이상하면 `invalid_start`로 저녁은 도전 없이 계속돼요.
> - **`preferences.skip_challenge_today`:** 작업의 `request_payload`에서 읽어 `load_menu_context` 최상위 `preferences`로 넘겨요. #125 R2 댓글의 "최상위에 작업별 `preferences.skip_challenge_today`" 합의와 같아요.
>   - R3 `conditions.py`도 `preferences.skip_challenge_today`를 이미 불리언 선호로 읽어요.
> - **A9 재조회:** A9 `approve_plan`도 같은 `load_menu_context`를 다시 부르고, 같은 작업 객체라 쉬기 값이 A1·A9에 똑같이 들어가요.
> - **시작 API:** `StrictBool`이고 `true`만 부모 전용(`403 FORBIDDEN`)이에요. `false`·생략은 저장·지문에서 빼서 기존 키 재시도가 `409`가 나지 않아요. #125 합의(R5 확인 포함)와 같아요.
> - CI 통과.
>
> ### 1. R2 후속: A1이 아직 `preferences`를 읽지 않아요
> - 지금 `dinner_conditions`는 `ctx["preferences"]`를 보지 않아요. 그래서 **이 PR만 병합되면 쉬기 요청은 `202`로 받지만 도전 채소는 그대로 적용돼요.**
> - R2가 바로 이어서 처리할게요.
>   - `ctx.preferences`를 `conditions.preferences`에 넣기
>   - 쉬기일 때 `challenge_status: {"status": "skipped"}`로 `suggest_next_challenge`를 부르지 않기
>   - 회귀 테스트: A1 후보 1회 계산, A9 결과 `challenge_vegetable: null`, B 맛봄 질문 없음
> - R4 앱은 아직 이 필드를 보내지 않아서, 그 사이 실제 영향은 없어요. 그래도 운영 배포는 R2 PR과 함께 나가면 좋겠어요.
>
> ### 2. 시연 경로: 설정 API와 시연 Worker의 카탈로그가 달라요
> - 설정 API(`api/households/challenge.py`의 `_tools()`)는 `load_catalog()`, 즉 **운영 카탈로그**를 써요. 운영 카탈로그에는 `verified` 메뉴가 0개라, 당근·브로콜리도 `menu_pending`이 돼서 저장할 수 없어요.
> - 시연 Worker(`DemoDinnerPlanTools`)는 #179 격리 카탈로그(C001)를 써요. 그래서 #125 체크리스트 4절의 서버 시연("브로콜리 저장 → 다음 A에서 `keep` → B 맛봄 질문")을 API로는 할 수 없어요.
> - 운영 기준으로는 맞는 동작이라(검수 메뉴 없는 채소는 저장 불가) 안전 문제는 아니에요. 시연용으로 다음 중 하나를 정해 주세요.
>   1. 시연 설정일 때 API도 같은 시연 카탈로그 쓰기
>   2. 시연 DB에 `household_challenge` 행을 직접 넣는 스크립트(결과에 "합성 검수 시연 데이터" 표시)
>
> ### 참고 (막지 않아요)
> - 작업 중간에 부모가 도전 채소를 바꾸면 A9가 새 채소로 다시 검사해요. 고른 메뉴에 그 채소 옵션이 없으면 `challenge_unavailable`로 보류될 수 있어요. 이건 R2 그래프 쪽에서 A1 결정을 A9까지 유지할지 정할게요(1번 PR에서 같이 볼게요).

<a id="review-238"></a>
## #238 feat: 격리 시연용 C001 도전 채소 주입

### APPROVED · 2026-12-03T02:15:32Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/238#pullrequestreview-6162549513) · 커밋 `d4b20f1`

> R2 승인합니다. 시연 Worker 설정·합성 C001 카탈로그·대상 MySQL UUID를 확인한 뒤에만 기존 도전 저장 함수를 호출합니다. 활성 부모와 최신 가구 조건을 확인하고, 최초 버전 0으로 저장하므로 기존 도전을 덮어쓰지 않습니다. 시연 시드와 설정 API를 대상으로 로컬 테스트 4개를 실행해 통과했습니다.
>
> CodeRabbit의 ProfileNotFound 지적은 유효합니다. 프로필이 없을 때도 다른 저장 실패와 같은 한 줄 안내로 처리해 주시면 좋겠습니다. 현재도 저장 함수가 롤백하므로 병합을 막는 의견은 아닙니다.
>
> #237은 병합 후 새 내부 PR에서 Assign reviewers가 시작되고 리뷰어가 실제로 지정되는지 확인하면 됩니다. #125의 AWS 격리 시연은 기록에 합성 검수 자료를 명시하고, 당일 쉬기 검증은 #235가 포함된 이미지에서 진행하면 됩니다.

<a id="review-239"></a>
## #239 docs: 메뉴 데이터 검수·가족별 확인·변형 레시피 기획 개정

### APPROVED · 2026-12-03T02:34:35Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/239#pullrequestreview-6162717031) · 커밋 `36aff5c`

> ## R2 리뷰 (박서현) · head `36aff5c`
>
> **승인합니다.** #125 PM 결정과 R2 의견(02:10)이 그대로 반영됐고, "정책 확정 ≠ 구현 완료", "계약·회귀 검증 전 운영 필터 완화 금지"를 문서마다 분리해 둔 점이 좋아요. 아래 1~3번은 계약 단계에서 정할 질문이라 병합을 막지 않아요. 결론만 PR에 적어 주시거나 계약 이슈로 넘겨 주시면 돼요.
>
> ### 확인한 것 (그래프 A·B와 맞음)
> - **같은 메뉴 버전 A2~A9:** 그래프 A는 후보의 `menu_id`·`version`을 A8 `recheck_plan`과 A9 승인까지 그대로 들고 가요. 변형을 **별도 메뉴 ID·버전**으로 두면 지금 구조로 원본과 섞이지 않아요(R3 [확인]과 같음).
> - **후보 Tool 1회·최대 3개·0개 보류·동일 입력 재추천 없음 유지:** A1~A4(`menu_choice.py`)와 같아요.
> - **변형에서 도전 채소가 빠지면 B 맛봄 없음:** R3 `_served`가 실제 채소 행이 있을 때만 `challenge_vegetable`을 채우고, B는 그 값이 없으면 `confirm_taste`를 만들지 않아요(#235 회귀 테스트와 같은 경로).
> - **알레르기 차단을 부모 확인으로 해제하지 않음, A8·A9 최신 조건 재검사:** 현재 A8·A9 동작(`_with_latest_household_checks`, A9 재조회)과 같아요.
>
> ### 계약 단계에서 정할 질문
> 1. **가족별 사전 확인은 그래프 대기가 아닌 API로 두는 것을 제안해요.**
>    - 정책 5절 표에 "가족별 사전 확인"의 담당이 R2·R4·R6이고, 아래에 "대기 시 MySQL 상태 저장 후 Worker 종료"가 있어서 LangGraph 작업처럼 읽혀요.
>    - 이 확인은 AI 판단이 없는 부모 입력·저장이라, A10·A11(장보기·오븐)처럼 R6 API + R3 검사 Tool로 처리하는 쪽이 맞아요(#143 결정과 같은 기준).
>    - 그러면 R2 그래프 A의 일은 **소비만** 해요. `load_menu_context`가 가구의 유효한 확인 목록(메뉴 ID·버전·조건 기준)을 내려주고, R3 `rank_menus`·`suggest_alternatives`·`recheck_plan`이 같은 허용 집합을 쓰면 돼요.
> 2. **확인한 메뉴가 0개인 가구의 저녁 추천.**
>    - 새 가구는 사전 확인 전이라 후보가 0개가 되고, 지금 규칙대로면 `no_candidate` 보류가 나와요. 그런데 이 보류의 안내는 "같은 조건으로는 다시 추천하지 않아요"라서 맞지 않아요.
>    - 보류 사유를 따로(예: `no_confirmed_menu`) 두고 "사전 확인 화면으로 가기"를 안내하거나, 첫 사용 흐름에서 사전 확인을 먼저 거치게 하는 방안 중 PM 결정이 필요해요. R4 화면도 영향을 받아요.
> 3. **A9 대기 중 조건이 바뀌어 가족별 확인이 "재확인 필요"가 된 경우.**
>    - 정책은 "A8~A9 재검사·승인도 같은 허용 기준"인데, 그대로 적용하면 대기 중 조건 변경만으로 A9가 보류돼요.
>    - R2 제안: 가족별 확인 유효성은 **후보 단계(A2~A3·A7)**에서 요구하고, A9는 지금처럼 최신 조건 재검사 + 부모의 명시적 승인으로 판단해요. 알려진 실제 함유 위반은 어느 쪽이든 막혀요.
>    - 반대로 A9에서도 확인 유효성을 요구한다면 보류 사유와 R4 안내를 정해야 해요. PM 결정 부탁드려요.
>
> ### 참고 (막지 않아요)
> - `state.md`·`planning_tools.md`·02·03·04에 같은 문단이 그대로 들어갔어요. 계약 확정 때는 `state.md`에는 그래프 입출력(허용 집합 전달 위치, 보류 사유)만 남기고 정책 문장은 `menu-review-policy.md` 링크로 줄이면 관리가 쉬워요. 계약 PR에서 R2가 정리할게요.
> - **일정:** 지금 데이터 검수 통과 메뉴는 0개이고 사전 확인 API·저장·화면도 없어요. 12/14 산출물과 12/22 발표(예정)에서는 현재 `verified` 필터와 #179 합성 시연 카탈로그를 쓰고, 이 정책은 "목표 정책·구현 예정"으로 표시하는 게 안전해요. 03 현황 문서에 그 구분을 한 줄 두면 좋겠어요.
> - PDF(28·30·31쪽)는 제 환경에 PDF 읽기 도구가 없어 Markdown 기준으로만 확인했어요.

### COMMENTED · 2026-12-03T07:25:10Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/239#pullrequestreview-6165336345) · 커밋 `55eda0f`

> @ChoiJiHun39 지훈님, 최신 `55eda0f`의 #247 반영을 R2 기준으로 다시 확인했습니다. 추천 정책 문서에는 최초 조회와 부모 명시 요청마다 계산 1회, 최대 3개, 소진 안내·명시 복원, 기존 안전·자격 조건 유지가 들어갔고 횟수 상한과 실제 필드는 협의 중으로 남아 있습니다.
>
> **본문 표에 적용 범위를 표시해 주세요.** `docs/04_서비스설계.md`의 A3·A4 표와 `docs/contracts/planning_tools.md`의 A2~A3 표에는 아직 11/26 기준의 ‘한 번만 호출 / 동일 입력 재추천 없음’과 기존 정렬 규칙이 현행 규칙으로 남아 있습니다. 하단 #247 섹션까지 읽어야 새 정책과 구분됩니다. 표에서 현재 구현과 목표 정책을 구분하고, 최초 조회·부모 새로고침별 1회와 최초 후보 0개 / 새 후보 소진 분기를 #247에 직접 연결해 주세요. `docs/05_평가기준.md`의 ‘같은 입력 재호출 없음’도 자동·중복 요청을 가리킨다고 명시하면 명시적 새로고침 검증과 함께 읽기 쉽습니다.
>
> `menu_round`, 화면 응답 필드와 최초 목록 복원 시 이력 처리는 #247에서 R2·R3·R4·R6가 맞추겠습니다. Markdown 변경분 공백 검사는 통과했습니다.

### APPROVED · 2026-12-03T08:37:34Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/239#pullrequestreview-6166234822) · 커밋 `54ed738`

> @ChoiJiHun39 지훈님, `54ed738`에서 요청한 본문 보완을 확인해 R2 승인합니다. 서비스 설계 A3·A4와 Tool 계약 표에서 현재 구현과 목표 정책을 구분하고, 평가 기준에서도 자동·중복 재계산과 부모 명시 요청을 구분했습니다. 최초 후보 0개와 새 후보 소진, 명시 복원 시 호출 0회·이력 유지가 일치합니다. 이번 제출 범위와 후속 구현 구분도 확인했고 Markdown 변경 공백 검사가 통과했습니다.

<a id="review-241"></a>
## #241 중단된 Worker 작업 수동 회수와 MySQL 스모크

### APPROVED · 2026-12-03T03:00:41Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/241#pullrequestreview-6162979993) · 커밋 `a0fdc23`

> R2 승인합니다. 선점 기록·현재 버전·running 상태를 한 번 더 조건으로 확인해 이전 실행의 결과 저장을 차단하는 방식과, resuming으로 회수할 때 수락 응답·대기 데이터를 보존하는 방식이 §5 계약과 일치합니다. 다음 질문까지 진행된 체크포인트에서는 manual / checkpoint_advanced로 판정하고 명시적 --fail 없이 원장을 갱신하지 않는 것도 확인했습니다.
>
> 최신 Docker CI 로그에서 MySQL 회수 스모크의 pending_matches, checkpoint_advanced, 이전 선점 저장 차단과 C 기록 중복 방지 실행을 확인했습니다. #102의 격리 검증 보고에는 A의 메뉴 선택·성분표 확인·승인, B1·B2·B5도 포함돼 있습니다. 로컬에서는 회수·원장·그래프 판정 관련 36개 테스트가 통과했습니다. #125의 격리 MySQL 판정 검증 근거로 연결하겠습니다. 운영 환경의 Worker 프로세스 종료 검증은 후속으로 확인합니다.

<a id="review-242"></a>
## #242 feat: R3 팀 데이터 검수 기록(data_review)을 조리 확인과 분리

### CHANGES_REQUESTED · 2026-12-03T03:03:41Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/242#pullrequestreview-6163004036) · 커밋 `74ec439`

> R2 검토했습니다. 팀 데이터 검수 기록을 조리 확인에서 분리했고, 기록만으로 운영 추천을 열지 않는 범위는 #125·#239와 일치합니다. 로컬 검수 테스트 23개와 백엔드·Docker CI도 통과했습니다. 새 기록을 입력할 때 스키마와 적재 결과가 일치하고 오류에서 문제 필드를 확인할 수 있도록 아래 두 건을 수정해 주세요.

- [backend/app/planning/data/combo.schema.json](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/242#discussion_r4779338964) · 2026-12-03T03:03:40Z

> [P2] 여기서는 checklist의 키가 모두 선택이고 false도 유효합니다. 따라서 다른 검수 필드를 갖춘 기록의 checklist: {}나 필수 항목 false가 JSON Schema를 통과하지만 catalog.py에서는 카탈로그 적재를 거부합니다. 항상 필요한 네 항목을 required로 지정하고 값은 true로 제한해 주세요. challenge_awareness_ok는 도전 옵션이 있을 때만 필수로 맞추면 됩니다.

- [backend/app/planning/catalog.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/242#discussion_r4779338971) · 2026-12-03T03:03:40Z

> [P3] 문자열 타입을 확인하기 전에 frozenset에 조회해서 reviewed_by: [] 또는 cross_checked_by: {}가 들어오면 필드 문제나 CatalogError 대신 TypeError가 납니다. 두 필드의 문자열 여부를 먼저 확인해 주세요. 적격 대조자와 작성자가 같은 경우(예를 들어 R5/R5)도 테스트하면 자기 대조 금지를 직접 검증할 수 있습니다.

### APPROVED · 2026-12-03T03:21:22Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/242#pullrequestreview-6163163507) · 커밋 `049a337`

> @nahongju1 홍주님, 049a337에서 변경 요청 두 건 반영을 확인해 승인합니다. JSON Schema 검사에서 정상 기록과 도전 옵션 없는 기록은 통과했고, 빈 체크리스트·필수 항목 false·도전 옵션이 있을 때 알림 항목 누락·검수자 배열·교차 대조자 객체는 거절됐습니다. 카탈로그에서도 검수자 타입 오류를 해당 필드 문제로 보고하고 R5/R5 자기 대조를 막습니다.
>
> 로컬 검수 테스트 26개, 스키마 검증 7가지, 백엔드 CI와 Docker 스모크가 통과했습니다. 검수 기록이 추천 자격에 적용되는 조건은 #125 팀 계약 후속으로 남깁니다.

<a id="review-243"></a>
## #243 release: 도전 채소·작업 이력·Worker 회수 배포

### COMMENTED · 2026-12-03T03:10:22Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/243#pullrequestreview-6163062885) · 커밋 `9225094`

> R2가 릴리스 범위와 회수 검증 순서를 확인했습니다. #233·#235가 함께 포함돼 부모의 당일 쉬기 요청과 그래프 처리가 함께 배포되고, #241의 019 적용 → 새 Worker 교체 → 선점 중 메타데이터 확인 순서도 반영됐습니다.
>
> main 병합으로 운영 배포가 시작되므로, 운영 DB의 015·017·018·019 적용 여부, 실제 동의 문구와 ONEEAT_CONSENT_POLICY_VERSION 일치, 최신 릴리스 CI 결과를 확인해 체크리스트에 기록한 뒤 병합해 주세요. 기존 running 작업의 처리와 실제 Worker 종료 검증은 계획대로 #102에서 확인하면 됩니다.

<a id="review-244"></a>
## #244 feat: 냉장고 Vision과 부모 재확인 연결

### APPROVED · 2026-12-03T05:26:30Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/244#pullrequestreview-6164162498) · 커밋 `d9abfc4`

> ## R2 리뷰 (박서현) · head `d9abfc4`
>
> **승인합니다.** 그래프 A5~A6의 Tool 계약(`check_photo_quality`·`recognize_ingredients`)과 맞고, 사진 처리 순서가 원칙대로예요. 아래 1번은 병합 전에 반영해 주시면 좋겠어요. 2번은 R2 그래프 쪽 후속이에요.
>
> ### 확인한 것
> - **사진 처리 순서:** 가구·`fridge`·`stored` 조회 → S3 → `inspect_image`(OpenCV 품질 → YuNet 얼굴) → Vision → JSON 검증 → 부모 확인. 원칙의 순서와 같아요.
> - **호출 직전 재확인:** `can_send`가 매 호출 직전에 사진 상태와 동의 문구 버전을 다시 확인해요. 그 사이 철회·삭제되면 보내지 않아요.
> - **그래프 계약:**
>   - `photo_quality: unreadable`이면 재료 결과가 비어야 하고, 요청 재료 ID의 누락·중복·외부 ID와 상태·사유 조합까지 검증해요.
>   - 형식 오류는 Tool 안에서 1번 재호출하고, 두 번째도 실패하면 `VisionUnavailable`로 올려요. `fridge_check.py`의 기존 계약과 같아요.
>   - 그래프는 `confirmed`만 "있음"으로 반영하고 `uncertain`·`not_seen`은 미확인으로 둬요. `not_seen`이 "없음"으로 바뀌지 않아요(새 테스트로 확인).
>   - `recognize_ingredients`는 같은 노드에서 `check_photo_quality`를 통과한 사진만 받아요.
> - **비밀 정보·저장:** 키는 읽기 전용 파일로만 읽고 환경변수·로그에 넣지 않아요. `store: false`이고, 자유 서술 `evidence`는 그래프 상태와 공개 응답에 남기지 않아요.
> - CI(Backend·Docker) 통과.
>
> ### 1. 동의·문구 버전 불일치를 `photo_unavailable`로 돌려주지 말아 주세요 (병합 전 권장)
> - `_authorized_key`는 `service_use`가 없거나 동의 문구 버전이 Worker 설정과 다르면 `None`을 돌려줘요. 그러면 `check_photo_quality`가 `photo_unavailable`이 되고, 그래프는 **사진 다시 찍기**를 요청해요.
> - 이건 다시 찍어도 풀리지 않아요. 특히 API와 Worker의 문구 버전이 어긋나면 모든 가구가 재촬영 2회 뒤 묶음 질문으로 가요.
> - 제안: 동의·버전 불일치는 `vision_unavailable`(또는 별도 사유)로 돌려주고, `photo_unavailable`은 "사진이 없거나 이 가구·유형의 저장 완료 사진이 아님"에만 써 주세요. 로그에는 고정 문구로 남겨 주세요(값은 빼고).
>
> ### 2. R2 후속: `vision_unavailable`은 재촬영 없이 바로 부모 확인으로 (질문에 대한 답)
> - 지금 그래프는 `vision_unavailable`도 다른 품질 실패처럼 **횟수에 포함되는 전체 재촬영**으로 처리해요(`decide` 1번 규칙). 그래서 설정 누락이나 공급자 장애에서도 부모가 사진을 두 번 더 찍은 뒤에야 묶음 질문을 받아요.
> - 앞으로 이렇게 나누려고 해요.
>
>   | 사유 | 그래프 다음 동작 |
>   | --- | --- |
>   | 흐림·어두움·작음·얼굴 감지 등 사진 문제 | 지금처럼 재촬영(횟수 포함, 최대 2회) |
>   | `photo_unavailable` | 재촬영 1회(다시 올리면 풀릴 수 있음) |
>   | `vision_unavailable`(설정 누락·동의 불일치·DB 조회 실패·공급자 장애·형식 오류 2회) | **재촬영 없이 바로 최종 묶음 질문** ("사진 확인을 지금 쓸 수 없어요. 한 탭으로 확인해 주세요") |
>
> - "재촬영·사진 질문 합산 최대 2회, 이후 최종 묶음 질문 1회" 상한은 그대로 지켜요. 부모가 고칠 수 없는 장애에 예산을 쓰지 않게 하는 것뿐이에요.
> - 이 PR과 별도로 R2 PR(`fridge_check.py` `decide`와 테스트)로 올릴게요. 이 PR의 Tool 쪽은 바꿀 것이 없어요.
>
> ### 참고 (막지 않아요)
> - **R4 표시:** 재촬영 대기의 `reason`이 소문자 코드(`image_blurry`·`face_detected`·`photo_unavailable`·`vision_unavailable` 등)로 와요. 앱의 `photoRejectMessage`는 업로드 오류의 대문자 코드를 기준으로 해요. 재촬영 화면에서도 같은 문구가 나오도록 R4에 알려 두면 좋아요.
> - **응답 시간:** 호출 1회 25초 제한 × 최대 2회라 최악에는 50초 넘게 걸려요. 앱 폴링이 그 사이 `running`을 보여 주니 동작 문제는 없어요. 시연 때 체감 시간만 확인해 주세요.
> - 로컬에서 테스트를 다시 돌리지는 않았어요. CI 결과를 기준으로 봤어요.

<a id="review-246"></a>
## #246 feat: T-M02 식단표 Vision 스모크 실행기 추가

### COMMENTED · 2026-12-03T07:17:13Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/246#pullrequestreview-6165250176) · 커밋 `f36852c`

> R2 리뷰입니다. 식단표 판독 결과에서 끼니명이 비어 있어도 판독 완료로 저장되는 경우를 재현해 인라인에 남겼습니다.

- [backend/app/tools/meal_plan_vision.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/246#discussion_r4781194445) · 2026-12-03T07:17:13Z

> [P2] 공백만 있는 끼니명은 판독 완료로 받지 말아 주세요.
>
> `meal_label`이 공백 또는 탭뿐이면 현재 조건을 통과해 `status: "read"`로 남습니다. 같은 날짜에 이런 셀 두 개를 넣어도, 뒤의 중복 검사에서 공백을 제거한 값이 비면 건너뛰므로 둘 다 통과했습니다. `read`에서는 `meal_label.strip()`이 비어 있으면 계약 검증에서 거절해 주세요. 실제로 끼니명을 읽을 수 없는 경우는 `meal_label: null`, `status: "needs_review"`, `reason_codes: ["meal_unclear"]`로 남기고, 공백·탭 입력을 회귀 테스트에 추가하면 좋겠습니다.

### COMMENTED · 2026-12-03T07:18:32Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/246#pullrequestreview-6165265674) · 커밋 `f36852c`

_본문 없음_

- [backend/app/tools/meal_plan_vision.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/246#discussion_r4781206182) · 2026-12-03T07:18:32Z

> @HJin-00 현진님, 이 항목 확인 부탁드립니다. 공백이나 탭뿐인 `meal_label`이 `read`로 통과하는 부분이고, 수정과 회귀 테스트가 올라오면 R2에서 다시 확인하겠습니다.

### COMMENTED · 2026-12-03T07:22:55Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/246#pullrequestreview-6165313230) · 커밋 `1a37a48`

_본문 없음_

- [backend/app/tools/meal_plan_vision.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/246#discussion_r4781242943) · 2026-12-03T07:22:55Z

> @HJin-00 현진님, `1a37a48`에서 반영 확인했습니다. 공백·탭만 있는 `meal_label`은 `read`에서 거절되고 회귀 테스트도 추가됐습니다. 해당 커밋의 식단표 출력 계약 테스트를 다시 실행해 20개 모두 통과했습니다. R2가 남긴 이 항목은 해결됐습니다.

<a id="review-248"></a>
## #248 feat: 접시 Vision 연결과 식단표 업로드 밝기 검사 개선

### CHANGES_REQUESTED · 2026-12-03T07:48:57Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/248#pullrequestreview-6165597310) · 커밋 `22c150d`

> @HJin-00 현진님, B3 얼굴 차단과 B5 부모 응답·식후 기록을 확인했습니다. 최신 커밋의 관련 테스트 34개가 통과했고, 아래 정리 실패 경로 두 건을 별도로 재현했습니다. 병합 전 보완 부탁드립니다.

- [backend/app/worker/tools_factory.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/248#discussion_r4781470970) · 2026-12-03T07:48:57Z

> [P2] B3에서 삭제에 실패한 거절 사진도 재시도할 수 있게 남겨 주세요.
>
> 얼굴 감지 샘플에서 즉시 삭제를 실패시키면 그래프는 `image_id`를 비우고 재촬영을 요청합니다. 이 경로는 정리 요청을 남기지 않아 이후 B6와 정리 타이머가 그 원본을 다시 처리할 수 없습니다. 검사가 실제로 거절한 같은 가구 사진의 삭제를 재시도할 수 있게 해 주세요. 한 작업에서 여러 번 재촬영할 수 있으므로 기존 `meal_photo_cleanup`의 작업 ID 단일 키가 다른 사진의 정리 요청을 누락시키지 않도록 함께 확인해 주세요.

- [backend/app/worker/tools_factory.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/248#discussion_r4781470976) · 2026-12-03T07:48:57Z

> [P2] 식사 기록이 확정될 때 정리 요청도 남도록 보장해 주세요.
>
> 식사 기록은 먼저 커밋되고 정리 예약은 이 별도 연결에서 실행됩니다. 예약 단계의 DB 오류를 주입하니 그래프는 완료됐지만 정리 요청과 원본 삭제가 둘 다 발생하지 않았습니다. 만료 처리처럼 기록·정리 예약을 같은 트랜잭션에 넣거나 예약 실패를 복구할 수 있게 해 주세요. 예약 INSERT 자체가 실패하는 경우도 회귀 테스트에 포함해 주세요.

### APPROVED · 2026-12-03T08:10:07Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/248#pullrequestreview-6165866109) · 커밋 `3b62d25`

> @HJin-00 현진님, `3b62d25`에서 앞서 요청한 두 건이 해결된 것을 확인해 R2 승인합니다.
>
> - B3 거절 사진은 삭제 전에 예약하고, 예약 자체가 실패하면 체크포인트에 남겨 B6 또는 기한 종료에서 예약합니다. 020으로 같은 작업의 여러 사진을 각각 예약합니다.
> - B6는 식후 기록과 정리 요청을 같은 트랜잭션으로 저장하므로 예약 실패를 완료로 숨기지 않습니다. 예약 이후 S3 정리 실패는 타이머 재시도 대상입니다.
>
> 격리 스냅샷에서 관련 테스트 123개와 변경 공백 검사가 통과했고, GitHub Backend checks·Docker/MySQL 스모크도 확인했습니다. 배포 전 마이그레이션 020 적용이 필요합니다.

<a id="review-249"></a>
## #249 feat: R3 식품군 점수 정렬·새로고침(#247)과 식품안전나라 레시피 메뉴 추가

### CHANGES_REQUESTED · 2026-12-03T08:37:34Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/249#pullrequestreview-6166234771) · 커밋 `be701c8`

> @nahongju1 홍주님, 관련 테스트 22개를 실행해 통과했지만, #125 시연에 영향을 주는 두 가지를 확인했습니다.
>
> 1. **[P1] C001 격리 시연의 도전 채소 초기 저장이 중단됩니다.** 기존 #238과 동일하게 `combos.json`만 C001 파일로 바꿔 실행했더니 `load_catalog()`가 신규 파일 973개도 읽어 총 974개가 됩니다. `seed_challenge.py`가 합성 C001 한 건인지 검사하다 DB 접속 전에 거절하는 것을 재현했습니다. 시연 카탈로그 소비자가 명시적으로 시드만 읽도록 하고, Compose와 동일한 마운트 조건에서 검증 부탁드립니다.
> 2. **[P2] 기본 그래프 A 추천 순서가 이번 제출 전에 바로 바뀝니다.** 기존 A2의 `rank_menus` 호출에는 새로고침 인자가 없어도 가중 정렬이 적용됩니다. `verified` 필터는 그대로지만 기존 메뉴의 순서와 상위 3개는 달라질 수 있습니다. #239의 현행 시연 계약을 지킬 수 있도록 기존 호출은 기존 정렬을 쓰고 새 점수는 명시적으로 선택하는 경로로 연결해 주세요.
>
> #239에서 팀 데이터 검수와 유효한 가족별 확인을 모두 거치도록 확정했습니다. 새 카탈로그의 `candidate`는 기본 추천에서 제외되는 점을 확인했고, 부모 확인으로 팀 검수를 대체하는 정책은 이번 변경에 반영하지 않는 것으로 이해했습니다.

### APPROVED · 2026-12-03T08:47:43Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/249#pullrequestreview-6166371309) · 커밋 `01ae3b6`

> @nahongju1 홍주님, `01ae3b6`에서 요청한 두 건 반영을 확인해 R2 승인합니다. 시연 Compose처럼 C001 파일만 덮어쓴 격리 복사본에서 카탈로그가 C001 한 건만 반환하고 초기 저장이 모의 DB 호출 지점까지 가는 것을 확인했습니다. 기존 호출은 이전 정렬을 유지하고, 새 점수는 `score_version`을 명시할 때만 적용됩니다. 관련 테스트 25개와 GitHub 백엔드·Docker 스모크가 통과했습니다. 실제 AWS 시연은 #125에서 별도 확인할 항목입니다.

<a id="review-251"></a>
## #251 feat: 그래프 C 식단표 Vision과 원본 정리 연결

### CHANGES_REQUESTED · 2026-12-03T08:38:05Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/251#pullrequestreview-6166241153) · 커밋 `0a33659`

> @HJin-00 현진님, C4·C5 판독과 그래프 C의 부모 확인·저장 경로 관련 테스트 57개를 다시 실행해 통과했습니다. 원본 정리 경로 한 건 보완 부탁드립니다.
>
> **[P2] 외부 Vision을 끈 상태에서도 식단표 원본을 정리할 수 있어야 합니다.** `SchedulePhotoTools.delete()`가 모델·동의 버전·OpenAI 키까지 요구하는 `_configured()`에 묶여 있습니다. 버킷이 설정된 상태에서 정책 버전만 비우면, C4는 사진을 검사할 수 있지만 C5에서 판독 불가로 넘어가고 종료 시 삭제 Tool도 호출하지 않습니다. 버킷을 둔 채 정책 버전만 비워 `delete_schedule_image` 호출이 0회인 것을 재현했습니다. 외부 전송 설정은 C5에서 검사하고, 정리는 버킷과 기존 가구·사진 유형·상태 검사를 기준으로 수행해 주세요. Vision 설정이 없는 상태에서 판독 불가로 종료하는 흐름에도 원본 정리 회귀 테스트를 추가하면 좋겠습니다.

### APPROVED · 2026-12-03T08:47:45Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/251#pullrequestreview-6166371568) · 커밋 `a30f1f0`

> @HJin-00 현진님, `a30f1f0`에서 요청한 원본 정리가 반영돼 R2 승인합니다. 버킷이 설정된 경우 외부 Vision을 꺼도 기존 가구·유형·상태 검사를 거쳐 식단표 원본을 정리합니다. 판독 불가로 종료될 때 공급자 호출 없이 정리하는 회귀 테스트를 포함해 관련 테스트 58개를 다시 실행했고, GitHub 백엔드·Docker 스모크도 통과했습니다.

<a id="review-253"></a>
## #253 fix: 식단표 저녁과 간식 끼니 저장 지원

### APPROVED · 2026-12-03T09:53:34Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/253#pullrequestreview-6167391611) · 커밋 `11aa7e3`

> @HJin-00 현진님, `11aa7e3` R2 승인합니다. 기존 C6 대기에서 저녁·간식이 미확인으로 남았던 체크포인트도 부모가 끼니를 지정하면 Vision 재호출 없이 C7 저장과 원본 정리로 이어지는 것을 확인했습니다. 같은 날짜의 점심·저녁·간식은 끼니별로 저장되고, 저녁 추천과 NEIS 대체 조회는 기존대로 확인된 점심만 사용합니다.
>
> 그래프 C·변환·저장·조회 관련 테스트 109개를 다시 실행해 통과했고, GitHub 백엔드 검사와 Docker/MySQL 스모크도 통과했습니다. 기존 AWS 격리 작업의 부모 확인 후 78칸 저장과 S3 원본 삭제는 후속 검증으로 남습니다.

<a id="review-267"></a>
## #267 feat: 도전 채소 설정 API와 오늘은 도전 쉬기 연결 (이슈 213)

### CHANGES_REQUESTED · 2026-12-05T05:18:40Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/267#pullrequestreview-6200755245) · 커밋 `32d4cea`

> @swhy4322 동현님, 기존 Flutter 테스트 52개와 검색 직후 더 보기 수정은 확인했습니다. 홈 화면의 두 경우를 모의 API 테스트로 재현해 남겼습니다. develop 충돌을 정리할 때 #265의 화면 변경과 #268의 식후 기록 결과도 함께 유지해 주세요.

- [frontend/lib/features/challenge/challenge_store.dart](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/267#discussion_r4809268770) · 2026-12-05T05:18:40Z

> [P2] 기본 목록 밖 채소로 저장된 도전도 홈에서 렌더링해 주세요.
>
> 여기서 서버의 채소 이름이 앱 기본 8종에 없으면 그 이름이 그대로 `vegId`가 됩니다. 도전 달력은 `vegFor`의 기본 카드로 처리하지만, 홈의 채소 배지와 아이별 도전 카드에 남은 `veggies[c.vegId]!`는 해당 채소에서 null 오류를 냅니다. GET 응답의 현재 채소를 미나리로 주고 홈을 열어 재현했습니다. 홈에도 `vegFor()`를 사용하고, 기본 목록 밖 이름을 돌려주는 화면 회귀 테스트를 추가해 주세요.

- [frontend/lib/features/today/today_screen.dart](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/267#discussion_r4809268776) · 2026-12-05T05:18:40Z

> [P2] 도전 조회가 끝나면 홈의 쉬기 버튼도 갱신해 주세요.
>
> 홈은 `AppScope`의 `AppModel`만 구독하지만, GET /challenge 결과는 `ChallengeStore`에만 알립니다. 저녁 작업 복원이 끝난 뒤 GET을 완료하는 테스트에서 도전 상태는 `keep`으로 바뀌어도 홈 구독자 알림은 0회였습니다. 다른 상태 변경이 없으면 첫 화면에서 ‘오늘은 도전 쉬기’ 버튼이 계속 빠집니다. 홈에서 도전 상태를 구독하거나 AppModel에 알림을 연결하고, 응답이 늦어도 버튼이 나타나는 테스트를 부탁드립니다.

### APPROVED · 2026-12-07T00:21:18Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/267#pullrequestreview-6214150691) · 커밋 `ec54fc2`

> ## R2 승인 (박서현) · head `ec54fc2`
>
> @swhy4322 동현님, 12/5에 요청한 두 건이 반영된 것을 코드로 확인했어요. **변경 요청을 해제하고 승인합니다.**
>
> - **기본 목록 밖 채소:** 홈 배지와 아이별 카드의 `veggies[...]!` 세 곳이 `vegFor()`로 바뀌었고, 미나리로 홈을 여는 테스트가 있어요.
> - **늦게 도착한 도전 조회:** `ChallengeStore` 알림이 `AppModel`로 이어져 '오늘은 도전 쉬기' 버튼이 갱신되고, 응답을 늦춘 테스트가 있어요.
>
> 백엔드·Docker CI 통과와 충돌 없음을 확인했어요. Flutter 테스트는 제가 다시 돌리지 않았고, R6가 확인한 81개 통과를 참고했어요. 앱에서의 A→B 실연동은 병합 뒤 #125에서 이어서 확인할게요.

<a id="review-269"></a>
## #269 feat: 급식 화면 실연동 - 출처 설정·NEIS·식단표 사진 등록과 칸 확인 (그래프 C)

### APPROVED · 2026-12-05T05:10:40Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/269#pullrequestreview-6200707248) · 커밋 `4b94d01`

> ## R2 리뷰 (박서현) · head `4b94d01`
>
> 그래프 C의 확인 대기 계약(`state.md` 6절, `graph_c.schedule_answer_rows`·`_confirmation_complete`)과 앱 응답을 대조했어요. **R2 그래프 계약 기준으로 승인합니다.** 위 R6 리뷰의 두 가지(정리 대기 중 "사진은 지웠어요" 문구, 업로드 뒤 등록 재시도 키)는 R2도 같은 의견이고, 병합 전에 반영해 주세요.
>
> ### 확인한 것 (그래프 C와 맞음)
> - **`confirm_schedule_cells` 응답 형식:** `period`·`cells`(`cell_id`는 새로 더한 칸이면 생략, `date`·`meal`·`menus` 또는 `confirmed_empty: true` + 빈 `menus`)·`ranges`(`issue_id`·`resolved`)가 서버 검증과 같아요.
> - **끼니 코드:** 앱의 `lunch`·`dinner`·`snack`·`am_snack`·`pm_snack`이 서버 `STORED_MEALS`와 같아요(#253 저녁·간식 저장 포함).
> - **알레르기 번호:** 고치거나 새로 쓴 메뉴는 `allergy_numbers: null`(미확인)로 보내고, '없음'(`[]`)으로 바꾸지 않아요. NEIS는 서버도 원래 이름과 다른 메뉴의 번호를 지우고, 사진은 표준 번호가 확인되지 않으면 모두 미확인이에요. 원칙의 "미확인은 없음이 아님"과 맞아요.
> - **완료 조건:** 앱은 모든 칸 확인, 잘린 범위 확인, 같은 날짜·끼니 중복 없음, NEIS 조회 범위 밖 날짜 없음, 사진 연·월이 다 정해져야 보낼 수 있어요. 서버의 `held(needs_confirmation)` 조건보다 같거나 엄격해서, 부모가 덜 확인한 채 보내 보류되는 경우를 앱에서 먼저 막아요.
> - **결과 안내:** `schedule_unreadable`(3장까지 읽기 시도 후 보류), `needs_confirmation`, NEIS `no_data`·`unavailable`·`cached`, `saved_count`가 계약과 맞아요. NEIS 실패 시 "급식 정보 없이도 저녁 추천은 계속"도 원칙과 같아요.
> - **재촬영:** `submit_schedule_image`는 `onlyVersion`으로 이전 대기 버전에 사진이 가지 않게 해요.
>
> ### 참고 (막지 않아요)
> - **구성원 화면:** `submit_schedule_image`·`confirm_schedule_cells`는 부모만 응답할 수 있어요(구성원은 `403`). 이 화면에는 역할 확인이 없어서, 구성원이 열면 입력은 되고 제출에서 거절돼요. 저녁 승인처럼 "급식 확인은 부모가 해요"로 막아 두면 좋아요.
> - **`schedule_reader_unavailable` 보류:** 지금은 기본 문구("다시 가져와 주세요")로 나와요. 계약상 "호환 버전 배포 뒤 새 등록 안내"라 바로 다시 해도 같은 결과예요. 시연 범위에서는 드문 경우라 후속으로 둬도 돼요.
> - 로컬에서 `flutter test`는 돌리지 않았어요. 코드 대조와 R6가 남긴 테스트 결과를 기준으로 봤어요.

### CHANGES_REQUESTED · 2026-12-07T05:49:05Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/269#pullrequestreview-6216230545) · 커밋 `f90e039`

> @swhy4322 동현님, `f90e039` 재확인했습니다. 사진 삭제 대기와 삭제 완료 안내, `saved_count: 0` 표시가 그래프 C 계약과 맞습니다. 기존 Flutter 급식 테스트 20개도 로컬에서 통과했습니다. 등록을 중복 없이 이어 가려면 아래 두 경우를 병합 전에 보완해 주세요.

- [frontend/lib/features/lunch/schedule_photo_import.dart](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/269#discussion_r4821378641) · 2026-12-07T05:49:05Z

> **[P2] 등록 성공 여부가 불명확한 응답에서도 기존 이미지와 요청 키를 유지해 주세요.**
>
> 업로드 뒤 첫 `imports` 요청에 프록시의 `504` 응답을 넣어 재현했습니다. 같은 등록을 다시 누르면 기대값은 업로드 1회·같은 요청 키인데, 현재는 업로드 2회·새 요청 키입니다. `504`가 `retryable`에 포함되지 않아 여기서는 대기 사진을, `OneEatApi._once`에서는 기존 키를 함께 지웁니다. 서버가 첫 등록을 이미 수락했을 수 있으므로, `502`·`504`처럼 처리 결과를 모르는 경우에는 같은 사진 ID·기관명·키로 `imports`만 다시 보내도록 부탁드립니다. 출처 불일치나 사진 없음처럼 결과가 확정된 오류의 초기화는 지금처럼 유지해 주세요.

- [frontend/lib/features/lunch/lunch_screen.dart](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/269#discussion_r4821378645) · 2026-12-07T05:49:05Z

> **[P2] 화면을 닫아도 서버가 수락한 작업 ID를 저장해 주세요.**
>
> 사진 업로드 후 `imports` 응답을 기다리는 중에 급식 화면에서 뒤로 갔다가 서버가 `202`를 반환하면, `SchedulePhotoImport.run`은 대기 사진을 지웁니다. 그런데 `job_id` 저장이 `_openJob` 안에 있고 여기서는 `mounted`가 거짓이라 호출하지 않습니다. 급식 화면을 다시 열었을 때 ‘이어서 확인’에 쓸 ID가 없어 서버가 만든 작업을 이어갈 수 없습니다. 화면 이동과 `job_id` 저장을 분리하고, 같은 가구의 작업 ID를 먼저 남긴 뒤 대기 사진 정보를 정리해 주세요.

### APPROVED · 2026-12-07T06:26:52Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/269#pullrequestreview-6216568717) · 커밋 `3612f58`

> @swhy4322 동현님, `3612f58` 확인했습니다. 요청드린 두 가지가 모두 반영돼 승인합니다. 502·504 뒤에는 같은 사진과 요청 키로 등록만 다시 보내고, 작업 ID는 대기 사진을 정리하기 전에 저장됩니다. 최신 develop과 합쳐 Flutter 테스트 115개와 정적 분석이 통과했습니다. 실기기는 확인하지 못했습니다.
>
> 병합을 막지 않는 의견입니다. `_rememberJob`이 응답을 받은 뒤 `householdId`를 읽어서, 요청 중 로그아웃하면 작업 ID가 저장되지 않고 다른 가구로 바뀌면 그 가구에 저장될 수 있습니다. 요청을 시작할 때 가구 ID를 받아 두면 막을 수 있습니다.

<a id="review-273"></a>
## #273 feat: 늦은 식후 기록 정정 API

### APPROVED · 2026-12-05T04:59:50Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/273#pullrequestreview-6200662139) · 커밋 `516a3ec`

> ## R2 리뷰 (박서현) · head `516a3ec`
>
> 요청하신 "기존 B1 재개 경로와 정정 작업의 상태 전환"을 그래프 B·원장 코드와 대조했어요. **정정 작업이 끝까지 답하면 그래프 B 경로와 잘 맞아서 승인합니다.** 다만 아래 1번은 "정정 중 기한이 지난 경우" 부모의 정정이 반영되지 않는 동작이라, 병합 전에 어느 쪽으로 할지 정해 주시면 좋겠어요.
>
> ### 확인한 것 (그래프 B·원장과 맞음)
> - **새 B1은 #192와 같은 모양이에요.** `insert_waiting_meal_job`으로 승인 저장과 같은 함수를 쓰고, `waiting`·`confirm_meal`·`pending_payload`(`menu`·`child_id`·`plan_id`)가 같아요.
>   - 그래서 첫 응답 때 Worker가 체크포인트를 만드는 경로(`worker/tasks.py`)가 그대로 동작해요.
>   - #102 `recovery_point`의 B1 비교 예외(`child_id`·`plan_id` 제외, `meal_no_checkpoint`)도 그대로 맞아요.
> - **기록 반영:** 새 작업 ID로 `save_meal_record`를 거치므로, 같은 작업 재실행은 `meal_record_write`로 1회만 반영돼요. 정정 저장은 같은 아이·날짜 행의 `revision`을 1 올려요. 기획서 "같은 기록은 1회만 반영"과 맞아요.
> - **상태 전환과 동시성:**
>   - 원래 작업이 종료 상태(`done`·`expired`·`failed`)일 때만 열어요.
>   - 같은 날 다른 계획의 진행 중 B가 있거나, 그날 기록이 다른 계획 것이면 `409`예요.
>   - 가구 행 잠금과 요청 키를 같은 트랜잭션에서 처리해서, 동시 요청이 와도 B1은 하나만 생겨요(스모크 확인).
> - **원래 작업 보존:** 원래 작업 행과 기록은 새 응답이 저장될 때까지 그대로예요. 계획의 아이별 작업 링크만 새 작업으로 바뀌어서, 계획 상세·앱은 새 B1을 보게 돼요.
> - **도전 채소:** 계획에 `challenge_vegetable`이 있으면 정정 B도 맛봄 질문을 다시 해요. 맛봄 기록도 같은 revision 규칙으로 바뀌어요.
> - CI(Backend·Docker) 통과.
>
> ### 1. 정정 작업이 B2·B5에서 기한을 넘기면 정정이 반영되지 않아요 (병합 전 결정 권장)
> - **상황:** 원래 기록이 `not_eaten`인데, 부모가 정정 B1에서 `{"ate": true}`라고 답한 뒤 사진(B2)이나 맛봄(B5)에서 멈췄어요. 기한(다음 날 12:00 KST)이 지나요.
> - **지금 동작:**
>   - 만료 처리(`expire_meals.py`)는 `write_meal_record(..., replace="unconfirmed")`로 저장해요. 그래서 기존 `confirmed`·`not_eaten`은 그대로 두고 `record_preserved: true`로 끝나요.
>   - 결과적으로 **부모가 명시적으로 답한 "먹었어요"가 버려지고 `not_eaten`이 남아요.**
> - **원래 보존 규칙의 목적:** 다른 작업이 쓴 확정 기록을 덮지 않게 하는 것이에요(`state.md` §5). 정정 작업은 바로 그 계획·아이의 기록을 바꾸려고 만든 작업이라 목적이 반대예요.
> - **선택지:**
>   1. 정정 작업이면 만료 때도 반영하기. 기존 기록의 `plan_id`가 이 작업의 계획과 같으면 교체 허용, `revision`은 1 올림. 정정 작업 표시는 `request_payload`에 `correction: true` 같은 값을 두는 식이에요.
>   2. 지금 동작을 유지하되 계약에 명시하기. "정정은 끝까지 답해야 반영되고, 중간에 기한이 지나면 이전 기록 유지". 앱(#212)은 `record_preserved: true`일 때 "정정이 반영되지 않았어요"를 안내해요.
> - R2 의견은 **1번**이에요. 부모가 B1에서 먹었다고 답한 순간 정정 의도가 분명하고, 일반 B의 "B2·B5 미응답은 확인된 식사로 기록" 규칙과도 맞아요. 어느 쪽이든 `state.md` §5의 B2·B5 보존 규칙에 정정 예외를 R2가 적을게요.
>
> ### 참고 (막지 않아요)
> - **정정 B1의 기한**은 정정 요청 시각 기준 다음 날 12:00(KST)이고, 기록 날짜는 원래 식사일이에요. 의도와 맞아 보여요. 08 명세에 "정정 기한은 요청 다음 날 12:00"을 한 줄 넣어 주시면 R4가 안내하기 쉬워요.
> - 정정 B1을 연 뒤 원래 작업 ID로 조회하면 종료 상태 그대로예요. 앱이 계획 상세의 새 작업 ID를 쓰도록 #212에 적어 두면 좋겠어요.
> - 로컬에서 테스트를 다시 돌리지는 않았어요. CI와 PR의 MySQL 스모크 기록을 기준으로 봤어요.

### COMMENTED · 2026-12-05T06:34:04Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/273#pullrequestreview-6201106336) · 커밋 `cf6a6b9`

> ### R2 재검토 · 정정 만료의 맛봄 보존
>
> @HJin-00 현진님, `cf6a6b9`에서 정정 B1 무응답 시 기존 기록 보존과, B1에서 `ate: true`가 수락된 뒤 B2·B5 만료 시 같은 계획의 식후 기록 갱신을 확인했습니다. 기존 확인 기록이 같은 계획·같은 도전 채소라면 명시한 맛봄 `true`·`false`가 모두 보존되고, 새 답변으로 정정을 완료하면 새 값이 저장됩니다. 다른 계획의 기록 보존과 재실행 시 중복 갱신 방지도 확인했습니다.
>
> [최신 MySQL 스모크](https://github.com/lgaxschool-main-project-team1/fridge-planner/actions/runs/47489110098/job/145577803096)가 통과했고, 변경된 규칙은 #275의 `state.md` §5에 반영했습니다. 원래 R2 지적은 해소됐습니다. 구현 #273을 먼저 병합한 뒤 문서 #275를 병합하면 됩니다.

<a id="review-274"></a>
## #274 feat: 백엔드 안전·기록·재개 평가 자동화

### COMMENTED · 2026-12-05T05:22:11Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/274#pullrequestreview-6200773998) · 커밋 `0570c6e`

> @HJin-00 현진님, R2 리뷰입니다. 로컬에서 평가 집계 테스트 2개와 합성 카탈로그 안전 평가를 실행했습니다. 개발셋 396건·시험셋 369건에서 위반 0건이었습니다.
>
> **스모크 실패 시에도 CI 요약을 남겨 주세요.** 워크플로의 `set -euo pipefail`과 `tee` 흐름에 모의 실패를 주입하니, 실패 종료 코드는 보존되지만 MySQL 평가 요약은 작성되기 전에 실행이 끝났습니다. 안전 평가도 위반으로 종료하면 요약의 JSON 코드 블록을 닫기 전에 끝납니다.
>
> 스모크별 종료 상태와 결과 누락을 요약에 기록한 뒤 CI를 실패시키는 순서로 보완해 주세요. 정상일 때의 사례별 수치는 그대로 두고, 재개와 저녁 승인 스모크 중 어느 쪽의 결과가 없었는지 구분해 주시면 됩니다. [관련 지적](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/274#discussion_r4809192929)

### COMMENTED · 2026-12-05T06:34:07Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/274#pullrequestreview-6201106531) · 커밋 `06ec328`

> ### R2 재검토 · 실패 시 CI 평가 요약
>
> @HJin-00 현진님, `06ec328`의 워크플로에 모의 실패를 넣어 안전 평가 7, 재개 스모크 11, 저녁 승인 스모크 13을 각각 확인했습니다. 세 경우 모두 JSON 요약을 닫고 원래 종료 코드를 반환했고, MySQL에서 한쪽 스모크가 실패하면 다른 쪽의 결과가 남았습니다. 평가 집계 테스트 5개도 통과했습니다.
>
> [최신 정상 Docker 스모크](https://github.com/lgaxschool-main-project-team1/fridge-planner/actions/runs/47489121013/job/145577798078)에서는 두 결과가 모두 `reported`였고, CI 회귀 사례의 재개 성공률은 100%, 중복되거나 바뀐 기록은 0건이었습니다. 두 평가 대상 스모크의 실패·누락이 요약에 남으므로 원래 R2 지적은 해소됐습니다.

<a id="review-276"></a>
## #276 data: R3 식품안전나라 메뉴 전체 AI 검수와 재료·알레르기 보정 (#254, #262)

### COMMENTED · 2026-12-05T06:33:53Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/276#pullrequestreview-6201105777) · 커밋 `db96199`

> ### R2 검토 · 카탈로그 노출 범위
>
> @nahongju1 홍주님, `db96199`의 카탈로그와 그래프 A 진입 경로를 확인했습니다.
>
> - 변환 메뉴 973개가 모두 `candidate`이고, 카탈로그에서 유효한 AI 검수 기록으로 확인되는 685개는 사전 확인 목록의 대상입니다. 이번 변경으로 그래프 A의 `verified` 추천 후보에 들어가는 변환 메뉴는 없습니다.
> - 기존에 목록에 있던 8개 중 계속 노출되는 7개의 메뉴 버전·내용과 재료 알레르기 코드는 기존값과 같았습니다. F2977은 검수 기록이 빠져 목록에서 제외되는 것도 확인했습니다.
> - 목록·상세의 밀 필터 회귀를 포함해 로컬 관련 테스트 708개가 통과했습니다. GitHub 백엔드 CI는 2,072개 통과·2개 건너뜀이고 Docker 스모크도 통과했습니다.
>
> 이 결과는 목록 노출과 그래프 A 계약의 검토입니다. 115개 인분 불일치 메뉴의 처리는 PM 결정 전까지 현재의 보류 상태를 유지하는 데 동의합니다.

### COMMENTED · 2026-12-05T08:24:03Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/276#pullrequestreview-6201676196) · 커밋 `db96199`

> ### R2 후속 리뷰 · 인분 보류 기준 확정
>
> @nahongju1 홍주님, @ChoiJiHun39 지훈님, [R5 결정](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/276#issuecomment-7434064276)과 [R3 후속 계획](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/276#issuecomment-7434097616)을 확인했습니다.
>
> - 인분 추정이 다른 115개 메뉴는 현재 PR에서 보류합니다. R3가 원문과 재료 분량을 대조해 인분 근거를 확인한 메뉴만 별도 PR로 올리고, 근거가 부족한 메뉴는 보류를 유지합니다.
> - 후속 PR에서는 메뉴별 인분 근거와 가구 인원에 따라 달라지는 재료 분량을 함께 확인하면 됩니다.
> - 현재 커밋 `db96199`는 기존 리뷰와 같고 백엔드·Docker CI가 통과했습니다. AI 검수 통과 메뉴는 사전 확인 목록의 대상이며, 그래프 A의 `verified` 추천 범위와 #125 시연 경로는 유지됩니다.
>
> R2 범위에서 이번 PR에 추가로 요청할 변경은 없습니다.

<a id="review-277"></a>
## #277 feat: R3 성분표 확인 재료에 '제품에 따라 들어 있을 수 있는 알레르기' 안내

### COMMENTED · 2026-12-05T06:33:58Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/277#pullrequestreview-6201106062) · 커밋 `8e9cabb`

> ### R2 검토 · A8 성분표 안내
>
> @nahongju1 홍주님, `8e9cabb`에서 R3 검사 결과의 `check_allergens`가 그래프 A의 A8 `resolve_ingredients` 확인 항목으로 전달되는 것을 확인했습니다. 공개 작업 상태 변환에서도 부모에게는 값이 남고 구성원에게는 빠집니다. 국간장의 밀 안내는 제품마다 달라질 수 있음을 표시하며 기존 필터·승인 판정에 쓰는 함유 코드와 구분됩니다.
>
> 관련 테스트 5개와 별도의 A8 전달·역할별 응답 검증을 통과했고, 백엔드·Docker CI도 통과했습니다. [R6의 재료 사전 검증 제안](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/277#discussion_r4809550630)에 동의합니다. 이후 재료를 추가할 때 잘못된 이름을 CI에서 발견할 수 있도록 사전 검증에 포함해 주세요.

### COMMENTED · 2026-12-05T06:42:23Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/277#pullrequestreview-6201142977) · 커밋 `9d793a2`

_본문 없음_

- [backend/app/planning/catalog.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/277#discussion_r4809588784) · 2026-12-05T06:42:23Z

> @nahongju1 홍주님, `9d793a2` 반영 확인했습니다. `label_check_allergens`의 잘못된 이름, 문자열 단독 값, 숫자가 든 목록을 카탈로그 로드 시 거절하는 코드와 회귀 테스트 3개를 확인했고, 최신 백엔드·Docker CI도 통과했습니다. R2가 요청한 재료 사전 검증은 해결됐습니다.

### APPROVED · 2026-12-05T06:49:11Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/277#pullrequestreview-6201171296) · 커밋 `9d793a2`

> ## R2 승인 (박서현) · head `9d793a2`
>
> **승인합니다.** 앞선 R2 검토(`8e9cabb` 기준)와 재료 사전 검증 확인(`9d793a2`)을 그대로 유지해요.
>
> - A8 `resolve_ingredients` 확인 항목의 `check_allergens`는 R3 검사 결과가 그래프 A에서 화면으로 그대로 전달되고, 공개 작업 상태에서는 부모에게만 보이고 구성원에게는 빠져요.
> - 국간장의 밀 안내는 "제품에 따라 달라질 수 있음"을 알리는 표시이고, 필터·승인 판정에 쓰는 함유 코드(`allergens`)와 분리돼 있어요. 국간장 메뉴는 지금처럼 보이고 승인 전 성분표 확인이 남아요(#257).
> - `label_check_allergens`의 잘못된 이름·문자열 단독 값·숫자 목록은 카탈로그 로드 때 거절하고 테스트 3개로 고정돼 있어요.
> - 백엔드·Docker CI 통과, 충돌 없음.
>
> R4 화면 안내("제품에 따라 밀이 들어 있을 수 있어요" 한 줄)는 #210에 항목으로 남겨 두면 좋아요. 로컬에서 테스트를 다시 돌리지는 않았고, CI와 위 대조 결과를 기준으로 했어요.

<a id="review-278"></a>
## #278 data: R3 원문 인분 근거로 메뉴 26개 추가 통과 (#276 후속)

### CHANGES_REQUESTED · 2026-12-07T00:26:34Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/278#pullrequestreview-6214180702) · 커밋 `75625f5`

> ## R2 리뷰 (박서현) · head `75625f5`
>
> @nahongju1 홍주님, 요청하신 **기록 형식은 #276과 같아요.** 다만 이번에 보류한 3개와 같은 이유로 **4개를 더 보류해 주세요(변경 요청).**
>
> ### 1. 1인분 열량과 재료량이 맞지 않는 메뉴 4개
> PR은 책자에 '1인분'이라고 적혀 있어도 열량이 재료량과 맞지 않으면 보류했어요(F0137·F0162·F0163). 저장소 초안의 `nutrition_per_serving`과 비교하니 아래 4개도 같은 경우예요. 재료 열량은 일반적인 값으로 어림했어요.
>
> | 메뉴 | 1인분 열량(초안) | 재료량 | 두 모델 추정 → 이번 값 |
> | --- | --- | --- | --- |
> | F0125 무 현미밥 | 180.1kcal | 현미·찹쌀 280g(쌀만 약 980kcal) | 3·4 → 1 |
> | F0181 양배추감자전 | 148.9kcal | 부침가루 45g + 식용유 15g(둘만 약 290kcal), 감자·달걀·돼지고기 별도 | 2·3 → 1 |
> | F0298 양배추롤 | 227.8kcal | 쌀 100g(약 350kcal) + 쇠고기 80g | 1·2 → 1 |
> | F0644 검은콩국수 | 343.6kcal, 단백질 11.2g | 검은콩 200g + 메밀면 120g + 견과류 | 1·2 → 1 |
>
> - 인분을 1로 두면 가구 인원만큼 재료량이 곱해져요. 세 식구의 무 현미밥이 쌀 840g이 돼요.
> - F0298은 "열량을 자동으로 뽑지 못했다"고 적으신 3권 10쪽에 들어 있어요. 그 10개는 초안의 열량으로 비교할 수 있어요.
> - 4개를 기록에서 빼고 `SOURCE_LABEL_CONFLICTS`에 넣은 뒤, 통과 수와 문서를 맞춰 주세요(719 → 715).
>
> ### 2. 한 번 더 봐 주세요 (막지 않아요)
> - **F3244 치즈 단호박:** 단호박 800g 한 통이 1인분이고 두 모델은 3·4인분으로 봤어요.
> - **F3276 닭봉 로제스튜:** 원문은 2인분이지만 닭봉 20개에 1인분 379kcal예요. 원문 인분 표기에도 같은 열량 기준을 적용할지 정해 주세요.
>
> ### 확인한 것
> - 기록 719개의 필드 구성이 모두 #276과 같고, 사람 검수 필드는 없으며, 두 모델의 체크리스트는 모두 통과예요. #276 대비 34개가 늘고 빠진 기록은 없어요.
> - 분량을 복구한 F0336·F0701·F0706은 원문과 맞고, 내용이 바뀌어 보류 상태예요.
> - 앱 코드 변경이 없어 그래프 A의 `verified` 추천과 #125 시연 경로에는 영향이 없어요.
> - 로컬 pytest 2,114개 통과(2개 건너뜀), ruff 통과.
>
> ### 병합 순서
> base가 #276 브랜치라 백엔드·Docker CI가 아직 돌지 않았어요. #276 병합 → base를 develop으로 변경 → CI 통과 확인 순서로 부탁드려요. 책자 PDF 원본은 직접 열어 보지 않았어요.

### APPROVED · 2026-12-07T00:37:32Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/278#pullrequestreview-6214248681) · 커밋 `751cb5a`

> ## R2 후속 리뷰 (박서현) · head `751cb5a`
>
> @nahongju1 홍주님, 보류 반영을 확인했어요. **변경 요청을 해제하고 승인합니다.**
>
> - **보류:** 요청한 F0125·F0181·F0298·F0644와 추가로 보류하신 F3244·F0242·F3276, 모두 7개가 실제 카탈로그에서 검수 미통과예요. 유효한 검수 기록은 712개예요.
> - **원문 인분 전체 점검:** 원문 인분 표기에도 같은 열량 기준을 적용하는 데 동의해요. 1.5배는 이번 검수용 어림 기준으로 이해했어요.
> - **검증:** 로컬 pytest 2,114개 통과(2개 건너뜀), ruff 통과.
>
> **제 예시를 정정해요.** 앞선 리뷰에서 "세 식구의 무 현미밥이 쌀 840g"이라고 적었는데, **700g**이 맞아요. 분량 계산은 아이를 어른의 0.5인분으로 보므로 어른 2·아이 1은 2.5인분(280g × 2.5)이에요. 보류 판단은 그대로예요.
>
> 병합은 #276 → base를 develop으로 변경 → 백엔드·Docker CI 통과 순서로 부탁드려요. #276과 #278을 같은 릴리스에 넣자는 R6 의견에도 동의해요.

<a id="review-279"></a>
## #279 docs: 기획서 AWS·역할 분리·구현 현황 정합화

### CHANGES_REQUESTED · 2026-12-07T01:42:19Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/279#pullrequestreview-6214587642) · 커밋 `e10d751`

> ## R2 리뷰 (박서현) · head `e10d751`
>
> 수정요청 항목은 대부분 코드·계약과 맞아요. AWS·S3, 역할 분리 표현, 앱 주기 조회, 그래프 D 서비스 연결 전, 접시 판단 불가, 23쪽 삭제 예외, 20쪽 이력 보존을 확인했고 총 34쪽도 그대로예요. **코드에 아직 없는 동작이 있는 것처럼 적힌 세 곳을 고쳐 주세요.**
>
> ### 1. 12·13쪽 A10: "그래프 밖 API로 구현" (수정 필요)
> - 백엔드에 장보기·오븐 API가 없어요. 앱은 "장보기 연결은 준비 중(#112)", "오븐 예열은 연동 준비 중(#113)"이라고 안내하고, 두 이슈 모두 열려 있어요.
> - 제안: "A10 장보기·오븐은 AI 판단이 없어 **그래프 밖 API로 분리(설계). 구현 전(#112·#113)**"
> - 13쪽의 "최신 to_buy 연결·오븐 source로 실제/Mock 구분"도 예정으로 표시해 주세요. `runtime-sync-review.md` 7번도 함께요.
> - 제가 드린 수정요청 7번의 "구현" 문구는 "분리(설계)"로 정정할게요.
>
> ### 2. 17쪽: "Flutter 화면·API 연결 구현" (수정 필요)
> - 지금 `develop`의 급식 화면은 실연동 전이에요. #269는 승인됐지만 병합 전이고요.
> - 제안: "Flutter 주요 화면·API 연결 구현(급식 화면 #269 병합 전, 장보기·오븐 준비 중)". #269가 먼저 병합되면 급식 부분은 빼면 돼요.
>
> ### 3. 23쪽: "삭제 실패분은 별도 정리 재시도한다" (수정 필요)
> - 그래프 C는 삭제에 실패한 ID를 결과의 `cleanup_pending_image_ids`에 남기기만 해요. 이 목록을 읽어 다시 지우는 코드는 없어요. `cleanup_meal_photos` 작업은 식후 사진만 처리해요.
> - 제안: "삭제에 실패하면 미삭제 사진 ID를 남긴다. 자동 재시도는 구현 전". `runtime-sync-review.md` 8번도 함께요.
> - @HJin-00 현진님, 따로 지우는 방법이 있으면 알려 주세요. 없으면 비공개 S3에 사진이 남을 수 있어서 후속 작업이 필요해요.
>
> ### 선택
> - 14·16쪽 "(별도 제출 문서·동일 기준 갱신 필요)", "(별도 문서와 동기화)"는 작업 메모라서 제출본에서는 "AI Agent 설계서 9절 참조"만 남기는 게 좋아요.
> - 설계서 9절은 표 5에 맞춰 두었고, 별도 PR로 올릴게요.
>
> 15쪽 일정표와 그림은 글자만 대조했고 화면 모양은 확인하지 못했어요.

### COMMENTED · 2026-12-07T02:14:23Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/279#pullrequestreview-6214791274) · 커밋 `31d9315`

> ## R2 재확인 (박서현) · head `31d9315`
>
> 요청드린 12·13·17·23쪽 세 가지와 14·16쪽 메모 정리가 모두 반영된 것을 확인했어요. 병합 전에 아래만 더 부탁드려요.
>
> 1. **26쪽 3번 "삭제 실패 ID는 … 정리 작업에서 재시도하며":** 23쪽과 같은 내용인데 지난 리뷰에서 제가 놓쳤어요. "삭제 실패 ID는 `cleanup_pending_image_ids`로 남기고(자동 재시도는 구현 전)"로 맞춰 주세요. 같은 표현이 있는 `state.md`는 R2가 고칠게요.
> 2. **14쪽 쪽 번호:** 이번 수정에서 하단의 "- 14 -"가 텍스트 추출에서 사라졌어요. 화면에도 없으면 되살려 주세요.
> 3. **17쪽 통합 시연:** R6 의견에 동의해요. A→B 두 경로는 앱까지 확인됨(합성 C001·Mock 성분표·Vision 비활성화), C는 #269 병합과 앱 검증 대기로 나눠 주세요. 설계서(#281)도 같은 기준으로 맞추고 있어요.
>
> 반영되면 바로 승인할게요.

### APPROVED · 2026-12-07T02:40:19Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/279#pullrequestreview-6214965813) · 커밋 `26e6768`

> @ChoiJiHun39 지훈님, `26e6768` 재확인했습니다. PDF 14쪽 하단 페이지 번호가 복원됐고, 17쪽에서 A→B 일반 도전·당일 쉬기 실연동 결과와 Flutter 급식 검증 대기 범위를 구분했습니다. 26쪽도 삭제 실패 ID를 `cleanup_pending_image_ids`로 남기며 자동 재시도는 구현 전으로 정정됐습니다. 요청한 세 항목이 모두 반영되어 R2 승인합니다.

<a id="review-284"></a>
## #284 fix: 대기 기한 초과와 완료 작업 응답 구분

### APPROVED · 2026-12-07T02:16:28Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/284#pullrequestreview-6214803066) · 커밋 `bb772da`

> ## R2 리뷰 (박서현) · head `bb772da`
>
> 그래프 B 계약과 맞아서 승인합니다.
>
> - **B1:** 기한이 지났거나 `expired`면 `DEADLINE_PASSED`라서, 앱이 같은 답을 다시 보내지 않아요.
> - **B2·B5:** 기한 처리로 `done`이 된 뒤에는 `VERSION_CONFLICT`라서, 앱이 저장된 식사 기록을 다시 조회해요.
> - 이미 수락돼 `running`인 작업에 기한 뒤 다른 응답이 와도 기한 초과로 잘못 안내하지 않아요.
> - 같은 키 재전송은 상태 검사보다 먼저 처리되어 최초 응답을 그대로 돌려줘요.
> - 최신 `develop`(`d124197`)과 합쳐 전체 테스트를 실행했고 2,156개 통과, 2개 건너뛰었어요.
>
> ### 참고 (병합을 막지 않아요)
> 1. **`state.md` 재개 단계 3:** "0행이면 `deadline_at <= now`일 때 `DEADLINE_PASSED`"라는 이전 순서가 남아 있어요. R2 계약 문서라 제가 후속으로 맞출게요.
> 2. **앱 문구(R4, #210):** `DEADLINE_PASSED`의 "이 끼니는 미확인으로 남아요"는 B1에만 맞아요. B2·B5는 만료 처리 전에 늦게 답하면 같은 코드를 받지만 식사는 확인된 기록으로 남고, 저녁 계획(A)에도 맞지 않아요. "응답 기한이 지났어요. 최신 상태를 불러왔어요."처럼 공통 문구가 안전해요.

<a id="review-286"></a>
## #286 data: R3 튀김옷·반죽 재료 열량 재점검으로 2개 보류 (#278 후속)

### APPROVED · 2026-12-07T02:22:20Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/286#pullrequestreview-6214836688) · 커밋 `7fd0d3d`

> ## R2 리뷰 (박서현) · head `7fd0d3d`
>
> 승인합니다. F2955·F1077 보류에 동의해요.
>
> - 통과 709개·보류 264개를 실제 카탈로그로 확인했어요.
> - F2955는 반죽 재료가 약 130g인데 70g씩 나누고, 1인분 중량도 95g이라 전체를 1인분으로 보기 어려워요.
> - 코드·데이터가 같은 `33bd3f3`을 `develop`(`d124197`)·#284·#285와 합쳐 전체 테스트를 실행했고 2,160개 통과, 2개 건너뛰었어요. 그 뒤 커밋은 문서 한 줄이에요.
>
> ### 참고: 오이초절임(F0824) 설명 보완 (병합을 막지 않아요)
> - 절임소스에 설탕 60g 말고도 **고추기름 40g**이 있는데 계산에서 빠진 것 같아요. 튀김용 기름이 아니라서 문서의 제외 기준과도 달라요.
> - 함께 넣으면 어림으로 원문 94.4kcal의 약 6.3배이고, 소스의 약 24%만 먹어도 1.5배예요. 그래서 "61% 이상"은 설탕만 센 값이라고 적어 주세요.
> - 통과 유지는 괜찮아 보여요. 오이·마늘·생강·홍고추가 71g이라 1인분 중량 75g과 비슷하고, 원문 지방도 0.8g이라 소스를 거의 뺀 1인분으로 볼 수 있어요. 이쪽을 통과 근거로 적는 편이 더 탄탄해요.

<a id="review-287"></a>
## #287 feat: 확인된 저녁 이력을 추천 컨텍스트에 연결

### CHANGES_REQUESTED · 2026-12-07T02:30:21Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/287#pullrequestreview-6214882804) · 커밋 `f465234`

> ## R2 리뷰 (박서현) · head `f465234`
>
> 이력 조회와 최신순 전달은 그래프 A 입력과 맞아요. **다만 이대로 병합하면 어제 먹은 메뉴가 첫 후보로 올라올 수 있어서, 후보 선택을 먼저 고친 뒤 병합하면 좋겠어요.**
>
> ### 1. 이력을 연결하면 최근에 먹은 메뉴가 앞으로 와요 (병합 전 수정 필요, @nahongju1)
> - `rank_menus`는 최근 메뉴도 `is_new: false`(익숙한 메뉴)로 보고, 새 메뉴보다 먼저 최대 2개를 골라요. 최근 감점은 익숙한 메뉴끼리의 순서에만 영향을 줘요.
> - 지금까지는 `recent_menu_ids`가 항상 빈 목록이라 드러나지 않았고, 이 PR에서 값이 들어가면 나타나요. 시드 메뉴 10개를 모두 `verified`로 둔 테스트 카탈로그로 확인했어요. 기본 정렬과 점수 정렬의 결과가 같아요.
>
> | 단골 | 어제 먹은 메뉴 | 후보 3개 |
> | --- | --- | --- |
> | 없음 | 기록 없음 | C001, C002, C003 |
> | 없음 | C009 | **C009**, C001, C002 |
> | C003 | C009 | C003, **C009**, C001 |
> | C003, C004 | C009 | C003, C004, C001 |
>
> - 기획서 33쪽의 "최근 먹은 메뉴는 감점, 가까울수록 크게"와 반대예요.
> - 제안: 익숙한 메뉴 칸을 **단골이면서 최근에 먹지 않은 메뉴**로 먼저 채우고, 최근 메뉴는 다른 후보가 부족할 때만 넣기. `test_without_score_version_the_demo_order_is_unchanged`가 지금 순서를 고정하고 있어서 함께 바꿔야 해요. R3 수정 PR을 먼저 병합해도 되고 이 PR에 함께 넣어도 돼요.
> - 시연은 메뉴가 C001 하나라 영향이 없고, 안전 필터와도 무관해요.
>
> ### 2. 질문하신 "등록 순서상 첫 아이" 기준 (R2 의견, 병합을 막지 않아요)
> - **식품군:** 첫 아이 기준에 동의해요. 아이별 기록을 더하면 같은 저녁이 두 번 세어져요.
> - **최근 메뉴:** 저녁은 가구가 함께 먹으니 **아이 중 한 명이라도 먹었다고 확인한 저녁**이면 넣는 게 좋아요. 지금은 첫 아이가 안 먹었거나 미응답이면, 둘째가 먹은 메뉴가 기록에서 빠져요. 같은 계획은 하루 한 번만 세면 돼요.
>
> ### 확인한 것
> - 최신순 전달은 `rank_menus` 계약(가장 최근 저녁이 앞)과 맞고, 당일·안 먹음·미확인 기록은 빠져요.
> - 승인 결과의 `menu.menu_id`와 조회 경로가 같고, 메뉴 ID가 없는 대체 상품은 식품군에만 반영돼요.
> - A7·A8·A9에서는 조건만 다시 읽으므로, 진행 중인 작업의 최근 메뉴는 바뀌지 않아요.
> - 최신 `develop`(`3a8dd0a`)과 합쳐 전체 테스트 2,162개 통과, 2개 건너뜀. MySQL 스모크는 PR 기록을 기준으로 봤어요.

### APPROVED · 2026-12-07T02:53:32Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/287#pullrequestreview-6215048398) · 커밋 `01ce4c8`

> @HJin-00 현진님, `01ce4c8`에서 요청드린 두 가지를 확인했습니다.
>
> - 기본·점수 정렬 모두 최근 7일에 먹지 않은 안전 후보를 먼저 채우고, 자리가 남을 때만 최근 메뉴를 뒤에 넣습니다. 두 경우를 회귀 테스트에서 확인했습니다.
> - 둘째만 먹었다고 확인해도 가구 메뉴 이력에 들어가며, 같은 날짜의 같은 계획을 두 아이가 확인해도 한 번만 셉니다. 저녁 식품군은 첫 등록 아이의 확인 기록 기준을 유지합니다.
>
> 백엔드 CI와 Docker 스모크 테스트 통과도 확인했습니다. R2 변경 요청이 모두 반영되어 승인합니다.

<a id="review-289"></a>
## #289 docs: R3 오이초절임(F0824) 통과 근거 보완 (#286 리뷰)

### CHANGES_REQUESTED · 2026-12-07T03:14:24Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/289#pullrequestreview-6215177920) · 커밋 `0198f93`

> @nahongju1 홍주님, 설탕과 고추기름을 함께 넣은 계산을 재현했습니다. 문서 24~25줄에서 섭취량에 대한 가정과 출처에서 확인된 값을 구분해 주세요. 기존 1인분 판정을 유지한다면, 검수 기록의 건더기 기준 추정을 근거로 적고 소스 잔류량은 미확인으로 남기면 좋겠습니다.

- [docs/planning-review/ai-review-batch-02.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/289#discussion_r4820499272) · 2026-12-07T03:14:24Z

> **[P2] 소스가 거의 빠졌다는 결론은 가설로 표시해 주세요.**
>
> 설탕 60g × 4와 고추기름 40g × 9는 약 600 kcal로, 원문 94.4 kcal의 약 6.4배입니다. 23.6%는 두 재료를 같은 비율로 먹고 나머지 재료의 열량을 제외했을 때 1.5배가 되는 계산값입니다. 실제 섭취율은 원문에 없어요. [FAO 열량 환산 기준](https://www.fao.org/4/Y5022E/y5022e04.htm)
>
> 식약처는 `INFO_WGT`를 1인분 중량으로 정의합니다. 조리 전 건더기 71g을 완성품 75g에서 빼도 실제 소스량은 알 수 없어요. 원문은 오이를 절여 짠 뒤 소스에 잠기게 하며, 같은 영양값 행에 지방 0.8g과 탄수화물 21.4g이 함께 적혀 있습니다. 낮은 지방 수치만으로 절임액 전체가 거의 빠졌다고 결론 내리기는 어렵습니다. 24~25줄 모두 1인분 중량과 건더기 중량이 비슷하다는 점까지만 적고, 원문의 영양 산출 기준과 소스 잔류량은 미확인으로 표시해 주세요. [식약처 API 원문 항목](https://www.foodsafetykorea.go.kr/api/newDatasetDetail.do?svc_no=COOKRCP01)

### COMMENTED · 2026-12-07T05:54:10Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/289#pullrequestreview-6216286031) · 커밋 `32a0efc`

_본문 없음_

- [docs/planning-review/ai-review-batch-02.md](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/289#discussion_r4821425849) · 2026-12-07T05:54:10Z

> @nahongju1 홍주님, 기존 지적 반영 확인했어요. `32a0efc`에서 추가하신 비교도 제시한 65~91 kcal/100g을 75g으로 환산하면 약 49~68 kcal가 맞아요.
>
> 다만 75g으로 맞춘 다른 피클의 열량으로는 F0824의 원재료 297g을 조리해 몇 인분이 나오는지 판단하기 어려워요. 24줄의 “재료가 1인분보다 많다는 신호가 없어요”, “이 비교와 … 근거로 유지”를 아래 문구로 정리해 주실 수 있을까요?
>
> > 오이피클 75g의 환산 열량은 참고값이다. F0824의 실제 완성 인분과 소스 섭취량은 미확인이다. 기존 1인분 판정은 오이 60g을 기준으로 한 두 검수 기록의 추정에 따른다.

### APPROVED · 2026-12-07T06:19:36Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/289#pullrequestreview-6216504145) · 커밋 `2033e30`

> @nahongju1 홍주님, `2033e30` 확인했습니다. 계산값(약 600kcal·24%)과 확인되지 않은 값(실제 인분·소스 섭취량)이 구분됐고, 1인분 판정 근거가 두 검수 기록의 추정으로 적혀 있어 승인합니다. 문서만 바뀌었고 판정·데이터 변경은 없는 것으로 봤습니다.

<a id="review-290"></a>
## #290 fix: R3 최근에 먹은 메뉴가 단골 칸을 차지하지 않게 후보 선택 수정 (#287 리뷰)

### COMMENTED · 2026-12-07T03:03:35Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/290#pullrequestreview-6215110167) · 커밋 `a0f1d39`

> @nahongju1 홍주님, @HJin-00 현진님, R2도 이번 시연 기준은 #287에 맞추는 데 동의합니다.
>
> 최근 7일에 먹지 않은 안전 후보를 먼저 채우고, 그 후보만으로 세 자리를 채울 수 없을 때에만 최근 메뉴를 뒤에 넣는 규칙입니다. #290의 `a0f1d39`에서는 최근 메뉴가 새 메뉴와 같은 점수 정렬에 들어갑니다. `test_score_adds_up_instead_of_one_rule_winning`도 최근 메뉴 C007이 먹지 않은 C004보다 앞설 수 있는 경우를 확인하고 있어, 점수 정렬에서는 #287과 후보가 달라질 수 있습니다.
>
> #287에 시연 규칙과 회귀 테스트, 가구 저녁 이력이 함께 들어 있으니 #287을 먼저 병합하고 #290의 중복 변경은 정리해 주세요. 최근 메뉴를 새 메뉴와 점수로 함께 비교하는 방식은 점수 정렬 적용 시점에 다시 검토하면 좋겠습니다.

<a id="review-291"></a>
## #291 냉장고 상단 카메라 영상 Vision 실험 자동화

### APPROVED · 2026-12-07T06:35:45Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/291#pullrequestreview-6216696322) · 커밋 `26302aa`

> @HJin-00 현진님, `26302aa` 확인했습니다. 품질·얼굴 검사를 통과한 프레임만 Vision으로 보내고, 관측 결과는 모두 부모 확인 대상으로 남습니다. 그래프 A와 연결되지 않은 개발 실험이라 작업 흐름에 영향이 없어 승인합니다.

<a id="review-292"></a>
## #292 카카오 토큰 시각 오차 허용과 로그인 회귀 검증

### APPROVED · 2026-12-07T06:35:47Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/292#pullrequestreview-6216696832) · 커밋 `7310f0c`

> @HJin-00 현진님, `7310f0c` 확인했습니다. 발급·만료 시각의 오차를 30초까지만 허용하고 45초는 거절하는 것을 테스트에서 확인해 승인합니다.

<a id="review-293"></a>
## #293 그래프 D 가상 데이터와 월간 리포트 API 연결

### APPROVED · 2026-12-07T06:35:50Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/293#pullrequestreview-6216697285) · 커밋 `243e6be`

> @HJin-00 현진님, `243e6be`에서 요청하신 두 가지를 확인했고 승인합니다.
>
> - **상태 계약:** `as_of`는 서버가 정하고, 미래 월은 `422`로 거절합니다. 같은 가구·아이·월은 작업 하나를 재사용하며 실패한 경우에만 새로 만듭니다. `state.md`의 그래프 D 계약과 맞습니다.
> - **조회 권한:** 리포트 API뿐 아니라 일반 작업 목록·상세에서도 부모만 월간 리포트를 볼 수 있습니다.
>
> 병합을 막지 않는 의견입니다. 이번 달 리포트를 월초에 만들면 월말에 다시 요청해도 그날 기준 결과가 나옵니다. 시연에서는 지난달을 쓰는 것을 제안합니다.

<a id="review-294"></a>
## #294 가상 오븐 지원 조회 및 부모 예열 Mock API

### APPROVED · 2026-12-07T06:35:53Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/294#pullrequestreview-6216697769) · 커밋 `30172f8`

> @HJin-00 현진님, `30172f8` 확인했습니다. 부모만 직접 조리로 승인된 계획에서 예열할 수 있고, A4a 대체 상품 계획은 `409`로 막힙니다. 응답에 `team_mock`·`simulated`가 표시돼 실제 호출과 구분되므로 승인합니다.
>
> 병합을 막지 않는 의견입니다. API는 오븐을 쓰지 않는 메뉴도 예열을 허용합니다. 앱에서 오븐을 쓰는 메뉴에만 버튼을 보여 주면 좋겠습니다.

<a id="review-295"></a>
## #295 도전 채소 공유 카드 API

### APPROVED · 2026-12-07T06:35:55Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/295#pullrequestreview-6216698313) · 커밋 `7be7759`

> @HJin-00 현진님, `7be7759` 확인했습니다. 부모만 쓸 수 있고, 응답에 제목·채소 이름·알고 자발적으로 맛본 날짜 수만 들어가 승인합니다.
>
> 병합을 막지 않는 의견입니다. 맛본 날짜를 세는 SQL은 테스트에서 커서를 모의해, 실제 MySQL에서 확인하는 검사가 없습니다. 스모크에 한 건 추가하는 것을 제안합니다.

<a id="review-296"></a>
## #296 가구·초대 API 응답 계약과 회귀 검증

### APPROVED · 2026-12-07T06:35:58Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/296#pullrequestreview-6216698804) · 커밋 `972b1a5`

> @HJin-00 현진님, `972b1a5` 확인했습니다. 가구 응답의 `no-store`, DB 설정 오류와 내부 오류의 구분, 초대 발급 로그의 단계 표시를 확인해 승인합니다.

<a id="review-297"></a>
## #297 장보기·구매 상태·제휴 시연 연결

### CHANGES_REQUESTED · 2026-12-07T06:23:56Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/297#pullrequestreview-6216539527) · 커밋 `660166a`

> @HJin-00 현진님, @swhy4322 동현님, `660166a`에서 A9의 최종 `to_buy`·Tool 분량이 계획 승인과 같은 트랜잭션에 저장되고 A4a 승인에는 장보기 항목이 생기지 않는 것을 확인했습니다. 로컬 R3 대체 상품 테스트 29개와 GitHub 백엔드·Docker 검사도 통과했습니다.
>
> A4a 시연 화면에서 두 가지를 맞춰 주세요.
>
> 1. **상품 출처:** API의 `partner_mock`을 선택·최종 승인 화면에서 ‘시연용 제휴 상품(Mock)’으로 표시해 주세요. 현재 같은 위젯에서 `team_mock`만 Mock으로 처리해 실제 제휴 상품 배지가 붙습니다.
> 2. **확인 안내:** 첫 카드의 “가족 알레르기와 급식 겹침을 확인한 대체 상품”을 “가족 알레르기와 상품 성분을 확인한 대체 상품”처럼 현재 확인 범위에 맞춰 주세요. A4a의 R3 Tool은 상품 라벨·알레르기·제외 재료를 확인하고, 급식 겹침은 검사하지 않습니다. [Flutter 카드](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/660166afe02dcd739c0c1c285bc900483976ca1f/frontend/lib/features/dinner/dinner_flow_screen.dart#L787-L804) · [R3 검사 코드](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/660166afe02dcd739c0c1c285bc900483976ca1f/backend/app/planning/menu_tools.py#L671-L772)

- [infra/worker/demo/demo_tools_factory.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/297#discussion_r4821625740) · 2026-12-07T06:23:56Z

> **[P2] `partner_mock`이 Flutter에서도 Mock 배지로 표시되게 연결해 주세요.**
>
> 그래프 A는 이 출처 값을 대체 상품 선택과 승인 대기에 그대로 전달합니다. 현재 Flutter의 배지 분기에는 `partner_mock`이 없어 두 화면에서 실제 ‘제휴 상품’으로 표시됩니다. [#112 합의](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/112)대로 앱 분기에도 이 값을 넣고, 선택·승인 카드에서 시연용 표시가 보이는지 확인 부탁드립니다.

### APPROVED · 2026-12-07T07:24:29Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/297#pullrequestreview-6217164478) · 커밋 `660166a`

> @HJin-00 현진님, #303이 `40f4a1f`로 병합돼 변경 요청 두 건이 `develop`에 들어온 것을 확인했습니다.
>
> - 대체 상품 선택·최종 승인 카드에서 `partner_mock`을 ‘시연용 제휴 상품(Mock)’으로 표시합니다.
> - 선택 안내를 ‘가족 알레르기와 상품 성분을 확인’으로 정정했습니다.
>
> 최신 develop과 합친 상태에서 새 Flutter 테스트 4개가 통과했습니다. #297의 백엔드·Docker 스모크도 통과했고, A4a 승인 시 아이별 식후 작업을 만들며 장보기 항목은 생성하지 않는 경로를 확인해 승인합니다. 격리 앱에서 승인부터 식후 기록까지 이어지는 확인은 #124에서 진행하면 됩니다.

<a id="review-298"></a>
## #298 사진·NEIS 급식 등록의 중복 작업 방지

### APPROVED · 2026-12-07T06:14:14Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/298#pullrequestreview-6216461830) · 커밋 `d7f3aee`

> @HJin-00 현진님, `d7f3aee`에서 급식 등록 중복 방지 흐름을 확인했습니다. 같은 가구·출처의 진행 중인 작업을 재사용할 때 요청 키에 기존 작업 ID를 같은 트랜잭션으로 기록하고, 등록 API가 새 작업을 만들었을 때만 발행하는 동작이 계약과 맞아요. Docker CI의 사진 동시 요청 3건 → 작업 ID 1개·발행 1회 검증도 확인했습니다. R2 승인합니다.
>
> 후속으로 NEIS의 ‘같은 학교·같은 기간에 서로 다른 요청 키’와 ‘기존 작업 종료 뒤 새 작업 생성’을 스모크에 추가하면 좋겠습니다. 명세의 ‘동일한 사진’도 ‘같은 `image_id`’로 적으면 재시도 범위가 명확해요. #269 앱에서도 등록을 다시 시도할 때 기존 사진 ID와 키를 유지해야 이 경로로 합쳐집니다.

<a id="review-299"></a>
## #299 작업 재발행 경고와 중단 사진 수동 회수

### APPROVED · 2026-12-07T06:36:01Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/299#pullrequestreview-6216699263) · 커밋 `04952c4`

> @HJin-00 현진님, `04952c4` 확인했습니다. Worker가 작업을 선점하면 재발행 횟수가 초기화되고, 다섯 번째 예약에서 한 번만 경고하며 재발행은 계속됩니다. 사진 회수는 기본이 미리보기이고, 달력 사진을 보존하며 정리 큐의 사진은 건드리지 않아 승인합니다.
>
> 병합을 막지 않는 의견입니다. 회수 대상을 오래된 순서로 고르기 때문에, 계속 실패하는 사진이 `--limit`만큼 쌓이면 뒤의 사진이 처리되지 않습니다.

<a id="review-300"></a>
## #300 백엔드 회귀 평가 발표용 내보내기

### CHANGES_REQUESTED · 2026-12-07T06:09:33Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/300#pullrequestreview-6216423815) · 커밋 `dadc0fe`

> @HJin-00 현진님, `dadc0fe`에서 발표용 출력을 확인했어요. 로컬 평가 테스트 6개와 합성 안전 평가 개발셋 396건·고정 시험셋 369건(위반 0건)을 확인했습니다. MySQL 로그가 누락된 경우에는 해당 지표가 미측정으로 나오는 것도 확인했어요. 발표 표에서 작은 두 가지를 보완 부탁드립니다.

- [tools/r6-backend-eval/run_eval.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/300#discussion_r4821530672) · 2026-12-07T06:09:33Z

> **[P2] 평가 사례가 0건이면 위반 수도 ‘미측정’으로 표시해 주세요.**
>
> 사례 수가 0인 안전 지표를 넣으면 지금은 `사례 0 / 위반 0`으로 출력됩니다. 해당 행만 발표 자료에 옮겨도 검사를 통과했다는 뜻으로 읽히지 않게, `cases == 0`이면 `0 / 미측정` 등으로 표시해 주세요. 사례가 있는 지표의 위반 0건과 구분하는 회귀 테스트도 부탁드립니다.

- [tools/r6-backend-eval/run_eval.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/300#discussion_r4821530682) · 2026-12-07T06:09:33Z

> **[P3] 기록 재전송 결과의 단위를 실패 사례 수로 표시해 주세요.**
>
> `duplicate_or_changed_records`는 실제 DB 행 수가 아니라 `cases - passed`로 계산한 재전송 검사의 실패 사례 수예요. 스모크 한 사례에는 반환값, 기록 버전, 정리 요청 같은 조건이 함께 들어갑니다. 발표용 표에는 예를 들어 `기록 재전송 검사 | 3 / 3 | 실패 사례 0건`처럼 적으면 데이터가 세는 단위와 맞습니다.

### APPROVED · 2026-12-07T06:36:04Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/300#pullrequestreview-6216699758) · 커밋 `b75d4e3`

> @HJin-00 현진님, `b75d4e3`에서 요청드린 두 가지가 반영된 것을 확인해 승인합니다. 사례 0건은 `미측정`으로, 기록 재전송은 실패 사례 수로 표시됩니다.
>
> 병합을 막지 않는 의견입니다. README의 발표용 MySQL 예시는 `resume.log`·`dinner.log`를 읽는데, 앞 명령은 `/tmp/oneeat-job-resume.log`·`/tmp/oneeat-dinner.log`를 만듭니다. 경로를 맞춰 주세요.

<a id="review-301"></a>
## #301 직접 입력한 도전 채소 접수 및 검수 결과

### APPROVED · 2026-12-07T06:36:06Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/301#pullrequestreview-6216700235) · 커밋 `22d950e`

> @HJin-00 현진님, `22d950e` 확인했습니다. 접수나 재료 연결만으로는 추천에 반영되지 않고, 부모가 도전을 선택할 때 알레르기·검수 메뉴 조건을 다시 거쳐 승인합니다.
>
> 병합을 막지 않는 의견입니다. `raw_name`은 저장만 하고 서비스에서 읽는 곳이 없습니다. 부모가 자유롭게 입력한 원문이라, 정리된 `vegetable`만 저장하는 것을 제안합니다.

<a id="review-302"></a>
## #302 Vision 호출량과 사용 토큰 관측

### APPROVED · 2026-12-07T06:42:07Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/302#pullrequestreview-6216758312) · 커밋 `ac9ec86`

> @HJin-00 현진님, `ac9ec86` 확인했습니다. 로그에는 모델·스키마·완료 여부·토큰 수·시간만 남고, 키·사진·응답 원문·가구 ID는 들어가지 않습니다. 기존 Vision 실패 처리도 그대로입니다. 최신 develop과 합쳐 백엔드 테스트 2,198개와 Ruff가 통과해 승인합니다.
>
> 병합을 막지 않는 의견입니다. 시간 초과·연결 실패와 크기 초과·JSON 오류 응답은 로그가 남지 않아, 호출 수가 실제보다 적게 집계될 수 있습니다. 이런 실패도 종류와 걸린 시간을 한 줄 남기면 좋겠습니다.

<a id="review-303"></a>
## #303 feat: 접시 달력·주간 식품군 균형 실연동과 홈 도장 수·기한 초과·성분표 안내 후속 (이슈 114)

### CHANGES_REQUESTED · 2026-12-07T05:35:19Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/303#pullrequestreview-6216119753) · 커밋 `1f22076`

> @swhy4322 동현님, `1f22076`에서 #210과 그래프 B 만료 계약을 대조했습니다. `DEADLINE_PASSED` 뒤 같은 대기 버전에 응답을 다시 보내지 않고, B2·B5가 `completed`로 끝난 뒤 `record_preserved`를 반영하는 흐름은 맞습니다.
>
> B1의 만료 결과는 아래 내용으로 보완 부탁드립니다. 테스트에서 B1 만료 때 기존 기록이 보존되는 경우와, B2·B5가 먼저 완료돼 새 응답이 `VERSION_CONFLICT`를 받은 뒤 저장 결과를 표시하는 경우까지 확인하면 좋겠습니다.

- [frontend/lib/features/today/meal_record_card.dart](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/303#discussion_r4821284344) · 2026-12-07T05:35:19Z

> **[P2] B1 작업이 만료돼도 이미 저장된 끼니는 미확인으로 안내하지 말아 주세요.**
>
> 같은 아이·날짜에 다른 저녁 계획으로 이미 `confirmed` 또는 `not_eaten`이 저장된 상태에서 이 계획의 B1이 만료될 수 있어요. 서버는 그 기록을 보존하고 이 작업만 `expired`로 바꿉니다. 카드의 `expired` 분기는 “기록 안 됨”, “미확인으로 남았어요”, “집계에서 빠져요”를 항상 표시하므로 이 경우 실제 저장 기록·집계와 달라집니다. 작업 조회에서 `expired`만 받으면 “이 식후 확인의 응답 기한이 지났어요”처럼 작업 상태만 안내하고, 끼니 상태는 달력 조회 등에서 확인한 값을 써 주세요. [B1 만료 저장 코드](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/c07f93eed4f9622a4407bb6f8ddce7ed368edab9/backend/app/jobs/expire_meals.py#L37-L63)

- [frontend/lib/features/today/meal_record_card.dart](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/303#discussion_r4821284353) · 2026-12-07T05:35:19Z

> **[P3] ‘새로 확인’의 조회 오류를 표시해 주세요.**
>
> 만료 처리 전 안내를 띄운 뒤 최신 상태 조회가 네트워크 오류나 `503`으로 실패하면 `refresh()`는 오류를 저장하고 이전 대기 스냅샷을 유지합니다. 이 분기가 아래 오류 표시보다 먼저 반환되어, 앱은 계속 “기록 결과를 정리하고 있어요”만 보여 줍니다. 조회에 실패한 경우에는 오류 안내와 ‘새로 확인’을 함께 표시해 주세요.

### COMMENTED · 2026-12-07T05:56:28Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/303#pullrequestreview-6216313444) · 커밋 `02f3935`

_본문 없음_

- [frontend/lib/features/today/meal_record_card.dart](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/303#discussion_r4821442879) · 2026-12-07T05:56:28Z

> @swhy4322 동현님, `02f3935`에서 B1 만료 문구와 ‘새로 확인’의 오류 표시가 반영된 걸 확인했어요. B1 만료 카드에서 달력의 이전 조회값이 남아 있는 경우만 한 번 더 봐 주세요.
>
> 예를 들어 달력에 `unconfirmed`가 남아 있는 동안 다른 계획으로 식사가 저장되고, 이번 작업이 만료된 뒤 달력 재조회가 `503`으로 실패할 수 있어요. `MealViews`는 재조회가 실패해도 이전 값을 유지하고, `meal_record_card.dart` 103줄은 그 값을 읽어 끼니를 미확인으로 표시합니다.
>
> 달력을 다시 조회하는 중이거나 조회에 실패했으면 이 카드에서는 작업 기한 안내만 보이고, 끼니 상태는 조회가 성공했을 때 표시해 주세요. ‘이전 조회값 있음 → 재조회 503’ 케이스도 테스트에 넣어 주시면 감사하겠습니다.

### APPROVED · 2026-12-07T06:39:23Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/303#pullrequestreview-6216735390) · 커밋 `dd3e11b`

> @swhy4322 동현님, `dd3e11b` 확인했습니다. 작업이 만료된 뒤 달력을 다시 조회하는 중이거나 조회에 실패하면, 이전 값이 남아 있어도 기한만 안내합니다. 만료 전에 시작한 조회가 늦게 끝난 경우에도 그 값을 쓰지 않고 다시 조회하는 것을 코드에서 확인했습니다.
>
> 요청드린 503 사례도 테스트에 추가됐고, 최신 develop과 합쳐 Flutter 테스트 140개와 정적 분석이 통과해 승인합니다. 실기기는 확인하지 못했습니다.
