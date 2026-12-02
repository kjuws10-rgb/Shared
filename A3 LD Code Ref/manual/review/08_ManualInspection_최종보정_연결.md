# Manual Inspection: 최종 Review Offset의 생산·저장·공유

## 현행 화면 진입점 확인: Sample 화면과 Controller 코어를 구분

**20f 상위 메뉴의 실제 INSPECTION(index2)은 `CManualInspectionSampleView`입니다.** SIMPLE(index0), BEAM INSPECTION(index1)의 `CReviewView`와도 구별합니다. `CManualInspectionController`/`CManualInspectionWorkspace`의 API가 소스에 있다는 사실만으로 이 상위 메뉴의 모든 버튼이 그 API를 호출한다고 설명하면 안 됩니다. 별도 `CManualInspectionView`의 풍부한 Controller 경로는 아래에서 **별도 코어/API**로 표기합니다. [CCorrectionView.xaml:254–264](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CCorrectionView.xaml#L254-L264)

현재 Sample 화면의 실제 저장 흐름은 다음과 같습니다.

```mermaid
flowchart LR
 S[검사 결과와 계산 방식 선택] --> D[보정 편차 계산]
 D --> M[갱신 또는 누적 미리보기 선택]
 M --> R[갱신 F=Δ / 누적 F=B+Δ]
 R --> C[적용 확인창]
 C --> W[Correction 공통 저장]
 W --> N[새 Review Offset CSV와 이력]
```

- **갱신(Replace)**: 기존 B를 사용하지 않고 계산 Δ를 F로 저장합니다.
- **누적(Accumulate)**: INITIALIZED가 아닌 최신 B를 DESIGN µm로 변환하여 Δ를 더합니다. B가 없거나 Init이면0에서 시작합니다.
- 계산만 하면 적용 mode 미리보기가 비워집니다. 사용자가 갱신/누적 미리보기를 고르기 전에는 적용 버튼이 활성화되지 않습니다. 따라서 특정 모드가 자동 기본값이라고 단정하지 않습니다.
- 적용 확인창 후 `SaveSampleOffsetApplyPreviewAsync` → `SaveSampleOffsetFromResultAsync` → Correction의 `SaveNewFromSourceIfUnchanged` 공통 writer를 호출합니다. 이 활성 경로는 source 파일 기준 중복 확인/사용자 재적용 확인 정책을 사용하며, 별도 Controller의 raw-token ledger가 모두 적용되는 것으로 단정하지 않습니다.

[CManualInspectionSampleView.OffsetPreview.cs:43–50](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L43-L50) [CManualInspectionSampleView.OffsetPreview.cs:108–164](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L108-L164) [CMenuReview.SampleOffsetApply.cs:20–83](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L83) [CMenuCorrection.cs:2486–2527](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2486-L2527)

현행 Sample의 OFFSET INIT는 **모델 전체** 저장행과 현재 Plan Shot을 합쳐0+INITIALIZED 새 파일을 만듭니다. Controller 코어의 선택 Cell/Head Init와 다릅니다. Sample 원복도 기존 Offset 이력 경로에 연결되므로 코어의 최대10회 Undo/Redo가 상위 메뉴에서 제공된다고 설명하지 않습니다. [CMenuCorrection.SampleOffsetHistory.cs:8–43](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs#L8-L43) [CMenuReview.SampleOffsetApply.cs:86–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L86-L91)


> 원본 `https://github.com/kjuws10-rgb/A3Drilling.git` · 브랜치 `master` · Commit `20f78e62955134bfb69f97bca39bf93ccfaaa30f` · 비교 `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4` · 2026-12-02 정적 소스 검토

![최종 Review Offset 연결](diagrams/review-08.svg)

이 장은 자동 추출 멤버 목록과 달리 실제 소스의 호출·변환·저장 경계를 사람이 따라간 설명입니다. 설비·벤더 DLL·AeroScript를 실행하지 않았습니다. 측정/운영 CSV·로컬 세션의 실제 값은 공개 자료에 복제하지 않습니다.

## 1. 사용자가 보는 값 두 가지

**측정편차 Δ**는 현재 관찰한 오차이고 **최종 Review 보정 B**는 이미 Recipe에 저장된 누적값입니다. 둘은 서로 다른 물리량입니다. 현행 Sample의 누적 모드와 별도 Controller 코어에서는 `F=B+Δ`, 현행 Sample의 갱신 모드에서는 `F=Δ`이며 다음 작업의 B는 저장된 F입니다. Δ는 저장했다고 저절로0이 되지 않습니다. 잔차가 줄었는지는 재가공 후 다시 측정해야 알 수 있습니다. [CManualInspectionWorkspace.cs:490–506](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L490-L506) [CManualInspectionController.cs:1215–1247](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1215-L1247)

| 예시 | 기존 B | 현재 Δ | 새 F |
|---|---:|---:|---:|
| 직접 측정 |10µm|2µm|12µm|
| 대표점 편차2µm를 다른 점에 복사 |-5µm|2µm|-3µm|
| Init |임의의 기존값|측정값 비움|0µm + INITIALIZED|

표는 X축 가상 수치입니다. 위 표의 대표 복사는 별도 Controller 코어의 측정편차 복사 사례이며 상위 Sample 화면 전체 동작을 뜻하지 않습니다. 이 코어 경로는 대표의 최종값12µm를 모든 대상에 덮어쓰는 동작이 아닙니다. 별도 Controller가 사용하는 측정편차 복사 경로는 편차2µm를 복사하여 **각 대상의 B에 더하는** 정책입니다. 코어에 남은 다른 일반 API(`PreviewReferenceCopy`/`BuildDirectCandidate`)는 absolute final을 다루기도 하므로 실제 UI 호출 경로를 반드시 함께 읽습니다. [CManualInspectionWorkspace.cs:769–803](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L769-L803) [CManualInspectionWorkspace.cs:847–852](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L847-L852)

## 2. 공통 저장 장소와 별도 Backend의 시작 경로

별도 CManualInspectionBackend 코어는 선택 Recipe를 읽고 Run·effective mode를 먼저 고정합니다. 최신 Review Offset CSV를 읽어 parameters에 주입한 뒤 좌표를 생성합니다. 따라서 Manual Inspection 자체에서 아직 측정하지 않았다는 이유로 저장된 보정행을 없는 것으로 취급하지 않습니다. 다만 저장된 F만 있고 raw Δ가 없으면 측정편차를0으로 발명하지 않습니다. [CManualInspectionBackend.cs:210–235](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L210-L235) [CManualInspectionWorkspace.cs:748–757](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L748-L757)

실제 활성 경로는 `Config/RECIPE/<RecipeId>_reviewoffset/`의 파일명상 가장 최신 `*_reviewoffset.csv`입니다. `final_r1` 같은 고정명 별도 파일이 필수는 아닙니다. 저장 파일에는 Cell/Shot별 F,SPACE,MEASUREMENT_STATE,초기화시각이 있습니다. [CReviewOffsetFile.cs:93–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L93-L117) [CReviewOffsetFile.cs:952–1011](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L952-L1011)

## 3. 별도 Controller 코어/API의 측정·대표복사·일괄보정

```mermaid
flowchart TD
 L[Recipe 최신 CSV의 B 로드] --> M[현재 위치/선택점 측정]
 M --> X[Vision mm → DESIGN µm 잔차]
 X --> D[측정편차·OK/NG 작업판]
 D --> C[대표 편차/판정 복사 가능]
 C --> K[현재 Cell 또는 선택 Cell 일괄보정]
 D --> K
 K --> V[OK·raw 계보·수치·공유Shot·Field 검증]
 V --> F[각 대상 F=B+Δ]
 F --> W[새 최종 CSV + 적용이력]
 W --> R[실제 저장값으로 Revision 확정]
 R --> U[2D·공유 Parameter·Monitor·다음 Script 준비]
```

- 단일 Cell 화면은 현재 Cell 전체 범위, 전체 Cell 보기는 명시적으로 선택한 Cell들만 대상입니다. 범위가 비어 있으면 전체 모델로 확장하지 않고 실패합니다. [CManualInspectionController.cs:1215–1247](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1215-L1247)
- NG·미측정·Masking·출처/장치 mode 불일치·이미 소비된 raw·한계초과점은 preview에서 제외합니다. 상태만 OK로 바꾸어 유효한 수치를 만들어내지는 않습니다. [CManualInspectionWorkspace.cs:397–438](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L397-L438)
- 저장키는 Cell/Shot이므로 같은 Shot의 여러 Beam이 다른 F를 요구하면 거부합니다. 하나의 Beam 보정이 그 Shot의 다른 표시 Beam에도 영향을 주므로 Field는 관련 Beam까지 검사합니다. [CManualInspectionWorkspace.cs:1063–1082](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1063-L1082)
- 수동 OK/편차 입력과 대표복사는 원측정·출처와 별도로 기록합니다. 이 경로가 실촬영 raw와 같다는 주장은 하지 않습니다. [CManualInspectionWorkspace.cs:818–842](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L818-L842)

## 4. 단위·좌표 변환을 한 번씩만

1. Vision 원측정 mm → Vision Flip → Stage 잔차 mm.
2. Stage 잔차 Y를 주행방향 `d=±1`로 나누어 DESIGN으로 환산.
3. Manual UI는1000배하여 DESIGN µm로 표시/계산.
4. 파일 저장은1000으로 나누어 DESIGN mm, 소수6자리.
5. Scanner Plan에서 SPACE에 따라 Head 축 변환하고 REVIEW_OFFSET_SCALE을 가공 기여분에만 적용.

[CManualInspectionCoordinateBridge.cs:14–49](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L14-L49) [CReviewMeasurementOffset.cs:12–18](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CReviewMeasurementOffset.cs#L12-L18) [CManualInspectionWorkspace.cs:1724–1728](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1724-L1728) [CShotCoordinatePlanBuilder.cs:141–156](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L141-L156)

예컨대 `d=-1`에서 Stage ΔY=-0.003mm는 DESIGN ΔY=+0.003mm입니다. 새 파일을 읽을 때 이 부호를 다시 뒤집는 대신 저장 SPACE에 맞는 소비 경로를 탑니다. raw·저장값·Monitor 값의 단위/축을 맞추지 않으면 서로 다른 수치를 보고 저장 실패로 오해할 수 있습니다.

## 5. Rough 다음 Fine의 의미

Rough/Fine는 별개 영구 보정층이 아니라 **같은 최종 Review map의 생산 방법**입니다. AUTO Fine은 최신 B+새 Δ로 누적합니다.3줄 Fine도 같은 Cell/X열의 Y Lagrange를 사용합니다.1개 anchor이면 상수,2개면 선형,3개면 최대2차이며 일반적으로3줄이 항상 선형이라는 설명은 맞지 않습니다. 다만3개 측정값이 직선 위에 있으면 결과도 직선입니다. [CAutoFineReviewCoordinator.cs:123–153](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L123-L153) [CFineOffsetInterpolator.cs:28–84](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L28-L84)

원래 Fine 결과 파일을 명시적으로 연 재계산 경로는 `Replace`와 `Accumulate`가 따로 있습니다. 원래 Fine Line 바깥에 새 관측이 없으면 같은 X열 전체를 보간합니다. 바깥에서 새로 측정한 Shot이 있으면 숨은 전체 전파를 막고 새/수정 결과만1:1 처리하는 분기가 있습니다. 이 별도 파일 재계산 기능을 일반 Cell Bulk의 누적정책과 혼동하지 않습니다. [CManualInspectionController.cs:1250–1294](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1250-L1294) [CManualInspectionWorkspace.cs:547–593](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L547-L593)

## 6. 별도 Controller 코어/API의 Init·Undo·다시 적용

Init는 최종 Review F도0으로 바꾸고 INITIALIZED 상태를 저장합니다. 기존 raw·이전 CSV를 물리 삭제하지 않습니다.0이라는 숫자와 실제 측정0을 분리하므로 초기화 후 회색 미측정으로 보여야 합니다. 보호되는 Default/FirstBeam/Align·Distortion 등 다른 보정은 같은 작업에서 지우지 않습니다. [CManualInspectionWorkspace.cs:651–669](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L651-L669) [CManualInspectionWorkspace.cs:1184–1201](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1184-L1201) [CManualInspectionBackend.cs:1073–1089](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1073-L1089)

Undo/Redo는 최대10단계의 값·초기화 상태를 새 Revision으로 저장합니다. 새 보정을 중간에서 적용하면 이후 redo 이력은 잘립니다. 되돌리기는 같은 구멍의 raw를 다시 누적할 허가가 아니므로 소비 토큰을 보존합니다. 기존 RollbackLatest는 활성 최신 파일을 보관 폴더로 이동시키는 별도 경로이며 성공 증거는 `_committed`에 남습니다. [CManualInspectionWorkspace.cs:1230–1310](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1230-L1310) [CReviewOffsetFile.cs:469–483](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L469-L483)

## 7. 별도 Controller 저장 코어와 공통 writer의 보호

| 경계 | 현재 보호 |
|---|---|
| UI 중복 명령 | Controller 직렬 명령 및 Workspace Applying 예약 |
| 계산 후 작업 변경 | generation/fingerprint/Run/좌표 signature 검증 |
| 같은 Shot Beam 충돌 | OffsetKey 단위 값 일치 검사 |
| 다른 writer의 새 버전 | expected 최신 path 검사 |
| 같은 파일명 내용 변경 | SHA 및 읽기 handle 검사 |
| 같은 raw 재누적 | 메모리 소비 토큰 + 로컬 reservation + 공용 committed 이력 |
| 저장 중 취소 | commit 전 실패는 abort, 성공 후 활성값은 실제 저장 표현으로 확정 |

[CManualInspectionWorkspace.cs:954–1088](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L954-L1088) [CManualInspectionWorkspace.cs:1093–1152](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1093-L1152) [CManualInspectionBackend.cs:990–1069](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L990-L1069) [CReviewOffsetFile.cs:279–354](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L279-L354)

프로세스 내부 semaphore에 더해 `.reviewoffset.lock.tmp` FileShare.None lease를 사용합니다. 이 lock을 지키는 writer끼리 동시 저장을 순서화합니다. 외부 편집기가 활성 파일을 같은 이름으로 바꾸는 경쟁은 stable read handle과 SHA로 막습니다. **공유 폴더의 다른 비협조 writer가 새 파일명을 임의 생성하는 행위까지 전역 차단한다고 볼 수는 없습니다.** [CReviewOffsetFile.cs:568–604](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L568-L604)

## 8. 남은 확인사항과 위험도

### R-01 · 중간/별도 Backend 코어 경로 · Field 정밀도 불일치

상위 Sample에 이 Field validator가 직접 연결됐다고 확인한 것은 아닙니다. 별도 CManualInspectionBackend 코어가 사용하는 `EvaluateField`는 새 F를 `CAlignShotOffsetData.RoundValue`로0.001mm 반올림합니다. 그러나 Review를 읽는 builder는 per-Shot `ReadDouble` 원값을 사용하고 ToScanner도 추가 반올림이 없습니다. CSV는0.000001mm 정밀도이므로 경계 근처에서는 검사한 좌표와 실제 명령 기여분이 최대 약0.5µm 다를 수 있습니다. bridge 주석의 “기존 reader가0.001mm 반올림”은 현재 구현과 맞지 않습니다. 실제 하위 출력 포맷을 포함한 경계값 시험 후 공통 정밀도 정책을 정할 필요가 있습니다. **이번에는 분석만 했으며 코드는 수정하지 않았습니다.** [CManualInspectionCoordinateBridge.cs:73–81](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L73-L81) [CShotCoordinatePlanBuilder.cs:275–281](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L275-L281) [CShotCoordinatePlanBuilder.cs:1238–1239](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1238-L1239) [CShotCoordinatePlanBuilder.cs:663–669](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L663-L669)

### R-02 · 조건부/별도 Backend 코어 경로 · Field X폭을 양축에 사용

현재 Field 검사는 X폭과 UI limit 중 작은 값의 절반을 양축에 적용합니다. 정방 Field가 보장되면 정책일 수 있지만 비정방 Head/축 교환/독립 Y폭이 필요한 장비라면 실제 허용 범위와 다를 수 있습니다. Stage 주행 궤적을 제외한 정지 기여분 검사라는 목적과 장비 소프트리밋을 함께 확인해야 합니다. [CManualInspectionCoordinateBridge.cs:58–83](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L58-L83)

### R-03 · 중간 · 다중파일 commit 중 강제종료

CSV를 활성명으로 rename한 뒤 적용 이력을 기록합니다. 일반 예외면 CSV를 삭제해 복구하지만 두 파일의 변경이 한 번의 원자적 연산은 아닙니다. rename 직후 강제종료/전원상실 시 새 F는 활성인데 committed source 이력은 없는 상태가 가능한지 재시작 실패주입 검증이 필요합니다. reservation이 이전 BaseRevision과 현재 파일 차이를 감지하면 재적용은 차단할 수 있으나 자동복구가 보장됐다는 뜻은 아닙니다. [CReviewOffsetFile.cs:305–322](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L305-L322) [CManualInspectionBackend.cs:1013–1029](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1013-L1029)

### R-04 · 조건부 · 오래된 구멍의 잔차 재사용

raw 토큰이 다르더라도 재가공하지 않고 같은 구멍을 새로 측정한 잔차는 이미 반영한 보정의 효과를 보여주지 않습니다. 이중클릭 방지와 물리적으로 새로운 가공 결과의 구분은 다릅니다. Run/가공 완료시각과 새 측정 계보를 실제 운용에서 확인해야 합니다. Fine 외삽의 overshoot·동일 Cell/X열의 Head 혼합도 별도 수치 검증 대상입니다. [CFineOffsetInterpolator.cs:28–84](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L28-L84) [CManualInspectionResultProjection.cs:33–76](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L33-L76)

### R-05 · 조건부 · 회전 Cell의 Fine 열 식별 전제

설계 Shot의 global X/Y는 Cell 회전을 반영합니다. 반면 Fine 열 키는 `(CellNo,Round(global DesignX,6))`이고 행 선택도 global DesignY를 사용합니다. 일반 비직각 회전에서는 같은 로컬 X열의 여러 Y가 서로 다른 global X가 되어 anchor 없는 대상 열이 그대로 유지되거나 일부 점만 적용될 수 있습니다. 이는 이전 수학에도 남아 있던 전제이며 이번 공통화만의 신규 버그라고 단정하지 않습니다.0° 축 정렬에서는 통상 열 가정과 일치합니다. 허용 Cell 회전각과 실제 Fine 사용 조합을 확인하고 로컬 GroupColumn/GroupRow 기준이 필요한지 검증해야 합니다.

[CCellPatternCalculator.cs:179–205](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Recipe/CCellPatternCalculator.cs#L179-L205) [CAutoFineReviewCoordinator.cs:232–282](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L232-L282) [CReviewRulePlanBuilder.cs:289–292](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L289-L292) [CReviewManager.cs:3643–3652](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CReviewManager.cs#L3643-L3652) [CFineOffsetInterpolator.cs:28–58](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L28-L58)

### R-06 · 높음/활성 Sample 경로 · 증감·총량·Field 검증 연결 누락

**현행 상위 INSPECTION의 Sample 저장 경로가 별도 Controller 코어의30µm 증감·200µm 총량·Field 검증을 호출한다는 근거는 없습니다.**30/200은 별도 `CManualInspectionBackend`가 만든 `ST_MANUAL_LIMITS`이고 Sample의 provider에서 그 backend로 저장하지 않습니다. [CManualInspectionBackend.cs:400–403](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L400-L403)

| 실제 활성 단계 | 확인하는 것 | 이 단계에서 확인하지 않는 것 |
|---|---|---|
| 결과 파일 읽기 | Recipe,Cell/Shot,Head,설계좌표,중복행,finite 결과 |30/200µm,최종 Scanner Field |
| Δ 계산 | 허용 방식,OK·finite,Fine 전점OK,Rough 기준 scope | 최대 증감·누적총량·Field |
| 갱신/누적 미리보기 | 현재 Recipe,latest B,finite F,대상 수 일치,6소수mm |30/200µm,Field 변환/범위 |
| 적용 직전 Sample | 같은 frame 객체,현재 Recipe,진행중 검사/운전 block,COMPLETED | 후보의 수치한계 재검증,source CSV 내용SHA |
| Correction 공통 저장 | source 경로,중복 source 적용 확인,기준 Offset path/SHA | 물리적 Field,Recipe/Setting 전체 재계산 |
| 공통 CSV writer | 유효 Cell/Shot,중복,finite,INITIALIZED면0 |30/200µm,장비/Head/Field |

[CMenuReview.SampleResultEdit.cs:304–342](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L304-L342) [CMenuReview.SampleResultEdit.cs:34–82](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L34-L82) [CMenuReview.SampleOffsetApply.cs:20–83](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L83) [CMenuCorrection.cs:2474–2527](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2474-L2527) [CReviewOffsetFile.cs:184–211](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L184-L211) [CReviewOffsetFile.cs:330–374](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L330-L374) [CShotCoordinatePlanBuilder.cs:1164–1183](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1164-L1183)

예를 들어 Δ31µm 또는 B190µm+Δ20µm=F210µm는 finite이고 위 Sample 식으로 계산 가능합니다. 별도 Workspace 한계 검사에 연결되지 않았으므로 이 정책으로 거부된다고 보장할 수 없습니다. 이것은 코드 경로로 확인한 검증 누락이며 이번에 실장비에 값을 적용한 시험이 아닙니다. 하위 제어기의 소프트리밋·출력 포맷이 별도로 거부할 수 있어도 잘못된 final 파일이 저장되지 않도록 하는 검증과는 다릅니다. **정책상30/200과Field를현행UI에서도강제할지 확정하고, 계산·적용·저장 직전의 공통 검증기로 묶어야 합니다.**

최종 writer의 SHA 재검사는 **기존 Offset B**에 대한 보호입니다. 미리보기에 사용한 결과 CSV 자체의 내용SHA나 현재 Setting/Recipe geometry를 다시 계산해 후보와 비교하는 보호까지 같은 기능으로 해석하면 안 됩니다. 명시적 파일을 연 뒤 외부 변경/설정 변경/긴 확인창 대기 시나리오를 별도 검증해야 합니다.

### R-07 · 중간/조건부 · 활성 Init의 저장 이후 운전 가드 실패

Init 시작점에 가드가 전혀 없는 것은 아닙니다. `RunSampleOffsetHistoryActionAsync`는 navigation lock과 SampleReviewBlockReason을 검사합니다. Root가 연결한 blocker는 MANUAL/PM,MAIN Ready,StageRequests/cleanup,Manual MOF/정지확인,Stage/Review 이동,Power/다른 Manual·Correction 작업을 진입 시 확인합니다. [CMenuReview.SampleOffsetApply.cs:86–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L86-L91) [CRootView.cs:2690–2695](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/CRootView.cs#L2690-L2695) [CRootView.cs:1339–1388](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/CRootView.cs#L1339-L1388)

그 이후 Init는 `_isReviewOperationRunning`으로 같은 UI의 관련 조작을 막고 비동기 로드·확인창을 거칩니다. 확인 후에는 Recipe ID를 다시 확인하나, Station 운전 상태를 파일 commit까지 예약하는 잠금은 이 함수에 없습니다. 순서는 **새0+INITIALIZED CSV 저장 → Station.InvalidatePreparedReviewOffset → 공용 초기화 관측**입니다. StationManager는 StageRequests를, Process는 Ready/ManualMOF/RequiresStop을 Invalidate 시점에 검사합니다. [CMenuCorrection.SampleOffsetHistory.cs:8–43](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs#L8-L43) [CStationManager.cs:117–121](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Station/CStationManager.cs#L117-L121) [CStationProcess.cs:1567–1575](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Station/CStationProcess.cs#L1567-L1575)

따라서 진입 가드 통과 후 상태가 다른 경로에서 바뀌면 **CSV는 이미 저장됐지만 후속 Invalidate가 예외를 내어 화면은 실패를 안내하는 부분 성공** 가능성이 있습니다. 정상 UI 조작은 여러 blocker로 제한되므로 매번 재현된다고 단정하지 않습니다. UI·호스트·자동화·다른 진입점 사이의 조건부 race이며, 실제 재현 시험은 미실시입니다. 파일의 expected path/SHA lease는 Offset writer 동시성 보호로서 Station 운전 상태의 원자적 예약을 대신하지 않습니다.

보호가 없는 가공 시작으로 과장하지도 않습니다. Process.Start는 준비된 Offset을 검사하고 RunProcessStep에서도 다시 최신 파일 경로/시각을 확인합니다. 변경되면 DoReady를 다시 요구합니다. **이미 실행 중인 processModel이 Init 파일 내용으로 즉시 변경된다는 근거는 없습니다.** 다만 진입 blocker와 저장 완료·준비무효화의 경계를 통합하거나, 적어도 저장 성공 이후의 경고를 실패와 구별해 재시도를 유발하지 않도록 할 필요가 있습니다. [CStationProcess.cs:272–308](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Station/CStationProcess.cs#L272-L308) [CStationProcess.cs:564–570](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Station/CStationProcess.cs#L564-L570) [CStationProcess.cs:1579–1600](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Station/CStationProcess.cs#L1579-L1600)

## 9. 최소 재현 시나리오

| 시나리오 | 기대 결과 |
|---|---|
| 최초 Recipe 로드, 저장 F 있음/raw 없음 | 최종 B 표시, 잔차0을 발명하지 않음 |
| 직접2µm 적용 두 번 클릭 | 첫 저장만 성공, 같은 raw 재누적 거부 |
| 대표Δ를 서로 다른 B에 복사 | 판정/편차를 복사 후 각 B+Δ 저장 |
| NG/미측정/NaN | 후보 제외 또는 적용 거부 |
| 특정 Head Init, 다른 Head B가 제한초과 | 지정 범위만0+INITIALIZED, 다른 B 유지 |
| Init 후 실측0 |0이지만 MEASURED로 구별 |
| Rough 저장 후 새 Fine 결과 적용 | 같은 final map에 최신 B+FineΔ |
| Fine3줄에 선형이 아닌 세 잔차 |2차 Lagrange 결과, 일반 선형 아님 |
| 파일/설정/Run 변경 중 저장 | stale 후보 거부, 최신 기준으로 재계산 |
| undo/redo와 재시작 | 값/STATE 복원과 raw 소비기록 유지 확인 |
| Field 한계 ±0.0005mm 근처 | 검증값·Plan·실제 출력 포맷 일치 확인 |
| 활성 rename 후 프로세스 종료 | 재시작 복구·누적 중복 차단 확인 |
| 허용 회전 Cell에서 Fine3줄 | 로컬 열/행과 global 열/행 일치 여부, 적용 target 수 확인 |
| 활성 Sample Δ31µm/F210µm/Field밖 후보 | 정책상 허용·거부 기준 확정 및 실제 공통검증 연결 확인 |
| Init 확인창 이후 다른 경로의 운전 상태 변경 | CSV commit 여부·준비무효화·사용자 성공/실패 안내 분리 확인 |

이 표는 코드로부터 도출한 **실행할 검증 시나리오**입니다. 이번 정적 검토만으로 실행 통과로 표시하지 않습니다. 세부 결과·검토 파일은 run의 `review-offset-crosscheck.json`에 기록합니다.

## 10. 이번 통합 검증의 실제 범위

부모 분석 작업의 별도 검증 Clone에서 원본 ManualInspection 공통 코드4개를 연결한 **Core300/300 통과**가 기록되었습니다. 합성 값과 fake Field evaluator를 쓴 공통 코어 시험이며 WPF UI·물리 Field·실제 Vision·장비 전체 빌드가 아닙니다. 검증 기록은 run의 `verification-results/core.json`입니다.

원문 그대로의 ControllerHarness는 synthetic Backend/WPF 계약을 사용하는 부분 검사입니다. `ST_REVIEW_RESULT_LEVEL_SETTINGS` stub 계약 누락으로 CS0246 세 곳에서 컴파일되지 않았습니다. 이는 생산 프로그램의 정식 설비 빌드 실패로 분류하지 않으며, Controller 상호작용 자동검증이 이 Harness로 입증되지 않은 상태라는 뜻입니다. 검증 기록은 `verification-results/controller-summary.json`입니다.

본 담당자는 읽기전용 원본을 정적으로 추적하고 위 가상 수식의 독립 산술 검산·문서 링크/범위·SVG 렌더를 확인했습니다. Core 시험을 읽기전용 원본에서 직접 실행했다고 보고하지 않습니다. 실행할 검증 시나리오 표와 실제 수행한 범위를 구분합니다.
