# 코드 리뷰 기록 #305–#436

[목록으로 돌아가기](reviews.md)

<a id="review-305"></a>
## #305 냉장고 영상 프레임 선택 개선 및 포장 라벨 판독 실험

### CHANGES_REQUESTED · 2026-12-07T08:37:05Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/305#pullrequestreview-6217960789) · 커밋 `1f87ed7`

> @HJin-00 현진님, `1f87ed7` 확인했습니다. 라벨은 인쇄 문구만 옮기고, 달걀 개수는 부모 확인 대상으로 남으며, 운영 그래프 A에는 영향이 없습니다. 최신 develop과 합쳐 백엔드 테스트 2,256개가 통과했습니다. 한 가지만 병합 전에 보완 부탁드립니다.
>
> **[P2] 얼굴이 감지된 구간의 인접 프레임은 보내지 말아 주세요.** `_motion_samples`는 기준 프레임이 `FACE_DETECTED`여도 ±0.16초 안에서 검사를 통과한 프레임을 골라 Vision에 보냅니다. 같은 사람이 찍힌 구간이라 통과한 프레임은 얼굴 검사가 놓친 것일 수 있습니다. 앞뒤를 얼굴 감지로, 한 장만 통과로 모의하니 그 한 장이 전송 대상에 들어갔습니다. 기준이나 인접 후보 중 하나라도 `FACE_DETECTED`면 그 구간 전체를 빼고, 균등 추출로 채울 때도 그 구간은 피해 주세요. 지금 테스트(`test_motion_replaces_rejected_frame_without_reusing_an_anchor`)는 얼굴 프레임을 옆 프레임으로 바꾸는 동작을 정상으로 두고 있어 함께 바꿔 주세요.
>
> 병합을 막지 않는 의견입니다.
> - **미리보기와 실제 흐름의 차이:** `--preview-conversation`은 첫 질문부터 `final: true`라 결과가 항상 `confirmation_budget_exhausted: true`입니다. 실제 그래프 A에 넘기면 A7 대안이 이미 있다고 확인된 재료의 메뉴로만 좁혀집니다. 문서에 미리보기 한계로 적고, 연결할 때 R2와 다시 정하면 좋겠습니다.
> - **범위 문서:** `fixed-camera-video-experiment.md`는 수량 추적을 하지 않는다고 적고 있습니다. 달걀 개수 실험은 R5 확인을 받아 문서를 맞춰 주세요.

### APPROVED · 2026-12-07T08:53:22Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/305#pullrequestreview-6218162878) · 커밋 `c95e985`

> @HJin-00 현진님, `c95e985` 확인했습니다. 요청드린 얼굴 구간 문제가 해결되어 승인합니다.
>
> - 지난번 재현 조건에서 전송되는 프레임이 0장이고, 나중에 발견된 얼굴도 앞서 통과한 주변 프레임을 막습니다.
> - 코드는 `7809bdf` 기준으로 최신 develop과 합쳐 백엔드 테스트 2,261개가 통과했습니다(2개 건너뜀). 이후 커밋은 문서만 바뀌었습니다. 실제 영상과 Vision 호출은 확인하지 않았습니다.
>
> **문구 제안(병합을 막지 않음):** `fixed-camera-video-experiment.md`의 "초기 서비스에서는 … 판정하지 않는다"는 신선도·소비기한·섭취 안전도 나중에 할 수 있다는 뜻으로 읽힙니다. "초기 서비스에서는 재고 관리·수량 추적을 하지 않는다. 신선도·소비기한·섭취 안전은 판정하지 않는다"처럼 나눠 주세요.
>
> **앱 연결 전에 보완할 점:** `inspect_image`는 밝기·흐림을 얼굴보다 먼저 검사합니다. 흐리거나 어두운 얼굴 프레임은 `IMAGE_BLURRY`·`IMAGE_LIGHTING`으로 끝나고 주변 프레임을 막지 못합니다. 영상에서는 품질 탈락 프레임도 얼굴 검사를 하면 막을 수 있습니다.

<a id="review-310"></a>
## #310 [R6] 접시·식단표 사진 정리를 API 서버로 이전

### CHANGES_REQUESTED · 2026-12-09T01:23:59Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/310#pullrequestreview-6252556298) · 커밋 `ad7db20`

> @HJin-00 현진님, 새 커밋 `ad7db20`에서 #304와의 문서 충돌, #314와 겹친 번호(사진 정리 030), C 수동 재예약 결과 갱신, 기존 NULL 달력 자르기 예약 보완을 확인했습니다.
>
> **[P2] B3 예약 실패 뒤 B6에서 예약을 복구할 때도 거절 원본 조회를 함께 차단해 주세요.** B3에서 바로 예약할 때는 정리 행과 `deleting` 전이가 같은 트랜잭션에 들어갑니다. 일시적 DB 오류가 나면 그래프는 거절 ID를 `deferred_plate_cleanup`에 보존하고 B6 저장에서 다시 큐에 넣습니다. 이 경로는 새 커밋에서도 정리 행만 쓰므로, 타이머 전까지 원본 상태가 `stored`이고 새 조회 대상에 남을 수 있습니다. B6와 만료 복구 경로에서도 거절한 사진의 예약과 조회 차단이 함께 반영되는지 확인하고, 달력용 자르기가 있는 정상 사진 경로를 별도로 보존해 주세요. [B3 복구 경로](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/ad7db20/backend/app/graphs/graph_b.py#L297-L305) · [정리 예약·저장](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/ad7db20/backend/app/db/meal_records.py#L94-L147) · [이미지 조회 상태](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/ad7db20/backend/app/db/households/images.py#L83-L103)
>
> C의 판독 불가에서 `held(schedule_unreadable)`와 미처리 사진 ID를 유지하고, 수동 재예약 성공 시 결과도 `queued`로 바뀌는 경로는 코드로 확인했습니다.

### APPROVED · 2026-12-09T02:01:05Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/310#pullrequestreview-6252892096) · 커밋 `9b1ebd6`

> @HJin-00 현진님, `9b1ebd6`을 재검토했습니다. 앞서 요청한 거절 접시 사진의 원본 조회 차단이 B3 직접 예약, B6 재예약, 기한 만료 경로에 반영돼 승인합니다.
>
> 거절 사진은 정리 예약과 `deleting` 전이가 같은 트랜잭션으로 처리되고, 정상 사진의 달력용 자르기는 유지됩니다. CI에서 백엔드 2,296개 통과·2개 건너뜀과 Docker MySQL 스모크 통과를 확인했습니다. 특히 B5 만료에서 정상·거절 사진이 한 번씩 예약되고, 오류 시 기록·예약·조회 상태가 함께 롤백되는 로그를 확인했습니다.
>
> 급식 사진 정리는 종료 후 작업 상세를 다시 조회하면 `cleanup_status`를 확인할 수 있다는 API 설명과, 실제 AWS에서의 원본 정리 확인을 배포 후속으로 남겨 주세요.

<a id="review-311"></a>
## #311 [R6] 그래프 D 가상 30일 데이터 계약 정리

### COMMENTED · 2026-12-08T08:37:47Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/311#pullrequestreview-6236860648) · 커밋 `7146efe`

> @HJin-00 현진님, `7146efe` 기준으로 합성 데이터 입력과 Tool 반환값, 같은 달 재요청 동작이 구현과 일치하는 것을 확인했습니다. 집계 기준일 관련 테스트 7개도 통과했습니다.
>
> **문서 병합 시 확인 부탁드립니다.** #304와 #311을 함께 적용해 보니 `state.md` §7 Graph D 본문과 §9 7번이 충돌합니다. §7에는 이 PR의 **합성 입력·Tool 반환·시연은 종료된 달 사용** 설명과 #304의 **부모만 생성·조회, 일반 작업 조회에서도 구성원에게 비공개, 같은 가구·아이·월의 작업 재사용과 기준일 유지**를 함께 남기면 좋겠습니다. §9 7번의 설명도 §7을 가리키도록 맞추면 됩니다.
>
> [#103 AWS 검증 기록](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/103)에서 API → Worker → 저장·조회 경로가 확인됐습니다. Flutter는 현재 예시 미리보기이므로 R2에서 식단 분석의 시연 데이터 표시를 별도로 확인하겠습니다.

<a id="review-314"></a>
## #314 feat: 아이별 급식 출처와 홈 급식 카드 실연동 (#125)

### COMMENTED · 2026-12-09T01:27:37Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/314#pullrequestreview-6252586422) · 커밋 `6abad4b`

> @swhy4322 동현님, 그래프 A의 급식 문맥을 확인했습니다. 서로 다른 두 기관의 확인된 점심 메뉴는 A2 입력에 모두 들어가며, 같은 기관 반복 조회는 합쳐지는 방향에 동의합니다.
>
> 다만 **둘 중 한 아이는 급식 출처 미설정이고, 다른 아이만 부모가 '급식 없음'을 확인**한 경우를 추가해 주세요. 지금은 출처 없는 아이가 `school_sources`에서 빠지고 단일 출처의 `confirmed_no_meal`이 그대로 전달됩니다. 가구의 모든 아이가 급식 없음을 확인했다는 의미와 구분해 두면 후속 소비자가 미설정을 확인 완료로 오해하지 않습니다. R6가 요청한 상태 계약에도 아이별 출처의 확인 범위, 주간 집계와 오늘 점심의 집계 범위를 함께 적어 주세요. [급식 문맥](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/6abad4b/backend/app/tools/menu_context.py#L57-L65) · [결과 병합](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/6abad4b/backend/app/graphs/menu_choice.py#L92-L119)

<a id="review-315"></a>
## #315 feat: 아이 몫 분리 상태와 AI 분리 검수 적재 (#309)

### CHANGES_REQUESTED · 2026-12-09T00:40:57Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/315#pullrequestreview-6252149517) · 커밋 `fb68e3f`

> @nahongju1 홍주님, 새 검수 데이터를 포함한 `fb68e3f` 기준으로 R2 리뷰 남깁니다. 기존 그래프 A의 메뉴 선택·승인 화면까지 `child_tip` 전달은 확인했습니다. 아래 세 가지를 병합 전에 맞춰 주세요.
>
> 1. **[P2] 추천에서 보류되는 메뉴는 A8·A9 재검사에서도 보류해 주세요.** `rank_menus`에만 `child_split_pending`이 있습니다. 어른만 먹는 조건에서 후보에 들어간 `pending` 메뉴에 아이 분량을 추가해 재검사하니, 같은 조건의 신규 추천에서는 빠지지만 `recheck_plan`은 `ok: true`와 `child_tip: null`을 반환했습니다. 추천과 재검사에 같은 판정을 적용하고, 최종 승인 직전 가구 조건이 바뀌어도 저장 전 보류되는지 확인해 주세요. [추천 판정](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/fb68e3f/backend/app/planning/menu_tools.py#L224-L231) · [재검사](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/fb68e3f/backend/app/planning/menu_tools.py#L406-L443)
> 2. **[P2] 공통 조리·아이 마무리 단계에 매운 양념을 넣는 지시가 남아 있으면 검수를 통과시키지 말아 주세요.** 재료 행을 어른 마무리로 옮긴 뒤 공통 단계에 “청양고추를 넣는다”를 남겨도 새 버전이 `split`으로 적재됐습니다. 실제 투입과 제외 지시를 구분하는 검사와 회귀 테스트가 필요합니다. 예를 들어 현재 데이터 F0825의 “겨자 양념을 붓지 않고”는 허용돼야 합니다. [분리 기록 적재](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/fb68e3f/backend/app/planning/child_split.py#L144-L169)
> 3. **[P2] 서로 다른 모델 두 개의 판정인지 확인해 주세요.** 같은 모델 판정을 복제해 두 건으로 만들어도 적재가 통과했습니다. 현재 반영된 237건에는 중복 모델이 없었습니다. 이후 데이터도 같은 기준을 지키도록 적재 시 서로 다른 모델 ID를 확인해 주세요. [모델 검증](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/fb68e3f/backend/app/planning/child_split.py#L85-L96)
>
> 위 세 동작을 로컬에서 재현했고, 최신 커밋의 관련 테스트 34개는 통과했습니다.

<a id="review-317"></a>
## #317 feat: 월간 리포트 시연 화면 API 연동 (#312)

### CHANGES_REQUESTED · 2026-12-09T00:51:24Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/317#pullrequestreview-6252251648) · 커밋 `1ac9cbc`

> @swhy4322 동현님, `1ac9cbc` 기준으로 월간 리포트 완료 목록 갱신 한 가지 수정 부탁드립니다.
>
> **[P2] 첫 목록 조회 중 리포트가 완료되면, 기존 조회가 끝난 뒤 완료 목록을 다시 불러와 주세요.** 화면을 열 때 시작한 GET 목록 응답을 지연시키고 리포트를 생성하는 Flutter 위젯 테스트로 재현했습니다. 작업이 `completed/approved`가 되면 상세는 정상으로 열리지만, 완료 처리의 `_loadList()`가 `_loadingList` 때문에 건너뛰어집니다. 첫 응답이 빈 목록으로 돌아오면 상세 아래에 “아직 완료된 리포트가 없어요”가 계속 표시됩니다. 이 상황에서는 현재 조회가 끝난 뒤 최신 목록을 다시 요청하고, 새로 만든 리포트가 목록에도 나타나는 회귀 테스트를 추가해 주세요. [목록 조회](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/1ac9cbc/frontend/lib/features/analysis/monthly_reports_screen.dart#L42-L61) · [완료 처리](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/1ac9cbc/frontend/lib/features/analysis/monthly_reports_screen.dart#L99-L110)
>
> 기존 정상 흐름 위젯 테스트는 로컬에서 통과했습니다. #312 격리 앱 검증에서는 같은 아이·같은 달을 다시 요청했을 때 완료 목록에 중복이 생기지 않고 상세의 집계 기준일이 유지되는지도 보겠습니다.

### APPROVED · 2026-12-09T02:14:57Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/317#pullrequestreview-6253008428) · 커밋 `50c645b`

> @swhy4322 동현님, `50c645b`에서 완료 목록 갱신을 확인했습니다. 첫 목록 응답이 늦게 돌아와도 조회가 끝난 뒤 최신 목록을 한 번 더 가져오고, 새 리포트가 목록에 표시됩니다. 이 상황을 재현하는 테스트를 포함한 Flutter 위젯 테스트 4개가 로컬에서 통과했습니다. 실패 상태에서만 재생성 안내를 표시하고 다음 달 메뉴 이름도 응답 계약대로 보여 주는 부분을 함께 확인했습니다.
>
> 백엔드 검사와 Docker 스모크가 모두 통과해 승인합니다. #312에서 격리 앱의 생성 → 완료 → 목록·상세와 같은 달 재요청 시 중복 없음·기준일 유지를 이어서 확인하면 됩니다.

<a id="review-319"></a>
## #319 feat: 도전 채소 카카오톡 공유 카드 연동 (#313)

### COMMENTED · 2026-12-09T01:27:23Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/319#pullrequestreview-6252584488) · 커밋 `290dba5`

> @swhy4322 동현님, `290dba5`의 공유 카드 위젯 테스트 3개를 로컬에서 다시 돌려 통과했습니다. 카드 확인 전에는 공유가 열리지 않고, 취소·구성원 차단·도전 변경 재조회도 확인했습니다. 전달하는 카드 문구는 제목·채소·맛본 날짜 수를 사용합니다.
>
> R2 코드·위젯 범위에는 추가 변경 요청이 없습니다. 실제 카카오 화면에서 카드 필드와 링크가 열리는지는 #313 격리 Android 검증에 남겨 주세요. 도메인 등록은 현진님 확인 항목으로 이해했습니다.

<a id="review-322"></a>
## #322 [R6] 냉장고 Vision의 흐릿한 포장 식품 과확정 제한

### COMMENTED · 2026-12-09T01:27:11Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/322#pullrequestreview-6252582900) · 커밋 `7fe62e0`

> @HJin-00 현진님, `7fe62e0`에서 그래프 A 접점을 확인했습니다. 치즈·슬라이스 치즈의 공급자 확정은 부모 확인 대상으로 내려가고, 해당 재료의 위치 힌트가 비워져 A6에서 이 항목만으로 재촬영하지 않습니다. 다른 재료의 자동 확인과 사진 전체 품질에 따른 재촬영은 유지됩니다. 이 보정은 재료 유무 판단에 적용되며 A8의 알레르기·성분표 검사를 대체하지 않습니다.
>
> R2 코드 범위에는 추가 변경 요청이 없습니다. 강제 확정 응답을 넣은 회귀 테스트가 실제 보정 경로를 검증하며, 개발 사진 반복 결과는 고정 시험 개선 성적으로 쓰지 않는 범위로 확인했습니다. 최종 판정 기준은 R1과 맞춰 주세요.

<a id="review-324"></a>
## #324 docs: 레시피별 역할 분류와 상단 추천·하단 검색 팝업 기획 반영

### COMMENTED · 2026-12-09T01:27:28Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/324#pullrequestreview-6252585235) · 커밋 `b42dfa4`

> @ChoiJiHun39 지훈님, R2 관점에서 상단 추천과 하단 읽기 전용 검색을 분리한 방향에 동의합니다. 검색 결과를 열고 닫아도 A4 대기·작업 버전·후보를 갱신하지 않고, 검색에서 실제 조리를 시작하는 동작은 #110·#254 후속에서 합의하면 됩니다.
>
> PDF 10쪽을 현재 기획서와 대조했습니다. 이번 제출에서 실제로 시연하는 **A2의 기존 Tool 필터·정렬, 동일 입력의 자동 재호출 없음**을 목표 문구와 함께 표시해 주세요. 34쪽의 부모가 명시적으로 새로고침할 때 1회 호출, 최초 목록 복원 시 0회 호출은 목표 정책으로 남아 있어 양쪽을 구분할 수 있습니다. 추후 검증에는 열린 A4에서 검색어 입력·상세 보기·닫기를 해도 같은 작업 ID·대기 버전·후보가 유지되는 사례를 쓰면 됩니다.

<a id="review-332"></a>
## #332 fix: 손상된 프로필의 급식 API 오류 응답 정리 (#95)

### CHANGES_REQUESTED · 2026-12-09T07:56:53Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/332#pullrequestreview-6256206680) · 커밋 `dc94399`

> @HJin-00 현진님, 급식 API·저장소 관련 테스트 78개를 로컬에서 확인했습니다. 새 등록의 프로필 검사와 같은 요청 키로 기존 결과를 재사용하는 경로도 확인했습니다. 손상된 아이 ID가 공통 오류 처리에서 빠지는 경우가 있어 아래 한 건 수정 부탁드립니다.

- [backend/app/db/households/profiles.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/332#discussion_r4853303328) · 2026-12-09T07:56:53Z

> [P2] 저장된 아이의 `member_id`가 `null`이면 이 함수에서 그대로 `[None]`을 반환합니다. 급식 출처 목록은 예외 처리 범위를 벗어난 뒤 `ChildMealSource`의 UUID 검증에서 실패하고, 아이 지정 조회·등록은 정상 프로필에 아이가 없는 `404`로 처리될 수 있습니다. 로컬에서 이 함수와 응답 모델을 사용해 `uuid_type` 오류를 재현했습니다.
>
> 급식 출처 조회에 쓰는 프로필의 아이 ID를 검증해 손상된 값은 `500 MEAL_SOURCE_PROFILE_INVALID`와 `Cache-Control: no-store`로 처리해 주세요. 잘못된 아이 ID로 신규 등록 작업이 발행되지 않고, 정상 프로필에 해당 아이가 없을 때의 `404`와 기존 요청 키 재생이 유지되는지도 회귀 테스트에 추가하면 좋겠습니다.

### APPROVED · 2026-12-09T08:11:00Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/332#pullrequestreview-6256387828) · 커밋 `63b334c`

> @HJin-00 현진님, `63b334c` 수정 확인했습니다. 승인합니다.
>
> - **로컬 검증:** 급식 출처·등록·조회·저장소 테스트 82개, 백엔드 전체 pytest 2,340개(2개 건너뜀), Ruff 검사·포맷을 모두 통과했습니다. 현재 `develop`(`9634b7f`) 기준입니다.
> - **지적 사항 반영:** `_profile_child_ids`가 아이 ID를 문자열·UUID로 먼저 검증해, `member_id: null`이나 잘못된 값이 `MealSourceProfileInvalid`로 처리되는 것을 확인했습니다. 출처 목록, 아이 지정 조회(`require_meal_source_child`), 신규 등록이 모두 이 검증을 거치므로 `uuid_type` 오류나 정상 프로필 `404`로 잘못 빠지는 경로는 막혔습니다.
> - **참고 (수정 요청 아님):** 검증하면서 ID를 `str(UUID(...))`로 정규화하므로, 프로필에 대문자 등 비표준 형식 ID가 있으면 `child_meal_source`의 원래 문자열과 짝이 맞지 않을 수 있습니다. 서버가 만드는 ID는 소문자 표준 형식이라 실제 영향은 낮다고 봅니다. 필요하면 후속으로 확인하면 될 것 같습니다.

<a id="review-333"></a>
## #333 feat: 식후 기록 정정·채소 검수 요청·보류 세부 사유 (#212·#213·#210)

### CHANGES_REQUESTED · 2026-12-09T07:57:03Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/333#pullrequestreview-6256208969) · 커밋 `dd69be0`

> @swhy4322 동현님, 이 PR의 기존 Flutter 테스트 10개를 로컬에서 통과했습니다. 별도 테스트에서 저녁 이력에서 홈으로 돌아오는 경로와 채소 요청 뒤 늦은 조회 응답이 도착하는 경로가 각각 실패해 두 건 수정 부탁드립니다.

- [frontend/lib/features/today/meal_record_card.dart](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/333#discussion_r4853305136) · 2026-12-09T07:57:03Z

> [P2] 저녁 이력에서 ‘기록 고치기’를 누르면 이 카드의 `_r`만 새 작업으로 바뀝니다. 같은 계획을 보여 주는 홈은 예전 작업 ID를 계속 쓰므로, 돌아왔을 때 완료 카드가 남고 새 질문에 답할 수 없습니다. 두 화면의 카드를 띄우고 이력에서 새 질문이 뜬 뒤 홈으로 돌아오는 위젯 테스트에서 재현했습니다.
>
> 정정이 수락되면 해당 아이의 최신 작업 ID를 홈과 이력이 공유하는 계획 상태에 반영하거나 계획 상세를 다시 조회해 주세요. 이력에서 정정 후 홈으로 돌아와도 같은 새 작업의 질문이 표시되는지 확인해 주세요.

- [frontend/lib/features/challenge/challenge_store.dart](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/333#discussion_r4853305146) · 2026-12-09T07:57:03Z

> [P2] 목록 GET이 시작된 뒤 POST 접수가 먼저 성공하면 새 요청이 목록에 들어가지만, 뒤늦게 도착한 GET이 접수 전 목록으로 덮어씁니다. 오래된 빈 목록을 POST 성공 뒤에 반환하는 테스트에서 방금 접수한 채소가 사라졌습니다.
>
> 접수보다 먼저 시작한 조회 결과를 버리거나, 접수 후 받은 최신 목록만 반영해 주세요. 응답 순서를 뒤집어도 접수한 채소가 ‘검수 대기’로 남는 것을 회귀 테스트로 확인해 주세요.

### APPROVED · 2026-12-09T08:22:16Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/333#pullrequestreview-6256523674) · 커밋 `8b8e8b5`

> 동현님, 수정 커밋 `8b8e8b5`에서 두 변경 요청의 반영을 확인했습니다.
>
> - 저녁 이력에서 아이의 식후 기록을 정정하면 해당 계획의 새 작업 ID가 홈에도 반영돼 같은 질문을 보여 줍니다. 다른 아이의 기존 작업은 유지됩니다.
> - 채소 접수 전에 시작한 목록 조회가 늦게 도착해도 새 요청은 유지되고, 접수 이후에 시작한 조회는 최신 검수 상태를 반영합니다.
>
> 관련 Flutter 테스트 13개와 전체 184개가 통과했고 `dart analyze`에서 문제가 없었습니다. R2 리뷰 범위에서 승인합니다. 실제 서버·실기기 확인은 통합 시연에서 이어가겠습니다.

<a id="review-335"></a>
## #335 feat: 처음 목록으로 저장 후보 자격 재확인 Tool과 새로고침·추천 자격 정리 (#247, #110)

### CHANGES_REQUESTED · 2026-12-10T00:22:27Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/335#pullrequestreview-6271662900) · 커밋 `2769ddd`

> **[R2 박서현] #335 리뷰**
>
> 홍주님, '처음 목록으로'용 Tool을 따로 빼 주셔서 그래프 쪽 재개 노드를 붙이기 쉬워졌습니다. `_eligibility()` 분리는 동작이 바뀌지 않았고, PR 브랜치에서 `tests/planning` 1,170개가 모두 통과하는 것을 확인했습니다. 저장된 순서 유지, 버전 변경 제외, 후보 Tool을 다시 부르지 않는 것도 의도대로입니다.
>
> **머지 전에 고쳐야 할 것**
>
> 1. **남은 후보의 재료 목록이 저장 당시 조건으로 남습니다.** (`recheck_candidates`, `kept.append({**saved, "needs_confirmation": confirm})`)
>    - `photo_targets`, `manual_ingredients`, `child_tip`은 조건에 따라 달라지는 값입니다. `active_rows`가 도전 채소와 아이·어른 수를 보고 재료를 고르기 때문입니다. 그런데 지금은 저장 당시 값이 그대로 나갑니다.
>    - **재현:** 도전 채소 없이 저장한 첫 목록을 브로콜리 도전 조건으로 다시 확인했습니다. C001은 후보로 남았지만 재료 목록에 `broccoli`가 없었습니다. 같은 조건의 `rank_menus` 결과에는 `broccoli`가 들어 있습니다.
>    - **그래프 A에서 생기는 일:**
>      - 부모가 이 메뉴를 고르면 A5·A6는 브로콜리를 묻지 않습니다.
>      - A8 `recheck_plan`은 오늘 조건으로 `active_rows`를 다시 계산하므로 `presence_not_ready`를 돌려줍니다.
>      - 그래프 A는 이 경우를 `RuntimeError`로 처리하므로 **작업이 오류로 끝납니다**.
>    - **생기는 경우:** 저장한 뒤에 오늘 쉬기를 켜거나 끈 경우, 도전 채소를 바꾼 경우, 가족 인원이 바뀐 경우입니다.
>    - **제안:** `rank_menus`에서 후보 항목을 만드는 부분(`photo_targets`, `manual_ingredients`, `child_tip`, `needs_confirmation`)을 함수로 빼 주세요. `recheck_candidates`도 이 함수로 오늘 조건에서 항목을 다시 만들면 됩니다. `is_new`는 저장값을 유지해도 됩니다.
>    - **테스트 제안:** 도전 채소가 바뀐 조건에서, 남은 후보의 재료 목록이 같은 조건의 `rank_menus` 결과와 같은지 확인하는 테스트를 넣어 주세요.
>
> **사소한 것**
>
> 2. `require_resolved_labels=True`이고 알레르기가 '모름'일 때 두 Tool의 결과가 다릅니다. `rank_menus`는 `rejected: []`, `recheck_candidates`는 전체를 `dropped`로 돌려줍니다. 안내 근거가 남는 지금 방식이 좋아 보입니다. 다만 다르다는 점을 docstring에 한 줄 적어 주세요.
>
> **R2에 물어보신 것**
>
> - **넘길 값:** 저장된 첫 후보 목록, 최신 `conditions`(그날 `school_meal` 포함), 그날의 `excluded_ingredient_ids`로 넘기겠습니다.
> - **남은 후보가 0개일 때 (제안):** 그래프에서는 처음부터 후보가 없는 `held(no_candidate)`와 구분해 별도 보류 사유로 끝내려 합니다. 이름은 예를 들어 `first_list_unavailable`이고, `dropped` 사유를 `details`에 넣는 방식입니다. 화면 문구는 동현님께 부탁드리겠습니다.
> - **재개 노드 일정:** 제출(12/14) 이후입니다. 시연은 지금처럼 최초 1회 호출 흐름을 유지합니다.
>
> 재현은 임시 테스트 코드로 했고 PR에는 넣지 않았습니다. 그래프 A에서 작업이 오류로 끝나는 부분은 코드를 읽고 판단했습니다. '처음 목록으로' 재개 노드가 아직 없어서 실제로 돌려 보지는 못했습니다.

### APPROVED · 2026-12-10T01:46:53Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/335#pullrequestreview-6272417085) · 커밋 `e019431`

> **[R2 박서현] #335 재확인 (`e019431`), 승인**
>
> 홍주님, 반영 감사합니다.
>
> - `_condition_fields()`를 `rank_menus`와 `recheck_candidates`가 함께 쓰게 되어, A5·A6에서 묻는 재료와 A8에서 검사하는 재료가 같아졌습니다.
> - 어제 재현 방식으로 모든 도전 채소 조건에서 다시 확인했습니다. 남은 후보 5건의 `photo_targets`·`manual_ingredients`·`child_tip`·`needs_confirmation`이 같은 조건의 `rank_menus` 결과와 모두 같습니다.
> - 이 커밋에서 `tests/planning`·`tests/graphs` 1,672개 통과와 Ruff 통과를 확인했습니다.
> - 사소한 것 2번(알레르기 '모름'일 때 차이)도 docstring과 `planning_tools.md`에 반영된 것을 확인했습니다.
>
> **R2 후속 (제출 이후, 재개 노드 작업 때)**
>
> - 현진님 제안대로 첫 조회 결과를 항목 전체로 `first_candidates`에 저장하고, 그 값을 그대로 넘기겠습니다.
> - A4 대기(`choose_menu`)에 `exhausted`와 `dropped`(개수·사유)를 싣는 필드 이름은 재개 노드를 만들 때 `state.md`에 적고 동현님과 맞추겠습니다.
> - 처음 목록이 모두 빠졌을 때의 보류 사유도 그때 함께 정하겠습니다.

<a id="review-337"></a>
## #337 feat: 냉장고 영상 반입·반출 재고 에이전트 로컬 실험과 개선 전후 기록 (#97)

### APPROVED · 2026-12-10T00:47:01Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/337#pullrequestreview-6271887036) · 커밋 `963df14`

> **[R2 박서현] #337 리뷰**
>
> 현진님, 실험 범위를 앱·Worker·DB 바깥으로 분명히 나누고 애매한 경우를 모두 부모 확인으로 보내도록 설계해 주셔서, 그래프 쪽에서 붙이기 좋겠습니다. PR 브랜치에서 아래를 확인했고 승인합니다.
>
> - `test_fridge_video_inventory_agent.py` 25개 통과, Ruff 통과
> - 처리 순서(품질 검사 → 얼굴 검사 → 외부 호출)
> - 얼굴이 나온 프레임은 보내지 않음
> - 신선도는 판단하지 않음
> - 수량은 Tool이 계산함
> - 같은 영상은 해시로 한 번만 반영함
>
> 이 내용이 팀 원칙과 맞습니다.
>
> **머지 전에 반영해 주시면 좋은 것 (사소한 것)**
>
> 1. `sample_video` docstring은 얼굴 프레임을 가려서 보낸다(`FACE_MASKED`)고 설명합니다. 실제 기본값은 `drop`(보내지 않음)이라, 정책별로 동작이 다르다는 내용으로 고쳐 주세요.
> 2. 영상에 새기는 `t=` 시각은 실제 프레임 시각이 아니라 샘플 목표 시각입니다. 휴대폰 영상처럼 프레임 간격이 일정하지 않으면 1초 안 중복 판정이 조금 어긋날 수 있습니다. 실험 기록 문서에 한 줄 남겨 주세요.
>
> **연결할 때 맞출 것 (이 PR에서는 고칠 필요 없음)**
>
> - Worker에 붙일 때는 #328의 외부 호출 기준에 맞춰야 합니다. 지금은 429·500·503에서 최대 2번 재시도하고(5초·15초 대기), 응답을 180초까지 기다립니다. 연결할 때 작업 대기 시간 상한을 따로 정해야 합니다.
> - 그래프 A의 등록 재고(#309·#330·#335)와 연결하더라도, 영상 재고 변경안은 **부모가 확인하기 전에는 재료 '있음'으로 쓰지 않는 것**으로 하겠습니다. 지금은 CLI의 `--apply`가 부모 확인을 대신합니다. 이 점을 문서에 적어 주시면 그래프를 연결할 때 같은 기준을 쓰겠습니다.
> - 반출 정확도는 측정하지 않았다고 적어 두셨으니, 발표 자료에서도 "개발 영상 9개, 반입만"으로 범위를 밝히는 데 동의합니다.
>
> 실제 Gemini 호출과 영상 9개 결과는 다시 돌려 보지 않았고, 테스트와 코드만 확인했습니다. 얼굴을 가려서 보내는 `mask` 옵션 채택은 팀 결정으로 남겨 두겠습니다.

<a id="review-338"></a>
## #338 docs: 12/9 팀 결정과 제출 범위를 원잇 기획서에 반영

### CHANGES_REQUESTED · 2026-12-14T02:08:31Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/338#pullrequestreview-6323812259) · 커밋 `40d7efb`

> 지훈님, 제출용 39쪽 PDF `40d7efbb` 확인했습니다. 8·11쪽의 선택적 재고 활용, 23쪽의 오늘 급식 카드, 37쪽의 A6 시연 범위와 A8·A9 승인 경계, 38·39쪽의 사진 재고·B5 격리 결과는 팀 결정과 맞습니다.
>
> 제출 전 35쪽 하단의 “R3 후보 구분 PR #392는 리뷰 중이다”를 갱신해 주세요. #392는 `9336831`로 develop에 병합됐습니다. 다음처럼 쓰면 서버 구현과 베타 활성화 조건이 정확합니다.
>
> > A4·A7 후보의 가족 확인 여부(`family_confirmed`)는 서버에 반영됐다(#392). R4 화면 표시와 격리 A1~A9 검증을 통과한 뒤 검수 메뉴 스위치를 켠다.
>
> 이 수정으로 12/14 제출 시연 범위가 달라지지는 않습니다.

### APPROVED · 2026-12-16T02:12:03Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/338#pullrequestreview-6363703346) · 커밋 `7f77703`

> @ChoiJiHun39 지훈님, `7f77703`에서 요청드린 35쪽 문구가 반영된 것을 확인했습니다. 이전에 리뷰한 `40d7efb`와 글자를 비교했고, 13·20쪽의 #399 결정과 39쪽의 #387 상태도 확인했습니다. 승인합니다.
>
> 20쪽에 #399가 "병합 전"으로 남아 있는데 12/14 17:42에 병합됐습니다. 병합을 막을 내용은 아니니 다음 개정 때 고쳐 주세요.

<a id="review-349"></a>
## #349 feat: 등록 재고와 저녁 레시피·반찬 흐름 연결

### COMMENTED · 2026-12-10T08:49:39Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/349#pullrequestreview-6276527812) · 커밋 `dcaa568`

> 현진님, `33daa4b` 통합 확인했습니다. 감독 순서는 같은 선택지일 때만 적용되고, `main_only`는 AI 정렬 밖의 부모 선택으로 유지되며, 장보기안은 에이전트와 화면이 같은 값을 씁니다. #349 단독 2,641 passed, #356과 합쳐 2,663 passed입니다. #356과 `state.md` 한 줄만 충돌하니, 나중에 머지하는 쪽에서 #356의 A3 줄과 #349의 "반찬 선택과 A7 조율" 줄을 모두 남기면 됩니다. R2 범위는 승인합니다.

<a id="review-357"></a>
## #357 feat: 떡국 등 주식 메인 분류와 주재료 계산 보완 (#339 근거 보완)

### APPROVED · 2026-12-10T08:49:38Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/357#pullrequestreview-6276527459) · 커밋 `89cb82d`

> 홍주님, R2 서현입니다. S5에서 주식형 국물 메인일 때 국 자리를 비우는 동작 확인했습니다. 기획의 자리 구성과 맞고 A3·A7 경로에는 영향이 없습니다. 브랜치에서 메뉴 테스트 1,176개 통과했고, 규칙을 빼면 새 반찬 테스트가 실패하는 것도 확인했습니다. 사소한 점: 정규식은 "만두국"도 잡는데 문서에는 "만둣국"만 있습니다. 승인합니다.

### COMMENTED · 2026-12-10T09:09:43Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/357#pullrequestreview-6276810414) · 커밋 `e94770f`

> @nahongju1 홍주님, 기존 R2 승인 이후 추가된 주재료 계산 변경까지 `e94770f` 기준으로 재검토했습니다. S5에서 떡국 같은 주식형 국물 메인을 담으면 국 자리가 채워져 별도 국 후보가 나오지 않는 동작을 확인했습니다. 조리용 액체 제외와 같은 종류 단백질 합산은 메뉴 역할 판정에 적용되고, 추가 테스트는 분류된 카탈로그에 목록에 없는 액체 이름이 들어오는 경우를 잡습니다. 메뉴 테스트 1,182개가 통과했고 R2 기준 추가 수정 요청은 없습니다.
>
> 감귤콩샐러드를 메인으로 표시하는 것처럼 새 주재료 기준으로 역할이 바뀐 항목은 R5 기획 확인을 부탁드립니다.

<a id="review-362"></a>
## #362 [R6] 저녁 베타 준비: 서비스 동의 검사와 배포 사전 점검

### APPROVED · 2026-12-11T00:24:04Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/362#pullrequestreview-6290755528) · 커밋 `db89a9f`

> R2 서현입니다. 요청하신 **그래프 A 동의 보류 시점**과 **기존 요청 재시도 동작**을 봤습니다. 오늘 `develop`(`9488bf2`)을 이 브랜치에 합쳐도 충돌이 없었고, 합친 코드로 `tests/graphs`·`tests/jobs`·`tests/worker`·`tests/api`·`test_menu_context.py` 1,115개가 모두 통과했습니다. **승인합니다.**
>
> ## 보류 시점 (확인)
> - 동의는 네 곳에서 확인합니다: 새 작업 생성(API), 새 응답 수락(API, `dinner_plan`만), Worker 실행 직전, 최종 승인 저장.
> - 그래프 노드 안에서도 A1 `build_menu_context`가 프로필·이력을 읽기 전에 가구 행을 잠그고 확인합니다. 철회 뒤에는 알레르기·아이 정보를 읽지 않습니다.
> - 어느 지점에서 걸려도 결과는 `done/held`, `reason: service_consent_required`입니다. 그래프 A의 기존 보류 결과(`{status: held, reason}`)와 모양이 같아서, 화면과 이력이 따로 분기하지 않아도 됩니다.
> - 최종 저장은 동의 변경과 같은 가구 행을 잠근 뒤 확인합니다. 그래서 철회가 먼저 반영되면 계획·장보기·B 작업이 만들어지지 않습니다. A8 재검사 → A9 부모 승인 순서는 그대로입니다.
>
> ## 재시도 (확인)
> - **시작:** 동의 확인이 `prepare_new_job` 안에 있어서, 새 작업을 만들 때만 확인합니다. 같은 키·입력의 재시도는 철회 뒤에도 이미 받은 `job_id`를 돌려줍니다.
> - **응답:** `claim_request_key`에서 저장된 응답이 있으면 동의 확인 전에 그대로 돌려줍니다. 처음 받는 응답만 동의를 확인합니다. 동의가 없어 예외가 나면 같은 트랜잭션이 되돌려지므로, 다시 동의한 뒤 같은 키로 보내면 정상 처리됩니다.
>
> ## 확인 필요 (막지 않음)
> 1. **이미 대기 중인 저녁 작업:** 철회 시점에 A4·A5·A9에서 기다리던 작업은 응답이 403으로 막히고, 기한이 지나면 `expired`가 됩니다. 화면에는 기한까지 '응답 대기'로 남습니다. 철회할 때 대기 작업을 바로 `held`로 닫을지, 지금처럼 기한 만료에 맡길지 정해 주세요. 지금 방식도 계획을 만들지 않으므로 안전합니다.
> 2. **실행 기록:** Worker가 동의 때문에 보류하면 `agent_messages`에 줄이 남지 않습니다(그래프 밖에서 끝나기 때문). 리허설 타임라인에서는 작업 결과의 `reason`으로 보이니 지금은 충분합니다.
> 3. **이미 만든 B 작업:** 승인 뒤 철회하면 이미 만든 식후 기록(B) 작업은 그대로 진행됩니다. 이 PR 범위(그래프 A) 밖이지만, 철회 뒤 B를 어떻게 할지는 따로 정해야 합니다.

<a id="review-370"></a>
## #370 feat: 냉장고 사진 1장으로 재료 제안 → 부모가 고른 재료만 재고 등록, 추천 재고 반영 스위치 (#329)

### APPROVED · 2026-12-11T00:19:15Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/370#pullrequestreview-6290707355) · 커밋 `ac0a489`

> R2 서현입니다. 요청하신 R2 부분(새 그래프 `stock_scan`과 등록, `propose_candidates`의 `stock=` 전달)을 `ac0a489` 기준으로 봤습니다. **승인합니다.** 제 #367은 같은 변경이라 닫았습니다.
>
> ## 확인한 것
> - **로컬 테스트:** `develop` `9488bf2`(#359·#361·#365 병합본)를 이 브랜치에 합쳐도 충돌이 없었습니다. 합친 코드로 `tests/graphs`·`tests/worker`·`tests/jobs` 794개가 모두 통과했습니다.
> - **그래프 등록:**
>   - `GRAPH_BUILDERS`, `GraphName`, API `JobGraph`, dispatch 두 곳(자동 재발행, 즉시 발행 `queued`), Tools 팩토리에 모두 `stock_scan`이 들어가 있습니다.
>   - Worker가 그래프 이름으로 실행하는 경로(`tasks.py` → `build_graph`)에서 빠진 곳은 없습니다.
>   - `result_status` 컬럼은 `VARCHAR(32)`라 `ok`·`retake`·`unavailable`을 저장할 수 있습니다.
> - **스캔 그래프:**
>   - 대기 지점이 없는 1단계 그래프이고, 순서는 품질·얼굴·동의 → Vision → JSON 검증 → 이름 매핑으로 CLAUDE.md 사진 순서와 같습니다.
>   - 사진이 거절되면 Vision을 부르지 않습니다.
>   - `InvalidVisionResponse`를 `VisionUnavailable`보다 먼저 잡는 순서가 맞습니다.
>   - 결과에 수량·신선도가 없고, 작업이 재고를 바꾸지 않는 것도 테스트로 확인돼 있습니다.
> - **추천 연결:**
>   - 스위치가 꺼져 있거나 재고가 비면 `rank_menus` 호출 인자가 지금과 같습니다.
>   - 켜져 있어도 `rank_menus`는 1회 호출이고 후보 순서만 바뀝니다.
>   - Worker 메서드가 DB 오류를 `None`으로 돌려 저녁 작업을 막지 않습니다.
>
> ## 제안 (막지 않음, 정렬 기능을 켜는 제출 이후에 해도 됩니다)
> 1. **재고 조회 예외 방어:** `propose_candidates`가 `load_stock()`을 그대로 부릅니다. Worker 메서드가 잡지 않는 예외(예: `read_stock` 결과 형식 오류)가 나면 저녁 작업 전체가 실패합니다. 재고는 순서 힌트라서, 그래프에서도 `try/except`로 `None`(지금 순서)으로 돌리는 편이 안전합니다.
> 2. **출처 조건:** `load_ranking_stock`에 `origin == "parent"` 조건이 없습니다. 지금은 출처가 `parent`뿐이라 문제없습니다. 다만 #329 계약대로 나중에 `vision` 관측이 들어오면 부모 확인 없이 정렬에 쓰이게 되므로, 조건을 미리 넣어 두면 좋겠습니다.
> 3. **실행 기록:** `ranking_stock_count`는 상태에만 남고 `agent_messages`에는 남지 않습니다. 지훈님이 요청하신 제출 이후 검증("부모가 확인한 보유 재료가 실제 순서에 반영되는지")을 타임라인에서 보려면, 재고를 넘겼을 때 `code/stock` 한 줄(넘긴 줄 수)을 A3 앞에 남기면 편합니다. #367에 같은 구현이 있었습니다.
> 4. **화면 표시 (R4와 함께):** 순서가 바뀐 이유가 메뉴 선택 화면에 보이지 않습니다. R3가 이미 계산한 `stock_ready`를 재고를 넘겼을 때만 `options`에 더하면 "필요 재료 확인됨"을 보여 줄 수 있습니다. 재료 목록은 내보내지 않습니다.
> 5. **A3 계획 AI와 함께 켤 때:** 계획 AI는 재고를 모르므로, 둘 다 켜면 AI가 재고 반영 순서를 다시 바꿀 수 있습니다. 제출 시연은 A3를 끄니 지금은 영향이 없고, 정렬 검증 때 R2가 계획 입력에 `stock_ready`를 넘기는 후속으로 맞추겠습니다.
>
> ## R2 범위 밖 (참고)
> - 스캔 원본 사진의 삭제 시점은 PR에 적어 주신 대로 확인이 필요합니다.
> - R1 리뷰(판정 경계, 평가용 근거)는 R1 의견대로 맞추시면 될 것 같습니다.

<a id="review-373"></a>
## #373 feat: 내 가족 단골 메뉴 설정과 저장 오류 안내 (#110)

### COMMENTED · 2026-12-14T02:12:00Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/373#pullrequestreview-6323832326) · 커밋 `1802fca`

> 동현님, R2에서 `1802fcad`의 첫 설정 → 단골 저장·건너뛰기 → 홈 경로와 API 호출을 확인했습니다. 제출 이후 격리 확인 때 저장 중 뒤로가기도 한 번 봐 주세요. `_save()`가 응답을 기다리는 동안 ‘건너뛰기’는 잠기지만 상단 뒤로가기와 시스템 뒤로가기는 열려 있습니다. 부모가 먼저 화면을 닫으면 저장은 진행되고, 화면 전환 중 응답이 돌아와 아직 `mounted`이면 성공 처리의 `pop(true)`가 직전 화면까지 닫을 수 있습니다. 저장 중에는 뒤로가기를 함께 막거나 성공 시 현재 라우트인지 확인해 주세요. 지연된 저장 응답으로 화면이 한 번만 닫히는 위젯 테스트가 있으면 좋겠습니다.
>
> 별도로 `_fetch()`는 검색 중 두 번째 검색어를 제출하면 바로 반환합니다. 검색창에는 새 검색어가 남고 결과는 첫 검색어로 표시될 수 있으니 마지막으로 제출한 검색어와 결과가 일치하는지도 확인 부탁드립니다. 이번 리뷰는 코드 기준이며 격리 앱은 실행하지 않았습니다.

### APPROVED · 2026-12-20T12:22:35Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/373#pullrequestreview-6430138254) · 커밋 `3b20945`

> @swhy4322 동현님, R2 박서현입니다. `3b20945` 기준으로 다시 확인했고 승인합니다.
>
> - develop 최신(`7ebd2bc`)과 충돌 없이 병합되고, 그 사이 develop에서 바뀐 파일 가운데 이 PR의 파일과 겹치는 것은 없습니다.
> - 앱 호출이 develop의 단골 API와 맞는 것을 확인했습니다. `expected_version`, 20개 제한, 409 `VERSION_CONFLICT`, 422 `FAVORITE_MENU_UNAVAILABLE`, `/menus`의 `favorites_first`·`favorite_only`입니다.
> - 이전 리뷰 내용도 반영된 것을 확인했습니다. 저장 중 뒤로가기 막기, 현재 화면일 때만 닫기, 예전 검색 결과 버리기, 422 뒤 다른 부모의 저장을 덮어쓰지 않기(`c6f9340`)입니다.
> - 진입점은 합의대로 내 가족뿐입니다. `OnboardingForm`의 단골 연결은 지금 호출하는 곳이 없어 동작에는 영향이 없습니다.
>
> 발표 뒤에 정리하면 좋을 것 두 가지입니다.
> 1. 422가 나면 어느 메뉴가 문제인지 표시되지 않아, 그대로 다시 저장하면 같은 422가 반복될 수 있습니다.
> 2. 저장된 단골이 나중에 가족 조건에서 빠지면 칩 이름이 '메뉴 정보 확인 중'으로 계속 보입니다. "지금 가족 조건으로는 추천되지 않아요"처럼 안내하면 좋겠습니다.
>
> 발표 빌드는 #496(main)으로 확정됐으니, 현진님 말씀대로 develop에는 병합해도 발표 앱에는 영향이 없습니다.

<a id="review-375"></a>
## #375 feat: 저녁 추천에 데이터 검수 메인 메뉴를 쓰는 스위치, 기본값 끔 (PM 12/11)

### CHANGES_REQUESTED · 2026-12-11T02:42:07Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/375#pullrequestreview-6292009887) · 커밋 `dce2618`

> @HJin-00 현진님, **[P1] 새 추천 후보를 A7·A8·A9에서도 같은 자격 기준으로 검사해 주세요.**
>
> `rank_menus()`는 플래그를 켜면 데이터 검수를 완료한 메인 메뉴를 후보로 내지만, [`_current_combo()`](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/dce2618e12f7c717e31eab500bb4a6ae120694e1/backend/app/planning/menu_tools.py#L557-L575)는 여전히 최신 `verified` 버전만 받습니다. 새 후보를 화면에서 선택해도 A8 재검사와 A9 최종 재검사에서는 `menu_unavailable`로 막힙니다. 같은 검사 때문에 A7의 원래 메뉴 장보기안과 ‘처음 목록으로’ 복원도 막힙니다.
>
> `dce2618`의 실제 카탈로그에서 스위치를 켜고 재현했습니다. `F0028` 새우 두부 계란찜, `F0039` 청국장 두부 검은깨 냉스프, `F0040` 호박 고구마 스프가 추천됐지만, 3개 모두 `recheck_plan()`에서 `menu_unavailable`, `recheck_candidates()`에서 `version_changed`가 나왔습니다. A7도 세 메뉴 모두 원래 메뉴를 사용할 수 없다고 판정했습니다.
>
> 추천과 재검사에서 **같은 메뉴 자격 판정**을 재사용해 주세요. 최신 버전 검사와 알레르기·성분표·급식 겹침 검사는 유지하고, 스위치를 끄면 기존 `verified` 기준으로 돌아가야 합니다. 회귀 테스트에는 스위치를 켜고 데이터 검수 메인을 추천한 뒤 A7 장보기 또는 대안 선택, A8 확인, A9 승인까지 이어지는 사례와 ‘처음 목록으로’ 복원을 포함해 주세요.

### APPROVED · 2026-12-11T05:22:54Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/375#pullrequestreview-6293441158) · 커밋 `a251b7e`

> @HJin-00 현진님, `a251b7e`에서 기존 R2 변경 요청(P1)이 해결돼 승인합니다.
>
> 실제 카탈로그로 이전에 막힌 F0028·F0039·F0040을 다시 확인했습니다. 세 메뉴 모두 ‘처음 목록으로’에서 유지됐고, 재료 하나를 없다고 응답한 경우 A7 장보기안이 생성됐습니다. A8에서는 `menu_unavailable`이 사라지고 성분표 확인 항목이 남았습니다. A9 승인 경로를 포함한 관련 백엔드 테스트 131개가 통과했습니다. 스위치를 끈 상태는 기존 `verified` 기준을 유지합니다.
>
> 실제 격리 앱에서 새 카탈로그로 A1~A9를 연결하는 검증은 배포 후에 진행하면 됩니다. 이번 실제 카탈로그 재현에서 성분표가 미확인인 대체 메뉴는 A7에 나오지 않았습니다.

<a id="review-379"></a>
## #379 [R6] 기기별 갱신 토큰으로 로그인 유지 (#378)

### CHANGES_REQUESTED · 2026-12-11T06:23:51Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/379#pullrequestreview-6294038867) · 커밋 `50f9fe2`

> @HJin-00 현진님, **[P2] 토큰 갱신 작업을 로그인 세대별로 분리해 주세요.**
>
> `50f9fe2`에서 기존 Flutter 갱신 테스트 12개는 통과했습니다. 계정 전환 중 새 계정도 갱신이 필요한 경우를 모의 HTTP 응답으로 추가하니 새 계정이 로그아웃됐습니다.
>
> - 이전 계정 요청의 갱신 응답을 대기시킨 뒤 로그아웃하고 새 계정으로 로그인합니다.
> - 새 계정의 요청도 `401`을 받으면, [현재 `_refreshAccess()`](https://github.com/lgaxschool-main-project-team1/fridge-planner/blob/50f9fe2e2369097daf9b8aa23e3fad0724e03bfd/frontend/lib/app/session.dart#L239-L250)가 새 계정의 갱신을 시작하지 않고 이전 계정의 `_refreshing`을 기다립니다.
> - 이전 갱신 결과가 로그인 세대 변경으로 `null`이 되면 새 계정 요청까지 갱신 실패로 처리됩니다. 테스트에서 갱신 호출은 이전 계정의 1회뿐이었고 새 계정의 로그인이 풀렸습니다.
>
> 같은 로그인 세대의 요청끼리만 진행 중인 갱신을 공유해 주세요. 이전 작업이 끝날 때는 현재 진행 중인 새 작업의 참조를 지우지 않도록 해 주세요. 회귀 테스트는 위 순서에서 **새 계정이 자기 토큰으로 별도 갱신하고, 요청이 성공하며, 로그인 상태가 유지되는지** 확인하면 됩니다.

### APPROVED · 2026-12-11T06:36:05Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/379#pullrequestreview-6294165185) · 커밋 `c7cfe46`

> @HJin-00 현진님, `c7cfe46`에서 기존 변경 요청(P2)이 해결된 것을 확인해 승인합니다.
>
> - 이전에 실패한 것과 같은 모의 계정 전환 테스트를 다시 실행했습니다. 이전 계정의 갱신 응답이 대기 중인 상태에서 새 계정 요청이 401을 받았고, 새 계정은 자기 갱신 토큰으로 별도 갱신한 뒤 요청을 성공했습니다. 이전 계정 응답을 뒤늦게 완료해도 새 계정의 로그인과 저장된 액세스·갱신 토큰이 유지됐습니다.
> - `test/refresh_token_test.dart` 13개와 별도 재현 테스트 1개가 통과했습니다. 최신 백엔드·Docker CI도 통과했습니다.

<a id="review-382"></a>
## #382 test: 홈 급식 카드 조회 실패 문구와 급식 탭 메뉴 일치 확인 (#320 V2)

### COMMENTED · 2026-12-11T05:43:05Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/382#pullrequestreview-6293626649) · 커밋 `057aa19`

> @swhy4322 동현님, R2에서 `057aa19`로 `flutter test test/home_lunch_test.dart`를 실행해 **10개 모두 통과**했습니다. 503일 때 홈이 ‘급식을 불러오지 못했어요’로 표시하고, ‘급식 정보 없음’과 ‘급식이 없는 날이에요’는 표시하지 않는 것을 확인했습니다. ‘오늘 점심’ 카드에서 급식 탭으로 들어가 같은 메뉴가 보이는 기본 경로도 통과했습니다.
>
> - **테스트 보완 제안:** 현재 메뉴 일치 시험은 아이가 한 명이라 `LunchScreen`에 `kidId` 전달이 빠져도 첫 아이가 기본 선택돼 통과할 수 있습니다. 메뉴가 다른 아이 두 명을 두고 두 번째 카드를 열어, 급식 탭에서 두 번째 아이와 그 아이 메뉴가 나오는지 확인하면 카드에서 선택한 아이가 전달되는 경로까지 잡을 수 있습니다.
> - **#320 실앱 확인 항목:** 홈의 ‘내일 점심’ 카드는 내일 급식을 조회하지만, 카드에서 급식 탭을 열 때 아이 ID만 넘기고 탭의 초기 날짜는 오늘로 설정됩니다. ‘오늘 점심’ 위젯 시험과 별도로, 저녁 확정 뒤 ‘내일 점심’을 눌렀을 때 해당 날짜로 열리는지도 #320에서 확인해 주세요. 앱 관련 기존 동작이라 이 테스트 PR의 병합을 막는 의견은 아닙니다.

### APPROVED · 2026-12-11T06:24:54Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/382#pullrequestreview-6294050981) · 커밋 `057aa19`

> @swhy4322 동현님, R2 박서현입니다. 시험 2개 확인했고 승인합니다.
>
> **확인한 것**
> - 로컬에서 PR 브랜치로 `flutter test test/home_lunch_test.dart`를 돌려 10개가 모두 통과했습니다. `flutter analyze`도 문제가 없었습니다.
> - 실패 시험에 쓴 `503 SCHOOL_MEAL_STORE_UNAVAILABLE`은 서버 `school_meals.py`가 실제로 돌려주는 코드라, 실제 상황과 같습니다.
> - 앱 `_liveLine`은 "실패", "출처 없음", "확인된 점심 없음", "급식이 없는 날" 네 경우를 서로 다른 문구로 나눕니다. 시험 1은 그중 실패 문구가 나오고 '급식 정보 없음'·'급식이 없는 날이에요'가 나오지 않는 것을 확인합니다.
> - 시험 2는 같은 서버 응답으로 홈 카드('오늘 점심 급식')와 카드를 눌러 연 급식 탭이 같은 아이·날짜·메뉴를 보이는지 확인합니다. #320에서 제가 격리 앱으로 보지 못한 부분이 이 시험으로 채워집니다.
>
> **참고 (막지 않음)**
> 1. 지금 CI는 백엔드 검사와 Docker만 돌고 Flutter 시험은 돌지 않습니다. 이 시험은 로컬에서만 지켜지니, 앱 PR에서는 지금처럼 본문에 시험 결과를 남겨 주시면 좋겠습니다.
> 2. 격리 앱에서 확인한 결과: 오늘(12/11 금)은 저녁을 이미 정해서 카드가 '내일 점심'(12/12 토)으로 나오고, "급식 정보 없음 · 확인된 점심 급식이 없어요"가 나옵니다. 급식 탭의 12/12와 같아서 정상입니다. 실기기에서 '오늘 점심'으로 비교하려면 저녁을 정하기 전 평일에 보셔야 합니다.

<a id="review-385"></a>
## #385 feat: 홈 TOP 3에 '조리 확인 전' 표시, 같은 아이 몫 문장은 식품군으로 (#375 R6·R5·R3)

### APPROVED · 2026-12-11T07:02:16Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/385#pullrequestreview-6294432968) · 커밋 `5ff962d`

> @swhy4322 동현님, `5ff962d` 기준으로 R2 승인합니다.
>
> - `cooking_confirmed: false`인 후보에만 ‘조리 확인 전’이 표시되고, 선택을 바꾸면 큰 카드의 표시도 따라 바뀝니다. 필드가 없는 기존 작업의 표시 규칙도 #375의 응답 계약과 맞습니다.
> - TOP 3에서 반복되는 공통 문구는 식품군으로 바뀌고, 현재 검수 데이터의 메뉴별 분리 안내에는 같은 문장이 없음을 확인했습니다. 승인 후 요약에 아이 몫 안내가 남는 것도 확인했습니다.
> - 홈 위젯 시험 12개와 #379 로그인 회귀 시험 14개를 함께 실행해 모두 통과했습니다.
>
> 격리 앱에서는 #375 스위치를 켠 뒤 실제 A4 후보의 칩 표시를 확인하면 됩니다.

<a id="review-387"></a>
## #387 feat: 내 가족에서 제휴 상품 표시 동의(선택)를 켜고 끈다 (#386 R2 지적)

### COMMENTED · 2026-12-11T07:24:16Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/387#pullrequestreview-6294652491) · 커밋 `c586e69`

> @swhy4322 동현님, `c586e69`에서 부모만 변경 가능, 켜기·끄기·취소, 다른 동의와 `expected_version` 유지까지 확인했습니다. 최신 `develop`과 합친 Flutter 위젯 시험 3개가 통과했습니다.
>
> 베타 앱에서 확인할 때 현진님 의견 1번도 함께 반영 부탁드립니다. 동의 PUT은 저장됐는데 곧이어 가구 새로고침만 실패한 경우, 지금은 부모에게 저장 오류처럼 보입니다. PUT 응답으로 동의 상태와 성공을 확정하고, 가구 새로고침 실패는 별도로 안내하면 부모가 방금 설정한 동의를 다시 뒤집는 일을 줄일 수 있습니다.
>
> 서버에서 동의를 켠 #328 기존 실행은 A4a 승인과 아이별 식후 카드 2개까지 통과했습니다. 이번 화면을 거친 격리 검증은 설정 켜기 → 새 저녁 작업에서 대체 상품 표시 → 설정 끄기 → 새 저녁 작업에서 미노출 순서로 확인하겠습니다.

<a id="review-390"></a>
## #390 feat: 베타 전 R6 준비 — 스캔 동의 확인, CI Flutter, 참가자 가구 삭제 명령 (#386)

### COMMENTED · 2026-12-14T02:03:37Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/390#pullrequestreview-6323784082) · 커밋 `9a071db`

_본문 없음_

- [backend/app/jobs/purge_households.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/390#discussion_r4907566520) · 2026-12-14T02:03:37Z

> R2에서 `9a071db`의 재개 경로를 확인했습니다. `resume.py`는 멤버십을 확인한 뒤 작업 행을 `FOR UPDATE`로 잠급니다. 가구 행의 공유 잠금은 그 뒤 `dinner_plan`에서만 잡습니다. 현재 MySQL 스모크가 확인하는 시점은 첫 사진을 삭제하는 도중이고, 0단계에서 실제 부모 응답과 작업 만료가 겹치는 경우는 아직 검증 대상입니다.
>
> R6에서 MySQL 연결 두 개로 같은 `waiting` 작업에 대해 아래 두 경우를 확인해 주세요.
>
> 1. 부모 응답이 먼저 커밋돼 작업이 `resuming`이면, 삭제 명령은 `active_jobs`로 중단되고 사진·체크포인트 삭제 호출은 각각 0회여야 합니다.
> 2. 0단계 만료가 먼저 커밋되고 작업 행이 남아 있는 시점에 새 요청 키로 부모 응답을 보내면, `409 DEADLINE_PASSED`가 반환되고 재개 작업이 발행되지 않아야 합니다.
>
> 두 결과를 이 스레드에 남겨 주시면 재개 경로 기준으로 다시 확인하겠습니다.

### COMMENTED · 2026-12-14T02:41:49Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/390#pullrequestreview-6324030883) · 커밋 `da3bdfc`

_본문 없음_

- [backend/app/jobs/purge_households.py](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/390#discussion_r4907770008) · 2026-12-14T02:41:49Z

> `da3bdfc` 확인했습니다. 두 경우 모두 실제 `resume_job_once`로 재현하고 삭제 호출 0회, 작업 상태 유지, 결과 기록 수까지 확인해 요청한 범위를 덮습니다.
>
> 동시 교착(1213)은 재개 경로에 재시도가 없어 부모가 일반 오류를 받을 수 있습니다(재시도는 `meal_records.py`·`school_meals.py`에만 있음). 삭제가 베타 종료 후 1회 실행이라 막지 않습니다. `docs/06_배포설계.md` 삭제 절차에 "참가자 응답이 끝난 뒤 실행" 한 줄만 부탁드립니다.
>
> Docker 스모크 CI 통과를 확인하고 승인하겠습니다.

### APPROVED · 2026-12-14T02:43:23Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/390#pullrequestreview-6324040414) · 커밋 `da3bdfc`

> R2 승인합니다. `da3bdfc` 기준으로 Docker 스모크 CI에서 `household purge smoke ok`까지 확인했습니다(부모 응답과 삭제가 겹치는 두 경우 포함). 삭제 절차의 '참가자 응답이 끝난 뒤 실행' 메모는 후속으로 부탁드립니다.

<a id="review-400"></a>
## #400 [R6] 부모 제품 표시 확인으로 저녁 승인하는 설계 초안 (#386)

### COMMENTED · 2026-12-15T05:43:11Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/400#pullrequestreview-6345171630) · 커밋 `a8197ac`

> @HJin-00 현진님, 6절 '확인 필요' 첫 번째(결정 2-1과 2절 4행)를 R2가 그래프 A 코드에서 확인했습니다. 기준은 `develop` `4014247`입니다.
>
> **결론: 지금 설계대로면 '확인 못 했어요'는 대안 없이 바로 보류로 끝납니다.**
>
> | A8 답 | 설계의 값 | 지금 그래프 A 동작 |
> | --- | --- | --- |
> | 표시에 없어요 | `label_checked_ok` | A8 재검사 → 통과하면 A9 |
> | 들어 있어요 | `exclude` | 제외 목록에 넣고 A8 재검사 → `allergen_hit` → **A7** (`graph_a.py` 799–801, 693–694행) |
> | 확인 못 했어요 | `unresolved` | `resolve_ingredients`가 `hold_reason = needs_confirmation`을 붙이고 **바로 `held`**. A7·A8을 거치지 않음 (803–804, 1075–1077행) |
>
> 그래서 결정 2-1의 "그 재료를 뺀 대안을 안내하고, 대안도 없으면 보류"가 되려면 분기를 바꿔야 합니다.
>
> **제안**
> 1. '확인 못 했어요'도 그 재료를 제외 목록에 넣고 A7로 보냅니다. 대안이 없으면 지금처럼 `held(no_safe_menu)`로 끝나므로 결정 2-1과 맞습니다.
> 2. 다만 `exclude`를 그대로 쓰면 기록과 화면에 '알레르기 성분이 있어 뺐다'로 남습니다. 제외 이유를 구분하는 값(예: 표시 확인 불가로 제외)을 따로 두면 좋겠습니다. 이 값은 R2가 질문 계약(`docs/contracts/state.md`)에 반영하겠습니다.
> 3. 5절에 적힌 대로 지금 A7 대체 메뉴는 0개입니다. 12/15 팀 테스트에서도 A7 대안 메뉴가 0개였습니다. 분기를 바꿔도 실제로는 장보기 안내나 보류가 대부분일 것이므로, 7절 검증표의 '확인 못 했어요' 줄은 이 결과까지 통과로 보는지 적어 두면 좋겠습니다.
>
> '확인 못 했어요'로 A7에 갔을 때 같은 재료가 장보기에 다시 나오는지는 R3 `suggest_alternatives` 안을 보지 않아 아직 확인하지 못했습니다. @nahongju1 홍주님 검토 때 같이 봐 주시면 감사하겠습니다.
>
> 이번에는 A8 답이 어디로 가는지만 그래프 A 코드에서 따라갔고, 다른 항목(프로필 버전 변경 뒤 A9 보류 등)은 보지 않았습니다.
>
> 참고로 #413(추천 메뉴 더 보기에서 확인이 필요한 재료만 표시)도 미확인 재료의 대안·보류 기준을 이 PR의 결정에 맞추기로 해서, 위 분기가 정해지면 같은 기준으로 따르겠습니다.

<a id="review-407"></a>
## #407 feat: 도전 달력에서 접시 달력 이미지 저장

### COMMENTED · 2026-12-15T03:39:43Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/407#pullrequestreview-6344002215) · 커밋 `4e20401`

> @swhy4322 동현님, 코드로 확인했습니다. 버튼 위치와 저장 중 아이·월이 바뀌었을 때 막는 처리가 잘 들어가 있습니다. 실행은 해 보지 않았고, 아래는 코드를 읽고 생긴 질문입니다.
>
> 1. **접시 사진이 다 뜨기 전에 저장하면 빈칸으로 찍힐 수 있어 보입니다.** 버튼은 달력 기록(`freshPlate`)만 받으면 켜지고, 칸 안의 접시 사진 로딩은 기다리지 않습니다. 사진이 있는 달을 열자마자 저장했을 때 이미지에 사진이 들어가는지 한 번 확인 부탁드립니다.
> 2. **달력 불러오기가 실패하면 버튼이 계속 꺼져 있습니다.** 달력 안에 오류 안내는 있지만, 버튼이 왜 안 눌리는지는 따로 알 수 없습니다. 지금 동작이 의도한 것인지 확인 부탁드립니다.
> 3. **저장된 이미지는 앱 밖에 남습니다.** 아이 이름과 접시 사진이 들어간 이미지가 사진 앱에 저장되므로, 앱에서 접시 사진을 지워도(#209) 저장된 이미지는 지워지지 않습니다. 저장 전에 안내가 필요한지는 @HJin-00 현진님 개인정보 기준과 맞춰 보면 좋겠습니다.
> 4. **참고:** 시연 모드의 달력 제목이 '\<채소\> 접시 달력'에서 '\<아이 이름\>의 접시 달력'으로 바뀝니다. PR 설명에 없어서 의도한 변경인지 확인 부탁드립니다.
>
> 1·2번은 베타 이후에 고쳐도 됩니다. 3번은 기준을 정한 뒤 반영하면 될 것 같습니다.

<a id="review-409"></a>
## #409 feat: 레시피 음성 모드 화면과 서버 Gemini 단계 음성 (#398)

### COMMENTED · 2026-12-15T05:31:32Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/409#pullrequestreview-6345038541) · 커밋 `9b0cada`

> @swhy4322 동현님, `9b0cada` 기준으로 코드를 읽고 남깁니다. 실행은 아직 하지 않았고, 12/17 실기기 점검 전에 맞춰 두면 좋을 점 위주입니다.
>
> **좋았던 점**
> - 듣기는 한 단계를 다 읽은 뒤에만 시작해서(`awaitSpeakCompletion`), 앱 목소리를 명령으로 잘못 듣는 일을 구조적으로 막았습니다.
> - 읽기·인식 모두 기기 안 음성만 씁니다(`network_required == '0'`, `createOnDeviceSpeechRecognizer`). 화면을 벗어나거나 `onPause`가 되면 인식을 멈춥니다.
>
> **12/17 전에 확인 부탁드릴 점**
>
> 1. **명령을 말할 시간이 단계를 읽은 직후 8초뿐입니다.** 지금 흐름은 '한 단계 읽기 → 8초 듣기 → 명령'의 반복이고, 8초 동안 말이 없거나(`null`) 모르는 말이면 '음성 명령을 확인하지 못했어요'를 띄우고 음성 모드가 끝납니다. 실제 요리에서는 단계를 듣고 몇 분 동안 손을 쓴 뒤 '다음'을 말하게 되는데, 그때는 이미 음성 모드가 꺼져 있어 손으로 버튼을 다시 눌러야 합니다. 12/17에는 '읽은 뒤 바로 말하기'뿐 아니라 '단계를 실제로 해 본 뒤 말하기'도 확인 항목에 넣으면 좋겠습니다. 방향(예: 조용하면 다시 듣기, 모르는 말이면 끝내지 않고 다시 듣기)은 결과를 보고 정해도 됩니다.
> 2. **말이 정확히 같을 때만 인식합니다.** 앞서 PR 댓글로 남긴 대로 '멈춰줘', '넘겨줘', '다음 거', '그만', '뒤로' 같은 말도 같은 명령으로 받으면 좋겠습니다. 특히 '멈춰줘'는 멈추려는 말인데 오류 문구가 나옵니다.
> 3. **마이크 권한이 디버그 빌드에만 있습니다.** `RECORD_AUDIO`와 인식 서비스 `queries`가 `src/debug/AndroidManifest.xml`에만 들어 있어서, 오늘 공유한 운영 APK처럼 release로 빌드하면 권한 요청이 바로 거절되고 '마이크를 허용하면…' 문구만 나올 것으로 보입니다. 12/17 확인용 빌드는 debug로 만들어야 한다고 #398에 적어 두면 좋겠습니다. 제출·베타에 넣을 때는 main manifest로 옮겨야 합니다.
> 4. **처음 쓰는 순간을 확인해 주세요.** `prepare`에서 권한 창이 닫힌 직후 바로 `listen`으로 가는데, `listen`은 `hasWindowFocus()`가 아니면 `busy`로 끝납니다. 권한 창이 닫히는 순간 포커스가 아직 돌아오지 않았다면 첫 사용에서 '음성 명령을 시작하지 못했어요'가 나올 수 있어 보입니다. 앱을 새로 설치한 상태에서 한 번 확인 부탁드립니다.
> 5. **테스트폰 조건:** 기기 안 인식은 Android 12(API 31) 이상이고, 한국어 인식 모델이 기기에 있어야 합니다. 12/17 기록표에 테스트폰 Android 버전과 '한국어 음성 사용 불가' 문구가 나왔는지도 같이 적으면 좋겠습니다.
>
> 1·2번은 12/17 결과를 보고 12/18 수정 범위로 정해도 됩니다. 3·4번은 12/17 빌드 전에 확인되면 좋겠습니다. 승인은 12/17 실기기 결과를 본 뒤 하겠습니다.

<a id="review-415"></a>
## #415 feat: 부모 제품 표시 확인으로 저녁 승인과 묶음 확인 버튼 (#400)

### COMMENTED · 2026-12-15T07:44:21Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/415#pullrequestreview-6346553111) · 커밋 `852d51c`

> 현진님, 최신 `852d51c` 기준으로 R2 경로를 확인했습니다. A8에서 화면에 제시한 프로필 버전을 응답 시 다시 확인하고, A9에서 최신 프로필로 재검사한 뒤 승인 저장 트랜잭션에서도 버전을 비교하는 변경을 봤습니다. 승인 직전에 바뀐 경우 저녁 계획 저장까지 진행하지 않는 방향이 맞습니다.
>
> 격리에서 037과 새 APK를 적용한 뒤 아래 세 가지 결과를 남겨 주세요. 현재 코드는 확인했고, 실제 앱 흐름은 확인 전입니다.
>
> 1. #419의 제품 미지정 재료에서 실제 포장을 확인한 뒤 A8 → A9 → 승인까지 이어지는지.
> 2. 표시 확인 화면을 연 상태에서 가족 알레르기를 변경하면 기존 답이 거절되고, 사용자가 최신 상태로 다시 확인할 수 있는지.
> 3. A8 응답을 끝낸 뒤 A9 승인 전에 알레르기를 변경하면 보류되고, 저녁 계획·장보기·식후 작업이 생성되지 않는지.
>
> ‘모르겠어요’가 현재 바로 보류되는 점은 #400에서 정한 해당 재료 제외 후 대안 안내와 동작이 다릅니다. 배포 범위를 정할 때 이 분기가 남아 있다는 점도 같이 확인 부탁드립니다. [#400 결정](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/400#issuecomment-7690584675)

<a id="review-420"></a>
## #420 feat: 냉장고 영상 가져오기로 재고 갱신, 재고 확인 기간 없애기, 사진 등록은 선택 (#125)

### COMMENTED · 2026-12-15T07:44:23Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/420#pullrequestreview-6346553509) · 커밋 `e16f2cf`

> 현진님, `e16f2cf` 기준 R2 확인입니다. 영상으로 들어오고 나간 재료를 제안하고 부모 확인 뒤 저장하는 흐름과 별개로, 아래 두 동작은 스위치 조합별로 확인이 필요합니다.
>
> 1. **오래된 등록 재고가 A5 재료 확인까지 생략합니다.** `ONEEAT_STOCK_NO_EXPIRY=on`은 재고 상태를 계속 `recent`로 돌려줘 추천 정렬과 A5에 함께 적용됩니다. 현재 영상은 휴대폰에서 올리고 부모가 저장하는 방식이라, 그 사이에 꺼낸 재료가 반영되지 않을 수 있습니다. #125에서 지훈님이 남긴 12/16 베타 기준은 24시간입니다. 기간 확대를 검토할 때 추천 정렬과 A5 재확인의 기준을 별도로 결정하면 좋겠습니다. [#125 베타 기준](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/125#issuecomment-7726743505)
> 2. **영상 스위치가 꺼져도 기존 사진 등록 버튼이 숨겨집니다.** 사진 등록 조건이 `showStockScan && (items.isEmpty || _pendingScanJob != null)`이라, 사진 기능만 켠 가구에 등록 재고가 하나라도 있으면 다시 찍을 수 없어요. 처음 한 번만 허용하는 동작은 영상 기능을 켠 경우에만 적용하고, 사진만 켜져 있는 모드에서는 기존 동작을 유지해 주세요. 두 모드를 위젯 테스트로 확인하면 좋겠습니다.

<a id="review-421"></a>
## #421 docs: 집밥 검색 200개 전후 비교와 김치찌개 레시피 초안 (#417)

### APPROVED · 2026-12-18T03:08:44Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/421#pullrequestreview-6404079112) · 커밋 `be2ef71`

> @ChoiJiHun39 지훈님, R2 박서현입니다. HR-001 김치찌개 초안을 원문과 교차 대조했습니다. 승인합니다.
>
> - `blob_sha`로 고정된 UniTools 원본(v2.0.0, CC BY-SA 4.0)의 `kimchi-jjigae`와 비교했습니다. 4인분, 재료 10행의 분량·단위, 영어 조리 5단계 문장이 모두 원문과 같습니다.
> - 초안 파일은 앱 코드가 읽지 않아(`home_recipe_drafts`를 불러오는 곳 없음) 병합해도 추천·검색에 나오지 않습니다. 그래서 앱 검색 확인은 홍주님 변환·등록 뒤에 하겠습니다.
>
> **의견 1개 (막지 않음):** 원문 "Spring onion"을 `대파`로 옮겼는데, 쪽파일 수도 있어 3개(`piece`)의 양이 크게 달라집니다. 변환 때 홍주님과 정하면 좋겠습니다. 홍주님이 짚은 김치 ID(새우 유무), 물·멸치 육수 선택, 아이 몫 분리 기준도 변환 단계에서 정하는 것으로 이해했습니다.

<a id="review-422"></a>
## #422 feat: 메뉴 검색이 띄어쓰기·표기 차이를 무시하고 재료 이름도 찾기 (#417)

### COMMENTED · 2026-12-15T07:43:31Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/422#pullrequestreview-6346543410) · 커밋 `bdc83b1`

> 홍주님, `bdc83b1`을 현재 `develop` 데이터에 적용한 로컬 비교에서 `소고기무국`·`쇠고기무국`은 0→1건, `계란말이`는 1→3건을 확인했습니다. `계란국`과 `김치찜`은 0건으로 유지됐습니다. 앱에서 숨기는 아이 몫 분리 대기 메뉴는 결과 수에서 제외했습니다.
>
> **검색 결과의 우선순위를 확인해 주세요.** 같은 조건에서 `애호박`을 검색하면 이름에 ‘애호박’이 들어간 첫 메뉴가 메인 15번째, 사이드 12번째였습니다. 검색어가 메뉴명에 들어간 결과를 먼저 보여 주고, 재료로만 일치한 메뉴는 그 뒤에 두면 집밥 메뉴를 찾기가 쉬워질 것 같습니다. 같은 종류의 결과 안에서는 기존 단골·이름순을 유지해도 됩니다.

<a id="review-423"></a>
## #423 fix: 추천 메뉴 더 보기 빌드의 확인 필요 제목·안내와 양념 1개 중복 이름 (#411, #401)

### COMMENTED · 2026-12-15T08:37:02Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/423#pullrequestreview-6347207713) · 커밋 `10c1aff`

> 현진님, `10c1aff` 기준으로 두 화면과 변경 테스트를 읽었습니다. ‘추천 메뉴 더 보기’ 스위치 양쪽이 같은 제목·안내를 쓰고, 양념이 한 개일 때 재료별 응답은 그대로 둔 채 묶음 줄만 숨기는 처리를 확인했습니다.
>
> 동현님이 짚으신 안내 문구에도 동의합니다. #414의 확인 필요 후보에는 가족 알레르기 ‘모름’과 미등록도 포함되므로 두 분기 모두 **“메뉴를 고르면 승인 전에 확인할 항목을 안내해 드려요”**로 맞춰 주세요. 베타용 빌드에서는 ‘모두 확인 필요’인 경우뿐 아니라 일반 추천과 확인 필요 후보가 섞인 경우에도 같은 기준으로 안내되는지 확인하면 좋겠습니다. 양념은 한 개일 때 개별 응답, 두 개 이상일 때 기존 응답을 유지한 묶음 선택까지 확인하겠습니다.

### APPROVED · 2026-12-16T02:12:07Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/423#pullrequestreview-6363703955) · 커밋 `5586c71`

> @HJin-00 현진님, `5586c71`에서 안내 문구가 두 화면에 똑같이 반영되고, 일반 추천과 확인 필요 후보가 섞인 테스트가 추가된 것을 코드로 확인했습니다. 승인합니다.
>
> 화면은 아직 직접 보지 못해, 베타 확정 APK에서 제목·안내 문구와 양념 1개 표시를 확인하겠습니다. 병합되면 #427의 `check_view_test.dart`와 충돌하니 동현님께도 알려 주세요.

<a id="review-424"></a>
## #424 fix: 알레르기 '없음'으로 확정한 가족에게는 성분표 확인을 묻지 않기

### COMMENTED · 2026-12-15T08:39:15Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/424#pullrequestreview-6347237503) · 커밋 `10cd33c`

> 홍주님, `10cd33c`의 성분 확인 규칙을 C001로 로컬 대조했습니다. 가족 알레르기가 확인된 ‘없음’이고 제외 재료도 없는 경우에만 `label_unconfirmed`가 사라졌습니다. 땅콩 알레르기 등록, 제외 재료 등록, ‘모름’, 미등록 조건에서는 기존 확인이 남는 결과를 확인했습니다. 운영 앱이나 격리 앱은 이번에 실행하지 않았습니다.
>
> - 현재 diff처럼 **‘모름’과 미등록은 계속 확인·보류**하는 기준에 동의합니다. ‘모름’을 ‘없음’으로 통과시키는 제안은 유지 중인 부모 확인 원칙과 달라 별도 결정과 검증이 필요한 범위로 봅니다.
> - #425는 ‘알레르기 없음’ 가족에게도 간장 성분표를 묻는 기존 동작을 기대하는 테스트가 있어 #424와 함께 들어가면 기대값이 어긋납니다. #424가 반영되면 그 테스트의 가족 조건을 관련 없는 알레르기 등록(예: 땅콩)으로 옮기고, **양념 묶음으로 답해도 A8 확인이 남는 것**을 고정하겠습니다. ‘없음’ 가족의 간장 확인 생략, ‘모름’ 보류, 대두 알레르기 후보 제외는 각각 구분해 보겠습니다.
> - #415와 함께 격리에서 볼 때는 두 가구를 쓰면 좋겠습니다. ‘없음’ 가구는 성분표 화면 없이 부모 승인으로 가는지, 확인 대상이 있는 가구는 실제 포장 표시를 확인한 뒤 승인되는지 확인합니다. [관련 #419](https://github.com/lgaxschool-main-project-team1/fridge-planner/issues/419)

### COMMENTED · 2026-12-15T09:13:25Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/424#pullrequestreview-6347732358) · 커밋 `fa79198`

> 홍주님, 최신 `fa79198` 기준으로 다시 봤습니다. 베타를 막던 알레르기 '없음' 가족 문제는 `10cd33c`로 풀리는 것을 앞 리뷰에서 확인했고, 그 부분은 그대로 동의합니다. 다만 `fa79198`('모름'을 '없음'과 같이 처리)은 **이 PR에서 빼서 별도 PR로 진행**하시길 요청드립니다.
>
> **1. 결정 근거가 아직 분명하지 않습니다**
> - 지훈님의 "제안대로 진행해 주세요"(17:23 KST)는 홍주님과 동현님이 "'모름' 처리까지 포함인가요?"라고 묻기(17:40 KST) **전** 댓글입니다. 그 질문에 대한 지훈님 답은 아직 없습니다.
> - 그리고 이 변경은 팀 안전 원칙을 바꿉니다. '모름'과 성분 미확인은 승인 전에 부모 확인을 받는다는 원칙이고, 근거는 기획서 21·22쪽입니다. 기획서가 최우선 기준이라, `CLAUDE.md`와 `02_도메인규칙.md` 문구만 바꿔서는 기준이 바뀌지 않는다고 봅니다.
>
> **2. 성분표 확인만이 아니라 알레르기 '모름' 확인도 함께 사라집니다 (코드 기준)**
> - `fa79198`에서 `profiles.py`는 '모름' 구성원도 `known_ids`에 넣습니다. 그래서 가족 `allergy_status`가 `known`이 됩니다.
> - `rules.py`의 알레르기 '모름' 확인(`allergy_unknown`, 153행)과 가족 알레르기 상태 확인(178행)은 `allergy_status == "unknown"`일 때만 붙습니다.
> - 따라서 '모름' 아이가 있는 가족에게 대두·달걀·우유처럼 알레르기 유발 재료가 든 메뉴도 **부모 확인 없이 승인까지 갑니다.** 지금은 A8에서 "이 재료에 대두가 들어 있어요"를 확인받습니다.
> - "대조할 기준이 없어 확인이 안전을 더하지 못한다"는 설명은 성분표 확인에는 맞습니다. 하지만 이 확인은 "아이에게 처음 먹일 수 있는 알레르기 재료가 있다"는 것을 승인 전에 부모에게 알리는 역할이라, 그 설명이 그대로 적용되지 않는다고 봅니다.
> - 이 부분은 코드를 읽고 추론한 것이고, '모름' 구성원이 있는 가족으로 실행해 보지는 않았습니다.
>
> **3. 제안**
> - **이 PR(베타 배포 대상):** `10cd33c`·`693da19`만 남깁니다. 알레르기 '없음' 가족은 성분표 없이 승인되고, '모름'·미등록 가족은 지금처럼 확인합니다.
> - **별도 PR:** '모름' 처리는 지훈님 명시 결정 → 기획서 반영 → 위 2번의 알레르기 유발 재료 안내를 남길지까지 정한 뒤 진행합니다.
> - '모름' 가족도 416개 모두 확인 필요라는 점(#419와 같은 막힘)은 맞습니다. 다만 #415가 들어가면 '모름' 가족은 '표시 확인했어요'가 없어 여전히 막힐 수 있습니다. 베타에서 이 가족을 어떻게 안내할지도 지훈님 결정에 함께 넣으면 좋겠습니다.
>
> @ChoiJiHun39 지훈님, 17:23 KST 동의가 '모름'을 '없음'으로 처리하는 것까지 포함하는지 이 PR에서 확인 부탁드립니다.
>
> **4. '모름' 선택지 자체를 어떻게 할지 (팀 논의 요청)**
> 앱을 보면서 "처음 알레르기를 고를 때 있음/없음만 있으면 되지 않나, '모름'이 있으면 복잡하다"는 이야기가 여러 번 나왔습니다. 확인해 보니 '모름'을 바로 없애기는 어렵습니다.
> - 민감정보(알레르기) 동의 전 기본값이 '모름'이고, 동의를 철회해도 '모름'으로 바뀝니다(`allergy_editor.dart` 79행, #214). 선택지에서 빼도 데이터에는 '모름' 상태가 남습니다.
> - '모름은 없음이 아니다'는 기획서 21·22쪽 원칙이고, 평가 지표 '알레르기·미확인 승인 0건'과도 연결됩니다.
>
> 그래서 없애기보다 부모 부담을 줄이는 방향을 함께 정했으면 합니다.
>
> | 선택지 | 내용 |
> | --- | --- |
> | (가) | '있어요/없어요'를 크게 보여 주고, '아직 몰라요'는 작은 보조 선택지로 둡니다. 데이터의 '모름'은 유지합니다 |
> | (나) | '모름'이 있어도 재료마다 막지 않고, 승인 화면에서 "아직 안 먹어 본 알레르기 재료(예: 대두)가 있어요"를 한 번만 확인받습니다 |
> | (다) | 지금처럼 '모름'이면 확인합니다(현재 원칙) |
>
> 내일 베타는 현재 원칙 (다)로 두고, 바꾸는 것은 베타 결과를 보고 정하면 좋겠습니다. 결정은 지훈님께 부탁드립니다. (나)는 기획서 원칙과 맞는지도 함께 봐 주세요.

<a id="review-427"></a>
## #427 fix: 재료 확인을 있어요/없어요 두 버튼으로 바꾸고 '모름'·'이 재료 없이' 선택지 제거

### COMMENTED · 2026-12-16T02:01:15Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/427#pullrequestreview-6363609595) · 커밋 `a181c78`

> @swhy4322 동현님, `a181c78` 기준으로 앱 변경과 그래프 A 코드를 읽었습니다. 앱에서 직접 눌러 보지는 않았습니다. 성분 확인(A8)이 아니라 **재료 확인(A6) 화면**에 대한 의견입니다.
>
> **질문 주신 세 가지**
> 1. **그래프 A:** 흐름은 끊기지 않습니다. `route_after_fridge`는 `present: false`가 하나만 있어도 A7로 보냅니다.
> 2. **테스트·시연:** 서버 테스트는 `without`을 서버에 직접 보내므로 이 PR의 영향을 받지 않습니다. 문서에서는 `docs/05_평가기준.md` 124행의 경계 사례에 '이 재료 없이 선택'이 있습니다.
> 3. **문서:** 방향이 정해지면 `state.md`와 기획서는 "서버는 받지만 앱에서는 고르지 않음"으로 고치는 것이 맞다고 봅니다. `state.md`는 제가 맡겠습니다.
>
> **병합 전에 고쳐 주세요**
> - `frontend/lib/data/job_backend.dart` 145~146행의 사진 확인 실패 안내에 `모르면 "이 재료 없이"를 고를 수 있어요`가 남아 있습니다. 버튼이 없어지므로 함께 지워 주세요.
>
> **결정이 필요한 점**
> - '없어요'와 '이 재료 없이'는 결과가 다릅니다. '없어요'는 없는 재료로 기록되고 장보기에 들어갈 수 있습니다. '이 재료 없이'는 없다고 기록하지 않고 장보기에서도 뺍니다(`state.md` 205행).
> - 두 버튼만 남으면 잘 모르는 부모도 '없어요'를 고르게 되어, 집에 있는 재료를 사라고 안내할 수 있습니다. '모름'을 누르면 나오던 확인 위치 안내도 함께 없어집니다.
> - 제 제안은 큰 버튼은 '있어요/없어요' 두 개로 두고, '잘 모르겠어요'를 아래 작은 선택지로 남기는 것입니다. 누르면 지금처럼 위치 안내와 '이 재료 없이 추천받기'를 보여 줍니다. #428의 알레르기 입력과 같은 방식입니다.
>
> @ChoiJiHun39 지훈님, 기획서 그래프 A에 있는 선택지라 확인 부탁드립니다. (1) 작은 선택지로 남기기, (2) 이 PR대로 없애기 중 정해 주세요. 저는 (1)을 제안합니다.
>
> 오늘(12/16) 베타 빌드에는 넣지 않고, 결정 후 병합하면 좋겠습니다.

### APPROVED · 2026-12-17T08:14:41Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/427#pullrequestreview-6387450753) · 커밋 `f610c87`

> `f610c87` 확인했습니다. 장보기 처리와 앱 테스트 374건이 정상이라 이번 배포에 포함하는 것에 동의합니다. 화면은 새 APK에서 확인하겠습니다.

<a id="review-429"></a>
## #429 release: 12/16 베타 성분 확인과 메뉴·재고 개선

### APPROVED · 2026-12-17T01:16:16Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/429#pullrequestreview-6383370638) · 커밋 `ed989e7`

> R2 박서현입니다. 최종 커밋 `ed989e7`을 확인하고 승인합니다.
>
> - 병합 차단 2건 해결: 제외 재료 누락(#436, 추천 대상 472개 메뉴에서 누락 0건), 영상 모델 기본값(#434)
> - 백엔드 2,919개 통과(2개 건너뜀), 앱 307개 통과, `flutter analyze` 문제 없음, CI 모두 통과
> - 참가 부모 세 가구 모두 만 18세 이상 확인 완료
>
> **`main` 병합은 이 커밋으로 만든 새 APK의 서명·카카오 복귀·영상 동의 화면 확인이 끝난 뒤에 부탁드립니다.** 기존 앱은 새 서버의 성분 확인 응답을 처리하지 못하므로 함께 교체해야 합니다. 이 커밋 뒤에 `develop`에 다른 PR이 들어가면 다시 확인하겠습니다.
>
> 운영 서버 동작과 실제 Gemini 영상 판독은 확인하지 않았습니다. 배포 후 알레르기 세 경로는 #419에, 재고 추천은 #125에 결과를 남기겠습니다.

<a id="review-430"></a>
## #430 fix: 운영 Worker Gemini 키 읽기 전용 마운트

### APPROVED · 2026-12-16T05:50:59Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/430#pullrequestreview-6365585555) · 커밋 `35d9ba8`

> @HJin-00 현진님, `35d9ba8` 확인했습니다. 영상 기본값이 꺼짐이고, 동의 버전이 없으면 API와 Worker에서 모두 막혀 병합에는 이견 없습니다. 승인합니다.
>
> **영상을 켜기 전에** 두 가지 보완 부탁드립니다.
> 1. Gemini 요청에 영상과 함께 등록 재고의 재료 이름이 들어갑니다. 동의 화면에도 적어 주세요.
> 2. `read_videos`에서 한 영상이 예상 밖 오류로 끝나면 나머지 원본은 삭제를 시도하지 않습니다. 2개로 시험하니 1개만 삭제를 시도했습니다.

<a id="review-431"></a>
## #431 fix: 아직 사지 않은 재료는 제품 표시 확인으로 승인하지 못하게 차단 (#429)

### APPROVED · 2026-12-16T05:50:57Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/431#pullrequestreview-6365585335) · 커밋 `bc3e8df`

> @HJin-00 현진님, `bc3e8df` 확인했습니다. 승인합니다.
>
> - 장보기 대상 재료는 화면, 응답 검사, 적용 단계에서 모두 '표시 확인했어요'가 막힙니다. 수정을 빼면 새 테스트 2개가 실패하는 것도 확인했습니다.
> - 최신 develop에 #430과 함께 합쳐 백엔드 2,892개와 앱 테스트가 통과했습니다. 실제 앱 화면은 새 APK에서 보겠습니다.
> - #426과는 `dinner_flow_screen.dart`, `resolve_view_test.dart`가 충돌해, 말씀하신 대로 이 PR을 먼저 병합하는 순서가 좋겠습니다.
>
> 베타 이후 제안: A7에서 '장보기'를 고르기 전에도 표시 확인이 필요한 재료면 보류될 수 있다고 알려 주면 좋겠습니다.

<a id="review-434"></a>
## #434 fix: 영상 모델 설정이 비어 있으면 기본 모델을 쓰도록 수정 (#429)

### APPROVED · 2026-12-17T00:44:59Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/434#pullrequestreview-6383072589) · 커밋 `0679cf4`

> R2 박서현입니다. `0679cf4`를 확인했습니다. 영상 모델 설정이 비어 있거나 공백이면 기본 모델을 쓰고, 지정한 값은 그대로 씁니다. `develop` `890d17e`에 #426과 함께 합친 상태로 백엔드 2,900개 통과(2개 건너뜀)했습니다. 실제 Gemini 호출은 확인하지 않았으니 배포 후 시험용 영상으로 확인 부탁드립니다.

<a id="review-436"></a>
## #436 fix: 재료 표기가 달라도 가족이 등록한 제외 재료를 추천에서 차단 (#429)

### APPROVED · 2026-12-17T01:05:47Z

[원본 리뷰](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/436#pullrequestreview-6383275457) · 커밋 `9e7dc6b`

> R2 박서현입니다. `9e7dc6b`를 최신 `develop`(`e10ed1f`)에 합쳐 확인했습니다. #429에 적은 메뉴가 모두 제외되고, 추천 대상 472개 메뉴에서 화면 이름으로 등록했을 때 누락은 0건입니다. 사과와 사과주스처럼 다른 재료는 함께 묶이지 않습니다. 백엔드 2,919개 통과(2개 건너뜀)했습니다. 앱 화면에서는 확인하지 않았습니다.
>
> 초안 상태를 해제하고 Docker 검사까지 통과하면 병합해도 좋습니다. '파프리카'로 등록했을 때 '빨강 파프리카'도 제외할지는 전부터 있던 동작이라 베타 이후에 정하면 됩니다.
