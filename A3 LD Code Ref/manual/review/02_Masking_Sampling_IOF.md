# Masking·Sampling·IOF: 검사점 제외와 실제 이동을 구별하기

수동 MOTION의 [보조축 0 설정](../architecture/12-17-aux-zero.md)은 기판 위 검사점, 마스킹 판정, Review Offset 초기화와 별개입니다. [Monitor의 MELSEC 현재값](../architecture/12-17-monitor.md)은 장치 맵의 수신값입니다.

> 최신 원본 기준: **2026-12-18 · master Ver12.17.0 · `543678f2c0c5632cfffefca3a42214eb50f93a8c`**. 아래 수동 소스 추적과 자동 구문 설명을 구분합니다.

## 12.16.0 · Zero Defence에서 첫 Beam 탈락 후 확인하는 범위

Masking·체스 제외를 거친 뒤 Beam 1이 탈락하면 남은 분기빔의 노광 시작과 종료가 정속 구간 안에 들어올 수 있는지 먼저 확인합니다. 단일 빔이면 후속 후보가 없습니다. 스테이지 정보가 부족하면 가능성을 열어 두며, 통과 후보도 실제 좌표와 나머지 조건을 개별 검사합니다. Fine 표본 행을 고르는 기준과 구분해야 합니다.

[첫 빔과 후속 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L4657-L4695) · [후보 선별](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L100-L135) · [주행 거리와 노광 거리](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L211-L241) · [측정·저장·가공 흐름도](12-16-review.md)

## 12.11.1 변경 이력 · 계산과 표시 모집단

Masking/Sampling/Fine 보간기 자체는 이번 diff 밖입니다. 새 직접검사 분류는 편집/선택 대상을 정하며 계산 helper 전체의 새 실측 필터와 동일하지 않습니다. [Native 방식·DESIGN 단위](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L34-L83) [출처 분류](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L397-L430) [표시와 쓰기 분리](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1289-L1324)

---


> **이전 2026-12-08 확인 기록 · 문서12.08.0:** master `c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9` · 프로그램 Ver12.7.0 · 비교 `1ae1e0ec14397888be6f3d084c575f7c210c34af` 한 Commit. 12/08 도입 절과 당시 시험 기록은 연혁이며, 맨 위 12.16.0 절이 이번 변경을 설명합니다. 현재 Git에는 Config/Data가 추적되지 않습니다. CSV/JSON 설명은 코드의 외부파일 계약이며 실제 운영 파일 존재·복구·실기 정상 동작의 증거가 아닙니다. 당시 순수 수치 회귀20건은 이번에 재실행하지 않았으며 새 PASS에 합산하지 않습니다. 본 담당의 이번 설비 정식 빌드·장비 실행은0입니다.

## 12/08 도입 · 현재 유지 계약: MASKING 없는 행을 선택하고 부족하면 준비를 막습니다

![Fine 행 선택과 후속 분기](diagrams/review-02.svg)

| 단계 | 실제 조건 | 해석 범위 |
|---|---|---|
| 행 구성 | lazy plan은 Cell의 논리 행, Y는 양끝점 평균. materialized AUTO는 ShotNo/PixelCountX로 원래 행 번호 유지 | 회전 후 global Y 기반 정렬이며 이동 경로 우회가 아님 |
| 깨끗한 행 | MASKING으로 시작하는 ExclusionReason이 한 점도 없고 executable점이 최소1개 | CHESS 일부 제외와 MASKING 행 전체 회피는 다름 |
| 줄 수 |1..7 clamp. 여러 줄은 앞·뒤 clean행과 중간 목표 근처의 서로 다른 clean행 | 간격 최적화나 모든 물리 row 간격 보장은 아님 |
| 부족 | 할당점 있는 Cell의 clean행이 요청보다 적으면 전체 빈계획+ValidationMessage | 적은 개수로 조용히 검사하지 않음. 할당점 없는 Cell은 skip |
| 실제 대상 | 선택 row의 점 가운데 Use·Head·제외 조건을 소비자에서 다시 필터 | 선택 row 수와 촬영점 수는 다름 |
| ZeroLine 후속 | IsZeroLineFollowUp이면 BuildUnshiftedFine | 일반 Fine의 mask-free 선택을 강제로 적용하지 않음 |

근거: [선택·부족·행 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L343-L443), [종전 후속 선택](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L269-L281), [표시·실제 대상 필터](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L390-L418), [AUTO 후속 분기·최종 대상](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L252-L285)

검증 실패는 Sample preview와 화면 안내, START 전과 확인 후 재검증, 기존 수동 Fine 준비, AUTO 계획의 예외로 전파됩니다. 안내가 보이는 것과 실제 Stage/카메라 시험 통과는 다릅니다. [검증 메시지 계약](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L88-L96), [시작 전 거부](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L25-L35), [확인 후 재검증](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L231-L244), [수동 Fine의 빈 상태](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6502-L6517), [화면 안내](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1431-L1446)

```mermaid
flowchart LR
 P[Cell 논리행·global Y] --> E[MASKING 없음 + executable점]
 E --> N{요청 줄 수 확보}
 N -->|부족| X[빈 계획·검증 메시지]
 N -->|가능| S[첫·중간·끝 clean행]
 S --> F[Use·Head·제외점 재필터]
 F --> I[정해진 순서 IOF/측정]
 Z[ZeroLine 후속 flag] --> O[기존 unshifted 선택]
```

후속 시험은 첫·중간·끝 MASKING, 한 점만 MASKING인 행, CHESS 일부/전체, 할당 Head 없음,1/3/5/7줄 부족, lazy/materialized 동일 계획,0/45/90도 회전, 확인창 사이 Recipe 변경입니다. 이번 실행 수치20건은 보간기/기하만이며 Sampling·WPF·실제 IOF는 정적 추적 범위입니다.


> **이전 2026-12-04 확인 기록:** master `1ae1e0ec14397888be6f3d084c575f7c210c34af` · 원본 UI Version `2026.12.3.0` · 비교 `20f78e62955134bfb69f97bca39bf93ccfaaa30f`. 표시 캐시와 실제 적용 읽기는 [04장](04_ReviewOffset_적용과_롤백.md), Sample 표시 범위는 [08장](08_ManualInspection_최종보정_연결.md)을 따릅니다. 이전 날짜의 설명은 검토 연혁으로 보존합니다.

![오프라인 흐름 그림](diagrams/review-02.svg)


원본: `kjuws10-rgb/A3Drilling` · `master` · `20f78e62955134bfb69f97bca39bf93ccfaaa30f`

이전 정적 검토 기록: **11.19.0 / 2026-11-20**, 비교 기준 11.17.0(`96e22cd027c84bf302b23f2949b98985d7f301bb`). 11.18/11.19 두 Commit의 변경과 이전부터 남아 있는 경계를 함께 확인했습니다. 아래 변경 항목과 기존 잔건을 구분합니다. 파일·함수·호출 경계의 정적 확인이며 장비 실행 시험 결과가 아닙니다.

이 장의 **코드 확인**은 해당 Commit의 실제 함수 본문을 정적으로 추적한 사실입니다. **해설**은 그 구조를 이해하기 위한 설명이며, **검증 과제**는 앞으로 실행할 시험입니다. 실장비의 부호·광학 상태·통신 타이밍·정밀도가 검증되었다는 뜻은 아닙니다. 예시 숫자는 설명용 가상값입니다.

## 1. 서로 다른 세 가지 문제

**Masking 판정**은 어느 설계 Shot이 사용 금지 영역과 겹치는지 정하는 문제입니다. **Sampling**은 사용 가능한 Shot 중 어느 줄·점을 검사할지 고르는 문제입니다. **IOF 준비**는 선택된 순서의 위치를 Stage에 넘겨 Trigger 동작을 준비하는 문제입니다. 세 기능의 입력과 출력이 다르므로 “Masking 반영됨”이라는 한 문장만으로 실제 경로가 마스크를 물리적으로 지나지 않는다고 판단하면 안 됩니다. [CShotCoordinatePlanBuilder.cs:919–982](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L919-L982) [CReviewRulePlanBuilder.cs:343–443](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L343-L443) [CStageReviewSequences.cs:752–812](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L752-L812)

```mermaid
flowchart TD
 D[설계 Shot과 DOE footprint] --> M[Masking과 CHESS 평가]
 M --> U[검사 사용 가능 Shot]
 U --> S[Cell별 검사 줄 Sampling]
 S --> O[순서 고정 Trigger buffer]
 O --> B[Stage IOF 위치 배열]
 B --> H[요청과 완료 handshake]
 H --> V[Vision count와 결과 검증]
```

## 2. Masking이 참조하는 기준 좌표

`CRecipeShotMaskingPlan.Build`는 모델별 Pixel 크기, ProcessPitch, 분기 수, Masking hole, edge 조건을 준비합니다. 코드 상수는 모델 최대 5종, hole 최대 3개입니다. 그룹 피치와 Beam 피치는 `groupPitch = pixelSize × ProcessPitch`, `beamPitch = groupPitch / splitBeamCount`로 계산합니다. 이 수치는 실제 광학 측정 피치가 아니라 Recipe에서 구성한 footprint입니다. [CShotCoordinatePlanBuilder.cs:854–916](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L854-L916)

`EvaluateShot`의 핵심은 **설계 좌표 기준 불변성**입니다. Recipe/Default/FirstBeam/Align/Review/Shift의 보정값이나 Head flip을 바꿨다고 동일 Shot의 Masking 결과가 달라지면 안 된다는 주석이 있습니다. local 중심은 `GroupColumn × GroupPitch`, `GroupRow × GroupPitch`입니다. 각 Beam을 작은 사각 footprint로 만들고 hole과의 교차 또는 edge 이탈을 검사합니다. [CShotCoordinatePlanBuilder.cs:919–982](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L919-L982)

| 입력 | 실제 사용 목적 | 혼동하면 안 되는 것 |
|---|---|---|
| `SPLITED_BEAM_COUNT` | 가로·세로 Beam 격자 루프 수 | 전체 Beam 총 개수와 혼동 금지. 4라면 루프는 4×4. |
| `MODELn_MASKING_HOLE_NUMBER` 및 위치·크기 | hole 사각형 목록 | 카메라가 실시간 검출한 결함 맵이 아니다. |
| edge offset | 유효 가공 가장자리 범위 | Stage travel soft limit가 아니다. |
| `CHESS` / `CHESS_TYPE` | 그룹 row/column의 주기적인 사용 여부 | Masking hole과는 별도 제외 이유다. |
| `BeamNumbers` | 마스크와 겹친 Beam 번호 목록 | 이번 Review에서 고른 Beam11 하나만의 결과가 아니다. |

필드의 계산 근거는 모델 구성과 Beam 루프, CHESS 판정입니다. [CShotCoordinatePlanBuilder.cs:879–916](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L879-L916) [CShotCoordinatePlanBuilder.cs:953–1019](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L953-L1019)

## 3. 한 Beam이라도 겹치면 Shot 사용은 어떻게 되는가

`ST_RECIPE_SHOT_MASKING_RESULT.IsMasked`는 `BeamNumbers.Count > 0`이고, `ShouldSkipLaser`는 `IsMasked || IsChessSkipped`입니다. AUTO Review 계획은 이 값이 참인 Shot을 사용하지 않습니다. 따라서 현재 이 경로의 Review 제외 기준은 “검사 Beam11의 중심만 hole 밖이면 허용”이 아니라 **Shot footprint 평가 결과 전체**입니다. [CShotCoordinatePlanBuilder.cs:833–851](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L833-L851) [CAutoFineReviewCoordinator.cs:230–285](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L230-L285)

**검토 포인트:** HIAA/Round라는 현장 용어 자체가 임의 원형 path solver를 뜻하지 않습니다. 현재 검토한 evaluator는 모델 hole 사각형과 edge 구성을 이용합니다. 현장에 필요한 곡선 경계가 해당 Recipe 표현으로 충분한지, 실제 Masking 도형이 어떤 키로 전달되는지는 별도 설계 확인이 필요합니다. 원·곡선 장애물을 정확히 따라 피해가는 알고리즘이 구현되었다고 확대 설명하지 않습니다. [CShotCoordinatePlanBuilder.cs:1000–1046](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1000-L1046)

잘못된 hole 크기나 유한하지 않은 값은 `BuildModel`에서 건너뛰는 분기가 있습니다. 데이터 오입력으로 의도한 마스크가 사라지는 상황을 잡으려면 UI 또는 Recipe 검증에서 별도 오류 표시가 필요한지 검토해야 합니다. “무시됨”은 “안전하게 전부 차단됨”과 다릅니다. [CShotCoordinatePlanBuilder.cs:1000–1019](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1000-L1019)

## 4. FINE 줄 선택의 실제 단위

`BuildFineFromCellSource`를 설명했던 이전 기록은 현재 BuildFine/EnumerateFineCells 경로로 대체합니다. 일반 Fine은 행 전체의 MASKING 없음과 유효 실행점 존재를 확인하고, 요청1..7개의 서로 다른 깨끗한 행을 고릅니다. 부족한 Cell에 Head 할당점이 있으면 빈 계획과 ValidationMessage를 반환합니다. 실제 실행점은 소비자가 Use/Head/제외 조건으로 다시 거릅니다. 이는 점 선택의 정책이며 임의 곡선을 따라 이동 경로를 우회하는 기능은 아닙니다. [현재 선택 원문](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L343-L443).

## 5. IOF에 보내는 위치는 Vision의 1001 식별자와 다르다

`CStageReviewSequences.PrepareIof`의 입력은 **순서가 있는 `ST_STAGE_IOF_POINT` 목록**입니다. 빈 배열, 비유한 X/Y, 일반 IOF 500점 초과를 거부합니다. zero-line은 점 수가 2 또는 4여야 합니다. Review X 전용 motion owner가 IOF buffer를 쓰는 것도 금지합니다. [CStageReviewSequences.cs:752–770](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L752-L770)

| 준비 단계 | 코드가 하는 일 | 왜 필요한가 |
|---|---|---|
| 사전 상태 확인 | 이전 Start/ACK가 0인지, Stage가 정지인지 확인 | 직전 요청 완료 비트가 남은 상태를 새 요청의 응답으로 오인하지 않기 위해. |
| 설정·개수 기록 | 일반/zero-line 설정과 별도 count key 기록 | 같은 배열을 다른 의미로 읽지 않게 한다. |
| 배열 구성 | 일반은 `points.Select(p => p.X)`, zero-line은 `p.Y` | **zero-line을 `[Y…][X…]`로 묶는 옛 방식이 아니다.** |
| Route 검증 | `IOF_POS_ARRAY_1`의 Double 타입과 용량 확인 | WORD 정수 배열로 잘못 쓰거나 용량을 넘지 않게 한다. |
| readback | 기록 값과 읽은 값의 오차가 `0.000051`보다 크면 실패 | 쓰기 함수 호출 성공과 실제 데이터 확인을 구분한다. |
| Start 요청 | 동결한 계획을 소유 상태로 보관하고 요청·완료 wait | 그 시도의 순서와 데이터가 끝까지 같은지 보장한다. |

표의 논리 이름과 검증 수치는 소스의 현재 구현 기준입니다. 실제 현장 주소는 해당 버전의 MELSEC map과 장비 사양을 같이 확인해야 합니다. 소스 주석에는 요청 `W8238`, 완료 `WC13C`, ACK `W823A`가 나오지만 주소 고정 사실을 모든 설비에 일반화하지 않습니다. [CStageReviewSequences.cs:763–812](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L763-L812)

## 6. 재시도 때 배열과 결과를 맞추는 방법

Fine flying은 시도마다 새 `triggerBuffer`를 만듭니다. 해당 배열로 IOF를 준비하고, 같은 순서로 `FLYING_READY`를 전송한 뒤 끝점으로 이동합니다. `FLYING_MOVE_DONE`의 count mismatch가 발생하면 허용된 조건에서 순서를 뒤집어 재시도합니다. 이때 실패 시도의 `1003`을 요청하지 않는 분기가 있습니다. [CReviewManager.cs:2900–2951](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L2900-L2951)

수신 결과 개수는 그 시도의 frozen buffer 개수와 일치해야 합니다. 측정 결과를 현재 화면 정렬이나 Recipe 전체 목록에 순서대로 붙이면 재시도 후 다른 Shot에 오차를 넣을 수 있습니다. 저장 전에는 coordinator가 식별자 집합을 다시 검증합니다. [CReviewManager.cs:2954–2985](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L2954-L2985) [CAutoFineReviewCoordinator.cs:173–200](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L173-L200)

## 7. 원하는 개선사항을 검증 가능한 요구로 바꾸기

| 요구 | 현재 확인한 근거 | 추가로 확인할 기준 |
|---|---|---|
| Masking 영역에서는 Trigger 미발생 | 사용 점 제외·IOF buffer 경로 존재 | 실제 최종 buffer에 제외 Shot이 없는지 확인. |
| Stage 경로 자체도 Masking 구간 회피 | 점 선택과 직선 이동만으로는 입증 불가 | 시작점~끝점 선분·전환 구간·Trigger window를 함께 기록. |
| 첫/중앙/마지막 줄이 막히면 유효 줄 대체 | row 선택과 Use 필터를 조합해 확인해야 함 | 줄별 예정/선택/제외 점 수와 대체 이유를 표시. |
| 모든 대상이 마스크인 Cell | 빈 line 또는 전체 검사점 부족 가능 | 조용히 성공하지 않고 명확한 불가 사유를 내야 함. |
| Trigger count 누락 | 1002 NCK 분기 있음 | 허용 재시도 횟수와 전체 보정 미적용을 확인. |

## 8. 권장 시험표 — 아직 실행하지 않은 검증 과제

1. 단일 Shot의 첫 Beam footprint만 hole에 걸리게 만든 가상 Recipe로 `BeamNumbers`, `ShouldSkipLaser`, 최종 `Use`를 순서대로 확인합니다. Beam11이 멀쩡해도 Shot 제외가 되는 현재 정책을 확인하는 시험입니다.
2. 보정값을 크게 바꾸되 설계 패턴은 유지합니다. Masking 결과는 같아야 하고 Scanner 최종 좌표만 바뀌어야 합니다.
3. 첫 줄 전체를 가리고 중앙·끝줄은 남긴 뒤 요청 줄 수와 실제 선택 줄 수, 검사점 수를 기록합니다. 요구한 세 줄이 유지되지 않는다면 자동 대체 정책을 별도로 정의합니다.
4. 500점과 501점, zero-line 2/4/3점, readback 오차 경계값을 시험합니다. 실장비 없이 mock route로 먼저 검증할 수 있습니다.
5. 정방향 첫 시도 count mismatch 후 역방향 재시도를 만들고, 각 ShotKey가 정확히 자기 결과를 받는지 확인합니다.
6. Stage의 실제 이동 경로를 검증할 때는 Trigger off만 보고 통과시키지 말고 encoder 경로와 유효 Trigger 위치를 함께 비교합니다.

마지막 6번은 물리 동작 평가가 필요한 항목이며, 이 문서에서 안전성이나 현장 통과를 판정하지 않았습니다.

## 9. 새 ONE LINE과 기존 FINE Sampling의 경계

ONE LINE은 사용자가 Shot 하나를 골라 **Glass 설계 Y가 같은 실행 가능한 줄**을 선택하는 기능입니다. FINE은 Cell별로 여러 row를 샘플링하고 같은 열의 보정값을 계산하기 위한 기능입니다. 화면에서 둘 다 줄처럼 보여도 선택 기준과 결과 소비자가 다릅니다. CreateIofLines의 줄 허용차는 0.001 mm이며 줄의 시작 기준 Y와 비교해 묶습니다. 인접 두 점만의 차이가 작은지를 계속 이어 붙이는 방식으로 해석하면 안 됩니다. [CReviewManager.cs:28–34](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L28-L34) [CReviewManager.cs:215–250](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L215-L250) [CReviewManager.cs:2256–2274](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L2256-L2274)

| 확인할 상황 | ONE LINE의 코드 경계 | 검증할 관찰값 |
|---|---|---|
| 기준 Shot이 Masking/CHESS 제외 | Use/Head와 화면 제외 사유 검사를 통과해야 선택 | 선택 거부·키 집합 비어 있음 |
| 줄 중간이 Masking | 남아 있는 Use 점으로 줄 구성 | 제외 Shot이 결과와 trigger 개수에 들어가지 않음 |
| 같은 Y에 Cell 2개 | Cell별 필터가 없어 같은 Glass 줄에 함께 포함 가능 | Cell별 count 합과 전체 line count |
| Mask 영역 위를 Stage가 지나감 | 검사점 제외와 이동선분은 다른 문제 | 실제 시작/끝·가감속·Trigger window를 별도 검증 |
| ONE LINE을 FINE 결과로 취급 | ResultType=ONE_LINE, DIRECT_LINE으로 동일Shot OK만 누적 | FINE 보간과 구분하고 ONE_LINE 직접 적용을 확인 |

설계 Masking 판정 함수는 유지되지만 현재 Fine row 선택은 위12/08 절의 mask-free 조건·부족 거부로 바뀌었습니다. 수동 ONE LINE의 기존 IOF 줄 묶음 재사용은 11.13.0에도 있던 기능이며 이번에도 유지합니다. 따라서 “Masking 형상을 피해 Stage 경로까지 자동 우회”하는 기능으로 확대하지 않습니다. 가려진 행을 피할 깨끗한 행이 부족하면 요청 개수를 줄이는 대신 준비를 거부합니다. [CMenuReview.cs:1431–1465](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuReview.cs#L1431-L1465) [CMenuCorrection.ReviewData.Offset.cs:288–297](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L288-L297)

## 10. 11.17 검토 연혁과12/08의 행 선택 정정

11.17에서는 표시 변경을 검토했습니다. 이번12/08은 RulePlanBuilder의 Fine 선택이 실제로 바뀌었으며 Stage/Shot 마스크 수식과 IOF 물리 경로는 별도입니다. ShotMap의 빨간 X는 제외 상태를 더 명확하게 그리는 **표시 변경**입니다. 물리 경로 우회 완료를 뜻하지 않습니다. [CReviewShotMapControl.cs:262–302](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CReviewShotMapControl.cs#L262-L302)

이전에는 기하학 행을 먼저 고른 뒤 제외점을 제거했습니다. 현재 일반 Fine은 행 안에 MASKING이 한 점이라도 있으면 다른 깨끗한 행을 선택하며, 그 행이 요청 수보다 적으면 검증 실패로 중단합니다. CHESS 제외점이 일부 있더라도 실행점이 남은 행은 후보가 될 수 있습니다. 행 선택과 실제 촬영점 수를 함께 확인합니다. [현재 선택 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L353-L378).

| 조건 | 확인 결과 | 해석 |
|---|---|---|
| 첫 row 전부 Masking | 실제 선택 row·트리거수 | 다른 깨끗한 행 선택 또는 부족 검증 실패 |
| 같은 열 첫 점만 제외 | 남은 anchor Y범위 | Fine 유효 양 끝 밖은 끝값 고정 |
| 마스크 중간 긴 구간 | IOF 선분·가감속·count | 점 제외와 물리 회피 각각 확인 |
| 같은 Y의 두 Cell | ONE LINE 최종 키 | Glass line과 Cell 경계 구분 |
| DOE OFF Head | footprint·검사 Beam | Default 전용 flag는 일반 마스크를 바꾸지 않음 |

위 시험은 후속 과제이며 실제 측정·운영 CSV 레코드를 문서에 복제하지 않습니다.

## 13. ONE LINE 보정 추가와 여전히 남는 Masking 경계

이전021은 ONE LINE을 `DIRECT_LINE`으로 구분했습니다. 현행20f는 SELECT/ONE_SHOT/ONE_LINE을 `DIRECT_SELECT`로 묶어 같은 Shot의 OK 오차만 직접 누적합니다. 전체 Cell이나 주변 라인으로 자동 보간하는 동작이 아닙니다. 이 ResultData Offset 적용 분기에는 BEAM_INSPECTION이 없으므로 해당 파일 형식을 여기서 직접 보정하는 것은 지원하지 않습니다. 새 Manual Inspection의 별도 측정/보정 흐름과는 구분합니다. [CMenuCorrection.ReviewData.Offset.cs:288–297](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L288-L297) [CMenuCorrection.ReviewData.Offset.cs:523–539](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L523-L539) [CMenuCorrection.ReviewData.cs:93–101](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L93-L101)

Fine의 줄 선정은 이번12/08에서 바뀌었습니다. 마스크 없는 행을 확보하는 조건은 일반 Fine에 적용하고 ZeroLine 후속은 명시 flag로 기존 선택을 사용합니다. 마스크 evaluator/물리 IOF 우회와는 별도이며 실제 촬영점 수·동일Y·회전 조건을 따로 검증합니다. [일반/후속 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L4-L18).

Stage·Vision 통신 파일의 이번 변경은 주로 보호 주석입니다. 점의 Trigger를 빼는 것과 물리 이동 선분이 HIAA/Round 영역을 우회하는 것은 별개이며, 원본 코드에 우회 경로가 새로 생긴 것으로 설명하지 않습니다. 취소·Count 불일치·Trigger 누락·역방향 재시도는 실제 Peer와의 연동 시험이 남습니다. [CReviewManager.cs:2022–2044](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L2022-L2044) [CStageReviewSequences.cs:752–776](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L752-L776)
