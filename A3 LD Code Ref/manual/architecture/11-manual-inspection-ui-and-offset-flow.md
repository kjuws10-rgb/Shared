# 11. Manual Inspection 계층: 현행 INSPECTION 화면과 최종 Review Offset

> 기준: `kjuws10-rgb/A3Drilling` · `master` · `20f78e62955134bfb69f97bca39bf93ccfaaa30f` · 2026-12-02. 비교 기준은 `0219666`입니다. 실제 C#/XAML·호출자·소비자를 읽은 정적 해설입니다. 장비·vendor DLL·AeroScript는 실행하지 않았습니다.

**현재 화면의 버튼이 어느 객체를 호출하는지부터 구분해야 합니다.** 현행 INSPECTION은 `CManualInspectionSampleView + CMenuReview provider`가 주 조작 경로입니다. 기존 `CManualInspectionController/Workspace`의 B+Δ·Cell Init·10회 Undo API도 소스에 남지만, 그것을 현재 화면의 모든 버튼 동작으로 설명하면 틀립니다.

![현행 INSPECTION에서 결과와 최종 보정을 연결하는 길](diagrams/11-manual-inspection.svg)

## 1. 현재 탭과 객체 구성

현재 Correction/Review 탭은 **SIMPLE0 / BEAM INSPECTION1 / INSPECTION2**입니다. 2번은 `CManualInspectionSampleView`이며 Controller를 DataContext로, `CMenuReview`를 `InspectionPreviewProvider`로 받습니다. [실제 XAML 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CCorrectionView.xaml#L254-L264), [선택 탭별 준비 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L615-L648)

| 객체 | 현행 역할 | 혼동하면 안 되는 부분 |
|---|---|---|
| `CManualInspectionController` | Recipe/Run·실제 점·Cell 경계·최종 CSV·변경 알림 Snapshot 공급 | 이 객체를 DataContext로 받는다고 모든 명령이 ExecuteAsync로 가는 것은 아님 |
| `CManualInspectionSampleView` | 현재 주 화면. 검사 조건·결과/Offset 지도·산포·결과 편집·적용 미리보기 | provider로 검사와 결과 파일/보정 작업 요청 |
| `CMenuReview` provider | Sample Plan·실측·재검사·결과 revision·Direct/Rough/Fine 계산·갱신/누적 미리보기 | 공통 Correction writer에 최종 CSV 쓰기를 위임 |
| `CMenuCorrection` | 공유 파일/Manager 주입, guard, 결과 기반 writer, Init/롤백, 기존 Review와 연결 | 기존 결과 패널과 새 Sample UI는 별도 상태 객체 |
| `CManualInspectionView` | 별도 XAML/코드와 기존 Controller API를 쓰는 구현이 남아 있음 | 현행 CCorrectionView에는 이 Control이 배치되지 않음 |
| `CManualInspectionReviewViewerWindow` | 현재 REVIEW VIEWER 팝업. provider의 도면·Shot·카메라 표시 | CManualInspectionView를 띄우는 팝업이 아님 |

[Controller 구독과 Snapshot 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L200-L245), [provider로 검사 시작](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L967-L984), [provider의 파일/저장/Init·롤백 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L428-L444), [별도 Viewer 생성](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1061-L1098).

직접 참조와 XAML 조립을 추적한 구분입니다. 미참조 Control이 존재한다는 이유로 모든 reflection/외부 동적 생성까지 실행 불가능하다고 판정한 것은 아닙니다.

## 2. Δ·B·F와 화면의 두 지도

| 이름 | 의미 | 단위 |
|---|---|---|
| Δ | 검사 결과에서 계산한 보정량. Direct는 OK 측정편차 1:1, Rough/Fine은 투영/보간 | 계산 표시 DESIGN µm, 파일로 갈 때 mm |
| B | 최신 모델 Review Offset CSV의 기존 최종 보정 | 파일 DESIGN 또는 legacy SCANNER mm, UI에서 DESIGN µm 환산 |
| F | 적용하려는 새 최종값 | **갱신: F=Δ / 누적: F=B+Δ** |

현행 화면은 결과 지도와 현재 Review Offset 지도를 별도로 만듭니다. 결과 지도는 실제/편집 결과 또는 계산한 Δ 미리보기이고, Offset 지도는 저장된 F 또는 사용자가 고른 갱신/누적 미리보기입니다. 제목도 `검사 결과`·`계산된 OFFSET`, `현재 REVIEW OFFSET`·`갱신/누적 OFFSET 미리보기`로 바뀝니다. 파일명은 실제 최종 파일 또는 미리보기의 기준 파일을 표시합니다. [별도 결과·Offset 투영](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1140-L1159), [지도·산포의 별도 모집단](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1206-L1236), [지도 제목·파일 출처](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1251-L1288)

저장된 F만으로 과거 원측정 Δ를 복원하지 않습니다. `CManualInspectionUiPoint`의 실제 측정 이력은 유효 WorkingΔ가 있어야 합니다. Offset 산포를 위해 F를 별도 표시용 점으로 바꾸는 처리는 결과 원본을 수정하거나 새 raw 증거를 만드는 작업이 아닙니다. [편차·측정 이력 계약](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionUiContract.cs#L92-L113), [Offset 전용 산포 투영](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1526-L1555)

## 3. 처음 모델을 읽는 순서

Root는 `PrepareInitialProcess`로 실제 모델을 준비한 뒤 Controller `EnsureLoaded`를 호출합니다. 선택 Recipe/Run·Stage/Vision 모드·최신 CSV를 읽고 실제 Review Plan과 Shot 좌표를 만들어 화면 Snapshot을 제공합니다. 시작 시 저장 보정을 읽었다고 새 측정/보정이 자동 적용되는 것은 아닙니다. [준비 후 최종값 선로딩](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/CRootView.cs#L1624-L1641), [선택 Recipe·기판·최종 CSV](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L208-L248), [Beam·실제 좌표 계획](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L280-L301)

Controller의 저장 사본은 최종 CSV의 경로·시각·SHA·값/Init 상태를 갖습니다. 같은 Recipe/Run/좌표 서명인지 확인하며 작업 Draft와 별도로 유지합니다. 현행 SampleView는 이 Snapshot의 점·Cell 배치·파일 정보를 사용하고, 검사 실행/결과 편집은 provider로 보냅니다. [최종 저장 사본 수용](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L184-L202), [활성 adapter와 분리한 최종값 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L757-L839), [실제 Snapshot 소비](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L234-L270)

## 4. 현행 검사·결과 편집 경로

```mermaid
sequenceDiagram
 participant V as 현행 SampleView
 participant P as CMenuReview provider
 participant R as 기존 Review·Stage
 participant F as 결과 CSV
 V->>P: StartSampleReview(조건·Recipe·Run)
 P->>R: 실제 Plan·장비 guard·검사
 R-->>P: 응답·진행·판정
 P->>F: 측정 결과 저장
 P-->>V: 결과 파일 경로
 V->>P: OpenSampleResult
 P-->>V: 결과 Frame·설계좌표 µm
 V->>P: 편집/복사/재검사 요청
 P->>F: 원본 유지·새 결과 Revision
 P-->>V: 새 Frame
```

실제 주 화면의 우클릭은 이동만, 이동 후 검사, 결과 수기 입력, 판정 NG/OK 변경, 복사 기준 Shot 지정 및 X/Y/X/Y 복사를 제공합니다. 이 작업은 **결과 revision을 만드는 단계**이며 최종 Offset 적용 단계와 다릅니다. [현행 우클릭 동작](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L12-L101), [검사와 결과 열기](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L967-L984)

대표 결과 복사는 선택한 축의 숫자를 복사하지만 **대상의 판정은 유지**합니다. 판정 변경은 별도 메뉴입니다. 유한 X/Y가 있는 결과를 기준으로 쓰며, 없는 반대축을 유지해야 하는 X-only/Y-only 복사는 거부합니다. 이전 Controller의 “편차와 판정을 함께 stage 복사”와 다릅니다. [X/Y 복사와 대상 Judge 보존](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L131-L158), [복사 확인·판정 별도 변경](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L69-L101)

결과 편집은 이전 파일을 덮어쓰는 대신 새 revision으로 저장하고 그 Frame을 다시 엽니다. 현재 Replica/Run과 파일의 위치·Head·Beam·설계 기준은 provider의 파일 읽기 경로에서 검사합니다. Raw/편집 숫자·판정이 모두 같은 의미라고 가정하지 않습니다.

## 5. 현행 OFFSET 계산 → 갱신/누적 미리보기 → 적용

1. 완료 결과에서 계산 방식을 고릅니다. 원래 Rough/Fine 결과에는 그 방식과 1:1을 선택할 수 있습니다.
2. Direct는 유효 OK 편차만 1:1 계산합니다. Rough는 Head 또는 Head+Cell 그룹에 기준 Shot이 여러 개면 거부합니다. Fine은 모든 입력 결과가 유효 OK여야 보간합니다.
3. 계산 직후 최종 write preview는 비어 있습니다. 사용자가 **갱신** 또는 **누적** 미리보기를 별도로 선택해야 적용 버튼이 활성화됩니다. 자동으로 어느 한 방식이 선택되는 구조가 아닙니다.
4. 갱신은 해당 대상의 B를 더하지 않고 F=Δ, 누적은 초기화되지 않은 B를 읽어 F=B+Δ입니다. 계산 대상 외 기존행은 유지합니다. 저장 정밀도와 같은 mm 소수 6자리로 미리보기를 만듭니다.
5. 적용 확인창 후 provider/Frame/미리보기 identity를 다시 확인합니다. provider는 현재 선택 Recipe·검사 잠금·운전 차단·완료 결과를 검사한 뒤 공통 writer를 호출합니다.

[Direct/Rough/Fine 계산 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L34-L83), [버튼 활성·계산 방식](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L26-L50), [계산 후 write preview 초기화](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L63-L68), [미리보기·확인·적용](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L107-L179), [F 계산과 현재 기준 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L82).

예를 들어 B=(4,-1)µm, 계산 Δ=(2,-3)µm이면 갱신 F=(2,-3), 누적 F=(6,-4)µm입니다. **최종 F와 측정 Δ가 다르다고 저장 실패는 아닙니다.** 숫자는 설명용 합성 예시입니다.

공통 writer는 결과 파일 경로의 기존 적용이력을 확인합니다. 이전 적용이 있으면 경고와 명시적 중복 허용을 받을 수 있습니다. 따라서 현행 SAMPLE 경로를 기존 Controller의 per-raw token 소비·강제 재적용 금지 경로와 같다고 설명하지 않습니다. 예상 latest basis를 writer에 함께 보내 동시 변경을 차단하는 것은 공통입니다. [결과 출처 중복 확인·basis 확인 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2470-L2527)

## 6. 현행 OFFSET INIT와 롤백

현행 Sample의 `OFFSET INIT`은 **선택 모델 전체**를 대상으로 합니다. 기존 최종 CSV의 숨은 행과 현재 Plan의 모든 Shot을 합친 뒤 `X/Y=0 + IsMeasurementOffsetInitialized=true`의 새 파일을 만듭니다. 모델을 재확인하고 `SaveNewIfLatestUnchanged`로 저장한 뒤 기존 준비 모델을 무효화하고 다른 보정 화면에 Init 상태를 알립니다. [현행 모델 전체 Init](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs#L8-L48), [공유 초기화 통지](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L4465-L4472)

숫자 0은 계산 중립값이며 측정 오차 0의 증거가 아닙니다. `STATE=INITIALIZED`를 Parameter에 전달하며, 실제 측정으로 저장한 0은 `MEASURED`와 구분합니다. [측정값 없음과 실제 0의 구분](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1191-L1227)

현행 `OFFSET 롤백`은 기존 `ExecuteReviewOffsetRollback`을 호출합니다. 최신 파일을 Rollback 보관 폴더로 이동하여 이전 파일을 다시 활성화하며, 이전 파일이 없으면 보정 없음으로 돌아갑니다. DoReady 재실행이 필요합니다. **기존 Workspace의 10회 Undo/Redo UI라고 부르면 안 됩니다.** [공유 이력 동작](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L85-L92), [현재 파일 롤백 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L4278-L4344)

## 7. 저장값을 다른 화면·새 Script와 공유하는가

```mermaid
flowchart LR
 A[현재 SAMPLE 결과] --> C[Direct/Rough/Fine Δ]
 C --> M[갱신 또는 누적 미리보기]
 M --> W[공통 writer: basis 확인·새 CSV]
 W --> F[모델 최신 Review Offset]
 F --> S[Manual Controller 최종 사본]
 S --> V[현재 OFFSET 지도·산포]
 F --> O[Monitor·Recipe overlay]
 F --> P[다음 DoReady·좌표 계획·새 A1 Script]
```

저장 완료는 `RefreshManualInspectionAfterReview`로 연결됩니다. Controller는 외부 결과/최종값을 읽어 Snapshot을 갱신하고 SampleView의 Changed 구독이 화면을 새로 그립니다. 다만 미완료 측정·미적용 후보/명시 파일 작업을 보존하기 위해 전체 sync를 지연할 수 있습니다. 파일 변경 순간에 모든 작업 상태를 강제로 대체하는 구조는 아닙니다. [기존 Review 완료 알림](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L546-L566), [최종 저장 뒤 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2501-L2527), [지연·보존 동기화](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L302-L359)

Monitor와 Recipe는 저장 CSV를 불변 사본으로 읽어 Parameter 복사본에만 합칩니다. 편집행이 별도 최종 보정 저장소로 바뀌지 않습니다. Monitor는 원본 저장값의 DESIGN µm와 선택 축/Scale를 반영한 mm 기여분을 함께 구분합니다. [모델·SHA·표시 사본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L10-L51), [원값과 적용 기여분](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4318-L4358), [Recipe 표시 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L723-L770)

Station은 DoReady에서 최신 CSV를 합칩니다. 기존 준비 모델은 파일 경로·SavedAt 또는 invalidated 상태가 달라지면 재준비를 요구합니다. 이미 만든 Script의 숫자를 지도 갱신만으로 즉시 바꾸는 방식이 아닙니다. Station의 외부 수정 비교가 내용 SHA까지 검사하는 것은 아닙니다. [실행 합성·준비 모델 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Station/CStationProcess.cs#L1528-L1600)

## 8. 외부 결과·파일·단위·성능 경계

Controller가 자동 투영하는 결과는 같은 모델뿐 아니라 알려진 기판·생성/가공 후 시각·Shift·Stage/Vision 모드·Head·설계 위치까지 확인합니다. 미측정·RETAINED·불일치 행은 자동 live 근거로 승격하지 않습니다. 반면 사용자가 직접 연 파일은 명시적 입력으로 별도 검사합니다. [자동 결과 투영](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L33-L83), [명시 파일·Init 시각·출처](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L323-L395)

Controller의 최종 CSV export API는 권위 파일을 SHA 검사 후 원문 바이트로 복사합니다. JSON bundle은 schema v2·DESIGN Review mm·SCANNER 최종좌표 mm이며 보호 설정은 참고용입니다. 이 API가 남아 있다는 사실과 현재 Sample UI의 파일 메뉴 노출은 구분합니다. UI 프로젝트 버전 `2026.11.30.0`과 Bundle ProgramVersion 상수 `11.26.0`도 별개입니다. [최종 원문 export](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L644-L690), [bundle schema와 보호 정책](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L74-L99), [native 버전](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Drilling.UI.csproj#L17-L22)

파일 watcher는 기본 650ms 뒤 변경 표식만 보냅니다. Controller의 직접 작업은 매 응답을 기록하고 화면 Publish만 80ms로 묶으며, 전체 결과 reload를 매 동작 뒤에 붙이지 않습니다. 현행 SampleView도 Changed를 Dispatcher에 한 번만 예약하고 결과-only 갱신·Point cache를 사용합니다. 실제 장치 지연과 대형 기판 성능은 별도 계측 대상입니다. [watcher](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L18-L61), [reload 분리](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L595-L607), [worker 보관·표시 throttle](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1635-L1686), [현행 UI 변경 알림](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L208-L232)

지도·산포 Control은 현재 화면과 기존 화면에서 공유됩니다. Ctrl 휠·범위 선택·Cell 비례 라벨·500ms blink·Auto/고정/Zoom 축 기능은 Control 구현에서 확인되지만, 실제 어떤 선택/동작 메뉴를 주는지는 호출 View가 정합니다. 현재 Sample의 결과/Offset Map.Configure와 context-menu factory를 함께 봐야 합니다. [공유 지도 조작·타이머](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L188-L218), [비례 라벨](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1049-L1089), [공유 산포축](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L184-L249), [실제 Map·Scatter 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1206-L1236)

## 9. 소스에 남은 기존 Controller/Workspace API의 범위

아래 기능은 실제 구현되어 있지만 **현재 Sample 버튼 경로와 분리하여 읽습니다.** 현재 XAML 직접 배치와 `ExecuteAsync` 호출 여부를 먼저 확인해야 합니다.

| 기존 API | 구현된 계약 | 현행 Sample과의 차이 |
|---|---|---|
| Controller BulkApply | 현재/선택 Cell, 실측·대표 Δ를 B+Δ, 한 저장·한 Undo Revision | Sample은 갱신/누적을 사용자가 선택 |
| Controller CopyReference | Δ/판정을 stage 복사, CSV는 Bulk 때 저장 | Sample은 결과 X/Y 새 revision·대상 판정 유지 |
| Controller InitializeOffsets | 현재 Cell의 최종 저장행까지 값 없음으로 저장 | Sample Init은 모델 전체 |
| Controller Undo/Redo | 최대10회 상태복원도 새CSV 저장·readback | Sample은 기존 최신 파일 롤백 |
| Controller Measure/Locate | 한 점 stationary feedback 검증, 찾기는 ±0.0005mm 일치만 | Sample은 provider의 이동/재검사·별도 Viewer 경로 |
| Controller per-raw reservation | Run+point+raw의 소비 기록으로 중복 누적 제한 | Sample 공통writer는 결과 파일 중복을 경고 후 명시 허용할 수 있음 |
| Controller 최종 export/JSON 복구 | SHA 원문·보호값 참고·세션/Recovery | 해당 API 존재와 현재 파일 버튼 노출은 별개 |

[기존 Init·복사·Bulk](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1110-L1247), [기존 저장·Undo/Redo](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1305-L1372), [기존 현재 위치 API](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L841-L899), [기존 reservation·CAS 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L982-L1070).

기존 Field helper는 F를 0.001mm로 반올림해 검사하지만 실제 Builder는 더 세밀한 CSV 수치를 소비합니다. 경계에서 약0.5µm/축 차이가 날 수 있고 X폭을 양축에 쓰는 전제도 있습니다. 이것이 곧 현행 Sample writer가 그 helper를 항상 호출한다는 뜻은 아닙니다. [Review 전문 교차검토](../review/08_ManualInspection_최종보정_연결.md)의 조건부 위험과 적용 경로를 함께 봅니다. [Field helper](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L61-L83), [실제 세밀한 값 소비](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L263-L281)

## 10. 위험도별 추가 확인

| 우선순위 | 확인 시나리오 | 확인할 결과 |
|---|---|---|
| 높음 · 현행 UI 연결 | Sample 화면의 계산·갱신·누적·적용·Init·롤백 각각 호출 추적 | 기존 Bulk/Undo 테스트로 다른 버튼을 검증했다고 오인하지 않기 |
| 높음 · 수치·한계 | 큰 수동 입력·Field 끝·직사각 Field·음수/비100% Scale | 실제 Sample writer 경로에 필요한 Field/총량 검증이 어떤 층에 있는지 별도 확인. 기존 Controller 한계 검사를 자동 상속했다고 가정하지 않음 |
| 높음 · 보정 반복 | 같은 구멍 새 token·같은 결과 경로 재적용·수정 revision 재적용 | 새 가공 뒤 잔차인지 운영 검증, 중복 허용 확인과 실제 F 일치 |
| 높음 · Init/롤백 | 선택 Cell 화면에서도 Sample Init, 최신/유일 파일 롤백 | 모델 전체 Init 범위 안내·이전 파일·다른 보정 종류 보존·DoReady 재준비 |
| 높음 · 공유 상태 | 적용→Manual Offset Map→Monitor 원값→새 DoReady/Script | 같은 파일 SHA·Cell/Shot·단위·Scale·계산/실행 회차 일치 |
| 높음 · 동시성·종료 | 확인창 중 모델/최종 파일 변경·쓰기 실패·저장 뒤 통지 실패 | basis 검사·실제 commit 상태, 재클릭 중복 적용 오판 방지 |
| 중간 · 결과 편집 | 복사 X/Y와 판정 변경·NG·빈 반대축 | 원결과 보존, 대상 판정 유지, 유효 OK만 계산 |
| 중간 · UI 성능 | 대형 기판·다수 파일·검사 진행·줌/축/토글 | 실제 응답시간·Frame/point 캐시·진행 표시. 500ms 타이머는 실시간 성능 보증 아님 |
| 중간 · 메타 | native버전과bundle버전, legacy 모드/Init 없는 CSV | 계보·형식·표시를 구분하고 자동 새 raw로 승격하지 않기 |

본 담당은 새 빌드/테스트 실행 없이 현재 source와 Harness assertions를 읽었습니다. 기존 `StartupFinalOffsets`, `RefreshScope`, `MonitorFinalConsistency`, `RepresentativeApplyCsv`는 특정 Controller/FakeBackend/seam 검증이며 현행 SampleView 전체 E2E나 장비 guard 검증이 아닙니다. 특히 RepresentativeApplyCsv는 production SaveCore 장비 소유 부분을 합성 writer로 바꾼다고 명시합니다. [합성 seam 한계](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L9-L24), [갱신 횟수 회귀](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L15-L120)

통합 담당의 별도 검증 Clone에서는 순수 Core 회귀300/300 통과를 보고했습니다. ControllerHarness 기본stub(`UseActualAssemblies=false`)은 `ST_REVIEW_RESULT_LEVEL_SETTINGS` 계약 누락으로 CS0246 3건이 발생해 빌드되지 않았습니다. 이는 검증 공백이며 원본 설비 정식 빌드 결과와 구분합니다. 최종 보고의 실제 명령·로그를 기준으로 해석합니다.

운영 CSV/Recovery JSON 실제 레코드·접속값·인증정보는 포함하지 않았습니다. 이 설명은 원본 주석 패치·모델 가중치 학습·Offline Studio 재색인 완료가 아닙니다.

다음 읽기: [01 실제 UI 조립](01-startup-and-composition.md), [02 저장 계약](02-recipe-settings-and-csv.md), [03 좌표·Script](03-coordinate-script-and-mof.md), [06 동시성](06-threading-snapshots-and-logs.md), [Review 코어](../review/08_ManualInspection_최종보정_연결.md).
