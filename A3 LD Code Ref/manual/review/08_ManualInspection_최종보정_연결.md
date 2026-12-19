# Manual Inspection: 최종 Review Offset의 생산·저장·공유

레시피가 바뀌면 이전 컨트롤러의 읽기를 취소합니다. 늦은 결과는 레시피, 실행 ID와 좌표 서명까지 대조한 후에만 표시합니다. [최종값 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L288-L332) · [화면 전환과 저장 후 확인](../architecture/12-18-monitor.md)

수동 MOTION의 [보조축 0 설정](../architecture/12-17-aux-zero.md)은 기판 위 검사점, 마스킹 판정, Review Offset 초기화와 별개입니다. [Monitor의 MELSEC 현재값](../architecture/12-17-monitor.md)은 장치 맵의 수신값입니다.

> 최신 원본 기준: **2026-12-19 · master Ver12.18.0 · `f5126ea4caf51660a4c20e40aceaacddb32e705d`**. 아래 수동 소스 추적과 자동 구문 설명을 구분합니다.

## 12.16.0 · Sample의 계획과 별도 Controller의 저장값을 구분합니다

Sample은 미리보기 생성 중 레시피나 Beam이 바뀌면 이전 결과를 버립니다. 적용은 완료된 검사 결과와 동일한 프레임인지 확인한 후 진행합니다. 별도 Controller는 저장값이 없거나 읽기에 실패한 경우 등을 구분해 다시 읽습니다. Workspace는 같은 Cell·Shot 안의 여러 Beam이 같은 보정값을 갖는지, 초기화한 Shot의 모든 Beam이 0인지 확인합니다. 이 검사를 Sample의 모든 버튼이 거친다고 해석하면 안 됩니다.

[미리보기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L19-L81) · [Sample 적용](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L70-L83) · [탭 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L147-L194) · [Beam별 값](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L97-L128) · [초기화 검증](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1986-L2009) · [측정·저장·가공 흐름도](12-16-review.md)

## 12.11.1 변경 이력 · 계산 사본과 최종 보정 적용

```mermaid
flowchart TD
 R[CSV 읽기·Native 확인] --> C[자동 편차 계산]
 R --> E[분류된 직접검사 행만 작업]
 E --> L[live 결과·보간은 일시 표시]
 L --> J{이번 재검사 전부 OK?}
 J -->|아니오| O[Revision 미저장·원래 결과와 Offset 유지]
 J -->|예| S[Revision 저장 후 재열기]
 S --> C
 C --> P[갱신/누적 F 예고·B 기준 보관]
 P --> A[별도 확인·진행창·조건부 writer]
```

### Native 계산과 파일의 분류

RESULT EDIT는 파일 FileOffsetMethod가 우선이고 없으면 Mode로 정한 Native 방식만 계산합니다. Rough/Fine에서 임의 1:1로 우회하는 선택·별도 계산/취소 버튼은 제거됐습니다. 결과 읽기/프레임 갱신 때 자동 계산합니다. DESIGN µm를 /1000해 mm helper로 보간하고 ×1000해 표시합니다. Fine은 유한 OK 전체 조건, Rough는 HEAD/HEAD_CELL별 기준 중복 검사를 유지합니다. 좌표식/보간기 자체의 변경과 UI 정책을 구분합니다. [Native 방식·DESIGN 단위](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L34-L83)

ResultSource가 빈 legacy 값 또는 MEASURED/EDITED/MANUAL/ERROR이면 직접검사 행으로 분류합니다. 이는 파일 호환 분류이며 실제 카메라 성공 인증이 아닙니다. 계산/retained 행은 편집·판정·복사·이동·재검·Find Mark 대상에서 제외하고 caller/provider가 모두 검사합니다. 다만 Offset 계산 본체는 OK+유한 X/Y를 검사하며 IsDirectlyInspected를 직접 추가 필터하지 않습니다. 모든 보정 계산이 새 직접실측 필터로 바뀌었다고 확대하지 않습니다. [출처 분류](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L397-L430) [직접검사 분류 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L361-L364) [Native 방식·DESIGN 단위](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L34-L83)

X-only/Y-only 복사는 해당 축만 바꾸고 대상 판정을 유지합니다. X/Y/결과값 복사는 두 축과 기준 판정도 함께 복사합니다. 현재 우클릭의 판정 메뉴는 OK만 남았지만 provider API는 OK/NG를 받습니다. 별도 REVIEW DATA와 Controller의 CopyReference를 이 메뉴와 섞지 않습니다. [수정·판정·축 복사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L86-L161) [Find Mark·선택·우클릭](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L11-L161)

### 일시 표시와 commit

live 결과와 live 계산 사본은 결과 지도 표시용이며 쓰기 후보가 아닙니다. 쓰기 미리보기는 완료된 저장 frame에 매달립니다. provider/frame 동일성·Loaded/모드·취소를 다시 확인한 뒤 계산을 게시하며 pending 중에는 저장 미리보기를 숨깁니다. 계산값이 없는 점은 원래 표시를 유지합니다. 같은 frame+method 시도를 기억하므로 실패 뒤 같은 객체에서 무조건 자동 재시도하는 구조는 아닙니다. [계산 사본·취소·게시 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L9-L101) [저장/live 프레임 식별](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1190-L1206) [표시와 쓰기 분리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1289-L1324)

Find Mark는 RESULT EDIT의 분류된 직접검사 Shot 하나만 대상으로 추가 확인 뒤 현재 REVIEW 카메라 위치에서 Inspection-only를 실행합니다. 선택 Shot으로 Stage를 이동시키지 않습니다. Beam 선택 팝업도 이동/재검과 다릅니다. NG면 live 보간 전에 거부합니다. 일반 재검도 한 non-OK가 있으면 이번 묶음 전체 Revision 저장을 거부합니다. 앞서 표시된 OK live 점이 새 파일/Offset commit을 뜻하지 않습니다. 취소/실패 뒤 임시 표시를 지우고 기존 결과로 돌아갑니다. [Find Mark·이동·재검 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L180-L259) [live·non-OK 거부·Revision·재열기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L273-L357) [기존 Inspection-only 소비자](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L3296-L3346)

Revision 저장 후 재열기만 실패하면 새 파일은 이미 생겼을 수 있습니다. 전용 예외를 받아 화면의 loaded 결과/복사 기준을 비우며, 저장 파일 자체를 롤백했다고 말하지 않습니다. [작업 종료·재열기 실패](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L201-L244) [진행 사본·재열기 예외](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L18-L34)

### Δ·B·F와 적용 진행창

최신 B를 실제 reader로 읽고 갱신 F=Δ / 누적 F=B+Δ를 만듭니다. 계산 대상 밖 기존 행은 보존하며 최종 DESIGN mm 6자리와 표시 µm를 구분합니다. 적용은 별도 확인과 basis path/SHA를 보관한 writer 위임 경로입니다. 자동 계산/live 표시는 저장이 아닙니다. 진행창은 ContentRendered 뒤 UI context에서 callback을 await하고 중복 확인창 Owner가 됩니다. 실행 중 닫기를 막지만 실제 진행률·취소 버튼·전체 timeout을 추가한 것은 아닙니다. 완료는 callback이 non-null 경로를 반환했을 때이며 DoReady 재준비/재시작 적용은 별도입니다. [B 읽기·F 구성·저장 위임](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L83) [미리보기 선택·실제 적용](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L132-L202) [UI await·진행창 닫기 제한](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L7-L52) [갱신/누적 확인 문구](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CRecipeConfirmDialog.xaml.cs#L228-L256)

검증은 Native별 부족/NG, legacy·MEASURED·EDITED·ERROR·CALCULATED·RETAINED 출처, 축 단축/전체 복사, 현재 카메라 위치·선택 변경, OK뒤NG 재검 묶음, 같은 frame 계산실패/재열기, 확인창 사이 외부 B 변경·저장/재열기 실패로 나눕니다. 이는 정적 시험 설계이며 WPF·장비 실행은 수행하지 않았습니다.

---


> **이전 2026-12-08 확인 기록 · 문서12.08.0:** master `c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9` · 프로그램 Ver12.7.0 · 비교 `1ae1e0ec14397888be6f3d084c575f7c210c34af` 한 Commit. 12/08 도입 절과 당시 시험 기록은 연혁이며, 맨 위 12.16.0 절이 이번 변경을 설명합니다. 현재 Git에는 Config/Data가 추적되지 않습니다. CSV/JSON 설명은 코드의 외부파일 계약이며 실제 운영 파일 존재·복구·실기 정상 동작의 증거가 아닙니다. 당시 순수 수치 회귀20건은 이번에 재실행하지 않았으며 새 PASS에 합산하지 않습니다. 본 담당의 이번 설비 정식 빌드·장비 실행은0입니다.

## 12/08 도입 · 현재 유지 계약: Sample 실제 경로와 별도 Workspace의 Fine 입력을 구분합니다

![Fine 입력과 실제 적용 경계](diagrams/review-10.svg)

Sample은 Fine preview의 ValidationMessage를 화면/START에 전달하고 확인 후 재생성 대상이 바뀌었는지도 검사합니다. 결과 계산은 CReviewManager.CalculateFineOffsets를 사용하여 논리열 식별과 global DesignY 끝값 고정을 소비합니다. 그 뒤 F=Δ/ B+Δ를 선택해 실제 기준 B와 함께 저장하는 경로는 유지됩니다. **표시·계산·저장·다음 가공은 다른 단계**이며 계산 그림만으로 실제 적용 성공을 판정하지 않습니다. [Fine preview](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L390-L418), [확인 후 대상 재검증](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L231-L244), [Sample 계산](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L45-L62), [기준 읽기·F 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L34-L83)

별도 Workspace의 파일 Fine 재계산은 같은 helper를 호출하지만 MatrixColumn을 지정하지 않습니다. 따라서 global X fallback은 그 별도 경로에 남습니다. CReviewManager 경로도 보간축을 local row로 바꾸지 않아90°에서 같은 논리열의 globalY가 겹치면 중복Y 거부가 가능합니다. 12/08 당시 합성 source-only 회귀20/20 중 이 제한을 기대한 검사도 포함됐습니다. 이번 재실행은 아닙니다. [MatrixColumn 미지정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L557-L582), [MatrixColumn 지정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L3685-L3699), [동일Y 거부](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L31-L42), [회전식](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CCellPatternCalculator.cs#L224-L247)

기존 Sample의30/200µm·Field 검증 연결, Init의 저장 후 운전무효화, raw/결과/최종 F 계보 잔건을 이번 수학 개선으로 해결됐다고 승격하지 않습니다. 현재 Config/Data 실파일이 없다는 사실도 외부 현장 데이터의 안전한 이관·복구를 입증하지 않습니다. 아래 기록은 당시 실행·정적 범위를 보존하며 이번 실행 PASS에 합산하지 않습니다.


> **이전 2026-12-04 확인 기록:** master `1ae1e0ec14397888be6f3d084c575f7c210c34af` · 원본 UI Version `2026.12.3.0` · 비교 `20f78e62955134bfb69f97bca39bf93ccfaaa30f`. 표시 캐시와 실제 적용 읽기는 [04장](04_ReviewOffset_적용과_롤백.md), Sample 표시 범위는 [08장](08_ManualInspection_최종보정_연결.md)을 따릅니다. 이전 날짜의 설명은 검토 연혁으로 보존합니다.

## 12/04 추가: Sample 화면의 보이는 영역만 갱신

이번 diff에서 CManualInspectionSampleView가 직접 LoadLatestForDisplay를 부르도록 바뀐 것은 아닙니다. Sample은 Controller snapshot을 기하/저장 F 표시로 받고 보정 계산·적용은 기존 provider 경로를 사용합니다. Sample의 저장 기준 B는 여전히 LoadLatest입니다. [기준 B 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L30-L53).

- Controller 변경 이벤트가 와도 숨겨진 Sample 화면은 그리기를 생략합니다. 다시 보일 때 IsVisibleChanged가 Refresh를 호출합니다. 숨겨진 동안 측정/보정 데이터를 지우거나 가공 상태를 바꾸는 변경은 아닙니다. [표시 전환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L126-L147), [Controller 이벤트](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L253-L266).
- Sample 결과 이벤트도 표시 중일 때만 결과 영역을 다시 그립니다. 숨겨진 동안 새 결과/Offset이 도착한 뒤 재진입했을 때 최신 snapshot이 반영되는지 확인해야 합니다. [결과 이벤트](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L593-L599).
- Result는 지도/산포 중 선택한 쪽만 구성합니다. Offset은 펼친 상태에서 지도/산포 중 선택한 쪽만 구성합니다. 모드 변경·Offset 펼치기에서 필요한 갱신을 다시 요청합니다. [모드 전환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L763-L788), [표시 중인 map/scatter 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1369-L1419).
- 같은 모드/접힘 상태를 다시 요청하면 early return합니다. 이는 중복 그리기 억제이며 갱신 F=Δ / 누적 F=B+Δ, 결과 복사, 모델 전체 Init, 공통 rollback 정책을 바꾸는 변경이 아닙니다.

![표시와 실제 적용 경로](diagrams/review-09.svg)

화면 편차 Δ와 저장 F, 실제 외부 CSV를 읽는 DoReady/준비파일 확인은 유지됩니다. Sample의30/200µm·Field 연결과 Init 저장 후 무효화 잔건은 남으며, Fine은 현재12/08에서 CReviewManager 논리열·끝값 고정이 추가됐습니다. 별도 Workspace의 X fallback과 globalY 제약은 위 현행 절을 따릅니다.

재진입, 접힘 해제, 지도↔산포 반복 전환, 여러 Cell 선택 후 전환을 각각 검증해야 합니다. 숨겨진 화면을 매번 다시 그리지 않는 동작과 데이터 미반영을 같은 의미로 취급하지 않습니다. 이번 정적 검토만으로 실제 UI 속도 개선률이나 실장비 정밀도 합격을 주장하지 않습니다.

## 현행 화면 진입점 확인: Sample 화면과 Controller 코어를 구분

**1ae에서 확인했고 현행도 유지되는 상위 메뉴의 실제 INSPECTION(index2)은 `CManualInspectionSampleView`입니다.** SIMPLE(index0), BEAM INSPECTION(index1)의 `CReviewView`와도 구별합니다. `CManualInspectionController`/`CManualInspectionWorkspace`의 API가 소스에 있다는 사실만으로 이 상위 메뉴의 모든 버튼이 그 API를 호출한다고 설명하면 안 됩니다. 별도 `CManualInspectionView`의 풍부한 Controller 경로는 아래에서 **별도 코어/API**로 표기합니다. [CCorrectionView.xaml:268–278](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CCorrectionView.xaml#L268-L278)

현재 Sample 화면의 실제 저장 흐름은 다음과 같습니다.

```mermaid
flowchart LR
 S[검사 결과의 Native 방식 확인] --> D[보정 편차 계산]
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

[CManualInspectionSampleView.OffsetPreview.cs:34–40](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L34-L40) [CManualInspectionSampleView.OffsetPreview.cs:126–185](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L126-L185) [CMenuReview.SampleOffsetApply.cs:20–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L83) [CMenuCorrection.cs:2497–2538](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2497-L2538)

현행 Sample의 OFFSET INIT는 **모델 전체** 저장행과 현재 Plan Shot을 합쳐0+INITIALIZED 새 파일을 만듭니다. Controller 코어의 선택 Cell/Head Init와 다릅니다. Sample 원복도 기존 Offset 이력 경로에 연결되므로 코어의 최대10회 Undo/Redo가 상위 메뉴에서 제공된다고 설명하지 않습니다. [CMenuCorrection.SampleOffsetHistory.cs:8–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs#L8-L43) [CMenuReview.SampleOffsetApply.cs:86–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L86-L91)


> 원본 `https://github.com/kjuws10-rgb/A3Drilling.git` · 브랜치 `master` · Commit `20f78e62955134bfb69f97bca39bf93ccfaaa30f` · 비교 `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4` · 2026-12-02 정적 소스 검토

![최종 Review Offset 연결](diagrams/review-08.svg)

이 장은 자동 추출 멤버 목록과 달리 실제 소스의 호출·변환·저장 경계를 에이전트가 직접 소스 추적으로 작성한 설명입니다. 설비·벤더 DLL·AeroScript를 실행하지 않았습니다. 측정/운영 CSV·로컬 세션의 실제 값은 공개 자료에 복제하지 않습니다.

## 1. 사용자가 보는 값 두 가지

**측정편차 Δ**는 현재 관찰한 오차이고 **최종 Review 보정 B**는 이미 Recipe에 저장된 누적값입니다. 둘은 서로 다른 물리량입니다. 현행 Sample의 누적 모드와 별도 Controller 코어에서는 `F=B+Δ`, 현행 Sample의 갱신 모드에서는 `F=Δ`이며 다음 작업의 B는 저장된 F입니다. Δ는 저장했다고 저절로0이 되지 않습니다. 잔차가 줄었는지는 재가공 후 다시 측정해야 알 수 있습니다. [CManualInspectionWorkspace.cs:492–508](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L492-L508) [CManualInspectionController.cs:1319–1351](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1319-L1351)

| 예시 | 기존 B | 현재 Δ | 새 F |
|---|---:|---:|---:|
| 직접 측정 |10µm|2µm|12µm|
| 대표점 편차2µm를 다른 점에 복사 |-5µm|2µm|-3µm|
| Init |임의의 기존값|측정값 비움|0µm + INITIALIZED|

표는 X축 가상 수치입니다. 위 표의 대표 복사는 별도 Controller 코어의 측정편차 복사 사례이며 상위 Sample 화면 전체 동작을 뜻하지 않습니다. 이 코어 경로는 대표의 최종값12µm를 모든 대상에 덮어쓰는 동작이 아닙니다. 별도 Controller가 사용하는 측정편차 복사 경로는 편차2µm를 복사하여 **각 대상의 B에 더하는** 정책입니다. 코어에 남은 다른 일반 API(`PreviewReferenceCopy`/`BuildDirectCandidate`)는 absolute final을 다루기도 하므로 실제 UI 호출 경로를 반드시 함께 읽습니다. [CManualInspectionWorkspace.cs:771–805](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L771-L805) [CManualInspectionWorkspace.cs:849–854](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L849-L854)

## 2. 공통 저장 장소와 별도 Backend의 시작 경로

별도 CManualInspectionBackend 코어는 선택 Recipe를 읽고 Run·effective mode를 먼저 고정합니다. 최신 Review Offset CSV의 Cell·Shot 색인을 이용해 가공 계획을 만들고 측정점에 연결합니다. [계획과 점 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L293-L314) 따라서 Manual Inspection 자체에서 아직 측정하지 않았다는 이유로 저장된 보정행을 없는 것으로 취급하지 않습니다. 다만 저장된 F만 있고 raw Δ가 없으면 측정편차를0으로 발명하지 않습니다. [CManualInspectionBackend.cs:210–235](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L210-L235) [CManualInspectionWorkspace.cs:750–759](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L750-L759)

실제 활성 경로는 `Config/RECIPE/<RecipeId>_reviewoffset/`의 파일명상 가장 최신 `*_reviewoffset.csv`입니다. `final_r1` 같은 고정명 별도 파일이 필수는 아닙니다. 저장 파일에는 Cell/Shot별 F,SPACE,MEASUREMENT_STATE,초기화시각이 있습니다. [CReviewOffsetFile.cs:127–151](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L127-L151) [CReviewOffsetFile.cs:996–1062](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L996-L1062)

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

- 단일 Cell 화면은 현재 Cell 전체 범위, 전체 Cell 보기는 명시적으로 선택한 Cell들만 대상입니다. 범위가 비어 있으면 전체 모델로 확장하지 않고 실패합니다. [CManualInspectionController.cs:1319–1351](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1319-L1351)
- NG·미측정·Masking·출처/장치 mode 불일치·이미 소비된 raw·한계초과점은 preview에서 제외합니다. 상태만 OK로 바꾸어 유효한 수치를 만들어내지는 않습니다. [CManualInspectionWorkspace.cs:399–440](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L399-L440)
- 저장키는 Cell/Shot이므로 같은 Shot의 여러 Beam이 다른 F를 요구하면 거부합니다. 하나의 Beam 보정이 그 Shot의 다른 표시 Beam에도 영향을 주므로 Field는 관련 Beam까지 검사합니다. [CManualInspectionWorkspace.cs:1065–1084](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1065-L1084)
- 수동 OK/편차 입력과 대표복사는 원측정·출처와 별도로 기록합니다. 이 경로가 실촬영 raw와 같다는 주장은 하지 않습니다. [CManualInspectionWorkspace.cs:820–844](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L820-L844)

## 4. 단위·좌표 변환을 한 번씩만

1. Vision 원측정 mm → Vision Flip → Stage 잔차 mm.
2. Stage 잔차 Y를 주행방향 `d=±1`로 나누어 DESIGN으로 환산.
3. Manual UI는1000배하여 DESIGN µm로 표시/계산.
4. 파일 저장은1000으로 나누어 DESIGN mm, 소수6자리.
5. Scanner Plan에서 SPACE에 따라 Head 축 변환하고 REVIEW_OFFSET_SCALE을 가공 기여분에만 적용.

[CManualInspectionCoordinateBridge.cs:14–49](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L14-L49) [CReviewMeasurementOffset.cs:12–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewMeasurementOffset.cs#L12-L18) [CManualInspectionWorkspace.cs:1725–1729](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1725-L1729) [CShotCoordinatePlanBuilder.cs:206–224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L206-L224)

예컨대 `d=-1`에서 Stage ΔY=-0.003mm는 DESIGN ΔY=+0.003mm입니다. 새 파일을 읽을 때 이 부호를 다시 뒤집는 대신 저장 SPACE에 맞는 소비 경로를 탑니다. raw·저장값·Monitor 값의 단위/축을 맞추지 않으면 서로 다른 수치를 보고 저장 실패로 오해할 수 있습니다.

## 5. Rough 다음 Fine의 의미

Rough/Fine는 별개 영구 보정층이 아니라 **같은 최종 Review map의 생산 방법**입니다. AUTO Fine은 최신 B+새 Δ로 누적합니다.현재 CReviewManager 경로의3줄 Fine은 Cell/논리열의 globalY Lagrange를 사용하고 별도 Workspace는 X fallback을 사용합니다.1개 anchor이면 상수,2개면 선형,3개면 최대2차이며 일반적으로3줄이 항상 선형이라는 설명은 맞지 않습니다. 다만3개 측정값이 직선 위에 있으면 결과도 직선입니다. [CAutoFineReviewCoordinator.cs:123–153](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L123-L153) [CFineOffsetInterpolator.cs:18–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L18-L89)

원래 Fine 결과 파일을 명시적으로 연 재계산 경로는 `Replace`와 `Accumulate`가 따로 있습니다. 원래 Fine Line 바깥에 새 관측이 없으면 같은 X열 전체를 보간합니다. 바깥에서 새로 측정한 Shot이 있으면 숨은 전체 전파를 막고 새/수정 결과만1:1 처리하는 분기가 있습니다. 이 별도 파일 재계산 기능을 일반 Cell Bulk의 누적정책과 혼동하지 않습니다. [CManualInspectionController.cs:1354–1398](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1354-L1398) [CManualInspectionWorkspace.cs:549–595](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L549-L595)

## 6. 별도 Controller 코어/API의 Init·Undo·다시 적용

Init는 최종 Review F도0으로 바꾸고 INITIALIZED 상태를 저장합니다. 기존 raw·이전 CSV를 물리 삭제하지 않습니다.0이라는 숫자와 실제 측정0을 분리하므로 초기화 후 회색 미측정으로 보여야 합니다. 보호되는 Default/FirstBeam/Align·Distortion 등 다른 보정은 같은 작업에서 지우지 않습니다. [CManualInspectionWorkspace.cs:653–671](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L653-L671) [CManualInspectionWorkspace.cs:1186–1203](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1186-L1203) [CManualInspectionBackend.cs:1101–1117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1101-L1117)

Undo/Redo는 최대10단계의 값·초기화 상태를 새 Revision으로 저장합니다. 새 보정을 중간에서 적용하면 이후 redo 이력은 잘립니다. 되돌리기는 같은 구멍의 raw를 다시 누적할 허가가 아니므로 소비 토큰을 보존합니다. 기존 RollbackLatest는 활성 최신 파일을 보관 폴더로 이동시키는 별도 경로이며 성공 증거는 `_committed`에 남습니다. [CManualInspectionWorkspace.cs:1232–1312](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1232-L1312) [CReviewOffsetFile.cs:503–517](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L503-L517)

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

[CManualInspectionWorkspace.cs:956–1090](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L956-L1090) [CManualInspectionWorkspace.cs:1095–1154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1095-L1154) [CManualInspectionBackend.cs:1018–1097](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1018-L1097) [CReviewOffsetFile.cs:313–388](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L313-L388)

프로세스 내부 semaphore에 더해 `.reviewoffset.lock.tmp` FileShare.None lease를 사용합니다. 이 lock을 지키는 writer끼리 동시 저장을 순서화합니다. 저장 직전 활성 파일 경로와 SHA를 다시 대조합니다. 이 검사는 해당 시점의 기준 파일 변경을 검출하며 외부 쓰기를 영구적으로 차단하지 않습니다. **공유 폴더의 다른 비협조 writer가 새 파일명을 임의 생성하는 행위까지 전역 차단한다고 볼 수는 없습니다.** [CReviewOffsetFile.cs:602–638](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L602-L638)

## 8. 남은 확인사항과 위험도

### R-01 · 중간/별도 Backend 코어 경로 · Field 정밀도 불일치

별도 Controller의 `EvaluateField`는 후보 보정값을 µm에서 mm로 환산한 뒤 0.001 mm 단위로 반올림하고 적용률을 곱합니다. 상위 Sample 화면이 이 검사를 직접 호출하는지는 별도로 확인해야 합니다. [Field 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L70-L81) · [반올림 규칙](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L706-L712)

**가공 계획에서 보정값을 읽는 경로는 두 가지입니다.** 색인이 없고 설정에 `_REVIEW_OFFSET_` 키가 있을 때만 기존 방식으로 Shot별 X/Y를 `ReadDouble`로 읽습니다. 색인이 있는 경우에는 Cell 번호와 Shot 이름으로 찾은 `row?.ReviewOffsetX`와 `row?.ReviewOffsetY`를 추가 반올림 없이 사용합니다. 이때 좌표계도 같은 행에서 확인합니다. 기존 키가 없고 대응하는 행도 없으면 X/Y 모두 0입니다. [기존 키 사용 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L298-L303) · [색인에서 행 찾기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L332-L339) · [축별 값과 좌표계 선택](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L350-L357)

따라서 검사 코드의 주석처럼 모든 가공 계획에서 0.001 mm로 반올림한다고 가정하면 안 됩니다. 예를 들어 적용률 100%에서 한 축의 저장값이 0.0005 mm라면 검사에는 0.001 mm가 들어가지만 색인에서 읽은 값은 0.0005 mm입니다. 반올림만으로 생기는 축별 차이는 이 조건에서 최대 0.5 µm이며, 적용률이 달라지면 그에 비례합니다. 실제 출력 정밀도와 Field 경계 판정은 별도 시험이 필요합니다. [좌표 변환과 적용률](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L210-L216)

### R-02 · 조건부/별도 Backend 코어 경로 · Field X폭을 양축에 사용

현재 Field 검사는 X폭과 UI limit 중 작은 값의 절반을 양축에 적용합니다. 정방 Field가 보장되면 정책일 수 있지만 비정방 Head/축 교환/독립 Y폭이 필요한 장비라면 실제 허용 범위와 다를 수 있습니다. Stage 주행 궤적을 제외한 정지 기여분 검사라는 목적과 장비 소프트리밋을 함께 확인해야 합니다. [CManualInspectionCoordinateBridge.cs:58–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L58-L83)

### R-03 · 중간 · 다중파일 commit 중 강제종료

CSV를 활성명으로 rename한 뒤 적용 이력을 기록합니다. 일반 예외면 CSV를 삭제해 복구하지만 두 파일의 변경이 한 번의 원자적 연산은 아닙니다. rename 직후 강제종료/전원상실 시 새 F는 활성인데 committed source 이력은 없는 상태가 가능한지 재시작 실패주입 검증이 필요합니다. reservation이 이전 BaseRevision과 현재 파일 차이를 감지하면 재적용은 차단할 수 있으나 자동복구가 보장됐다는 뜻은 아닙니다. [CReviewOffsetFile.cs:339–356](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L339-L356) [CManualInspectionBackend.cs:1041–1057](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1041-L1057)

### R-04 · 조건부 · 오래된 구멍의 잔차 재사용

raw 토큰이 다르더라도 재가공하지 않고 같은 구멍을 새로 측정한 잔차는 이미 반영한 보정의 효과를 보여주지 않습니다. 이중클릭 방지와 물리적으로 새로운 가공 결과의 구분은 다릅니다. Run/가공 완료시각과 새 측정 계보를 실제 운용에서 확인해야 합니다. 현재 Fine은 범위 밖을 끝값 고정합니다. 내부 다항식 overshoot·동일 Cell/열의 Head 혼합은 별도 수치 검증 대상입니다. [CFineOffsetInterpolator.cs:18–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L18-L89) [CManualInspectionResultProjection.cs:33–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CManualInspectionResultProjection.cs#L33-L76)

### R-05 · 조건부 · 회전 Cell의 Fine 열 식별 전제

설계 Shot의 global X/Y는 Cell 회전을 반영합니다. 현재 CReviewManager는 MatrixColumn을 주입해 global X가 달라도 같은 논리열을 묶지만, 보간축은 global DesignY입니다.90°에서 localY 이동은 globalX로 향하고 같은 논리열의 globalY는 round6에서 중복될 수 있어 helper가 거부합니다. 별도 Workspace 직접 재계산은 MatrixColumn을 주입하지 않아 기존 X fallback 전제도 남습니다. 12/08 당시 실제 기하 계산기와 보간기만 사용한 합성20건 중45° 성공/90° 중복Y 거부를 확인했으며 실기 회전 지원 전체의 합격/불합격으로 확대하지 않습니다. [회전 기하](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CCellPatternCalculator.cs#L224-L247), [현재 열·Y](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L31-L68), [별도 Workspace](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L557-L577).

### R-06 · 높음/활성 Sample 경로 · 증감·총량·Field 검증 연결 누락

**현행 상위 INSPECTION의 Sample 저장 경로가 별도 Controller 코어의30µm 증감·200µm 총량·Field 검증을 호출한다는 근거는 없습니다.**30/200은 별도 `CManualInspectionBackend`가 만든 `ST_MANUAL_LIMITS`이고 Sample의 provider에서 그 backend로 저장하지 않습니다. [CManualInspectionBackend.cs:413–415](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L413-L415)

| 실제 활성 단계 | 확인하는 것 | 이 단계에서 확인하지 않는 것 |
|---|---|---|
| 결과 파일 읽기 | Recipe,Cell/Shot,Head,설계좌표,중복행,finite 결과 |30/200µm,최종 Scanner Field |
| Δ 계산 | 허용 방식,OK·finite,Fine 전점OK,Rough 기준 scope | 최대 증감·누적총량·Field |
| 갱신/누적 미리보기 | 현재 Recipe,latest B,finite F,대상 수 일치,6소수mm |30/200µm,Field 변환/범위 |
| 적용 직전 Sample | 같은 frame 객체,현재 Recipe,진행중 검사/운전 block,COMPLETED | 후보의 수치한계 재검증,source CSV 내용SHA |
| Correction 공통 저장 | source 경로,중복 source 적용 확인,기준 Offset path/SHA | 물리적 Field,Recipe/Setting 전체 재계산 |
| 공통 CSV writer | 유효 Cell/Shot,중복,finite,INITIALIZED면0 |30/200µm,장비/Head/Field |

[CMenuReview.SampleResultEdit.cs:375–418](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L375-L418) [CMenuReview.SampleResultEdit.cs:34–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L34-L82) [CMenuReview.SampleOffsetApply.cs:20–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L83) [CMenuCorrection.cs:2485–2538](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2485-L2538) [CReviewOffsetFile.cs:218–245](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L218-L245) [CReviewOffsetFile.cs:364–408](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L364-L408) [CShotCoordinatePlanBuilder.cs:1213–1258](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1213-L1258)

예를 들어 Δ31µm 또는 B190µm+Δ20µm=F210µm는 finite이고 위 Sample 식으로 계산 가능합니다. 별도 Workspace 한계 검사에 연결되지 않았으므로 이 정책으로 거부된다고 보장할 수 없습니다. 이것은 코드 경로로 확인한 검증 누락이며 이번에 실장비에 값을 적용한 시험이 아닙니다. 하위 제어기의 소프트리밋·출력 포맷이 별도로 거부할 수 있어도 잘못된 final 파일이 저장되지 않도록 하는 검증과는 다릅니다. **정책상30/200과Field를현행UI에서도강제할지 확정하고, 계산·적용·저장 직전의 공통 검증기로 묶어야 합니다.**

최종 writer의 SHA 재검사는 **기존 Offset B**에 대한 보호입니다. 미리보기에 사용한 결과 CSV 자체의 내용SHA나 현재 Setting/Recipe geometry를 다시 계산해 후보와 비교하는 보호까지 같은 기능으로 해석하면 안 됩니다. 명시적 파일을 연 뒤 외부 변경/설정 변경/긴 확인창 대기 시나리오를 별도 검증해야 합니다.

### R-07 · 중간/조건부 · 활성 Init의 저장 이후 운전 가드 실패

Init 시작점에 가드가 전혀 없는 것은 아닙니다. `RunSampleOffsetHistoryActionAsync`는 navigation lock과 SampleReviewBlockReason을 검사합니다. Root가 연결한 blocker는 MANUAL/PM,MAIN Ready,StageRequests/cleanup,Manual MOF/정지확인,Stage/Review 이동,Power/다른 Manual·Correction 작업을 진입 시 확인합니다. [CMenuReview.SampleOffsetApply.cs:86–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L86-L91) [CRootView.cs:2803–2810](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L2803-L2810) [CRootView.cs:1395–1444](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1395-L1444)

그 이후 Init는 `_isReviewOperationRunning`으로 같은 UI의 관련 조작을 막고 비동기 로드·확인창을 거칩니다. 확인 후에는 Recipe ID를 다시 확인하나, Station 운전 상태를 파일 commit까지 예약하는 잠금은 이 함수에 없습니다. 순서는 **새0+INITIALIZED CSV 저장 → Station.InvalidatePreparedReviewOffset → 공용 초기화 관측**입니다. StationManager는 StageRequests를, Process는 Ready/ManualMOF/RequiresStop을 Invalidate 시점에 검사합니다. [CMenuCorrection.SampleOffsetHistory.cs:8–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs#L8-L43) [CStationManager.cs:117–121](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationManager.cs#L117-L121) [CStationProcess.cs:1573–1581](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1573-L1581)

따라서 진입 가드 통과 후 상태가 다른 경로에서 바뀌면 **CSV는 이미 저장됐지만 후속 Invalidate가 예외를 내어 화면은 실패를 안내하는 부분 성공** 가능성이 있습니다. 정상 UI 조작은 여러 blocker로 제한되므로 매번 재현된다고 단정하지 않습니다. UI·호스트·자동화·다른 진입점 사이의 조건부 race이며, 실제 재현 시험은 미실시입니다. 파일의 expected path/SHA lease는 Offset writer 동시성 보호로서 Station 운전 상태의 원자적 예약을 대신하지 않습니다.

보호가 없는 가공 시작으로 과장하지도 않습니다. Process.Start는 준비된 Offset을 검사하고 RunProcessStep에서도 다시 최신 파일 경로/시각을 확인합니다. 변경되면 DoReady를 다시 요구합니다. **이미 실행 중인 processModel이 Init 파일 내용으로 즉시 변경된다는 근거는 없습니다.** 다만 진입 blocker와 저장 완료·준비무효화의 경계를 통합하거나, 적어도 저장 성공 이후의 경고를 실패와 구별해 재시도를 유발하지 않도록 할 필요가 있습니다. [CStationProcess.cs:266–302](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L266-L302) [CStationProcess.cs:561–567](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L561-L567) [CStationProcess.cs:1585–1606](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1585-L1606)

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

이 표는 코드로부터 도출한 **실행할 검증 시나리오**입니다. 이번 정적 검토만으로 실행 통과로 표시하지 않습니다. 이번 검토의 세부 근거·잔건·검증 경계는 run의 `architecture-review.json`에 기록합니다. 이전 c8 검토 기록은 역사 자료로 구분합니다.

## 10. 이전12/02·12/04 실행·확인 기록을 보존

**2026-12-02, 이전 원본 `20f78e62955134bfb69f97bca39bf93ccfaaa30f`**의 별도 검증 Clone에서 ManualInspection 공통 코드4개를 연결한 Core300/300 통과가 기록됐습니다. 합성 값과 fake Field evaluator를 쓴 시험이며 WPF UI·물리 Field·실제 Vision·장비 전체 빌드가 아닙니다. 당시12/04 원본 `1ae1e0ec14397888be6f3d084c575f7c210c34af`에서 이 Core 시험은 재실행하지 않았고 이번 PASS 합산은0입니다. 과거 근거는 Code Ref의 `validation/history/20f78e62955134bfb69f97bca39bf93ccfaaa30f/core-test-summary.json`으로 구분합니다.

**같은12/02 이전 원본20f**의 ControllerHarness는 synthetic Backend/WPF 계약을 쓰는 부분 검사였고, `ST_REVIEW_RESULT_LEVEL_SETTINGS` stub 계약 누락으로 CS0246 세 곳에서 컴파일되지 않았습니다. 이는 당시 생산 프로그램 전체 빌드 실패가 아니며, 당시12/04에 같은 실패를 새로 재현했다는 뜻도 아닙니다. 이번 Controller 시험은 미실행이고 실행 PASS 합산은0입니다. 과거 근거는 `validation/history/20f78e62955134bfb69f97bca39bf93ccfaaa30f/controller-test-summary.json`으로 보존합니다.

당시12/04 담당자는 읽기전용 원본의 diff·호출자·표시 캐시와 실제 저장 경계를 정적으로 추적하고 문서 링크/줄 범위·SVG를 검증합니다. 생성기·모델 원문·오프라인 자료의 이번 도구 검증은 별도 현재 validation 기록을 따르며, 이전 Core300/Controller 결과와 합치지 않습니다. 실행할 시나리오 표와 이번 실제 수행 범위를 구분합니다.
