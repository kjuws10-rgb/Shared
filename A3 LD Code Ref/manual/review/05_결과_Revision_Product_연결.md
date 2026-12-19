# ReviewResult·재검사 Revision·Product 이력의 결합

레시피가 바뀌면 이전 컨트롤러의 읽기를 취소합니다. 늦은 결과는 레시피, 실행 ID와 좌표 서명까지 대조한 후에만 표시합니다. [최종값 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L288-L332) · [화면 전환과 저장 후 확인](../architecture/12-18-monitor.md)

> 최신 원본 기준: **2026-12-19 · master Ver12.18.0 · `f5126ea4caf51660a4c20e40aceaacddb32e705d`**. 아래 수동 소스 추적과 자동 구문 설명을 구분합니다.

## 12.16.0 · 레시피 변경 후 결과 목록을 갱신하는 기준

적용 레시피가 바뀌면 결과 목록과 선택을 비우고 읽기 요청의 세대 번호를 올립니다. 같은 레시피와 검사 유형이면 이미 불러온 목록을 이용할 수 있습니다. 목록을 읽는 동안 모델을 바꿨다면 이전 요청의 결과가 뒤늦게 새 모델을 덮지 않도록 검사합니다. 목록 초기화는 디스크의 Revision이나 Product 이력을 삭제하는 동작과 구별합니다.

[목록 초기화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L129-L155) · [비동기 결과 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L309-L355) · [적용 레시피 전환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L23-L41) · [측정·저장·가공 흐름도](12-16-review.md)

## 12.11.1 변경 이력 · 결과 revision의 작업 대상

직접검사로 분류한 파일 행만 편집/판정/복사/이동/재검/Find Mark에 씁니다. 빈 legacy·MEASURED·EDITED·MANUAL·ERROR 분류는 실제 카메라 성공 인증이 아닙니다. X/Y 단축은 대상 판정 유지, XY는 기준 판정도 복사합니다. 현재 우클릭 NG 메뉴 제거와 별도 API/REVIEW DATA는 구분합니다. [출처 분류](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L397-L430) [수정·판정·축 복사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L86-L161) [Find Mark·선택·우클릭](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L11-L161)

재검은 일시 표시가 있어도 한 non-OK이면 이번 묶음 전체 Revision 저장을 거부합니다. 파일 commit후 재열기 실패는 파일 미생성과 다르며 화면 loaded 상태를 비웁니다. 선택 개수/Cell 목록은 직접검사 분류 행 기준으로 보간 타일 수와 다릅니다. Product/Station writer schema는 이번 diff 밖입니다. [live·non-OK 거부·Revision·재열기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L273-L357) [작업 종료·재열기 실패](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L201-L244) [08장](08_ManualInspection_최종보정_연결.md)

---


> **이전 2026-12-08 확인 기록 · 문서12.08.0:** master `c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9` · 프로그램 Ver12.7.0 · 비교 `1ae1e0ec14397888be6f3d084c575f7c210c34af` 한 Commit. 12/08 도입 절과 당시 시험 기록은 연혁이며, 맨 위 12.16.0 절이 이번 변경을 설명합니다. 현재 Git에는 Config/Data가 추적되지 않습니다. CSV/JSON 설명은 코드의 외부파일 계약이며 실제 운영 파일 존재·복구·실기 정상 동작의 증거가 아닙니다. 당시 순수 수치 회귀20건은 이번에 재실행하지 않았으며 새 PASS에 합산하지 않습니다. 본 담당의 이번 설비 정식 빌드·장비 실행은0입니다.

## 12/08 도입 · 현재 유지 계약: Git에서 빠진 실행자료와 코드의 저장 계약을 구분합니다

이번 Commit은 Config/Data를 Git 추적에서 제거했습니다. 이전12/04의 Recipe/결과 행 수 집계는 당시 자료에 대한 연혁이며 현재 파일의 존재나 복원 결과가 아닙니다. 지금은 결과·최종 보정·Product·세션/소비 이력의 **reader/writer와 schema 계약**을 설명합니다. 다른 환경에 남아 있는 현장 파일이 삭제됐는지까지 이 Git diff만으로 판단하지 않습니다.

| 외부자료 | 현재 코드의 부재 처리 | 해석 |
|---|---|---|
| JHMI_SETTING / JHMI_RCP 정의 | 필수 헤더 검사에서 파일이 없으면 예외 | built-in 보충만으로 빈 환경 전체를 재생성하는 기능 아님 |
| RECIPE 폴더 | LoadAll은 없으면 빈 목록 | 실제 선택 Recipe·보정/티칭 데이터가 생기는 것 아님 |
| Review Offset | 폴더/활성 파일 없으면 Empty | 최신 실제 보정의 복구·현장 승인과 별개 |
| Manual MOF 성공 이력 | Data/ManualMof/LastSuccessfulMof.json 없으면 null | 이전 Shift를 추측해 복원하지 않음 |

근거: [Setting 정의 의존성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L145-L156), [Recipe 목록 부재](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L62-L75), [Recipe 정의 의존성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L848-L858), [필수 파일 예외](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L280-L296), [Offset 없음](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L127-L151), [MOF 이력 없음](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L3771-L3786)

최근 Manual MOF 이력은 이제 Script 폴더의 부모를 추정하지 않고 Manager가 넘긴 외부 환경 Data 경로 아래로 갑니다. ScannerStatus/QueueCount는 LogManager가 있으면 그 LogDirectory 아래로 옮기고, 주입이 없으면 기존 Script 기반 fallback이 남습니다. 이 위치 변경이 ReviewResult/최종 F의 새 저장 포맷을 만든 것은 아닙니다. [Data 경로 주입](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L126-L138), [Scanner 로그 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L2634-L2649), [Queue 로그 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L3192-L3207)


> **이전 2026-12-04 확인 기록:** master `1ae1e0ec14397888be6f3d084c575f7c210c34af` · 원본 UI Version `2026.12.3.0` · 비교 `20f78e62955134bfb69f97bca39bf93ccfaaa30f`. 표시 캐시와 실제 적용 읽기는 [04장](04_ReviewOffset_적용과_롤백.md), Sample 표시 범위는 [08장](08_ManualInspection_최종보정_연결.md)을 따릅니다. 이전 날짜의 설명은 검토 연혁으로 보존합니다.

## 12/04 추가: 결과 이력과 배포 Recipe 변경을 구분

이전12/04의13개 구현 파일 중 Review 저장소 변경은 표시용 cache API와 그 소비자였습니다. Review 결과/Product writer와 측정→DESIGN·저장 F 수식은 이 범위에서 바뀌지 않았습니다. 당시 운영 파일 추가 집계는 이력이며 현재12/08에는 Config/Data 추적 파일이 없습니다. 코드의 저장 계약과 외부 데이터 존재를 구분합니다.

헤더만 확인한 운영 CSV는 다음과 같습니다. 실제 레코드 값·제품 ID·측정 편차는 복제하지 않았습니다.

| 자료군 | 확인 파일 수 | 헤더/순서 확인 |
|---|---:|---|
| 신규 최종 Review Offset snapshot |32|7열, 이전 형식과 동일 |
| 변경 적용 출처 이력 |2|3열, 이전 형식과 동일 |
| 신규 Data/Review 결과 |184|46열82개·37열21개·30열81개, 모두 이전 Commit에서 관측한 형식 |
| 변경 ActiveProduct |1|TYPE/NAME/VALUE, 이전 형식과 동일 |

이는 **헤더 동등성 검사**입니다. 실제 행의 숫자·시간·상태 값 자료형을 읽어 검증한 것은 아닙니다. CSV writer 소스의 열 변경이 없다는 확인과 행별 데이터 유효성 검사는 분리합니다.

Config/RECIPE/test0929.csv는 헤더 없는 TAB/NAME/VALUE 레코드입니다. 전후43,375개 키가 동일하며 추가/삭제/중복은 없습니다. 값이 달라진42,802개는 모두 AlignOffset 계열의 수치 변경이며 ReviewOffset/그외 계열의 값 변경은0개입니다. 계수 자체는 수록하지 않습니다. **좌표 계산식이 같아도 배포 Recipe의 Align 보정 설정이 바뀌면 실제 좌표값은 달라질 수 있습니다.** 이 변경을 최종 Review F의 변경과 동일하게 묶지 않습니다.

생성기의 첫 행 any-token 휴리스틱을 별도로 대조한 결과, 이 Recipe는 이전/현재 모두 known_header=false입니다. 따라서 현재 Recipe의 첫 레코드가 컬럼 후보로 공개되는 현상은 확인되지 않았습니다. 이 판정은 일반 CSV 전체에서 휴리스틱이 항상 올바르다는 보장이 아닙니다. 운영 CSV의 실제 헤더는 소비 writer와 대조해 위 표를 작성했습니다.

표시용 FileData에 SHA가 있다는 사실과 매번 원본을 재검사했다는 주장은 다릅니다. Monitor/Recipe는 과거 snapshot을 재사용할 수 있고 Sample 저장·AUTO Fine·Station 준비는 LoadLatest를 계속 씁니다. [표시/실제 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L78-L151), [Sample 기준](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L30-L53), [Station](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1545-L1606).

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


> 이전 2026-12-02 원본: master `20f78e62955134bfb69f97bca39bf93ccfaaa30f`. 당시 정적 분석과 시험 기록을 보존합니다. 현재 변경 설명은 맨 위 12.16.0 절을 우선합니다.

## 20f 현행 추가: 결과 관측과 최종 Offset을 두 통로로 연결

최신 기준은 **master `20f78e62955134bfb69f97bca39bf93ccfaaa30f`**, 비교 기준은 `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4`입니다. 이번 내용은 정적 소스 추적이며 실제 측정 CSV 레코드나 로컬 비공개 세션을 문서에 복제하지 않았습니다.

### 무엇이 업데이트되는가

| 자료 | 책임 | 자동 동기화에서의 역할 |
|---|---|---|
| Review 결과 CSV | 언제 어떤 목표에서 무엇을 측정했는지 | 유효한 현재 제품/좌표/장치 모드의 외부 관측만2D에 투영 |
| Review Offset CSV | 다음 가공에 사용할 최종 누적 보정 | 현재 Recipe의 최신 활성본을 읽어2D·Monitor·가공 준비가 공유 |
| Product Review | 현재 Glass의 Running/Completed와 결과 요약 | 결과 Run을 구별하는 근거; Offset snapshot 자체는 아님 |
| Manual 작업판/receipt | 편차, 대표복사, 수동입력, 소비 토큰, Undo | raw와 편집값 구분 및 같은 측정 이중 누적 방지 |

이 구분이 있어야 “다른 화면에서 측정했다”와 “그 측정으로 보정을 저장했다”를 혼동하지 않습니다. 결과만 새로 나왔으면 편차/판정이 바뀔 수 있지만 최종 B는 그대로일 수 있습니다. 최종 F 저장 후에는 B/Scanner 기여분이 갱신됩니다. [CManualInspectionResultProjection.cs:5–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CManualInspectionResultProjection.cs#L5-L25) [CManualInspectionBackend.cs:227–232](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L227-L232) [CManualInspectionController.cs:1433–1451](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1433-L1451)

### 별도 Backend의 자동 결과 투영: 아무 파일이나 섞지 않는 이유

별도 Backend의 자동 투영 `ST_MANUAL_RESULT_FRAME`은 현재 Recipe·알려진 Glass·최소 시각·Shift·Stage/Vision 각각의 simulation 여부를 묶습니다. 파일의 이 조건이 모두 일치해야 자동 관측 대상으로 들어갑니다. 행에서는 Cell/Shot/Beam, Head, 설계 X/Y(오차1e-6mm 이내), 저장시각과 판정을 확인합니다. 중복 row가 있는 파일은 거부합니다. [CManualInspectionResultProjection.cs:10–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CManualInspectionResultProjection.cs#L10-L17) [CManualInspectionResultProjection.cs:33–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CManualInspectionResultProjection.cs#L33-L76)

- UNMEASURED/WAIT/UNKNOWN 등은 관측하지 않습니다.
- RETAINED는 새 파일시각이 실제 촬영시각을 증명하지 못하므로 자동 관측에서 제외됩니다.
- raw가 아닌 EDITED/MANUAL 값도 IMPORTED 관측으로 남기며 현재 장치가 촬영한 raw로 바꾸지 않습니다.
- 자동 투영 거부는 파일 삭제나 영구 측정 금지가 아닙니다. 사용자가 명시적으로 여는 파일 경로의 별도 문맥 검증은 Backend/Controller가 담당합니다. [CManualInspectionResultProjection.cs:58–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CManualInspectionResultProjection.cs#L58-L83)

```mermaid
flowchart LR
 X[다른 Review 경로 결과] --> F[현재 제품·시간·Shift·Mode 확인]
 F --> G[행의 설계좌표·Head·Beam 확인]
 G --> O[IMPORTED 관측]
 O --> M[2D 측정편차·판정]
 R[최신 Recipe Review Offset] --> B[2D 최종 B]
 B --> P[다음 가공 Plan]
 M --> C[사용자 확인 후 보정 후보]
 C --> S[새 최종 Offset 저장]
 S --> B
```

### Product와 측정 mode 기록

공통 Review 결과 저장은 유효 Stage simulation 여부와 Vision simulation 여부를 각각 기록합니다. 혼합 mode를 단일 `IsSimulation`으로 뭉개면 자동 관측이 다른 환경의 결과를 섞을 수 있으므로 두 필드를 함께 봅니다. 결과 파일 저장 이후 연결된 Product에 `SetReviewCompleted(...,CancellationToken.None)`을 호출합니다. 결과 파일 성공과 Product 완료 사이 장애 가능성이 사라진다는 의미는 아닙니다. [CReviewManager.cs:1662–1680](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L1662-L1680)

`CreateProductReviewData`는 Rule/Scope/Beam/기준 Cell·Shot/RoughReference/FineLineCount 등을 Product 진행정보에 싣습니다. 현재 최종 Review 보정값을 Product 요약에 복제하는 함수가 아닙니다. [CReviewManager.cs:1693–1715](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L1693-L1715)

### 별도 Controller 코어의 편집·보정·원측정 계보

별도 Controller Manual 작업판은 대표복사와 수동 OK의 근거를 별도 record에 두고 OriginalMeasurement를 보존합니다. 저장 snapshot이 raw와 보정 driving 토큰을 함께 동결합니다. Backend는 로컬 ApplySources receipt와 point reservation을 만들고, 동일 토큰의 성공 여부는 공용 writer의 committed source 이력으로 확인합니다. **raw를 복제하거나 NG를 OK로 화면에서 바꾸었다는 이유만으로 실제 Vision 촬영이 새로 발생한 것은 아닙니다.** [CManualInspectionWorkspace.cs:820–844](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L820-L844) [CManualInspectionWorkspace.cs:1114–1138](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1114-L1138) [CManualInspectionBackend.cs:1018–1058](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1018-L1058)

모델 파일을 내보낼 때는 미저장 후보나 필터된 작업판을 활성 final로 내보내지 않습니다. `ExportCurrentOffsetCsvAsync`는 최신 저장본의 SHA를 재확인하고 원문 byte를 복사합니다. 활성 폴더에 또 다른 `*_reviewoffset.csv` 이름으로 내보내는 동작은 최신 활성 선택을 바꿀 수 있어 거부합니다. [CManualInspectionBackend.cs:656–720](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L656-L720)

### 개발·운영 확인 순서

1. 현재 Recipe와 최신 offset 파일명/SHA를 먼저 기록합니다.
2. 현재 Glass/Run/좌표 signature/Shift/두 simulation mode를 대조합니다.
3. 보이는 편차가 MEASURED, IMPORTED, 대표 복사, 수동입력 중 무엇인지 확인합니다.
4. 저장 성공 후 파일 F,2D의 최종 B,Monitor의 변환·적용률 반영 기여분을 같은 좌표계/단위로 비교합니다.
5. 화면 재계산 완료와 이미 준비됐던 가공 계획의 무효화/다음 준비를 구별합니다. 이미 시작한 가공 좌표가 중간에 바뀐다고 해석하지 않습니다.
6. 재시작·다른 프로세스·취소·원복 후에도 동일 raw 이중 누적이 차단되는지 별도 시험합니다.

자세한 신규 연결과 남은 위험은 [08장](08_ManualInspection_최종보정_연결.md)을 따릅니다.


---

## 이전 누적 검토 기록(수기 기록 보존)

다음은 과거 검토 기록을 보존한 본문입니다. 변경 전 동작·미확인 사항을 포함하므로 현행 판단은 위 20f 절을 우선합니다. 예전 인용 링크는 최신 Commit의 대응 줄로 이동했으며, 삭제/분리된 구현은 위 현행 절의 신규 함수 근거를 따릅니다. 이전 기록의 날짜·버전·판단 이력은 소급 수정하지 않았습니다.


> 이전 누적 검토의 기준: **2026-11-25 · master Ver11.23.0 · `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4`**. 이전 버전의 변경 설명은 연혁으로 보존하며, 이번 Stage Glass Data·Product 필드 변경은 [Stage Glass 상세장](../architecture/10-stage-glass-data-and-product-fields.md)에서 다룹니다.

![오프라인 흐름 그림](diagrams/review-05.svg)


원본: `kjuws10-rgb/A3Drilling` · `master` · `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4`

이전 정적 검토 기록: **11.19.0 / 2026-11-20**, 비교 기준 11.17.0(`96e22cd027c84bf302b23f2949b98985d7f301bb`). 11.18/11.19 두 Commit의 변경과 이전부터 남아 있는 경계를 함께 확인했습니다. 아래 변경 항목과 기존 잔건을 구분합니다. 파일·함수·호출 경계의 정적 확인이며 장비 실행 시험 결과가 아닙니다.

이 장의 **코드 확인**은 해당 Commit의 실제 함수 본문을 정적으로 추적한 사실입니다. **해설**은 그 구조를 이해하기 위한 설명이며, **검증 과제**는 앞으로 실행할 시험입니다. 실장비의 부호·광학 상태·통신 타이밍·정밀도가 검증되었다는 뜻은 아닙니다. 예시 숫자는 설명용 가상값입니다.

## 1. 세 종류의 이력이 별도로 존재한다

이 프로젝트에서 측정 결과 파일, 보정 snapshot, Product 진행 상태는 다른 자료입니다. ReviewResult는 측정 수치와 판정을 저장합니다. ReviewOffset은 다음 가공에 쓸 보정값을 저장합니다. Product는 현재 Glass/공정의 Review가 Running/Completed인지와 결과 요약을 관리합니다. 파일 하나가 존재한다고 나머지 두 상태가 자동으로 동일하다고 추정하면 안 됩니다. [CReviewResultFile.cs:156–304](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L156-L304) [CAutoFineReviewCoordinator.cs:123–170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L123-L170) [CProductManager.cs:445–507](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Product/CProductManager.cs#L445-L507)

```mermaid
flowchart TD
 G[Glass와 Recipe 식별자] --> P[Product 진행 상태]
 G --> M[Review 실행 결과]
 M --> B[BASE 결과 CSV]
 B --> Q[선택 Shot 재검사]
 Q --> R[새 REINSP Revision CSV]
 B --> K[KEY IN 또는 COPY 후보]
 K --> E[새 EDIT Revision CSV]
 E --> O
 R --> O[별도 Offset 적용 판단]
 M --> S[Product Review Completed 요약]
 O --> A[다음 가공 준비 최신 Offset]
```

그림의 Product 화살표는 데이터 책임을 구분한 것입니다. 수동 재검사 Revision을 만들 때 자동으로 과거 Product 요약도 수정되는지 여부는 이 장에서 확인한 파일 함수만으로 보장하지 않습니다.

## 2. 재검사의 UI 입력이 모이는 곳

`SaveReinspectionResult`는 완료된 재검사 항목만 모읍니다. 각 update에는 `CellNo`, `ShotKey`, `ShotName`, 원래 Beam, 실제 재검사 Beam, raw 결과 X/Y, 변환된 결과 X/Y, 상태가 들어갑니다. 사용자가 다른 Beam으로 재검사했을 때 원래 row와 실제 사용 Beam을 구분하는 이유입니다. 완료 update가 없으면 저장을 거부하고 BASE 파일명과 갱신 Shot 수를 확인한 뒤 파일 writer를 호출합니다. [CMenuCorrection.ReviewData.Reinspection.cs:339–395](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Reinspection.cs#L339-L395)

| 값 | 구분 목적 |
|---|---|
| SourceBeamNo | BASE 결과에서 어떤 측정 행을 바꾸려는지 찾는 단서 |
| BeamNo | 이번 재검사에 실제 선택한 Beam |
| RawResultX/Y | 수신 오차가 어떤 방향이었는지 추적 |
| ResultX/Y | 변환 후 후처리할 오차 |
| Judge/State | 완료 OK인지 완료 NG인지 구분 |

UI 저장은 새 파일 경로를 받으면 unsaved 상태를 해제합니다. 취소와 일반 예외는 별도로 표시합니다. 저장 버튼을 눌렀다는 조작 이력만으로 파일이 생성되었다고 판단하지 말고 성공 경로와 실제 파일명까지 확인해야 합니다. [CMenuCorrection.ReviewData.Reinspection.cs:385–411](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Reinspection.cs#L385-L411)

## 3. BASE 파일을 덮어쓰지 않는 Revision 생성

`SaveReinspectionRevision`은 source file 존재, header 존재, row 존재를 먼저 확인합니다. `BEAM1_JUDGE` header를 가진 BEAM INSPECTION 결과는 이 재검사 writer로 저장할 수 없습니다. 즉 어떤 결과 타입이든 같은 Revision 함수에 넣을 수 있는 구조가 아닙니다. [CReviewResultFile.cs:156–272](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L156-L272)

BASE 행을 dictionary로 복사한 뒤 update마다 검증하고 대상 행을 찾습니다. 같은 BASE row를 두 번 바꾸려 하면 `updatedRowIndexes`가 중복을 차단합니다. 기존 `SAVED_AT` 열이 있으면 Revision 시각 표현을 갱신합니다. 현재 기준 함수는 기존 파일을 직접 overwrite하는 대신 새 고유 CSV를 만듭니다. [CReviewResultFile.cs:274–304](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L274-L304)

새 파일 stem은 StripRevisionSuffix가 _REINSP_와 _EDIT_의 마지막 위치를 각각 구한 뒤, 존재하는 두 위치 중 앞선 지점에서 잘라냅니다. 그 뒤 이번 종류(REINSP 또는 EDIT)와 timestamp를 붙입니다. 부모 파일을 덮어쓰지 않고 같은 폴더에 새 고유 파일을 만듭니다. 파일명 축약은 부모/자식 관계의 명시적 ID나 내용 해시를 기록하는 기능과 다릅니다. [CReviewResultFile.cs:299–315](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L299-L315)

## 4. 어떤 열을 어떻게 갱신하는가

`ApplyReinspectionUpdate`는 BASE에 **존재하는 열만** 갱신합니다. 아래 이름들은 저장 형식의 호환 열이며, 무조건 모든 결과 CSV에 동시에 존재한다는 뜻은 아닙니다. 좌표 열은 X와 Y가 한 쌍으로 있어야 하며 한쪽만 있으면 실패합니다. 갱신할 좌표 쌍이 하나도 없으면 저장할 수 없습니다. [CReviewResultFile.cs:399–433](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L399-L433)

| 열 묶음 | 들어가는 update 값 | 의미 |
|---|---|---|
| `RECV_TARGET_MINUS_HOLE_X/Y`, `RECV_X/Y` | RawResultX/Y | raw 방향 오차 |
| `VISION_FLIP_CONVERT_X/Y`, `CONVERTED_X/Y`, `ERROR_X/Y` | ResultX/Y | 변환된 오차 |
| `BEAM_NO` | BeamNo | 재검사 Beam |
| `JUDGE`, `STATE` | Judge 대문자 | 재검사 판정 |
| `RESULT_SOURCE` | MEASURED | 직접 측정으로 갱신된 행임을 표시 |

**해설:** result CSV의 `ERROR_X/Y`를 모든 코드 경로에서 raw Vision 축이라고 간주하면 안 됩니다. 이 Revision writer는 ResultX/Y를 넣습니다. 결과를 load해 보정할 때 어느 경로에서 flip이 이미 적용되었는지 확인해야 합니다. UI FINE/AUTO delta builder가 `EN_VISION_FLIP_TYPE.Normal`을 전달하는 것도 파일의 변환 후 오차를 다시 flip하지 않기 위한 읽기 관점에서 검토해야 할 연결점입니다. [CReviewResultFile.cs:418–422](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L418-L422) [CMenuCorrection.ReviewData.Offset.cs:451–476](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L451-L476)

## 5. 측정 행과 보간 행을 구별하는 이유

UI Offset 적용의 `MeasuredRows`는 결과 중 `ResultSource` metadata가 하나라도 있으면 `MEASURED`·`RETAINED`·`EDITED` 행을 사용합니다. metadata가 전혀 없는 Legacy 결과에서는 Judge가 OK 또는 NG인 행을 fallback으로 선택합니다. 이미 보간해 표시한 행을 다시 실측 anchor로 넣으면 보간 결과를 실측처럼 재활용하게 되기 때문에 source 역할을 구분하는 것이 중요합니다. [CMenuCorrection.ReviewData.Offset.cs:479–488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L479-L488)

새 Revision에서 source를 MEASURED로 바꾸는 행과, 미수정된 BASE 행의 기존 source 상태가 함께 남을 수 있습니다. “Revision 파일 전체가 이번에 새로 촬영한 결과”라고 해석하면 안 됩니다. 어떤 Shot이 이번 재검사로 바뀌었는지 update 목록과 원본 연결을 함께 보아야 합니다. [CReviewResultFile.cs:274–296](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L274-L296) [CReviewResultFile.cs:428–433](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L428-L433)

## 6. Product Review 상태의 정확한 책임

`SetReviewRunning`은 지정 Product의 Review.State를 Running으로 바꾸고 PersistAndLog를 호출합니다. `SetReviewProgress`는 진행 중 snapshot을 Active 저장소에 쓰고 `_current`를 갱신합니다. `SetReviewCompleted`는 Completed, SavedAt, Results의 복사본을 만들고 완료 로그와 함께 저장합니다. 각 함수는 `_updateGate` 안에서 실행됩니다. [CProductManager.cs:445–507](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Product/CProductManager.cs#L445-L507)

| 이벤트 | Product 필드 | 다른 자료와의 차이 |
|---|---|---|
| Review 시작 | State=Running | 결과 CSV 완성 전 상태 |
| 진행 갱신 | Running + 진행 Results | 중간 snapshot, 최종 보정 아님 |
| Review 완료 | Completed + SavedAt + Results | Product 요약 완료, Offset 파일 생성과 동일 함수 아님 |
| 재검사 Revision 저장 | ReviewResult 새 파일 | 이 파일 writer 자체는 Product 상태를 수정하지 않음 |

Product 관리자는 시작 시 중단된 진행 상태를 복구하는 경로를 갖지만, 이는 저장 상태의 정리와 이력 처리입니다. 그 사실만으로 Stage가 물리적으로 원점에 복귀했다거나 미완료 가공을 이어서 실행할 수 있다고 결론내려서는 안 됩니다. [CProductManager.cs:25–121](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Product/CProductManager.cs#L25-L121)

## 7. 파일 간 연결을 디버깅하는 순서

1. **대상 고정:** GlassId, RecipeId, RunId와 화면에서 연 BASE 파일명을 먼저 확인합니다. 서로 다른 Glass 결과를 비슷한 timestamp만 보고 결합하지 않습니다.
2. **측정 결과:** 실행이 Completed인지, `ResultFilePath`가 있고 `ResultSaveError`가 없는지 봅니다. [CAutoFineReviewCoordinator.cs:43–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L43-L76)
3. **행 정합성:** 요구한 검사점과 결과의 식별자 집합·개수가 일치하는지 확인합니다. [CAutoFineReviewCoordinator.cs:173–200](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L173-L200)
4. **Revision:** 재검사 대상이 몇 개인지, 어떤 Beam을 썼는지, 새 파일명이 무엇인지 확인합니다. [CMenuCorrection.ReviewData.Reinspection.cs:346–398](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Reinspection.cs#L346-L398)
5. **보정:** 해당 source 파일에서 Offset을 적용한 적이 있는지, Current/Delta/Final이 무엇인지, 새 Offset snapshot이 무엇인지 봅니다. [CMenuCorrection.ReviewData.Offset.cs:313–348](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L313-L348) [CReviewOffsetFile.cs:204–288](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L204-L288)
6. **다음 가공:** 준비 parameter에 load된 Offset 파일명과 시각을 확인합니다. 과거 Product가 Completed라는 사실만 보지 않습니다. [CStationProcess.cs:1545–1569](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1545-L1569)

## 8. 주석과 Offline Studio 검색어 설계

이 장은 “Review 좌표를 Vision에 전달”이라는 질문을 결과 CSV 작성 함수로만 답하는 오류를 줄이기 위한 보조 문서이기도 합니다. 검색 시 다음 책임을 구분해야 합니다.

| 질문 표현 | 우선 찾을 symbol | 이 장의 연결 |
|---|---|---|
| 좌표 계산 | `CalculateReviewTarget` | 카메라/Stage 목표, 통신 식별자와 구분 |
| Vision 전송 | `CVisionComm.SendPacket` | 실제 TCP byte write 경계 |
| 측정 결과 저장 | `CReviewResultFile.Save...` | 측정 artifact |
| 재검사 저장 | `SaveReinspectionRevision` | BASE 보존, 새 Revision |
| Offset 적용 | `SaveNewFromSource`, `BuildOffsetApplyPlan` | 누적값과 source 이력 |
| Product 완료 | `SetReviewCompleted` | Glass 진행 요약 |

## 9. 검증 과제

| 시험 | 기대 기준 |
|---|---|
| BASE 없는 파일 / header 없음 / rows 없음 | Revision 생성 전 명확한 오류 |
| BEAM INSPECTION 결과를 재검사 writer에 입력 | 허용하지 않음 |
| 한 row를 두 update가 지정 | 중복 row 갱신 거부 |
| X열만 있고 Y열 없는 Legacy CSV | 부분 좌표 저장 거부 |
| 다른 Beam으로 재측정 | source row 식별은 정확하고 BEAM_NO는 새 Beam으로 갱신 |
| Revision의 Revision 저장 | 중첩 suffix 없이 새 고유 파일, 기존 두 파일 유지 |
| 출처와 보간 행 혼합 | MEASURED/RETAINED/EDITED만 후보, 보간행 제외 |
| Product progress 중 저장 예외 | 완료로 오인하지 않고 실제 저장 실패 드러남 |
| UI에서 결과만 확인 후 닫기 | Offset 최신 파일이 바뀌지 않음 |

검증 방법은 synthetic CSV와 가짜 Product 저장소를 이용한 단위·통합시험을 우선 권장합니다. 현장 파일의 실제 측정 행은 이 문서에 복제하지 않았습니다.

## 10. RESULT EDIT: 무엇을 누르면 어떤 자료가 바뀌는가

REVIEW DATA는 결과 트리에서 파일 선택 → DATA LOAD → Cell/Shot/산포도 탐색 순서입니다. 산포도는 현재 선택 Cell의 유한한 Result X/Y를 mm 축에 그립니다. MIN<MAX·UNIT>0·40칸 이하를 확인하며 범위 밖 점은 그리지 않습니다. 사라진 점이 측정 삭제된 것은 아닙니다. 표시 요약의 POINTS와 VISIBLE 개수를 함께 확인해야 합니다. [CMenuCorrection.ReviewData.Display.cs:693–855](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L693-L855)

RESULT EDIT MODE는 데이터가 LOAD되어 있고 재검사 모드가 아닐 때 열 수 있습니다. 재검사 모드 진입도 EDIT 모드와 상호 배제합니다. 하지만 모드 종료가 편집 목록을 전부 초기화하는 것은 아닙니다. 모드 OFF는 선택 표시를 지우며, 다른 결과를 실제 LOAD하여 ClearLoadedDisplay/ResetResultEditState가 실행될 때 목록과 source/target도 초기화합니다. [CMenuCorrection.ReviewData.cs:96–107](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L96-L107) [CMenuCorrection.ReviewData.cs:271–293](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L271-L293) [CMenuCorrection.ReviewData.Reinspection.cs:39–49](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Reinspection.cs#L39-L49) [CMenuCorrection.ReviewData.Edit.cs:565–584](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L565-L584)

### KEY IN

현재 Shot 추가, 체크한 Shot 추가, 전체 NG Shot 추가를 선택합니다. 전체 NG 추가는 현재 Cell의 보이는 행만이 아니라 _allRows에서 NG를 고릅니다. 항목은 CellNo+BeamNo+ShotKey로 중복을 막고 번호를 다시 매깁니다. 추가 직후 ORG X/Y를 소수3자리로 보여 주고 EDIT X/Y·EDIT J를 편집합니다. 숫자는 InvariantCulture 유한값이어야 합니다. 사용자가 OK를 고르면 소스 허용오차를 다시 계산해서 OK인지 검증하는 경로는 SaveResultEdit에 없습니다. [CMenuCorrection.ReviewData.Edit.cs:246–279](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L246-L279) [CMenuCorrection.ReviewData.Edit.cs:418–469](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L418-L469) [CMenuCorrection.ReviewData.Edit.cs:640–720](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L640-L720)

### COPY

SOURCE는 정확히 한 Shot이어야 합니다. 여러 선택이 있으면 경고하고, 선택 체크가 없으면 현재 SelectedRow를 사용합니다. 대상은 source와 같은 행 및 이미 추가된 행을 제외합니다. COPY X와 COPY Y는 source의 해당 OriginalXText 또는 OriginalYText만, COPY JUDGE는 OriginalJudge만, COPY ALL은 X/Y와 판정을 함께 복사합니다. 기준 항목의 편집 후보값을 다시 복제하는 기능이 아닙니다. source/target에 서로 다른 Cell·Head가 있는 것을 이 함수가 금지하지는 않습니다. [CMenuCorrection.ReviewData.Edit.cs:236–240](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L236-L240) [CMenuCorrection.ReviewData.Edit.cs:304–416](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L304-L416)

지도 드래그는 현재 Cell에서 사각형 안에 **Shot 중심점**이 들어온 행을 선택합니다. 산포도 드래그는 현재 보이는 hit 목록에서 점을 선택합니다. 새 사각형 선택은 이전 전체 체크를 먼저 지운 뒤 대체합니다. 드래그가 가로·세로 모두5픽셀 미만이면 단일 점을 고르고 그 현재 Shot 하나로 선택을 바꿉니다. 범위 밖 산포도 점을 포함해 전체 NG를 복사하려면 별도의 NG/목록 조작과 대조해야 합니다. [CMenuCorrection.ReviewData.Edit.cs:160–216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L160-L216) [CReviewDataView.xaml.cs:174–236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CReviewDataView.xaml.cs#L174-L236)

### RESULT SAVE

1. KEY IN이면 그 목록, COPY면 target 목록만 읽습니다.
2. EDIT X/Y를 숫자로 확인하고 표시된 ORG(소수3자리) 및 원 판정과 달라진 항목만 update로 만듭니다. 변하지 않은 축은 Source.ResultX/Y 원래 정밀도를 유지합니다.
3. BASE 파일명과 수정 Shot 수를 확인한 뒤 SaveEditedRevision을 호출합니다. 이때 새 측정을 하지 않고 SourceBeamNo를 보존합니다.
4. writer는 BASE 파일을 디스크에서 다시 읽고 행을 식별합니다. source가 메모리에 LOAD된 뒤 외부에서 수정되었는지 내용 해시로 비교하는 절차는 보이지 않습니다.
5. 새 _EDIT_ 파일을 저장한 뒤, 다시 LOAD할지 묻습니다. 거절하면 화면은 기존 결과에 머무르므로 저장 파일과 현재 LOAD 파일명을 구분해야 합니다.

[CMenuCorrection.ReviewData.Edit.cs:418–530](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L418-L530) [CReviewResultFile.cs:171–315](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L171-L315)

## 11. 원본 보존과 추적성의 범위

| 항목 | 현재 EDIT writer 동작 | 해석 경계 |
|---|---|---|
| 기존 BASE | overwrite하지 않음 | 원본 보존과 새 파일 계보의 완전성은 별개 |
| 좌표 | 변환열 3쌍 중 존재하는 쌍 모두 갱신 | raw열이 함께 있으면 이전 raw를 유지하므로 새 변환값과 수학적으로 맞지 않을 수 있음 |
| 변환열 전부 없음 | RECV_TARGET_MINUS_HOLE/RECV에 수정값 fallback | 이름은 raw지만 값은 UI의 변환 후 결과일 수 있어 Flip 의미 확인 필요 |
| 판정 | JUDGE/STATE에 사용자가 정한 OK/NG | 새 촬영·허용오차 통과가 자동 입증되지 않음 |
| 출처 | RESULT_SOURCE 열이 있을 때 EDITED | 없는 형식에는 새 출처 열을 만들지 않음 |
| 원인/코드 | VISION_RESULT_CODE 빈 값, NG이면 RESULT_EDIT | 원래 Vision code/원인을 이 행에서 잃음; 원 BASE에는 남음 |
| 시각 | 기존 SAVED_AT를 모든 행에서 Revision 시각으로 갱신 | 수정되지 않은 행도 새 촬영한 것처럼 시각을 읽으면 안 됨 |
| 변경 이력 | 새 파일명과 변경된 열 | 사용자·사유·source Shot/부모 hash·기준 OffsetRevision을 추가 기록하는 계약은 없음 |

[CReviewResultFile.cs:274–315](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L274-L315) [CReviewResultFile.cs:435–496](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L435-L496)

**정밀도 확인:** COPY는 source의 F3 표시 문자열을 사용하므로 원본이0.01234 mm라면 다른 target에 복사되는 후보는0.012 mm입니다. 이것은 설명용 값입니다. 무변경 저장에서는 F3와 비교하여 같으면 update를 만들지 않아 원 정밀도를 보존합니다. 단일축 변경 시 반대축도 원 수치를 유지합니다. 복사 정밀도와 표시 정밀도, 저장 정밀도를 같은 것으로 설명하지 않습니다. [CMenuCorrection.ReviewData.Edit.cs:439–467](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L439-L467) [CMenuCorrection.ReviewData.Edit.cs:665–667](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L665-L667)

**UI 근거 표시:** 새 result model에는 ResultSource/VisionResultCode/NgReason가 있으나 ST_REVIEW_DATA_GRID_ROW는 Head·Cell·Shot·Beam·ResultX/Y·Judge 위주이고 이 세 metadata를 넘기지 않습니다. 따라서 산포도의 초록색/그리드 OK만으로 MEASURED와 EDITED를 구별할 수 있다고 주장할 근거가 없습니다. [CReviewResultFile.cs:573–593](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L573-L593) [CMenuCorrection.ReviewData.Display.cs:284–300](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L284-L300) [CMenuCorrection.ReviewData.Display.cs:1481–1507](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L1481-L1507)

## 12. Product 메모리와 재시작 저장의 차이

CReviewManager는 새 NG metadata를 ST_PRODUCT_REVIEW_RESULT에 채우며 실행 중 Product 결과를 계획에 복원할 때도 읽습니다. 그러나 CProductFile의 compact 저장은 여전히 HEAD/CELL/BEAM/ERROR_X/ERROR_Y/JUDGE 6개 필드만 기록하고, Load도 기존 생성자만 사용합니다. 따라서 메모리에서 보이던 VisionResultCode/NgReason는 Active Product 저장→재시작 복원에서 기본 null/빈 값으로 빠질 수 있습니다. [CReviewManager.cs:1719–1735](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L1719-L1735) [CReviewManager.cs:1819–1842](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L1819-L1842) [CProductFile.cs:157–164](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L157-L164) [CProductFile.cs:298–309](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L298-L309)

ReviewResult CSV에는 새 metadata 열이 남을 수 있으므로 결과 파일을 직접 LOAD하면 그 파일의 metadata는 읽힙니다. 그러나 이 동작이 Active Product의 누락 필드를 자동으로 역주입한다는 호출은 본 경로에 없습니다. **CSV 보존, UI 표시, Product 영속성은 각각 별도로 검사**해야 합니다. [CReviewResultFile.cs:573–593](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L573-L593) [CMenuCorrection.ReviewData.Display.cs:177–190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L177-L190)

## 13. 형식별 검증 시나리오

| 시나리오 | 반드시 확인할 결과 |
|---|---|
| ALL/FINE의 NG를 COPY JUDGE로 OK | 새 파일 EDITED 여부, 수정값이 적용 후보에 포함되는지, 수동 OK가 새 측정으로 오인되지 않는지 |
| ONE SHOT 결과 EDIT/OK | RESULT_SOURCE 헤더 부재와 legacy fallback, 수정값 OFFSET APPLY 후보 여부 |
| COPY X만 / Y만 / JUDGE만 / ALL | 좌표와 판정이 각각 독립적으로 바뀌고 새 측정으로 오인하지 않는지 |
| 같은 F3를 갖는 고정밀 source/target | 무변경 경고·원축 정밀도 유지·복사 반올림 범위 |
| raw+converted 동시 헤더 | EDIT 후 raw는 유지되고 converted만 바뀌는 차이를 명시할 수 있는지 |
| 결과 LOAD 뒤 source 파일 외부 변경 | 저장 시 다시 읽힌 BASE와 화면 ORG가 불일치할 가능성 |
| REINSP→EDIT→REINSP | 각 파일 원본 보존·suffix·행 수·판정/코드/출처 변환 |
| 같은 내용을 다른 Revision 경로로 APPLY | BASE의 이미 적용한 MEASURED 행이 다시 누적되는지 |
| NG metadata 포함 Product 저장·재시작 | 판정은 남지만 원인/코드가 빠지는지, CSV와 차이가 있는지 |

이 표는 합성 CSV·가짜 저장소에서 우선 재현할 계획입니다. 문서 작성 중 실측 행이나 운영 CSV를 열어 검증하지 않았고 장비/카메라를 실행하지 않았습니다.

## 14. 11.17.0 최근 결과 LOAD와 실행 잠금

ALL SHOT·ONE SHOT·ONE LINE에 LAST RESULT LOAD/CLEAR가 추가됩니다. Manager는 catalog에서 Source=MANUAL, 같은 RecipeId와 ResultType을 고릅니다. catalog의 SavedAt 내림차순 첫 파일을 읽고 UI는 cancellation/generation으로 과거 비동기 응답이 새 모드를 덮지 않게 합니다. LOAD 중 또는 로드 결과가 남아 있을 때 새 검사·이동 관련 조작을 차단합니다. 파일 열람은 새 측정이나 Offset 적용이 아닙니다. [CMenuReview.cs:2612–2735](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L2612-L2735) [CReviewResultFile.Catalog.cs:13–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L13-L29)

로드 화면은 현재 Recipe로 계획을 다시 만들고 파일 Shift·Beam·오차/판정을 얹습니다. ShotKey 우선, 실패하면 Cell의 ShotName으로 찾습니다. 같은 RecipeId는 확인하지만 Recipe 내용 hash/당시 Head배정/Geometry revision을 맞추는 검증은 이 경로에서 보이지 않습니다. 같은 ID의 Recipe가 수정되면 과거 좌표와 현재 재구성 좌표를 혼동할 수 있어 provenance 검증이 필요합니다. [CMenuReview.cs:2738–2862](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L2738-L2862)

| 대상 | 현재 키 / 동작 | 한계 |
|---|---|---|
| 최근 파일 | MANUAL+RecipeId+ResultType+SavedAt | 현재 GlassId 전용 조회 아님 |
| 위치 재구성 | 현재 Recipe+파일 Shift+행 Beam | 과거 Recipe hash 검증 없음 |
| 행 연결 | ShotKey / Cell+ShotName fallback | 설계 변경·동명이름 시험 |
| 여러 Beam 같은 Shot | ShotKey dictionary에 마지막 행 | BEAM INSP 전용 loader와 구분 |
| 결과 색 | 현재 OPTION 임계색 재계산 | 당시 등급 snapshot 저장 아님 |
| Product | 실행 상태·요약 | 과거 열람은 Product 재측정 아님 |

이전 11.17 분석에서 일반 writer 변경은 없었으나, 현재 11.19에서는 ReviewResult의 Number 직렬화와 ReviewOffset의 전일자 중복검색이 바뀌었습니다. Revision metadata와 Product compact serializer의 기존 한계는 별도로 유지합니다. 실제 측정 CSV는 복제하지 않고 스키마·생성·소비 코드만 연결합니다.

시험은 같은 RecipeId의 모델/Cell 변경 후 과거 LOAD, 다른 Glass의 최근 MANUAL, 저장시각 동률, LOAD 중 Recipe 변경, NG/RETAINED/EDITED 혼합을 나눕니다. 잠금·실제 파일 경로·재구성 좌표·별도 보정 후보를 비교합니다.

최근 MANUAL 선택 helper 근거: [CReviewManager.cs:1619–1641](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L1619-L1641)


### Live·최근 LOAD·REVIEW DATA의 색상은 따로 확인합니다

| 경로 | 상태·등급 처리 | 색상 해석 |
|---|---|---|
| Live 검사 | Ready/WAIT는 등급 결과가 아니고 VisionFind NG도 등급에서 제외 | Current의 녹색 점멸은 현재 검사점/진행 상태 표시이며 품질 OK색이 아님 |
| 최근 MANUAL LOAD | 파일의 비OK 행은 State=Ng/Judge=NG로 정규화하고 NgReason은 보존 | VisionFind NG는 등급 제외되지만, 오차0·Reason빈값의 비OK 행은 L1이 될 수 있음 |
| REVIEW DATA 파일 LOAD | 각 로드 행의 ErrorX/Y로 Level을 계산 | 낮은 Level 색과 원행의 Judge·출처를 함께 봐야 함 |

[CMenuReview.cs:2756–2828](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L2756-L2828) [CMenuReview.cs:4993–5023](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L4993-L5023) [CReviewShotMapControl.cs:282–299](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CReviewShotMapControl.cs#L282-L299) [CMenuCorrection.ReviewData.Display.cs:274–300](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L274-L300)

## 15. INSPECTION에서 검사·결과·보정을 이어서 사용하는 경로

상위 Review 화면은 SIMPLE/INSPECTION 두 탭으로 단순화됩니다. INSPECTION 내부에는 ALL SHOT/ONE SHOT/ONE LINE/BEAM INSPECTION/ROUGH/FINE 모드와 RUN/RESULT 작업공간이 있습니다. RUN에서 새 측정하고 결과 저장이 성공하면 `OpenSavedResultWorkspace`가 별도 `InspectionReviewData.OpenResult`를 거쳐 RESULT로 전환합니다. 이동만 한 경우에는 새 측정 파일을 만들었다고 보지 않습니다. [CMenuCorrection.cs:569–587](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L569-L587) [CMenuReview.cs:2508–2528](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L2508-L2528) [CMenuReview.cs:3909–3919](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L3909-L3919)

RESULT 트리는 현재 Recipe와 선택 검사모드로 필터링합니다. FINE만 MANUAL/FINE과 AUTO/AUTO를 함께 보이고 그 외는 MANUAL의 동일 ResultType입니다. 파일 LOAD가 오래 걸리는 부분은 background `PrepareLoadedRunReviewResult`, ShotKey 및 Cell+ShotName dictionary, `(CellNo,ShotNo)` lookup으로 나뉩니다. 세대번호·취소·현재 Recipe/모드 재확인 뒤 화면을 갱신합니다. 원본 측정이나 결과파일의 좌표를 변경하는 최적화는 아닙니다. 실제 응답시간/FPS·WPF 조작부하 개선은 측정하지 않았습니다. [CMenuCorrection.ReviewData.cs:322–358](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L322-L358) [CMenuCorrection.ReviewData.cs:473–574](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L473-L574) [CMenuReview.cs:2689–2736](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L2689-L2736) [CMenuReview.cs:2738–2846](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L2738-L2846)

```mermaid
flowchart LR
 RUN[INSPECTION RUN] --> SAVE[측정 결과 CSV 저장]
 SAVE --> RESULT[RESULT 자동 LOAD]
 RESULT --> EDIT[KEY IN 또는 COPY X Y JUDGE ALL]
 EDIT --> REV[새 EDIT Revision 저장]
 REV --> LOAD[Revision LOAD]
 LOAD --> APPLY[별도 OFFSET APPLY]
 APPLY --> NEXT[다음 가공 준비에서 사용]
 RESULT --> VIEW[조회만 하고 종료 가능]
```

**대표값 상태 승계:** COPY ALL은 원대표의 X/Y/OK·NG를 함께 후보에 넣습니다. COPY X/Y만은 판정을 바꾸지 않고 COPY JUDGE만은 수치를 바꾸지 않습니다. 저장할 때 `RESULT_SOURCE=EDITED`로 구분하고 VisionResultCode는 지우며 NG_REASON은 NG일 때 RESULT_EDIT로 기록합니다. 원대표의 Vision NG 상세 사유·코드·출처 전체를 그대로 복제하는 기능은 아닙니다. [CMenuCorrection.ReviewData.Edit.cs:371–419](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L371-L419) [CReviewResultFile.cs:434–471](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L434-L471)

UI 편집 후보는 F3 원값을 사용하므로 새 결과 CSV의 F6 저장 개선이 COPY의 정밀도까지 바꾸지는 않습니다. 또한 수동 OK를 공차로 재판정하는 가드는 SaveResultEdit에 없고, 이 OK 편집행은 이제 보정 후보에 들어갑니다. 실측과 수동 승인을 구별할 source Shot·사유·사용자·기준 Offset 계보는 별도 설계 검토 대상입니다. [CMenuCorrection.ReviewData.Edit.cs:422–459](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L422-L459) [CMenuCorrection.ReviewData.Edit.cs:665–666](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L665-L666) [CMenuCorrection.ReviewData.Offset.cs:451–488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L451-L488)

## 16. 2026-11-21 로그 구현 추가: 결과 파일과 진단 파일을 구분하기

> 2026-11-21 갱신: `28764c9` → `334b359`의 유일한 소스 변경은 `CLogManager.cs` 1,562행 추가입니다. 이전의 “로그 서비스 선언·PM 저장 형식 미확인”은 아래 새 근거로 대체합니다. Recipe·좌표·ReviewResult·Offset 계산과 저장 코드는 이 범위에서 바뀌지 않았습니다.

`WriteReviewLog`는 동일한 REVIEW 액션을 Sequence 큐와 동기 Station 텍스트에 전달하고 예외는 Trace로 기록합니다. FINE_PROGRESS는 Recipe/Glass context와 함께 Sequence로 들어갑니다. 새 formatter는 Review 계획의 Glass를 기억하되 새 Review 접수/완료 때 별도 상태를 초기화하고, Process와 Review가 교차해 아직 Review Glass를 모르면 “미확정”으로 남깁니다. 이 규칙은 로그의 표시 상관이며 ReviewResult 행의 소유권·측정 출처 검증을 대체하지 않습니다. [CReviewManager.cs:1073–1089](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L1073-L1089) [CReviewManager.cs:2796–2805](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L2796-L2805) [CLogManager.cs:1045–1107](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Log/CLogManager.cs#L1045-L1107)

`FINE_RESULT_SAVED`, `AUTO_REVIEW_OFFSET_SAVED` 문자열은 사람이 볼 단서입니다. 성공/실패 원본은 각각 결과 CSV·활성 Offset·Product 저장 결과와 비교합니다. 같은 이벤트의 Sequence/Station 두 행을 두 번 측정한 것으로 세지 않습니다. 큐가 늦게 쓰거나 손실될 수 있고, 동기 Station append 실패는 Review helper가 잡아도 이미 저장된 결과 파일을 없애지 않습니다. Product의 SaveActive 이후 진단 로그 실패도 상태 전이 실패로 바꾸지 않습니다. [CLogManager.cs:1251–1267](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Log/CLogManager.cs#L1251-L1267) [CProductManager.cs:790–820](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Product/CProductManager.cs#L790-L820)

ReviewResult/Offset/CSV/Cell·Shot·Beam 좌표·Head 배정·Masking·Sampling Rule·Vision 패킷·Correction Offset·Product compact 형식은 이번 단일 파일 diff에서 변경되지 않았습니다. [09 로그 상세](../architecture/09_Log_PM_큐와_이력추적.md)를 함께 색인하되, 로그 한국어 표현과 계산/저장 원본의 우선순위를 뒤집지 않습니다.

## Ver11.23.0 추가 추적: 외부 JUDGEMENT와 LD 공정 Result

Product 외부 기판 필드는 이제 `CStageGlassDataMap`의 43개 이름을 공통으로 쓴다. JUDGEMENT는 물류 PC 원문 문자열로 보관하고, LD 프로그램 내부 공정 판정은 PRODUCT_RESULT에 쓴다. 새 Result가 비어 있을 때만 구형 JUDGEMENT-only ActiveProduct 호환 값을 읽는다. **외부 판정·Review 측정 판정·Product 내부 공정 결과는 서로 다른 값**이다. 새 Product 생성이 ReviewResult/ReviewOffset을 자동 적용하거나 측정 OK를 만들어 주는 것도 아니다. [상태 필드 분리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Product/CProductManager.cs#L823-L878), [읽기 호환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Product/CProductManager.cs#L1050-L1058).

이번 diff에는 ReviewManager/ReviewResult/ReviewOffset writer의 코드 변경이 없다. 반면 운영·보정 결과 파일은 많이 추가되었으므로, 파일 수 증가를 Review 저장 형식이 바뀐 것으로 오인하면 안 된다. 운영/측정 실제 행은 공개 자료에 복제하지 않는다. PPID와 Product 연결의 입력·필드·한계는 [Stage Glass Data 상세장](../architecture/10-stage-glass-data-and-product-fields.md)을 참조한다.
