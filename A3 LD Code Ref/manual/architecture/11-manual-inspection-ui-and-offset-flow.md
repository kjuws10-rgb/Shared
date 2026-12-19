# 11. Manual Inspection 계층: 현행 INSPECTION 화면과 최종 Review Offset

## 문서 12.19.0 · Ver 12.18.0

레시피 교체로 컨트롤러가 종료되면 기존 읽기와 늦은 화면 갱신을 막습니다. 저장한 값의 재확인은 현재 컨트롤러의 수명에 묶입니다. [전환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L238-L249) · [결과 대조](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L288-L332) · [저장 후 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1448-L1476)

[장치 송신과 실제 응답](12-18-devices.md) · [Monitor와 검사 화면 갱신](12-18-monitor.md)

## 이전 문서 12.18.0 · Ver 12.17.0

Manual MOTION의 보조축을 0으로 설정해도 Manual Inspection의 측정 편차나 최종 Review Offset은 지워지지 않습니다. 변경된 명령은 엔코더 축을 대조해 자동화 관리자에 전달합니다. [명령 대상과 실행](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L109-L160)

[수동 보조축 0 확인](12-17-aux-zero.md) · [MELSEC 현재값과 재조회](12-17-monitor.md)

## 12.16.0 · 수동 Shift와 적용 범위

검사 시 마지막 성공 MOF의 Shift를 선택하면 검사 목표가 달라질 수 있습니다. 이 이력은 레시피별 최종 Review 보정 F 및 다음 수동 REL에 사용할 기억값과 따로 관리합니다. 이력과 현재 레시피가 둘 다 알려져 서로 다르면 사용을 막고, 과거 기록의 레시피를 모르는 경우에는 경고를 확인합니다. 현재 기판이 생성되기 전의 완료 기록도 자동 연결 시 구분합니다. [선택 진입](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L35-L47) · [레시피 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L19-L41) · [기판 시각 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1415-L1428).

[수동·자동 흐름도와 검증 시나리오](12-16-process.md)

> 최신 원본 기준: **2026-12-19 · master Ver12.18.0 · `f5126ea4caf51660a4c20e40aceaacddb32e705d`**. 아래 수동 소스 추적과 자동 구문 설명을 구분합니다.

## 12.11.1 변경 이력 · Native 자동 계산·결과 작업·적용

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


## 12/08 도입 · 현재 유지 계약: 검사 불가 사유를 미리보기와 실행에 함께 전달

현재 SAMPLE의 Fine 미리보기는 일반 Fine builder가 반환한 ValidationMessage를 별도 필드에 보관합니다. 마스킹 없는 실행 가능 행이 부족하면 대상0개와 구체 사유를 표시합니다. 실행 전에는 대상0개에서 이 사유를 우선 설명하고, 확인 후 RunPlan 재생성에서도 같은 검증을 다시 수행합니다. UI 미리보기만 경고하고 실행은 과거 대상대로 계속 보내는 방식이 아닙니다. [미리보기 오류 필드](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L90-L98) · [사유 생산과 빈 대상](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L390-L414) · [시작 전 사유](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L25-L35) · [RunPlan에서 재확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L231-L242)

View는 편집 상태가 아닐 때 Cell 기준 설명/Tooltip에 검사 사유를 표시합니다. 결과 편집 중에는 미리보기 사유를 결과값 설명으로 덮지 않습니다. 기존 수동 Fine 화면도 ValidationMessage가 있으면 계획·Lines를 비우고 Running=false와 상태 사유를 공개합니다. 단순 label 추가만도 아니며, 대표값 복제·상태 승계·갱신/누적 저장 수식을 이번에 새로 바꾼 것은 아닙니다. [검사 사유의 표시 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1430-L1446) · [별도 수동 Fine 소비자](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6498-L6522)

Fine 보간은 CReviewManager가 logical MatrixColumn을 넣는 경로와 별도 Workspace가 DesignX fallback을 유지하는 경로를 분리합니다. 외부 Y에는 edge clamp, 내부에는 기존 다점 Lagrange가 적용됩니다. 좌표·회전·Masking 경계는 [03장](03-coordinate-script-and-mof.md)과 Review 상세장을 따릅니다. 12/04 도입의 보이는 지도/산포만 Configure, Ctrl 휠·다중선택·pan·대표값/판정 상태·Δ/B/F 구분은 유지합니다.

환경루트가 바뀌면 저장된 최종 Review F와 적용 이력·과거 Manual MOF 성공 Shift가 다른 저장소를 가리킬 수 있으므로, 검사 사유가 없는 화면을 보여 준다는 이유만으로 이전 조건이 복원됐다고 판단하지 않습니다. 모델/Setting 변경 직후 확인-실행 사이 대상 재검증, 사유 해소 후 재선정, 결과 편집 중 전환,0선 후속의 별도 규칙을 시험해야 합니다. 이번 정적 추적은 WPF 실행·장비 동작 검증이 아닙니다. 본문에 보존한12/02·12/04 시험 설명은 과거 원본의 기록이며 이번12/08 PASS에 합산하지 않습니다.

## 2026-12-04 추가: 보이는 화면과 현재 조작 부분만 갱신합니다

이번 변경은 기존 SampleView의 측정/편집/최종 보정 경로를 유지하면서 표시 작업을 줄입니다. 숨겨진 View의 Controller Changed와 provider 결과 알림은 지도 갱신을 생략하고, 다시 Loaded·Visible이 되면 Refresh가 현재 상태를 가져옵니다. Controller Changed의 worker→Dispatcher 병합과 provider의 결과 전용 이벤트는 서로 다른 생산자입니다. provider는 기존 DispatcherTimer의 측정 표시 flush를 사용하며 새 IsVisible 검사는 측정·결과 저장 취소 조건이 아닙니다. [재표시·provider](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L125-L187), [Controller Changed](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L254-L294), [결과 전용 알림](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L596-L599), [provider flush](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L195-L228).

| 표시 상태 | 이번 Configure 대상 | 다시 선택/펼칠 때 |
|---|---|---|
| 결과 Matrix | ResultMap만 | 같은 모드 재선택 생략, Scatter로 바꾸면 최신 결과 재구성 |
| 결과 Scatter | ResultScatter만 | 첫 진입 축 기본값 초기화와 이후 축 상태 유지 확인 |
| Offset 접힘 | OffsetMap/OffsetScatter 모두 생략 | 펼칠 때 RefreshMaps로 현재 저장 F 표시 |
| Offset Matrix | 펼침 상태의 OffsetMap만 | Scatter로 바꾸면 최신 Offset 산포 재구성 |
| Offset Scatter | 펼침 상태의 OffsetScatter만 | Matrix로 바꾸면 최신 Offset 지도 재구성 |
| 결과-only 알림 | 선택된 결과 표시만 | Offset 데이터까지 불필요하게 다시 Configure하지 않음 |

[모드·접기 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L764-L795), [결과 타일 마스크](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1302-L1329), [보이는 표면만 Configure](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1364-L1416).

결과 편집 모드의 빈 Fine 행 마스크 타일 덧붙이기도 Matrix에서만 합니다. Scatter는 실제 결과 점을 사용합니다. 이 표시 생략 때문에 측정 목표나 보정 범위가 바뀌었다고 설명하지 않습니다. 같은 Δ·B·F, 모델·회차·Cell/Shot·Init 상태를 유지하면서 표면만 바꾸는지 검증해야 합니다.

지도는 선택·focus와 hover/drag를 별도 retained overlay로 그립니다. Ctrl휠·범위선택·Alt 이동·방향키·우클릭 메뉴 같은 기존 조작 의미는 호출 View가 정하며, overlay 분리 자체가 새 측정·보정 명령을 보내지 않습니다. 드래그 도중 snapshot/가시점/형상이 바뀌면 기존 취소·pan 복귀를 유지합니다. [변경 중 gesture 정리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L289-L347), [선택·포인터 overlay](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L1013-L1072), [gesture 갱신·완료](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L1567-L1623), [취소](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L1845-L1860).

검증 순서는 **현재 결과/최종값 확인 → 화면 숨김 → 새 결과 또는 보정 저장 → 재표시 → Matrix/Scatter 왕복 → Offset 접기/펼치기 → 선택/우클릭/확대/이동**입니다. 같은 점 키·NG/미측정·Init 상태·단위·대표값·실제 요청 count와 파일 변경 여부를 대조합니다. 대량 타일의 실제 FPS·메모리와 전 WPF E2E는 별도 실행 시험입니다.

> 최초 작성은 2026-12-04 · 당시 비교 기준은 `20f78e62955134bfb69f97bca39bf93ccfaaa30f`입니다. 아래 활성 소스 링크는 현재 master `f5126ea4caf51660a4c20e40aceaacddb32e705d`로 대조했습니다. 실제 C#/XAML·호출자·소비자를 읽은 정적 해설입니다. 장비·vendor DLL·AeroScript는 실행하지 않았습니다.

**현재 화면의 버튼이 어느 객체를 호출하는지부터 구분해야 합니다.** 현행 INSPECTION은 `CManualInspectionSampleView + CMenuReview provider`가 주 조작 경로입니다. 기존 `CManualInspectionController/Workspace`의 B+Δ·Cell Init·10회 Undo API도 소스에 남지만, 그것을 현재 화면의 모든 버튼 동작으로 설명하면 틀립니다.

![SAMPLE Fine 검증 사유와 보정 적용의 분리](diagrams/11-manual-inspection.svg)

## 1. 현재 탭과 객체 구성

현재 Correction/Review 탭은 **SIMPLE0 / BEAM INSPECTION1 / INSPECTION2**입니다. 2번은 `CManualInspectionSampleView`이며 Controller를 DataContext로, `CMenuReview`를 `InspectionPreviewProvider`로 받습니다. [실제 XAML 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CCorrectionView.xaml#L268-L278), [선택 탭별 준비 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L616-L656)

| 객체 | 현행 역할 | 혼동하면 안 되는 부분 |
|---|---|---|
| `CManualInspectionController` | Recipe/Run·실제 점·Cell 경계·최종 CSV·변경 알림 Snapshot 공급 | 이 객체를 DataContext로 받는다고 모든 명령이 ExecuteAsync로 가는 것은 아님 |
| `CManualInspectionSampleView` | 현재 주 화면. 검사 조건·결과/Offset 지도·산포·결과 편집·적용 미리보기 | provider로 검사와 결과 파일/보정 작업 요청 |
| `CMenuReview` provider | Sample Plan·실측·재검사·결과 revision·Direct/Rough/Fine 계산·갱신/누적 미리보기 | 공통 Correction writer에 최종 CSV 쓰기를 위임 |
| `CMenuCorrection` | 공유 파일/Manager 주입, guard, 결과 기반 writer, Init/롤백, 기존 Review와 연결 | 기존 결과 패널과 새 Sample UI는 별도 상태 객체 |
| `CManualInspectionView` | 별도 XAML/코드와 기존 Controller API를 쓰는 구현이 남아 있음 | 현행 CCorrectionView에는 이 Control이 배치되지 않음 |
| `CManualInspectionReviewViewerWindow` | 현재 REVIEW VIEWER 팝업. provider의 도면·Shot·카메라 표시 | CManualInspectionView를 띄우는 팝업이 아님 |

[Controller 구독과 Snapshot 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L222-L298), [provider로 검사 시작](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1090-L1116), [provider의 파일/저장/Init·롤백 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L428-L444), [별도 Viewer 생성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1205-L1247).

직접 참조와 XAML 조립을 추적한 구분입니다. 미참조 Control이 존재한다는 이유로 모든 reflection/외부 동적 생성까지 실행 불가능하다고 판정한 것은 아닙니다.

## 2. Δ·B·F와 화면의 두 지도

| 이름 | 의미 | 단위 |
|---|---|---|
| Δ | 검사 결과에서 계산한 보정량. Direct는 OK 측정편차 1:1, Rough/Fine은 투영/보간 | 계산 표시 DESIGN µm, 파일로 갈 때 mm |
| B | 최신 모델 Review Offset CSV의 기존 최종 보정 | 파일 DESIGN 또는 legacy SCANNER mm, UI에서 DESIGN µm 환산 |
| F | 적용하려는 새 최종값 | **갱신: F=Δ / 누적: F=B+Δ** |

현행 화면은 결과 지도와 현재 Review Offset 지도를 별도로 만듭니다. 결과 지도는 실제/편집 결과 또는 계산한 Δ 미리보기이고, Offset 지도는 저장된 F 또는 사용자가 고른 갱신/누적 미리보기입니다. 제목도 `검사 결과`·`계산된 OFFSET`, `현재 REVIEW OFFSET`·`갱신/누적 OFFSET 미리보기`로 바뀝니다. 파일명은 실제 최종 파일 또는 미리보기의 기준 파일을 표시합니다. [별도 결과·Offset 투영](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1289-L1319), [지도·산포의 별도 모집단](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1364-L1416), [지도 제목·파일 출처](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1426-L1465)

저장된 F만으로 과거 원측정 Δ를 복원하지 않습니다. `CManualInspectionUiPoint`의 실제 측정 이력은 유효 WorkingΔ가 있어야 합니다. Offset 산포를 위해 F를 별도 표시용 점으로 바꾸는 처리는 결과 원본을 수정하거나 새 raw 증거를 만드는 작업이 아닙니다. [편차·측정 이력 계약](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionUiContract.cs#L94-L115), [Offset 전용 산포 투영](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1715-L1744)

## 3. 처음 모델을 읽는 순서

Root는 `PrepareInitialProcess`로 실제 모델을 준비한 뒤 Controller `EnsureLoaded`를 호출합니다. 선택 Recipe/Run·Stage/Vision 모드·최신 CSV를 읽고 실제 Review Plan과 Shot 좌표를 만들어 화면 Snapshot을 제공합니다. 시작 시 저장 보정을 읽었다고 새 측정/보정이 자동 적용되는 것은 아닙니다. [준비 후 최종값 선로딩](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1680-L1699), [선택 Recipe·기판·최종 CSV](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L208-L248), [Beam·실제 좌표 계획](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L280-L315)

Controller의 저장 사본은 최종 CSV의 경로·시각·SHA·값/Init 상태를 갖습니다. 같은 Recipe/Run/좌표 서명인지 확인하며 작업 Draft와 별도로 유지합니다. 현행 SampleView는 이 Snapshot의 점·Cell 배치·파일 정보를 사용하고, 검사 실행/결과 편집은 provider로 보냅니다. [최종 저장 사본 수용](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L268-L286), [활성 adapter와 분리한 최종값 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L769-L867), [실제 Snapshot 소비](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L266-L319)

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

실제 주 화면의 우클릭은 이동만, 이동 후 검사, 결과 수기 입력, 판정 OK 변경(현재 우클릭), 복사 기준 Shot 지정 및 X/Y/X/Y 복사를 제공합니다. 이 작업은 **결과 revision을 만드는 단계**이며 최종 Offset 적용 단계와 다릅니다. [현행 우클릭 동작](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L83-L177), [검사와 결과 열기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1090-L1116)

X/Y 단축 복사는 대상 판정을 유지하고 X/Y/결과값 복사는 기준 판정도 승계합니다. 현재 판정 메뉴는 OK이며 provider는 OK/NG를 받습니다. 유한 X/Y가 있는 결과를 기준으로 쓰며, 없는 반대축을 유지해야 하는 X-only/Y-only 복사는 거부합니다. 이전 Controller의 “편차와 판정을 함께 stage 복사”와 다릅니다. [축 단축 복사·XY 판정 승계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L133-L161), [복사 확인·판정 별도 변경](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L142-L177)

결과 편집은 이전 파일을 덮어쓰는 대신 새 revision으로 저장하고 그 Frame을 다시 엽니다. 현재 Replica/Run과 파일의 위치·Head·Beam·설계 기준은 provider의 파일 읽기 경로에서 검사합니다. Raw/편집 숫자·판정이 모두 같은 의미라고 가정하지 않습니다.

## 5. 현행 OFFSET 계산 → 갱신/누적 미리보기 → 적용

1. 완료 결과의 Native 방식으로 자동 계산하며 Rough/Fine에서 1:1 우회는 허용하지 않습니다.
2. Direct는 유효 OK 편차만 1:1 계산합니다. Rough는 Head 또는 Head+Cell 그룹에 기준 Shot이 여러 개면 거부합니다. Fine은 모든 입력 결과가 유효 OK여야 보간합니다.
3. 계산 직후 최종 write preview는 비어 있습니다. 사용자가 **갱신** 또는 **누적** 미리보기를 별도로 선택해야 적용 버튼이 활성화됩니다. 자동으로 어느 한 방식이 선택되는 구조가 아닙니다.
4. 갱신은 해당 대상의 B를 더하지 않고 F=Δ, 누적은 초기화되지 않은 B를 읽어 F=B+Δ입니다. 계산 대상 외 기존행은 유지합니다. 저장 정밀도와 같은 mm 소수 6자리로 미리보기를 만듭니다.
5. 적용 확인창 후 provider/Frame/미리보기 identity를 다시 확인합니다. provider는 현재 선택 Recipe·검사 잠금·운전 차단·완료 결과를 검사한 뒤 공통 writer를 호출합니다.

[Direct/Rough/Fine 계산 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L34-L83), [버튼 활성·계산 방식](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L28-L40), [계산 후 write preview 초기화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L64-L69), [미리보기·확인·적용](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L125-L204), [F 계산과 현재 기준 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L82).

예를 들어 B=(4,-1)µm, 계산 Δ=(2,-3)µm이면 갱신 F=(2,-3), 누적 F=(6,-4)µm입니다. **최종 F와 측정 Δ가 다르다고 저장 실패는 아닙니다.** 숫자는 설명용 합성 예시입니다.

공통 writer는 결과 파일 경로의 기존 적용이력을 확인합니다. 이전 적용이 있으면 경고와 명시적 중복 허용을 받을 수 있습니다. 따라서 현행 SAMPLE 경로를 기존 Controller의 per-raw token 소비·강제 재적용 금지 경로와 같다고 설명하지 않습니다. 예상 latest basis를 writer에 함께 보내 동시 변경을 차단하는 것은 공통입니다. [결과 출처 중복 확인·basis 확인 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2481-L2538)

## 6. 현행 OFFSET INIT와 롤백

현행 Sample의 `OFFSET INIT`은 **선택 모델 전체**를 대상으로 합니다. 기존 최종 CSV의 숨은 행과 현재 Plan의 모든 Shot을 합친 뒤 `X/Y=0 + IsMeasurementOffsetInitialized=true`의 새 파일을 만듭니다. 모델을 재확인하고 `SaveNewIfLatestUnchanged`로 저장한 뒤 기존 준비 모델을 무효화하고 다른 보정 화면에 Init 상태를 알립니다. [현행 모델 전체 Init](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs#L8-L48), [공유 초기화 통지](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L4471-L4478)

숫자 0은 계산 중립값이며 측정 오차 0의 증거가 아닙니다. `STATE=INITIALIZED`를 Parameter에 전달하며, 실제 측정으로 저장한 0은 `MEASURED`와 구분합니다. [측정값 없음과 실제 0의 구분](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1266-L1302)

현행 `OFFSET 롤백`은 기존 `ExecuteReviewOffsetRollback`을 호출합니다. 최신 파일을 Rollback 보관 폴더로 이동하여 이전 파일을 다시 활성화하며, 이전 파일이 없으면 보정 없음으로 돌아갑니다. DoReady 재실행이 필요합니다. **기존 Workspace의 10회 Undo/Redo UI라고 부르면 안 됩니다.** [공유 이력 동작](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L85-L92), [현재 파일 롤백 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L4284-L4350)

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

저장 완료는 `RefreshManualInspectionAfterReview`로 연결됩니다. Controller는 외부 결과/최종값을 읽어 Snapshot을 갱신하고 SampleView의 Changed 구독이 화면을 새로 그립니다. 다만 미완료 측정·미적용 후보/명시 파일 작업을 보존하기 위해 전체 sync를 지연할 수 있습니다. 파일 변경 순간에 모든 작업 상태를 강제로 대체하는 구조는 아닙니다. [기존 Review 완료 알림](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L546-L566), [최종 저장 뒤 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2512-L2538), [지연·보존 동기화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L389-L450)

Monitor와 Recipe는 저장 CSV를 불변 사본으로 읽어 Parameter 복사본에만 합칩니다. 편집행이 별도 최종 보정 저장소로 바뀌지 않습니다. Monitor는 원본 저장값의 DESIGN µm와 선택 축/Scale를 반영한 mm 기여분을 함께 구분합니다. [모델·SHA·표시 사본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L10-L54), [원값과 적용 기여분](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4539-L4579), [Recipe 표시 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L734-L784)

Station은 DoReady에서 최신 CSV를 합칩니다. 기존 준비 모델은 파일 경로·SavedAt 또는 invalidated 상태가 달라지면 재준비를 요구합니다. 이미 만든 Script의 숫자를 지도 갱신만으로 즉시 바꾸는 방식이 아닙니다. Station의 외부 수정 비교가 내용 SHA까지 검사하는 것은 아닙니다. [실행 합성·준비 모델 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1528-L1606)

## 8. 외부 결과·파일·단위·성능 경계

Controller가 자동 투영하는 결과는 같은 모델뿐 아니라 알려진 기판·생성/가공 후 시각·Shift·Stage/Vision 모드·Head·설계 위치까지 확인합니다. 미측정·RETAINED·불일치 행은 자동 live 근거로 승격하지 않습니다. 반면 사용자가 직접 연 파일은 명시적 입력으로 별도 검사합니다. [자동 결과 투영](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CManualInspectionResultProjection.cs#L33-L83), [명시 파일·Init 시각·출처](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L365-L405)

Controller의 최종 CSV export API는 권위 파일을 SHA 검사 후 원문 바이트로 복사합니다. JSON bundle은 schema v2·DESIGN Review mm·SCANNER 최종좌표 mm이며 보호 설정은 참고용입니다. 이 API가 남아 있다는 사실과 현재 Sample UI의 파일 메뉴 노출은 구분합니다. UI 프로젝트 버전 `2026.12.18.0`과 Bundle ProgramVersion 상수 `11.26.0`도 별개입니다. [최종 원문 export](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L656-L702), [bundle schema와 보호 정책](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L74-L99), [native 버전](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Drilling.UI.csproj#L17-L22)

파일 watcher는 기본 650ms 뒤 변경 표식만 보냅니다. Controller의 직접 작업은 매 응답을 기록하고 화면 Publish만 80ms로 묶으며, 전체 결과 reload를 매 동작 뒤에 붙이지 않습니다. 현행 SampleView도 Changed를 Dispatcher에 한 번만 예약하고 결과-only 갱신·Point cache를 사용합니다. 실제 장치 지연과 대형 기판 성능은 별도 계측 대상입니다. [watcher](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L18-L61), [reload 분리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L695-L706), [worker 보관·표시 throttle](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1809-L1863), [현행 UI 변경 알림](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L222-L267)

지도·산포 Control은 현재 화면과 기존 화면에서 공유됩니다. Ctrl 휠·범위 선택·Cell 비례 라벨·500ms blink·Auto/고정/Zoom 축 기능은 Control 구현에서 확인되지만, 실제 어떤 선택/동작 메뉴를 주는지는 호출 View가 정합니다. 현재 Sample의 결과/Offset Map.Configure와 context-menu factory를 함께 봐야 합니다. [공유 지도 조작·타이머](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L193-L223), [비례 라벨](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L1149-L1189), [공유 산포축](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionScatterControl.cs#L184-L249), [실제 Map·Scatter 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1364-L1416)

## 9. 소스에 남은 기존 Controller/Workspace API의 범위

아래 기능은 실제 구현되어 있지만 **현재 Sample 버튼 경로와 분리하여 읽습니다.** 현재 XAML 직접 배치와 `ExecuteAsync` 호출 여부를 먼저 확인해야 합니다.

| 기존 API | 구현된 계약 | 현행 Sample과의 차이 |
|---|---|---|
| Controller BulkApply | 현재/선택 Cell, 실측·대표 Δ를 B+Δ, 한 저장·한 Undo Revision | Sample은 갱신/누적을 사용자가 선택 |
| Controller CopyReference | Δ/판정을 stage 복사, CSV는 Bulk 때 저장 | Sample은 축 단축에서 판정 유지, XY는 판정 승계 |
| Controller InitializeOffsets | 현재 Cell의 최종 저장행까지 값 없음으로 저장 | Sample Init은 모델 전체 |
| Controller Undo/Redo | 최대10회 상태복원도 새CSV 저장·readback | Sample은 기존 최신 파일 롤백 |
| Controller Measure/Locate | 한 점 stationary feedback 검증, 찾기는 ±0.0005mm 일치만 | Sample은 provider의 이동/재검사·별도 Viewer 경로 |
| Controller per-raw reservation | Run+point+raw의 소비 기록으로 중복 누적 제한 | Sample 공통writer는 결과 파일 중복을 경고 후 명시 허용할 수 있음 |
| Controller 최종 export/JSON 복구 | SHA 원문·보호값 참고·세션/Recovery | 해당 API 존재와 현재 파일 버튼 노출은 별개 |

[기존 Init·복사·Bulk](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1214-L1351), [기존 저장·Undo/Redo](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1409-L1476), [기존 현재 위치 API](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L869-L927), [기존 reservation·CAS 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1010-L1098).

기존 Field helper는 F를 0.001mm로 반올림해 검사하지만 실제 Builder는 더 세밀한 CSV 수치를 소비합니다. 경계에서 약0.5µm/축 차이가 날 수 있고 X폭을 양축에 쓰는 전제도 있습니다. 이것이 곧 현행 Sample writer가 그 helper를 항상 호출한다는 뜻은 아닙니다. [Review 전문 교차검토](../review/08_ManualInspection_최종보정_연결.md)의 조건부 위험과 적용 경로를 함께 봅니다. [Field helper](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L61-L83), [실제 세밀한 값 소비](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L335-L357)

## 10. 위험도별 추가 확인

| 우선순위 | 확인 시나리오 | 확인할 결과 |
|---|---|---|
| 높음 · 현행 UI 연결 | Sample 화면의 계산·갱신·누적·적용·Init·롤백 각각 호출 추적 | 기존 Bulk/Undo 테스트로 다른 버튼을 검증했다고 오인하지 않기 |
| 높음 · 수치·한계 | 큰 수동 입력·Field 끝·직사각 Field·음수/비100% Scale | 실제 Sample writer 경로에 필요한 Field/총량 검증이 어떤 층에 있는지 별도 확인. 기존 Controller 한계 검사를 자동 상속했다고 가정하지 않음 |
| 높음 · 보정 반복 | 같은 구멍 새 token·같은 결과 경로 재적용·수정 revision 재적용 | 새 가공 뒤 잔차인지 운영 검증, 중복 허용 확인과 실제 F 일치 |
| 높음 · Init/롤백 | 선택 Cell 화면에서도 Sample Init, 최신/유일 파일 롤백 | 모델 전체 Init 범위 안내·이전 파일·다른 보정 종류 보존·DoReady 재준비 |
| 높음 · 공유 상태 | 적용→Manual Offset Map→Monitor 원값→새 DoReady/Script | 같은 파일 SHA·Cell/Shot·단위·Scale·계산/실행 회차 일치 |
| 높음 · 동시성·종료 | 확인창 중 모델/최종 파일 변경·쓰기 실패·저장 뒤 통지 실패 | basis 검사·실제 commit 상태, 재클릭 중복 적용 오판 방지 |
| 중간 · 결과 편집 | 복사 X/Y와 판정 변경·NG·빈 반대축 | 원결과 보존, 축 단축은 판정 유지·XY는 판정 승계, 유효 OK 계산 |
| 중간 · UI 성능 | 대형 기판·다수 파일·검사 진행·줌/축/토글 | 실제 응답시간·Frame/point 캐시·진행 표시. 500ms 타이머는 실시간 성능 보증 아님 |
| 중간 · 메타 | native버전과bundle버전, legacy 모드/Init 없는 CSV | 계보·형식·표시를 구분하고 자동 새 raw로 승격하지 않기 |

본 담당은 새 빌드/테스트 실행 없이 현재 source와 Harness assertions를 읽었습니다. 기존 `StartupFinalOffsets`, `RefreshScope`, `MonitorFinalConsistency`, `RepresentativeApplyCsv`는 특정 Controller/FakeBackend/seam 검증이며 현행 SampleView 전체 E2E나 장비 guard 검증이 아닙니다. 특히 RepresentativeApplyCsv는 production SaveCore 장비 소유 부분을 합성 writer로 바꾼다고 명시합니다. [합성 seam 한계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L9-L24), [갱신 횟수 회귀](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L15-L120)

**과거 실행 근거 · 2026-12-02 / 원본 `20f78e62955134bfb69f97bca39bf93ccfaaa30f`:** 당시 별도 검증 Clone의 순수 Core 회귀는300/300 통과했습니다. 같은 날 ControllerHarness 기본stub(`UseActualAssemblies=false`)은 `ST_REVIEW_RESULT_LEVEL_SETTINGS` 계약 누락으로 CS0246 3건이 발생해 빌드되지 않았습니다. [당시 Core 실행 요약](https://github.com/kjuws10-rgb/Shared/blob/952920e91e2253aec098f3e25fde53fb12b7b114/A3%20LD%20Code%20Ref/validation/core-test-summary.json), [당시 Controller 실행 요약](https://github.com/kjuws10-rgb/Shared/blob/952920e91e2253aec098f3e25fde53fb12b7b114/A3%20LD%20Code%20Ref/validation/controller-test-summary.json).

이번 **2026-12-04 / 원본 `1ae1e0e…`에서는 해당 Core/Controller 회귀를 실행하지 않았고 새 실행 횟수 합산은0**입니다. 과거 성공·실패는 당시 검증 범위의 이력으로 보존하며 현재 빌드 성공/실패 또는 SampleView E2E 결과로 대체하지 않습니다. 원본 소스 링크는 현재 구현 추적용이고 위 Shared 링크는 날짜가 고정된 과거 실행 근거입니다.

운영 CSV/Recovery JSON 실제 레코드·접속값·인증정보는 포함하지 않았습니다. 이 설명은 원본 주석 패치·모델 가중치 학습·Offline Studio 재색인 완료가 아닙니다.

다음 읽기: [01 실제 UI 조립](01-startup-and-composition.md), [02 저장 계약](02-recipe-settings-and-csv.md), [03 좌표·Script](03-coordinate-script-and-mof.md), [06 동시성](06-threading-snapshots-and-logs.md), [Review 코어](../review/08_ManualInspection_최종보정_연결.md).
