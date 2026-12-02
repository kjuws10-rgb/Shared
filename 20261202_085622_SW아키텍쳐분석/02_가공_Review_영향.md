# 가공·Review 영향

## 측정과 보정은 분리

현재 Correction의 최상위 탭은 SIMPLE / BEAM INSPECTION / INSPECTION이며, INSPECTION의 실제 화면은 `CManualInspectionSampleView`입니다. 측정 Δ는 잔차, CSV의 F는 최종 보정입니다. **갱신은 F=Δ, 누적은 F=B+Δ**입니다. 계산만 끝낸 상태에서는 모드가 미선택이며 적용 버튼이 비활성입니다. 대표값 복사는 결과 X/Y를 수정하는 단계로, 대상의 Judge를 그대로 보존합니다. OK/NG 변경은 별도 동작입니다. [실제 화면 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CCorrectionView.xaml#L254-L264), [두 적용 모드](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L66), [결과 대표 복사](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L131-L158).

별도 `CManualInspectionView`·Controller/Workspace에는 B+Δ 후보, 선택 범위 Init, 10단계 Undo/Redo와 raw 소비 검증 API가 남아 있습니다. 그러나 현재 최상위 INSPECTION 동작을 모두 그 API로 설명하면 틀립니다. 상세장에서도 두 경로를 분리했습니다. [최종 보정 상세장](../A3%20LD%20Code%20Ref/manual/review/08_ManualInspection_최종보정_연결.md).

Stage 편차가 이미 Vision Flip을 통과했으면 다시 Flip하지 않습니다. 공통 `StageToDesign`은 Y를 `StageScanDirectionY`로 나눕니다. 저장할 때 Manual의 µm를 mm로 바꾸고, 가공에서 Head 축 변환/REVIEW_OFFSET_SCALE을 한 번 적용합니다. [Stage→Design 경계](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CReviewMeasurementOffset.cs#L1-L19), [Manual 입출력 단위](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L15-L49).

## 초기화·새 측정·Undo/Redo

현재 SAMPLE의 OFFSET INIT은 **현재 모델 전체**의 기존 행과 현재 계획 행을 합쳐 X/Y=0, INITIALIZED로 새 CSV에 저장합니다. 선택 Cell/Head만 초기화하는 Controller API와 다릅니다. 측정 근거 없음과 실측0은 구분합니다. [실제 초기화](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs#L8-L48).

현재 화면의 되돌리기는 공통 Review Offset rollback 연결이며, 별도 Controller의 10단계 Undo/Redo UI가 활성화됐다는 뜻이 아닙니다. Default/First Beam/Align·Distortion 같은 보호 설정은 Review CSV 초기화와 별개입니다. 적용은 완료된 검사 결과를 요구하고 현재 Recipe·동작 소유권을 다시 확인합니다. [현재 APPLY 진입](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L70-L91).

## 화면과 Script 공유

```mermaid
flowchart LR
 A[현재 SAMPLE 결과 Δ] --> B[갱신 F=Δ 또는 누적 F=B+Δ]
 B --> C[OK·완료 상태·Recipe·최신 기준 검사]
 C --> E[공통 writer로 CSV 신규 저장]
 E --> M[Manual 최종 F/이력]
 E --> N[Monitor·Recipe 복사본 overlay]
 E --> S[DoReady 최신값 읽기]
 S --> T[새 좌표 계획·A1 Script]
 T --> U[START 전 준비 일치 검사]
```

이미 준비한 A1 Script를 즉석 수정한다는 뜻은 아닙니다. Station은 무효화 또는 경로/SavedAt 변경이면 재준비를 요구합니다. 파일 SHA를 검사하는 writer 경계와 Station의 경로/SavedAt 검사는 다릅니다. [Station 읽기/무효화/START 전 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Station/CStationProcess.cs#L1549-L1600).

2D 레벨/산포는 유효한 작업 편차 Δ를 기준으로 하며, 저장 F만 존재한다고 Δ를 합성하지 않습니다. F는 별도 최종값 표시로 확인합니다. 다른 Review 결과의 자동 동기화는 미완료 동작/미적용 후보를 보존할 때 지연될 수 있어 모든 화면의 즉시 동기화를 보장한다고 설명하지 않습니다. [UI 계약 상세](../A3%20LD%20Code%20Ref/manual/architecture/11-manual-inspection-ui-and-offset-flow.md).

## Fine의 공통 수학

`CFineOffsetInterpolator`는 같은 Cell/global Design X 열의 기준점을 Y방향 Lagrange 보간합니다. 기준점이 없는 열은 기존 값을 유지합니다. 회전 Cell의 로컬 열과 global X 열이 같은지는 별도 확인해야 합니다. ‘세 줄이면 항상 선형’이라는 일반식은 현재 구현을 설명하지 못합니다. [열 묶기·보간](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L21-L86).
