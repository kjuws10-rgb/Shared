# 12.16.0 Review 계획과 보정값이 가공에 반영되는 과정

레시피가 바뀌면 이전 컨트롤러의 읽기를 취소합니다. 늦은 결과는 레시피, 실행 ID와 좌표 서명까지 대조한 후에만 표시합니다. [최종값 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L288-L332) · [화면 전환과 저장 후 확인](../architecture/12-18-monitor.md)

> 2026-12-19 · master · f5126ea4caf51660a4c20e40aceaacddb32e705d · Ver 12.18.0 · 직접 소스를 따라간 정적 검토

**선택한 측정점, 현재 화면의 편차, 파일에 저장한 보정값은 서로 구분한다.** 측정점은 Beam까지 구분하지만, 가공 쪽에서는 같은 Cell과 Shot에 속하는 빔들이 하나의 Review Offset을 참조한다. 아래 그림에서 가공 전 확인은 파일의 내용이 완전히 동일하다는 보장까지 제공하지 않는다.

![Review 계획부터 파일 저장과 가공 직전 확인까지](12-16-review.svg)

## 1. 어떤 점을 측정하는가

- **Review 계획**은 레시피 ID와 좌표 생성 조건이 같으면 이전에 정한 Cell·Shot별 Head 배정과 제외 정보를 재사용한다. 전체 점 계획은 Beam, Shift X/Y, 여백과 레시피 파라미터 등도 일치해야 재사용할 수 있다. 일부 점을 고를 때는 각 점의 배정·제외 상태와 선택 조건을 다시 검사해 Ready 또는 Skip을 정한다. [배정 정보](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L502-L534) · [전체 계획과 선택 계획](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L551-L595)
- **Sample 미리보기**는 Rough, Fine, 전체 Shot, 선택 Shot, 선택 Line 등을 구분한다. 계획을 만드는 중 레시피나 Beam이 바뀌면 이전 요청의 결과를 다시 붙이지 않는다. 측정을 시작할 때 선택한 레시피와 대상을 재확인하고, 최근 수동 MOF의 Shift를 쓸지, 0으로 할지 또는 취소할지 결정한 뒤 실행 계획을 만든다. [초기화와 비동기 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L19-L81) · [모드 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L84-L106) · [실행 전 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L24-L80)
- **Zero Defence**는 Masking·체스 조건을 거친 뒤 Beam 1부터 검증한다. 첫 빔이 탈락하면 단일 빔은 종료하고, 16분기라면 나머지 빔의 노광 구간이 정속 구간 안에 들어올 가능성을 먼저 본다. 스테이지 정보가 부족하면 조기 탈락을 피한다. 후보가 있어도 좌표를 구해 개별 검증을 통과해야 한다. [후보 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L4657-L4695) · [남은 후보 선별](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L100-L135) · [노광 범위 계산](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L211-L241)

진행 거리(mm)는 스테이지 Y에서 시작 Y를 뺀 값에 주행 방향을 곱해 구한다. 가속이 끝난 후부터 감속이 시작되기 전까지 **진행 거리와 노광 종료 위치**가 모두 들어와야 한다. 노광 중 이동 거리(mm)는 속도(mm/s) × 노광 시간(s)이다.

## 2. 레시피를 바꾸거나 파일을 열 때

적용 레시피 ID가 바뀌고 화면 전환이 허용되면 기존 Manual Inspection 컨트롤러를 종료하고 Review·Sample 상태를 초기화한다. 탭으로 돌아올 때는 저장 결과가 없거나 이전 읽기가 실패·불일치한 경우와 무효화 상태를 구분해 갱신한다. 늦게 온 다른 작업의 결과는 현재 화면에 덮어쓰지 않는다. [레시피 전환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L23-L41) · [탭 활성화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L147-L194) · [저장 결과 재조회](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L288-L332)

Manual Inspection은 명시적으로 연 파일의 Shift를 우선한다. 자동으로 최근 결과를 사용할 때는 유효한 수동 MOF 완료 기록을 확인하고 없으면 0 mm를 쓴다. 파일에 중복 점이 있거나 Head가 다르거나 제공된 설계 좌표가 허용 차이 0.000001 mm를 넘으면 거부한다. 초기화 시각 이전 또는 같은 시각의 자동 결과는 미측정으로 처리한다. 직접 불러온 결과에는 이 자동 제거 조건을 적용하지 않는다. [Shift와 중복 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L293-L314) · [점 대조](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L346-L374) · [초기화 시각 판정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L394-L408)

## 3. 편차를 저장할 때 어떤 값이 남는가

| 구분 | 계산 또는 처리 |
|---|---|
| Sample 대체 | 선택한 DESIGN 편차가 +3 µm이면 기존 +10 µm을 대신해 +3 µm을 저장한다. |
| Sample 누적 | 같은 조건에서 기존 측정값 +10 µm에 +3 µm을 더해 +13 µm을 저장한다. 초기화 상태는 기초 측정값에서 제외한다. |
| 단위 변환 | 위 두 예시는 각각 +0.003 mm와 +0.013 mm이다. DESIGN 값을 1,000으로 나누고 소수점 여섯 자리로 반올림한다. |
| 초기화와 0 | INITIALIZED는 X와 Y가 모두 0이어야 한다. MEASURED인 0은 실제 측정 결과일 수 있다. 누락된 키의 계산상 기본값 0도 측정 완료를 뜻하지 않는다. |

[Sample 계산과 저장 요청](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L83) · [CSV 좌표계와 상태](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1001-L1049) · [Shot 조회](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L332-L357)

Manual 저장은 기존 가공 준비 상태를 무효화하고 다시 저장 조건을 검사한다. 기존 경로와 SHA가 달라지면 덮어쓰지 않는다. 새 CSV 작성 뒤 이력 기록이 실패하면 새 파일 삭제를 시도하고, 이마저 실패하면 두 오류를 함께 전달한다. **저장에 실패한 뒤에는 현재 적용 파일과 가공 준비 상태를 다시 확인해야 한다.** [Manual 저장 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1066-L1096) · [변경 검사와 실패 복구](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L314-L357)

## 4. 같은 파일을 보더라도 확인 항목이 다르다

| 위치 | 확인하는 내용 |
|---|---|
| Recipe·Monitor | [Recipe 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L736-L784)과 [Monitor 표시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3419-L3431)는 [표시용 캐시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L78-L106)를 사용한다. 레시피, 경로, 길이, 수정·생성 시각이 같으면 기존 결과를 돌려줄 수 있다. [REVIEW OFFSET 표시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3809-L3827)에서 DESIGN과 SCANNER 좌표계를 구분한다. |
| 파일 읽기와 가공 계획 | [실제 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L943-L989)는 파일 내용의 SHA까지 비교해 파싱 결과를 재사용한다. [행 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1218-L1265)에서 중복 키, 유효하지 않은 좌표, 초기화 값 오류를 거른다. [색인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L7-L65)은 Cell 번호와 정규화한 Shot 키로 행 위치를 찾는다. |
| MAIN START | [준비 단계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1554-L1569)에서 최신 보정값을 준비한다. [직전 대조](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1585-L1606)에서는 준비 무효화 여부와 경로·저장 시각을 확인한다. 준비 시점의 내용 SHA와 직접 비교하지 않는다. |

[MAIN START 진입](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L272-L303)과 [스크립트 생성 전](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L561-L572)에 준비 상태를 다시 대조합니다. [Stage AUTO의 DoReady](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L4085-L4104)는 보정값을 읽고 스크립트를 생성·전송합니다. [Process 단독 요청과 실행](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L4118-L4145)에서는 기존 세트를 사용할 수 있으며 MAIN START와 동일한 경로·저장 시각 대조는 확인되지 않습니다.

**우선 점검할 위험**은 외부에서 같은 경로와 저장 시각을 유지한 채 유효한 CSV의 수치만 바꾸는 경우다. 읽기 단계에서 새 내용이 감지돼도 MAIN START의 대조가 이 차이만으로 준비를 취소한다고 단정할 수 없다. 표시용 캐시까지 이전 값이 유지되려면 길이와 파일 시각 조건도 일치해야 한다.

```mermaid
flowchart LR
    A[측정 결과] --> B[보정 계산]
    B --> C{저장 조건 일치}
    C -->|아니요| D[저장 중단과 재확인]
    C -->|예| E[새 Review Offset CSV]
    E --> F[Recipe와 Monitor 표시]
    E --> G[MAIN START용 가공값 준비]
    G --> H{무효화 또는 경로와 저장 시각 변경}
    H -->|예| I[재준비 필요]
    H -->|아니요| J[이 대조 단계 통과]
```

## 5. 회귀 검증 시나리오

1. Sample 미리보기를 만드는 중 레시피와 Beam을 교체한다. 이전 점과 선택 Line이 새 화면에 남는지 확인한다.
2. Beam 1이 제외되고 후속 빔 하나만 정속 범위에 들어오는 경우와 모두 벗어나는 경우를 비교한다. 후보 선별 뒤 다른 검증에서 탈락하는 경우도 포함한다.
3. 같은 Shot에 대체·누적·초기화를 각각 적용한 시험 파일에서 단위와 상태를 확인한다. 초기화 전 결과의 자동 조회와 직접 열기도 비교한다.
4. 격리한 시험용 CSV로 저장 도중 다른 작성자가 파일을 바꾼 경우와 가공 준비 후 같은 이름으로 내용만 바꾼 경우를 구분해 확인한다. 화면의 캐시와 준비된 값도 별도로 기록한다.

위 시나리오는 소스에서 도출한 확인 항목이다. 장비 동작과 실제 가공 결과는 검증하지 않았다.
