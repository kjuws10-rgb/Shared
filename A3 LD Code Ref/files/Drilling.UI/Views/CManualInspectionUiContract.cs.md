# Drilling.UI/Views/CManualInspectionUiContract.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 83b406cdd865e14cc841844129a097f7860533d53c0c7f6dfd264108f456b34b |
| 파일 분류 | code |
| 원본 크기/행 | 20,387 bytes / 322 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/cfba9c0735d8319fca27.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| IManualInspectionController | InterfaceDeclaration | 9–15 | IManualInspectionController |
| EN_MANUAL_INSPECTION_UI_ACTION | EnumDeclaration | 17–25 | EN_MANUAL_INSPECTION_UI_ACTION |
| CManualInspectionUiOffset | RecordDeclaration | 28–28 | CManualInspectionUiOffset |
| CManualInspectionUiLayoutVertex | RecordDeclaration | 31–31 | CManualInspectionUiLayoutVertex |
| CManualInspectionUiCellLayout | RecordDeclaration | 32–38 | CManualInspectionUiCellLayout |
| CManualInspectionUiPoint | RecordDeclaration | 41–127 | CManualInspectionUiPoint |
| CManualInspectionUiCandidateRow | RecordDeclaration | 129–143 | CManualInspectionUiCandidateRow |
| CManualInspectionUiRevision | RecordDeclaration | 145–151 | CManualInspectionUiRevision |
| CManualInspectionUiResultFile | RecordDeclaration | 153–154 | CManualInspectionUiResultFile |
| CManualInspectionLevels | ClassDeclaration | 157–178 | CManualInspectionLevels |
| CManualInspectionUiSnapshot | RecordDeclaration | 184–288 | CManualInspectionUiSnapshot |
| CManualInspectionUiRequest | RecordDeclaration | 290–322 | CManualInspectionUiRequest |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Snapshot | PropertyDeclaration | L11–11 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.IManualInspectionController.Snapshot |
| get_Snapshot | GetAccessorDeclaration | L11–11 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.IManualInspectionController.Snapshot.get |
| Changed | EventFieldDeclaration | L12–12 | System.EventHandler? Drilling.UI.Views.IManualInspectionController.Changed |
| ExecuteAsync | MethodDeclaration | L13–14 | System.Threading.Tasks.Task Drilling.UI.Views.IManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| LoadCurrentRecipe | EnumMemberDeclaration | L19–19 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe |
| LoadResultFile | EnumMemberDeclaration | L19–19 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile |
| Refresh | EnumMemberDeclaration | L19–19 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Refresh |
| NewSimulation | EnumMemberDeclaration | L19–19 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation |
| ImportSession | EnumMemberDeclaration | L19–19 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ImportSession |
| ExportSession | EnumMemberDeclaration | L19–19 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ExportSession |
| ExportCsv | EnumMemberDeclaration | L20–20 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv |
| Move | EnumMemberDeclaration | L20–20 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Move |
| MoveMeasure | EnumMemberDeclaration | L20–20 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure |
| MoveMeasureCorrect | EnumMemberDeclaration | L20–20 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect |
| Measure | EnumMemberDeclaration | L20–20 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Measure |
| RetryRemaining | EnumMemberDeclaration | L20–20 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining |
| Stop | EnumMemberDeclaration | L20–20 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Stop |
| Calculate | EnumMemberDeclaration | L21–21 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Calculate |
| Validate | EnumMemberDeclaration | L21–21 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Validate |
| Apply | EnumMemberDeclaration | L21–21 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Apply |
| Rollback | EnumMemberDeclaration | L21–21 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Rollback |
| CopyReference | EnumMemberDeclaration | L21–21 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.CopyReference |
| UndoCopy | EnumMemberDeclaration | L21–21 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.UndoCopy |
| UpdateLimits | EnumMemberDeclaration | L21–21 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits |
| SetAllowManual | EnumMemberDeclaration | L21–21 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.SetAllowManual |
| UpdateLevels | EnumMemberDeclaration | L21–21 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels |
| ShowPoint | EnumMemberDeclaration | L21–21 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint |
| ReturnToPreviousWorkspace | EnumMemberDeclaration | L22–22 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace |
| InitializeOffsets | EnumMemberDeclaration | L22–22 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets |
| CancelOffsetEdit | EnumMemberDeclaration | L22–22 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit |
| ExportOffsetBundle | EnumMemberDeclaration | L22–22 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle |
| ImportOffsetBundle | EnumMemberDeclaration | L22–22 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle |
| BulkApply | EnumMemberDeclaration | L23–23 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.BulkApply |
| UndoOffsets | EnumMemberDeclaration | L23–23 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets |
| RedoOffsets | EnumMemberDeclaration | L23–23 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets |
| ApplySelectedOffsets | EnumMemberDeclaration | L23–23 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets |
| ExportFinalOffsets | EnumMemberDeclaration | L23–23 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ExportFinalOffsets |
| ForceMeasurement | EnumMemberDeclaration | L23–23 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement |
| ExportCurrentOffsetCsv | EnumMemberDeclaration | L23–23 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv |
| LocateCurrentPosition | EnumMemberDeclaration | L24–24 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition |
| StageOffsetValue | EnumMemberDeclaration | L24–24 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.StageOffsetValue |
| RecalculateOffsetsReplace | EnumMemberDeclaration | L24–24 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.RecalculateOffsetsReplace |
| RecalculateOffsetsAccumulate | EnumMemberDeclaration | L24–24 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.RecalculateOffsetsAccumulate |
| CellNo | PropertyDeclaration | L34–34 | int Drilling.UI.Views.CManualInspectionUiCellLayout.CellNo |
| get_CellNo | GetAccessorDeclaration | L34–34 | int Drilling.UI.Views.CManualInspectionUiCellLayout.CellNo.get |
| set_CellNo | InitAccessorDeclaration | L34–34 | void Drilling.UI.Views.CManualInspectionUiCellLayout.CellNo.init |
| ModelType | PropertyDeclaration | L35–35 | int Drilling.UI.Views.CManualInspectionUiCellLayout.ModelType |
| get_ModelType | GetAccessorDeclaration | L35–35 | int Drilling.UI.Views.CManualInspectionUiCellLayout.ModelType.get |
| set_ModelType | InitAccessorDeclaration | L35–35 | void Drilling.UI.Views.CManualInspectionUiCellLayout.ModelType.init |
| BoundaryMm | PropertyDeclaration | L36–36 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiLayoutVertex> Drilling.UI.Views.CManualInspectionUiCellLayout.BoundaryMm |
| get_BoundaryMm | GetAccessorDeclaration | L36–36 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiLayoutVertex> Drilling.UI.Views.CManualInspectionUiCellLayout.BoundaryMm.get |
| set_BoundaryMm | InitAccessorDeclaration | L36–36 | void Drilling.UI.Views.CManualInspectionUiCellLayout.BoundaryMm.init |
| Enabled | PropertyDeclaration | L37–37 | bool Drilling.UI.Views.CManualInspectionUiCellLayout.Enabled |
| get_Enabled | GetAccessorDeclaration | L37–37 | bool Drilling.UI.Views.CManualInspectionUiCellLayout.Enabled.get |
| set_Enabled | InitAccessorDeclaration | L37–37 | void Drilling.UI.Views.CManualInspectionUiCellLayout.Enabled.init |
| IsOperatorResult | PropertyDeclaration | L43–43 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsOperatorResult |
| get_IsOperatorResult | GetAccessorDeclaration | L43–43 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsOperatorResult.get |
| set_IsOperatorResult | InitAccessorDeclaration | L43–43 | void Drilling.UI.Views.CManualInspectionUiPoint.IsOperatorResult.init |
| OperatorReason | PropertyDeclaration | L44–44 | string Drilling.UI.Views.CManualInspectionUiPoint.OperatorReason |
| get_OperatorReason | GetAccessorDeclaration | L44–44 | string Drilling.UI.Views.CManualInspectionUiPoint.OperatorReason.get |
| set_OperatorReason | InitAccessorDeclaration | L44–44 | void Drilling.UI.Views.CManualInspectionUiPoint.OperatorReason.init |
| Key | PropertyDeclaration | L45–45 | string Drilling.UI.Views.CManualInspectionUiPoint.Key |
| get_Key | GetAccessorDeclaration | L45–45 | string Drilling.UI.Views.CManualInspectionUiPoint.Key.get |
| set_Key | InitAccessorDeclaration | L45–45 | void Drilling.UI.Views.CManualInspectionUiPoint.Key.init |
| CellNo | PropertyDeclaration | L46–46 | int Drilling.UI.Views.CManualInspectionUiPoint.CellNo |
| get_CellNo | GetAccessorDeclaration | L46–46 | int Drilling.UI.Views.CManualInspectionUiPoint.CellNo.get |
| set_CellNo | InitAccessorDeclaration | L46–46 | void Drilling.UI.Views.CManualInspectionUiPoint.CellNo.init |
| HeadNo | PropertyDeclaration | L47–47 | int Drilling.UI.Views.CManualInspectionUiPoint.HeadNo |
| get_HeadNo | GetAccessorDeclaration | L47–47 | int Drilling.UI.Views.CManualInspectionUiPoint.HeadNo.get |
| set_HeadNo | InitAccessorDeclaration | L47–47 | void Drilling.UI.Views.CManualInspectionUiPoint.HeadNo.init |
| ShotNo | PropertyDeclaration | L48–48 | int Drilling.UI.Views.CManualInspectionUiPoint.ShotNo |
| get_ShotNo | GetAccessorDeclaration | L48–48 | int Drilling.UI.Views.CManualInspectionUiPoint.ShotNo.get |
| set_ShotNo | InitAccessorDeclaration | L48–48 | void Drilling.UI.Views.CManualInspectionUiPoint.ShotNo.init |
| BeamNo | PropertyDeclaration | L49–49 | int Drilling.UI.Views.CManualInspectionUiPoint.BeamNo |
| get_BeamNo | GetAccessorDeclaration | L49–49 | int Drilling.UI.Views.CManualInspectionUiPoint.BeamNo.get |
| set_BeamNo | InitAccessorDeclaration | L49–49 | void Drilling.UI.Views.CManualInspectionUiPoint.BeamNo.init |
| Row | PropertyDeclaration | L50–50 | int Drilling.UI.Views.CManualInspectionUiPoint.Row |
| get_Row | GetAccessorDeclaration | L50–50 | int Drilling.UI.Views.CManualInspectionUiPoint.Row.get |
| set_Row | InitAccessorDeclaration | L50–50 | void Drilling.UI.Views.CManualInspectionUiPoint.Row.init |
| Column | PropertyDeclaration | L51–51 | int Drilling.UI.Views.CManualInspectionUiPoint.Column |
| get_Column | GetAccessorDeclaration | L51–51 | int Drilling.UI.Views.CManualInspectionUiPoint.Column.get |
| set_Column | InitAccessorDeclaration | L51–51 | void Drilling.UI.Views.CManualInspectionUiPoint.Column.init |
| IsMasked | PropertyDeclaration | L52–52 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMasked |
| get_IsMasked | GetAccessorDeclaration | L52–52 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMasked.get |
| set_IsMasked | InitAccessorDeclaration | L52–52 | void Drilling.UI.Views.CManualInspectionUiPoint.IsMasked.init |
| IsMeasurementOffsetInitialized | PropertyDeclaration | L53–53 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementOffsetInitialized |
| get_IsMeasurementOffsetInitialized | GetAccessorDeclaration | L53–53 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementOffsetInitialized.get |
| set_IsMeasurementOffsetInitialized | InitAccessorDeclaration | L53–53 | void Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementOffsetInitialized.init |
| IsMeasurementStateCleared | PropertyDeclaration | L54–54 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementStateCleared |
| get_IsMeasurementStateCleared | GetAccessorDeclaration | L54–54 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementStateCleared.get |
| set_IsMeasurementStateCleared | InitAccessorDeclaration | L54–54 | void Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementStateCleared.init |
| CanCopyReferenceState | PropertyDeclaration | L55–55 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanCopyReferenceState |
| get_CanCopyReferenceState | GetAccessorDeclaration | L55–55 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanCopyReferenceState.get |
| set_CanCopyReferenceState | InitAccessorDeclaration | L55–55 | void Drilling.UI.Views.CManualInspectionUiPoint.CanCopyReferenceState.init |
| DesignXmm | PropertyDeclaration | L56–56 | double Drilling.UI.Views.CManualInspectionUiPoint.DesignXmm |
| get_DesignXmm | GetAccessorDeclaration | L56–56 | double Drilling.UI.Views.CManualInspectionUiPoint.DesignXmm.get |
| set_DesignXmm | InitAccessorDeclaration | L56–56 | void Drilling.UI.Views.CManualInspectionUiPoint.DesignXmm.init |
| DesignYmm | PropertyDeclaration | L57–57 | double Drilling.UI.Views.CManualInspectionUiPoint.DesignYmm |
| get_DesignYmm | GetAccessorDeclaration | L57–57 | double Drilling.UI.Views.CManualInspectionUiPoint.DesignYmm.get |
| set_DesignYmm | InitAccessorDeclaration | L57–57 | void Drilling.UI.Views.CManualInspectionUiPoint.DesignYmm.init |
| WorkingJudge | PropertyDeclaration | L58–58 | string Drilling.UI.Views.CManualInspectionUiPoint.WorkingJudge |
| get_WorkingJudge | GetAccessorDeclaration | L58–58 | string Drilling.UI.Views.CManualInspectionUiPoint.WorkingJudge.get |
| set_WorkingJudge | InitAccessorDeclaration | L58–58 | void Drilling.UI.Views.CManualInspectionUiPoint.WorkingJudge.init |
| OriginalJudge | PropertyDeclaration | L59–59 | string Drilling.UI.Views.CManualInspectionUiPoint.OriginalJudge |
| get_OriginalJudge | GetAccessorDeclaration | L59–59 | string Drilling.UI.Views.CManualInspectionUiPoint.OriginalJudge.get |
| set_OriginalJudge | InitAccessorDeclaration | L59–59 | void Drilling.UI.Views.CManualInspectionUiPoint.OriginalJudge.init |
| WorkingXUm | PropertyDeclaration | L60–60 | double? Drilling.UI.Views.CManualInspectionUiPoint.WorkingXUm |
| get_WorkingXUm | GetAccessorDeclaration | L60–60 | double? Drilling.UI.Views.CManualInspectionUiPoint.WorkingXUm.get |
| set_WorkingXUm | InitAccessorDeclaration | L60–60 | void Drilling.UI.Views.CManualInspectionUiPoint.WorkingXUm.init |
| WorkingYUm | PropertyDeclaration | L61–61 | double? Drilling.UI.Views.CManualInspectionUiPoint.WorkingYUm |
| get_WorkingYUm | GetAccessorDeclaration | L61–61 | double? Drilling.UI.Views.CManualInspectionUiPoint.WorkingYUm.get |
| set_WorkingYUm | InitAccessorDeclaration | L61–61 | void Drilling.UI.Views.CManualInspectionUiPoint.WorkingYUm.init |
| OriginalXUm | PropertyDeclaration | L62–62 | double? Drilling.UI.Views.CManualInspectionUiPoint.OriginalXUm |
| get_OriginalXUm | GetAccessorDeclaration | L62–62 | double? Drilling.UI.Views.CManualInspectionUiPoint.OriginalXUm.get |
| set_OriginalXUm | InitAccessorDeclaration | L62–62 | void Drilling.UI.Views.CManualInspectionUiPoint.OriginalXUm.init |
| OriginalYUm | PropertyDeclaration | L63–63 | double? Drilling.UI.Views.CManualInspectionUiPoint.OriginalYUm |
| get_OriginalYUm | GetAccessorDeclaration | L63–63 | double? Drilling.UI.Views.CManualInspectionUiPoint.OriginalYUm.get |
| set_OriginalYUm | InitAccessorDeclaration | L63–63 | void Drilling.UI.Views.CManualInspectionUiPoint.OriginalYUm.init |
| BaseXUm | PropertyDeclaration | L64–64 | double Drilling.UI.Views.CManualInspectionUiPoint.BaseXUm |
| get_BaseXUm | GetAccessorDeclaration | L64–64 | double Drilling.UI.Views.CManualInspectionUiPoint.BaseXUm.get |
| set_BaseXUm | InitAccessorDeclaration | L64–64 | void Drilling.UI.Views.CManualInspectionUiPoint.BaseXUm.init |
| BaseYUm | PropertyDeclaration | L65–65 | double Drilling.UI.Views.CManualInspectionUiPoint.BaseYUm |
| get_BaseYUm | GetAccessorDeclaration | L65–65 | double Drilling.UI.Views.CManualInspectionUiPoint.BaseYUm.get |
| set_BaseYUm | InitAccessorDeclaration | L65–65 | void Drilling.UI.Views.CManualInspectionUiPoint.BaseYUm.init |
| HasAppliedOffset | PropertyDeclaration | L67–67 | bool Drilling.UI.Views.CManualInspectionUiPoint.HasAppliedOffset |
| get_HasAppliedOffset | GetAccessorDeclaration | L67–67 | bool Drilling.UI.Views.CManualInspectionUiPoint.HasAppliedOffset.get |
| set_HasAppliedOffset | InitAccessorDeclaration | L67–67 | void Drilling.UI.Views.CManualInspectionUiPoint.HasAppliedOffset.init |
| AppliedLevel | PropertyDeclaration | L68–68 | int? Drilling.UI.Views.CManualInspectionUiPoint.AppliedLevel |
| get_AppliedLevel | GetAccessorDeclaration | L68–68 | int? Drilling.UI.Views.CManualInspectionUiPoint.AppliedLevel.get |
| set_AppliedLevel | InitAccessorDeclaration | L68–68 | void Drilling.UI.Views.CManualInspectionUiPoint.AppliedLevel.init |
| AppliedMetricUm | PropertyDeclaration | L69–69 | double? Drilling.UI.Views.CManualInspectionUiPoint.AppliedMetricUm |
| get_AppliedMetricUm | GetAccessorDeclaration | L69–69 | double? Drilling.UI.Views.CManualInspectionUiPoint.AppliedMetricUm.get |
| set_AppliedMetricUm | InitAccessorDeclaration | L69–69 | void Drilling.UI.Views.CManualInspectionUiPoint.AppliedMetricUm.init |
| DisplayedMeasurementOrigin | PropertyDeclaration | L70–70 | string Drilling.UI.Views.CManualInspectionUiPoint.DisplayedMeasurementOrigin |
| get_DisplayedMeasurementOrigin | GetAccessorDeclaration | L70–70 | string Drilling.UI.Views.CManualInspectionUiPoint.DisplayedMeasurementOrigin.get |
| set_DisplayedMeasurementOrigin | InitAccessorDeclaration | L70–70 | void Drilling.UI.Views.CManualInspectionUiPoint.DisplayedMeasurementOrigin.init |
| MeasurementSourcePath | PropertyDeclaration | L71–71 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementSourcePath |
| get_MeasurementSourcePath | GetAccessorDeclaration | L71–71 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementSourcePath.get |
| set_MeasurementSourcePath | InitAccessorDeclaration | L71–71 | void Drilling.UI.Views.CManualInspectionUiPoint.MeasurementSourcePath.init |
| CandidateXUm | PropertyDeclaration | L72–72 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateXUm |
| get_CandidateXUm | GetAccessorDeclaration | L72–72 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateXUm.get |
| set_CandidateXUm | InitAccessorDeclaration | L72–72 | void Drilling.UI.Views.CManualInspectionUiPoint.CandidateXUm.init |
| CandidateYUm | PropertyDeclaration | L73–73 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateYUm |
| get_CandidateYUm | GetAccessorDeclaration | L73–73 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateYUm.get |
| set_CandidateYUm | InitAccessorDeclaration | L73–73 | void Drilling.UI.Views.CManualInspectionUiPoint.CandidateYUm.init |
| CandidateDeltaXUm | PropertyDeclaration | L75–75 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaXUm |
| get_CandidateDeltaXUm | GetAccessorDeclaration | L75–75 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaXUm.get |
| set_CandidateDeltaXUm | InitAccessorDeclaration | L75–75 | void Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaXUm.init |
| CandidateDeltaYUm | PropertyDeclaration | L76–76 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaYUm |
| get_CandidateDeltaYUm | GetAccessorDeclaration | L76–76 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaYUm.get |
| set_CandidateDeltaYUm | InitAccessorDeclaration | L76–76 | void Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaYUm.init |
| ReferenceFinalXUm | PropertyDeclaration | L78–78 | double? Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalXUm |
| get_ReferenceFinalXUm | GetAccessorDeclaration | L78–78 | double? Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalXUm.get |
| set_ReferenceFinalXUm | InitAccessorDeclaration | L78–78 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalXUm.init |
| ReferenceFinalYUm | PropertyDeclaration | L79–79 | double? Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalYUm |
| get_ReferenceFinalYUm | GetAccessorDeclaration | L79–79 | double? Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalYUm.get |
| set_ReferenceFinalYUm | InitAccessorDeclaration | L79–79 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalYUm.init |
| ReferenceValueKind | PropertyDeclaration | L80–80 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueKind |
| get_ReferenceValueKind | GetAccessorDeclaration | L80–80 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueKind.get |
| set_ReferenceValueKind | InitAccessorDeclaration | L80–80 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueKind.init |
| ReferenceValueJudge | PropertyDeclaration | L81–81 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueJudge |
| get_ReferenceValueJudge | GetAccessorDeclaration | L81–81 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueJudge.get |
| set_ReferenceValueJudge | InitAccessorDeclaration | L81–81 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueJudge.init |
| ReferenceValueUnavailableReason | PropertyDeclaration | L82–82 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueUnavailableReason |
| get_ReferenceValueUnavailableReason | GetAccessorDeclaration | L82–82 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueUnavailableReason.get |
| set_ReferenceValueUnavailableReason | InitAccessorDeclaration | L82–82 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueUnavailableReason.init |
| Source | PropertyDeclaration | L83–83 | string Drilling.UI.Views.CManualInspectionUiPoint.Source |
| get_Source | GetAccessorDeclaration | L83–83 | string Drilling.UI.Views.CManualInspectionUiPoint.Source.get |
| set_Source | InitAccessorDeclaration | L83–83 | void Drilling.UI.Views.CManualInspectionUiPoint.Source.init |
| IsProxy | PropertyDeclaration | L84–84 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsProxy |
| get_IsProxy | GetAccessorDeclaration | L84–84 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsProxy.get |
| set_IsProxy | InitAccessorDeclaration | L84–84 | void Drilling.UI.Views.CManualInspectionUiPoint.IsProxy.init |
| ReferenceKey | PropertyDeclaration | L85–85 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceKey |
| get_ReferenceKey | GetAccessorDeclaration | L85–85 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceKey.get |
| set_ReferenceKey | InitAccessorDeclaration | L85–85 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceKey.init |
| MeasurementToken | PropertyDeclaration | L86–86 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementToken |
| get_MeasurementToken | GetAccessorDeclaration | L86–86 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementToken.get |
| set_MeasurementToken | InitAccessorDeclaration | L86–86 | void Drilling.UI.Views.CManualInspectionUiPoint.MeasurementToken.init |
| Details | PropertyDeclaration | L87–87 | string Drilling.UI.Views.CManualInspectionUiPoint.Details |
| get_Details | GetAccessorDeclaration | L87–87 | string Drilling.UI.Views.CManualInspectionUiPoint.Details.get |
| set_Details | InitAccessorDeclaration | L87–87 | void Drilling.UI.Views.CManualInspectionUiPoint.Details.init |
| CanUseImportedForCorrection | PropertyDeclaration | L88–88 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanUseImportedForCorrection |
| get_CanUseImportedForCorrection | GetAccessorDeclaration | L88–88 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanUseImportedForCorrection.get |
| set_CanUseImportedForCorrection | InitAccessorDeclaration | L88–88 | void Drilling.UI.Views.CManualInspectionUiPoint.CanUseImportedForCorrection.init |
| HasWorkingMeasurement | PropertyDeclaration | L94–94 | bool Drilling.UI.Views.CManualInspectionUiPoint.HasWorkingMeasurement |
| HasMeasurementHistory | PropertyDeclaration | L95–96 | bool Drilling.UI.Views.CManualInspectionUiPoint.HasMeasurementHistory |
| UsesAppliedMeasurement | PropertyDeclaration | L99–99 | bool Drilling.UI.Views.CManualInspectionUiPoint.UsesAppliedMeasurement |
| MeasurementXUm | PropertyDeclaration | L100–100 | double? Drilling.UI.Views.CManualInspectionUiPoint.MeasurementXUm |
| MeasurementYUm | PropertyDeclaration | L101–101 | double? Drilling.UI.Views.CManualInspectionUiPoint.MeasurementYUm |
| MeasurementErrorText | PropertyDeclaration | L102–102 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementErrorText |
| MeasurementStatusText | PropertyDeclaration | L103–104 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementStatusText |
| MeasurementBasisText | PropertyDeclaration | L105–106 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementBasisText |
| MeasurementSourceCode | PropertyDeclaration | L107–107 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementSourceCode |
| CanBeReference | PropertyDeclaration | L108–108 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanBeReference |
| CanCopyAsReference | PropertyDeclaration | L109–113 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanCopyAsReference |
| Identity | PropertyDeclaration | L114–114 | string Drilling.UI.Views.CManualInspectionUiPoint.Identity |
| WorkingErrorText | PropertyDeclaration | L115–115 | string Drilling.UI.Views.CManualInspectionUiPoint.WorkingErrorText |
| OriginalErrorText | PropertyDeclaration | L116–116 | string Drilling.UI.Views.CManualInspectionUiPoint.OriginalErrorText |
| BaseOffsetText | PropertyDeclaration | L117–117 | string Drilling.UI.Views.CManualInspectionUiPoint.BaseOffsetText |
| CandidateOffsetText | PropertyDeclaration | L118–119 | string Drilling.UI.Views.CManualInspectionUiPoint.CandidateOffsetText |
| SourceText | PropertyDeclaration | L120–121 | string Drilling.UI.Views.CManualInspectionUiPoint.SourceText |
| ReferenceText | PropertyDeclaration | L122–122 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceText |
| Finite | MethodDeclaration | L123–123 | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) |
| Number | MethodDeclaration | L124–125 | string Drilling.UI.Views.CManualInspectionUiPoint.Number(double?, bool) |
| Pair | MethodDeclaration | L126–126 | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) |
| Key | PropertyDeclaration | L131–131 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Key |
| get_Key | GetAccessorDeclaration | L131–131 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Key.get |
| set_Key | InitAccessorDeclaration | L131–131 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.Key.init |
| Source | PropertyDeclaration | L132–132 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Source |
| get_Source | GetAccessorDeclaration | L132–132 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Source.get |
| set_Source | InitAccessorDeclaration | L132–132 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.Source.init |
| BaseXUm | PropertyDeclaration | L133–133 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseXUm |
| get_BaseXUm | GetAccessorDeclaration | L133–133 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseXUm.get |
| set_BaseXUm | InitAccessorDeclaration | L133–133 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseXUm.init |
| BaseYUm | PropertyDeclaration | L134–134 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseYUm |
| get_BaseYUm | GetAccessorDeclaration | L134–134 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseYUm.get |
| set_BaseYUm | InitAccessorDeclaration | L134–134 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseYUm.init |
| DeltaXUm | PropertyDeclaration | L135–135 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaXUm |
| get_DeltaXUm | GetAccessorDeclaration | L135–135 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaXUm.get |
| set_DeltaXUm | InitAccessorDeclaration | L135–135 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaXUm.init |
| DeltaYUm | PropertyDeclaration | L136–136 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaYUm |
| get_DeltaYUm | GetAccessorDeclaration | L136–136 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaYUm.get |
| set_DeltaYUm | InitAccessorDeclaration | L136–136 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaYUm.init |
| FinalXUm | PropertyDeclaration | L137–137 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalXUm |
| get_FinalXUm | GetAccessorDeclaration | L137–137 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalXUm.get |
| set_FinalXUm | InitAccessorDeclaration | L137–137 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalXUm.init |
| FinalYUm | PropertyDeclaration | L138–138 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalYUm |
| get_FinalYUm | GetAccessorDeclaration | L138–138 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalYUm.get |
| set_FinalYUm | InitAccessorDeclaration | L138–138 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalYUm.init |
| Reason | PropertyDeclaration | L139–139 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Reason |
| get_Reason | GetAccessorDeclaration | L139–139 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Reason.get |
| set_Reason | InitAccessorDeclaration | L139–139 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.Reason.init |
| BaseText | PropertyDeclaration | L140–140 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseText |
| DeltaText | PropertyDeclaration | L141–141 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaText |
| FinalText | PropertyDeclaration | L142–142 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalText |
| Id | PropertyDeclaration | L147–147 | string Drilling.UI.Views.CManualInspectionUiRevision.Id |
| get_Id | GetAccessorDeclaration | L147–147 | string Drilling.UI.Views.CManualInspectionUiRevision.Id.get |
| set_Id | InitAccessorDeclaration | L147–147 | void Drilling.UI.Views.CManualInspectionUiRevision.Id.init |
| CreatedAt | PropertyDeclaration | L148–148 | string Drilling.UI.Views.CManualInspectionUiRevision.CreatedAt |
| get_CreatedAt | GetAccessorDeclaration | L148–148 | string Drilling.UI.Views.CManualInspectionUiRevision.CreatedAt.get |
| set_CreatedAt | InitAccessorDeclaration | L148–148 | void Drilling.UI.Views.CManualInspectionUiRevision.CreatedAt.init |
| Reason | PropertyDeclaration | L149–149 | string Drilling.UI.Views.CManualInspectionUiRevision.Reason |
| get_Reason | GetAccessorDeclaration | L149–149 | string Drilling.UI.Views.CManualInspectionUiRevision.Reason.get |
| set_Reason | InitAccessorDeclaration | L149–149 | void Drilling.UI.Views.CManualInspectionUiRevision.Reason.init |
| DisplayText | PropertyDeclaration | L150–150 | string Drilling.UI.Views.CManualInspectionUiRevision.DisplayText |
| Metric | MethodDeclaration | L159–168 | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) |
| Evaluate | MethodDeclaration | L170–177 | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) |
| Version | PropertyDeclaration | L186–186 | long Drilling.UI.Views.CManualInspectionUiSnapshot.Version |
| get_Version | GetAccessorDeclaration | L186–186 | long Drilling.UI.Views.CManualInspectionUiSnapshot.Version.get |
| set_Version | InitAccessorDeclaration | L186–186 | void Drilling.UI.Views.CManualInspectionUiSnapshot.Version.init |
| RecipeId | PropertyDeclaration | L187–187 | string Drilling.UI.Views.CManualInspectionUiSnapshot.RecipeId |
| get_RecipeId | GetAccessorDeclaration | L187–187 | string Drilling.UI.Views.CManualInspectionUiSnapshot.RecipeId.get |
| set_RecipeId | InitAccessorDeclaration | L187–187 | void Drilling.UI.Views.CManualInspectionUiSnapshot.RecipeId.init |
| RunId | PropertyDeclaration | L188–188 | string Drilling.UI.Views.CManualInspectionUiSnapshot.RunId |
| get_RunId | GetAccessorDeclaration | L188–188 | string Drilling.UI.Views.CManualInspectionUiSnapshot.RunId.get |
| set_RunId | InitAccessorDeclaration | L188–188 | void Drilling.UI.Views.CManualInspectionUiSnapshot.RunId.init |
| CoordinateSignature | PropertyDeclaration | L189–189 | string Drilling.UI.Views.CManualInspectionUiSnapshot.CoordinateSignature |
| get_CoordinateSignature | GetAccessorDeclaration | L189–189 | string Drilling.UI.Views.CManualInspectionUiSnapshot.CoordinateSignature.get |
| set_CoordinateSignature | InitAccessorDeclaration | L189–189 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CoordinateSignature.init |
| ActiveRevisionId | PropertyDeclaration | L190–190 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveRevisionId |
| get_ActiveRevisionId | GetAccessorDeclaration | L190–190 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveRevisionId.get |
| set_ActiveRevisionId | InitAccessorDeclaration | L190–190 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveRevisionId.init |
| HasFinalOffsetSnapshot | PropertyDeclaration | L192–192 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.HasFinalOffsetSnapshot |
| get_HasFinalOffsetSnapshot | GetAccessorDeclaration | L192–192 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.HasFinalOffsetSnapshot.get |
| set_HasFinalOffsetSnapshot | InitAccessorDeclaration | L192–192 | void Drilling.UI.Views.CManualInspectionUiSnapshot.HasFinalOffsetSnapshot.init |
| FinalOffsetPoints | PropertyDeclaration | L193–194 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetPoints |
| get_FinalOffsetPoints | GetAccessorDeclaration | L193–193 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetPoints.get |
| set_FinalOffsetPoints | InitAccessorDeclaration | L193–193 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetPoints.init |
| FinalInitializedOffsetKeys | PropertyDeclaration | L195–195 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedOffsetKeys |
| get_FinalInitializedOffsetKeys | GetAccessorDeclaration | L195–195 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedOffsetKeys.get |
| set_FinalInitializedOffsetKeys | InitAccessorDeclaration | L195–195 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedOffsetKeys.init |
| FinalInitializedPointKeys | PropertyDeclaration | L196–196 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedPointKeys |
| get_FinalInitializedPointKeys | GetAccessorDeclaration | L196–196 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedPointKeys.get |
| set_FinalInitializedPointKeys | InitAccessorDeclaration | L196–196 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedPointKeys.init |
| FinalAppliedPointKeys | PropertyDeclaration | L197–197 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalAppliedPointKeys |
| get_FinalAppliedPointKeys | GetAccessorDeclaration | L197–197 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalAppliedPointKeys.get |
| set_FinalAppliedPointKeys | InitAccessorDeclaration | L197–197 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalAppliedPointKeys.init |
| FinalOffsetFilePath | PropertyDeclaration | L198–198 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFilePath |
| get_FinalOffsetFilePath | GetAccessorDeclaration | L198–198 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFilePath.get |
| set_FinalOffsetFilePath | InitAccessorDeclaration | L198–198 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFilePath.init |
| FinalOffsetFileName | PropertyDeclaration | L199–199 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFileName |
| get_FinalOffsetFileName | GetAccessorDeclaration | L199–199 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFileName.get |
| set_FinalOffsetFileName | InitAccessorDeclaration | L199–199 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFileName.init |
| FinalOffsetSavedAt | PropertyDeclaration | L200–200 | System.DateTimeOffset? Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetSavedAt |
| get_FinalOffsetSavedAt | GetAccessorDeclaration | L200–200 | System.DateTimeOffset? Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetSavedAt.get |
| set_FinalOffsetSavedAt | InitAccessorDeclaration | L200–200 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetSavedAt.init |
| FinalOffsetContentSha256 | PropertyDeclaration | L201–201 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetContentSha256 |
| get_FinalOffsetContentSha256 | GetAccessorDeclaration | L201–201 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetContentSha256.get |
| set_FinalOffsetContentSha256 | InitAccessorDeclaration | L201–201 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetContentSha256.init |
| FinalOffsetRevisionId | PropertyDeclaration | L202–202 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRevisionId |
| get_FinalOffsetRevisionId | GetAccessorDeclaration | L202–202 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRevisionId.get |
| set_FinalOffsetRevisionId | InitAccessorDeclaration | L202–202 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRevisionId.init |
| FinalOffsetRowCount | PropertyDeclaration | L203–203 | int Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRowCount |
| get_FinalOffsetRowCount | GetAccessorDeclaration | L203–203 | int Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRowCount.get |
| set_FinalOffsetRowCount | InitAccessorDeclaration | L203–203 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRowCount.init |
| FinalOffsetInitializedRowCount | PropertyDeclaration | L204–204 | int Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetInitializedRowCount |
| get_FinalOffsetInitializedRowCount | GetAccessorDeclaration | L204–204 | int Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetInitializedRowCount.get |
| set_FinalOffsetInitializedRowCount | InitAccessorDeclaration | L204–204 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetInitializedRowCount.init |
| FinalOffsetStatusText | PropertyDeclaration | L205–205 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetStatusText |
| get_FinalOffsetStatusText | GetAccessorDeclaration | L205–205 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetStatusText.get |
| set_FinalOffsetStatusText | InitAccessorDeclaration | L205–205 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetStatusText.init |
| LastSaveVerificationCode | PropertyDeclaration | L208–208 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationCode |
| get_LastSaveVerificationCode | GetAccessorDeclaration | L208–208 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationCode.get |
| set_LastSaveVerificationCode | InitAccessorDeclaration | L208–208 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationCode.init |
| LastSaveVerificationText | PropertyDeclaration | L209–209 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationText |
| get_LastSaveVerificationText | GetAccessorDeclaration | L209–209 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationText.get |
| set_LastSaveVerificationText | InitAccessorDeclaration | L209–209 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationText.init |
| LastSavedRevisionId | PropertyDeclaration | L210–210 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSavedRevisionId |
| get_LastSavedRevisionId | GetAccessorDeclaration | L210–210 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSavedRevisionId.get |
| set_LastSavedRevisionId | InitAccessorDeclaration | L210–210 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LastSavedRevisionId.init |
| SourcePath | PropertyDeclaration | L211–211 | string Drilling.UI.Views.CManualInspectionUiSnapshot.SourcePath |
| get_SourcePath | GetAccessorDeclaration | L211–211 | string Drilling.UI.Views.CManualInspectionUiSnapshot.SourcePath.get |
| set_SourcePath | InitAccessorDeclaration | L211–211 | void Drilling.UI.Views.CManualInspectionUiSnapshot.SourcePath.init |
| IsSimulation | PropertyDeclaration | L212–212 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsSimulation |
| get_IsSimulation | GetAccessorDeclaration | L212–212 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsSimulation.get |
| set_IsSimulation | InitAccessorDeclaration | L212–212 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsSimulation.init |
| IsBusy | PropertyDeclaration | L213–213 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsBusy |
| get_IsBusy | GetAccessorDeclaration | L213–213 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsBusy.get |
| set_IsBusy | InitAccessorDeclaration | L213–213 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsBusy.init |
| ProgressStage | PropertyDeclaration | L215–215 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressStage |
| get_ProgressStage | GetAccessorDeclaration | L215–215 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressStage.get |
| set_ProgressStage | InitAccessorDeclaration | L215–215 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressStage.init |
| ProgressText | PropertyDeclaration | L216–216 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressText |
| get_ProgressText | GetAccessorDeclaration | L216–216 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressText.get |
| set_ProgressText | InitAccessorDeclaration | L216–216 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressText.init |
| IsProgressIndeterminate | PropertyDeclaration | L217–217 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsProgressIndeterminate |
| get_IsProgressIndeterminate | GetAccessorDeclaration | L217–217 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsProgressIndeterminate.get |
| set_IsProgressIndeterminate | InitAccessorDeclaration | L217–217 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsProgressIndeterminate.init |
| IsReadOnly | PropertyDeclaration | L218–218 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsReadOnly |
| get_IsReadOnly | GetAccessorDeclaration | L218–218 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsReadOnly.get |
| set_IsReadOnly | InitAccessorDeclaration | L218–218 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsReadOnly.init |
| CanReturnToPreviousWorkspace | PropertyDeclaration | L219–219 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanReturnToPreviousWorkspace |
| get_CanReturnToPreviousWorkspace | GetAccessorDeclaration | L219–219 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanReturnToPreviousWorkspace.get |
| set_CanReturnToPreviousWorkspace | InitAccessorDeclaration | L219–219 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanReturnToPreviousWorkspace.init |
| IsOffsetEditPending | PropertyDeclaration | L220–220 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsOffsetEditPending |
| get_IsOffsetEditPending | GetAccessorDeclaration | L220–220 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsOffsetEditPending.get |
| set_IsOffsetEditPending | InitAccessorDeclaration | L220–220 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsOffsetEditPending.init |
| PendingOffsetCellNo | PropertyDeclaration | L221–221 | int? Drilling.UI.Views.CManualInspectionUiSnapshot.PendingOffsetCellNo |
| get_PendingOffsetCellNo | GetAccessorDeclaration | L221–221 | int? Drilling.UI.Views.CManualInspectionUiSnapshot.PendingOffsetCellNo.get |
| set_PendingOffsetCellNo | InitAccessorDeclaration | L221–221 | void Drilling.UI.Views.CManualInspectionUiSnapshot.PendingOffsetCellNo.init |
| OffsetInitPending | PropertyDeclaration | L222–222 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetInitPending |
| get_OffsetInitPending | GetAccessorDeclaration | L222–222 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetInitPending.get |
| set_OffsetInitPending | InitAccessorDeclaration | L222–222 | void Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetInitPending.init |
| OffsetSummaryText | PropertyDeclaration | L223–223 | string Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetSummaryText |
| get_OffsetSummaryText | GetAccessorDeclaration | L223–223 | string Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetSummaryText.get |
| set_OffsetSummaryText | InitAccessorDeclaration | L223–223 | void Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetSummaryText.init |
| LastMeasuredPointKey | PropertyDeclaration | L224–224 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasuredPointKey |
| get_LastMeasuredPointKey | GetAccessorDeclaration | L224–224 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasuredPointKey.get |
| set_LastMeasuredPointKey | InitAccessorDeclaration | L224–224 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasuredPointKey.init |
| CurrentPositionPointKey | PropertyDeclaration | L226–226 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.CurrentPositionPointKey |
| get_CurrentPositionPointKey | GetAccessorDeclaration | L226–226 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.CurrentPositionPointKey.get |
| set_CurrentPositionPointKey | InitAccessorDeclaration | L226–226 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CurrentPositionPointKey.init |
| IsMeasurementInProgress | PropertyDeclaration | L228–228 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsMeasurementInProgress |
| get_IsMeasurementInProgress | GetAccessorDeclaration | L228–228 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsMeasurementInProgress.get |
| set_IsMeasurementInProgress | InitAccessorDeclaration | L228–228 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsMeasurementInProgress.init |
| ActiveMeasurementPointKey | PropertyDeclaration | L229–229 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKey |
| get_ActiveMeasurementPointKey | GetAccessorDeclaration | L229–229 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKey.get |
| set_ActiveMeasurementPointKey | InitAccessorDeclaration | L229–229 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKey.init |
| ActiveMeasurementPointKeys | PropertyDeclaration | L230–230 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKeys |
| get_ActiveMeasurementPointKeys | GetAccessorDeclaration | L230–230 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKeys.get |
| set_ActiveMeasurementPointKeys | InitAccessorDeclaration | L230–230 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKeys.init |
| MeasurementSequence | PropertyDeclaration | L231–231 | long Drilling.UI.Views.CManualInspectionUiSnapshot.MeasurementSequence |
| get_MeasurementSequence | GetAccessorDeclaration | L231–231 | long Drilling.UI.Views.CManualInspectionUiSnapshot.MeasurementSequence.get |
| set_MeasurementSequence | InitAccessorDeclaration | L231–231 | void Drilling.UI.Views.CManualInspectionUiSnapshot.MeasurementSequence.init |
| LastMeasurementText | PropertyDeclaration | L232–232 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasurementText |
| get_LastMeasurementText | GetAccessorDeclaration | L232–232 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasurementText.get |
| set_LastMeasurementText | InitAccessorDeclaration | L232–232 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasurementText.init |
| CellLayouts | PropertyDeclaration | L233–233 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayouts |
| get_CellLayouts | GetAccessorDeclaration | L233–233 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayouts.get |
| set_CellLayouts | InitAccessorDeclaration | L233–233 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayouts.init |
| CellLayoutYDown | PropertyDeclaration | L234–234 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayoutYDown |
| get_CellLayoutYDown | GetAccessorDeclaration | L234–234 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayoutYDown.get |
| set_CellLayoutYDown | InitAccessorDeclaration | L234–234 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayoutYDown.init |
| GlassWidthMm | PropertyDeclaration | L235–235 | double Drilling.UI.Views.CManualInspectionUiSnapshot.GlassWidthMm |
| get_GlassWidthMm | GetAccessorDeclaration | L235–235 | double Drilling.UI.Views.CManualInspectionUiSnapshot.GlassWidthMm.get |
| set_GlassWidthMm | InitAccessorDeclaration | L235–235 | void Drilling.UI.Views.CManualInspectionUiSnapshot.GlassWidthMm.init |
| GlassHeightMm | PropertyDeclaration | L236–236 | double Drilling.UI.Views.CManualInspectionUiSnapshot.GlassHeightMm |
| get_GlassHeightMm | GetAccessorDeclaration | L236–236 | double Drilling.UI.Views.CManualInspectionUiSnapshot.GlassHeightMm.get |
| set_GlassHeightMm | InitAccessorDeclaration | L236–236 | void Drilling.UI.Views.CManualInspectionUiSnapshot.GlassHeightMm.init |
| HasIncomplete | PropertyDeclaration | L237–237 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.HasIncomplete |
| get_HasIncomplete | GetAccessorDeclaration | L237–237 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.HasIncomplete.get |
| set_HasIncomplete | InitAccessorDeclaration | L237–237 | void Drilling.UI.Views.CManualInspectionUiSnapshot.HasIncomplete.init |
| RemainingCount | PropertyDeclaration | L238–238 | int Drilling.UI.Views.CManualInspectionUiSnapshot.RemainingCount |
| get_RemainingCount | GetAccessorDeclaration | L238–238 | int Drilling.UI.Views.CManualInspectionUiSnapshot.RemainingCount.get |
| set_RemainingCount | InitAccessorDeclaration | L238–238 | void Drilling.UI.Views.CManualInspectionUiSnapshot.RemainingCount.init |
| CompletedCount | PropertyDeclaration | L239–239 | int Drilling.UI.Views.CManualInspectionUiSnapshot.CompletedCount |
| get_CompletedCount | GetAccessorDeclaration | L239–239 | int Drilling.UI.Views.CManualInspectionUiSnapshot.CompletedCount.get |
| set_CompletedCount | InitAccessorDeclaration | L239–239 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CompletedCount.init |
| TotalCount | PropertyDeclaration | L240–240 | int Drilling.UI.Views.CManualInspectionUiSnapshot.TotalCount |
| get_TotalCount | GetAccessorDeclaration | L240–240 | int Drilling.UI.Views.CManualInspectionUiSnapshot.TotalCount.get |
| set_TotalCount | InitAccessorDeclaration | L240–240 | void Drilling.UI.Views.CManualInspectionUiSnapshot.TotalCount.init |
| StageXmm | PropertyDeclaration | L242–242 | double Drilling.UI.Views.CManualInspectionUiSnapshot.StageXmm |
| get_StageXmm | GetAccessorDeclaration | L242–242 | double Drilling.UI.Views.CManualInspectionUiSnapshot.StageXmm.get |
| set_StageXmm | InitAccessorDeclaration | L242–242 | void Drilling.UI.Views.CManualInspectionUiSnapshot.StageXmm.init |
| StageYmm | PropertyDeclaration | L243–243 | double Drilling.UI.Views.CManualInspectionUiSnapshot.StageYmm |
| get_StageYmm | GetAccessorDeclaration | L243–243 | double Drilling.UI.Views.CManualInspectionUiSnapshot.StageYmm.get |
| set_StageYmm | InitAccessorDeclaration | L243–243 | void Drilling.UI.Views.CManualInspectionUiSnapshot.StageYmm.init |
| StatusText | PropertyDeclaration | L244–244 | string Drilling.UI.Views.CManualInspectionUiSnapshot.StatusText |
| get_StatusText | GetAccessorDeclaration | L244–244 | string Drilling.UI.Views.CManualInspectionUiSnapshot.StatusText.get |
| set_StatusText | InitAccessorDeclaration | L244–244 | void Drilling.UI.Views.CManualInspectionUiSnapshot.StatusText.init |
| Message | PropertyDeclaration | L245–245 | string Drilling.UI.Views.CManualInspectionUiSnapshot.Message |
| get_Message | GetAccessorDeclaration | L245–245 | string Drilling.UI.Views.CManualInspectionUiSnapshot.Message.get |
| set_Message | InitAccessorDeclaration | L245–245 | void Drilling.UI.Views.CManualInspectionUiSnapshot.Message.init |
| PersistenceText | PropertyDeclaration | L246–246 | string Drilling.UI.Views.CManualInspectionUiSnapshot.PersistenceText |
| get_PersistenceText | GetAccessorDeclaration | L246–246 | string Drilling.UI.Views.CManualInspectionUiSnapshot.PersistenceText.get |
| set_PersistenceText | InitAccessorDeclaration | L246–246 | void Drilling.UI.Views.CManualInspectionUiSnapshot.PersistenceText.init |
| SyncPending | PropertyDeclaration | L247–247 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.SyncPending |
| get_SyncPending | GetAccessorDeclaration | L247–247 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.SyncPending.get |
| set_SyncPending | InitAccessorDeclaration | L247–247 | void Drilling.UI.Views.CManualInspectionUiSnapshot.SyncPending.init |
| SynchronizationText | PropertyDeclaration | L248–248 | string Drilling.UI.Views.CManualInspectionUiSnapshot.SynchronizationText |
| get_SynchronizationText | GetAccessorDeclaration | L248–248 | string Drilling.UI.Views.CManualInspectionUiSnapshot.SynchronizationText.get |
| set_SynchronizationText | InitAccessorDeclaration | L248–248 | void Drilling.UI.Views.CManualInspectionUiSnapshot.SynchronizationText.init |
| ImportedResultCount | PropertyDeclaration | L249–249 | int Drilling.UI.Views.CManualInspectionUiSnapshot.ImportedResultCount |
| get_ImportedResultCount | GetAccessorDeclaration | L249–249 | int Drilling.UI.Views.CManualInspectionUiSnapshot.ImportedResultCount.get |
| set_ImportedResultCount | InitAccessorDeclaration | L249–249 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ImportedResultCount.init |
| RecentResults | PropertyDeclaration | L250–250 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile> Drilling.UI.Views.CManualInspectionUiSnapshot.RecentResults |
| get_RecentResults | GetAccessorDeclaration | L250–250 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile> Drilling.UI.Views.CManualInspectionUiSnapshot.RecentResults.get |
| set_RecentResults | InitAccessorDeclaration | L250–250 | void Drilling.UI.Views.CManualInspectionUiSnapshot.RecentResults.init |
| Points | PropertyDeclaration | L251–251 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionUiSnapshot.Points |
| get_Points | GetAccessorDeclaration | L251–251 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionUiSnapshot.Points.get |
| set_Points | InitAccessorDeclaration | L251–251 | void Drilling.UI.Views.CManualInspectionUiSnapshot.Points.init |
| CandidateRows | PropertyDeclaration | L252–252 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateRows |
| get_CandidateRows | GetAccessorDeclaration | L252–252 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateRows.get |
| set_CandidateRows | InitAccessorDeclaration | L252–252 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateRows.init |
| Revisions | PropertyDeclaration | L253–253 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiRevision> Drilling.UI.Views.CManualInspectionUiSnapshot.Revisions |
| get_Revisions | GetAccessorDeclaration | L253–253 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiRevision> Drilling.UI.Views.CManualInspectionUiSnapshot.Revisions.get |
| set_Revisions | InitAccessorDeclaration | L253–253 | void Drilling.UI.Views.CManualInspectionUiSnapshot.Revisions.init |
| CandidateStatus | PropertyDeclaration | L254–254 | string Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateStatus |
| get_CandidateStatus | GetAccessorDeclaration | L254–254 | string Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateStatus.get |
| set_CandidateStatus | InitAccessorDeclaration | L254–254 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateStatus.init |
| ValidationPassed | PropertyDeclaration | L255–255 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationPassed |
| get_ValidationPassed | GetAccessorDeclaration | L255–255 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationPassed.get |
| set_ValidationPassed | InitAccessorDeclaration | L255–255 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationPassed.init |
| CanApply | PropertyDeclaration | L256–256 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanApply |
| get_CanApply | GetAccessorDeclaration | L256–256 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanApply.get |
| set_CanApply | InitAccessorDeclaration | L256–256 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanApply.init |
| CanRollback | PropertyDeclaration | L257–257 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanRollback |
| get_CanRollback | GetAccessorDeclaration | L257–257 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanRollback.get |
| set_CanRollback | InitAccessorDeclaration | L257–257 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanRollback.init |
| CanBulkApply | PropertyDeclaration | L258–258 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanBulkApply |
| get_CanBulkApply | GetAccessorDeclaration | L258–258 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanBulkApply.get |
| set_CanBulkApply | InitAccessorDeclaration | L258–258 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanBulkApply.init |
| CanUndoOffsets | PropertyDeclaration | L259–259 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoOffsets |
| get_CanUndoOffsets | GetAccessorDeclaration | L259–259 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoOffsets.get |
| set_CanUndoOffsets | InitAccessorDeclaration | L259–259 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoOffsets.init |
| CanRedoOffsets | PropertyDeclaration | L260–260 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanRedoOffsets |
| get_CanRedoOffsets | GetAccessorDeclaration | L260–260 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanRedoOffsets.get |
| set_CanRedoOffsets | InitAccessorDeclaration | L260–260 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanRedoOffsets.init |
| UndoOffsetCount | PropertyDeclaration | L261–261 | int Drilling.UI.Views.CManualInspectionUiSnapshot.UndoOffsetCount |
| get_UndoOffsetCount | GetAccessorDeclaration | L261–261 | int Drilling.UI.Views.CManualInspectionUiSnapshot.UndoOffsetCount.get |
| set_UndoOffsetCount | InitAccessorDeclaration | L261–261 | void Drilling.UI.Views.CManualInspectionUiSnapshot.UndoOffsetCount.init |
| RedoOffsetCount | PropertyDeclaration | L262–262 | int Drilling.UI.Views.CManualInspectionUiSnapshot.RedoOffsetCount |
| get_RedoOffsetCount | GetAccessorDeclaration | L262–262 | int Drilling.UI.Views.CManualInspectionUiSnapshot.RedoOffsetCount.get |
| set_RedoOffsetCount | InitAccessorDeclaration | L262–262 | void Drilling.UI.Views.CManualInspectionUiSnapshot.RedoOffsetCount.init |
| BulkEligibleCount | PropertyDeclaration | L263–263 | int Drilling.UI.Views.CManualInspectionUiSnapshot.BulkEligibleCount |
| get_BulkEligibleCount | GetAccessorDeclaration | L263–263 | int Drilling.UI.Views.CManualInspectionUiSnapshot.BulkEligibleCount.get |
| set_BulkEligibleCount | InitAccessorDeclaration | L263–263 | void Drilling.UI.Views.CManualInspectionUiSnapshot.BulkEligibleCount.init |
| CellBulkEligibleCounts | PropertyDeclaration | L264–264 | System.Collections.Generic.IReadOnlyDictionary<int, int> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligibleCounts |
| get_CellBulkEligibleCounts | GetAccessorDeclaration | L264–264 | System.Collections.Generic.IReadOnlyDictionary<int, int> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligibleCounts.get |
| set_CellBulkEligibleCounts | InitAccessorDeclaration | L264–264 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligibleCounts.init |
| CellBulkEligiblePointKeys | PropertyDeclaration | L266–267 | System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.IReadOnlyList<string>> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligiblePointKeys |
| get_CellBulkEligiblePointKeys | GetAccessorDeclaration | L266–266 | System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.IReadOnlyList<string>> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligiblePointKeys.get |
| set_CellBulkEligiblePointKeys | InitAccessorDeclaration | L266–266 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligiblePointKeys.init |
| CellBulkSummaryTexts | PropertyDeclaration | L268–268 | System.Collections.Generic.IReadOnlyDictionary<int, string> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkSummaryTexts |
| get_CellBulkSummaryTexts | GetAccessorDeclaration | L268–268 | System.Collections.Generic.IReadOnlyDictionary<int, string> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkSummaryTexts.get |
| set_CellBulkSummaryTexts | InitAccessorDeclaration | L268–268 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkSummaryTexts.init |
| BulkSummaryText | PropertyDeclaration | L269–269 | string Drilling.UI.Views.CManualInspectionUiSnapshot.BulkSummaryText |
| get_BulkSummaryText | GetAccessorDeclaration | L269–269 | string Drilling.UI.Views.CManualInspectionUiSnapshot.BulkSummaryText.get |
| set_BulkSummaryText | InitAccessorDeclaration | L269–269 | void Drilling.UI.Views.CManualInspectionUiSnapshot.BulkSummaryText.init |
| OffsetHistoryText | PropertyDeclaration | L270–270 | string Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetHistoryText |
| get_OffsetHistoryText | GetAccessorDeclaration | L270–270 | string Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetHistoryText.get |
| set_OffsetHistoryText | InitAccessorDeclaration | L270–270 | void Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetHistoryText.init |
| CanUndoCopy | PropertyDeclaration | L271–271 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoCopy |
| get_CanUndoCopy | GetAccessorDeclaration | L271–271 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoCopy.get |
| set_CanUndoCopy | InitAccessorDeclaration | L271–271 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoCopy.init |
| AllowManual | PropertyDeclaration | L272–272 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.AllowManual |
| get_AllowManual | GetAccessorDeclaration | L272–272 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.AllowManual.get |
| set_AllowManual | InitAccessorDeclaration | L272–272 | void Drilling.UI.Views.CManualInspectionUiSnapshot.AllowManual.init |
| ValidationErrors | PropertyDeclaration | L273–273 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationErrors |
| get_ValidationErrors | GetAccessorDeclaration | L273–273 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationErrors.get |
| set_ValidationErrors | InitAccessorDeclaration | L273–273 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationErrors.init |
| ValidationWarnings | PropertyDeclaration | L274–274 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationWarnings |
| get_ValidationWarnings | GetAccessorDeclaration | L274–274 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationWarnings.get |
| set_ValidationWarnings | InitAccessorDeclaration | L274–274 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationWarnings.init |
| MaxCandidateDeltaUm | PropertyDeclaration | L275–275 | double Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateDeltaUm |
| get_MaxCandidateDeltaUm | GetAccessorDeclaration | L275–275 | double Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateDeltaUm.get |
| set_MaxCandidateDeltaUm | InitAccessorDeclaration | L275–275 | void Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateDeltaUm.init |
| MaxCandidateTotalUm | PropertyDeclaration | L276–276 | double Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateTotalUm |
| get_MaxCandidateTotalUm | GetAccessorDeclaration | L276–276 | double Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateTotalUm.get |
| set_MaxCandidateTotalUm | InitAccessorDeclaration | L276–276 | void Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateTotalUm.init |
| ToleranceXUm | PropertyDeclaration | L277–277 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceXUm |
| get_ToleranceXUm | GetAccessorDeclaration | L277–277 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceXUm.get |
| set_ToleranceXUm | InitAccessorDeclaration | L277–277 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceXUm.init |
| ToleranceYUm | PropertyDeclaration | L278–278 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceYUm |
| get_ToleranceYUm | GetAccessorDeclaration | L278–278 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceYUm.get |
| set_ToleranceYUm | InitAccessorDeclaration | L278–278 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceYUm.init |
| DeltaLimitUm | PropertyDeclaration | L279–279 | double Drilling.UI.Views.CManualInspectionUiSnapshot.DeltaLimitUm |
| get_DeltaLimitUm | GetAccessorDeclaration | L279–279 | double Drilling.UI.Views.CManualInspectionUiSnapshot.DeltaLimitUm.get |
| set_DeltaLimitUm | InitAccessorDeclaration | L279–279 | void Drilling.UI.Views.CManualInspectionUiSnapshot.DeltaLimitUm.init |
| TotalLimitUm | PropertyDeclaration | L280–280 | double Drilling.UI.Views.CManualInspectionUiSnapshot.TotalLimitUm |
| get_TotalLimitUm | GetAccessorDeclaration | L280–280 | double Drilling.UI.Views.CManualInspectionUiSnapshot.TotalLimitUm.get |
| set_TotalLimitUm | InitAccessorDeclaration | L280–280 | void Drilling.UI.Views.CManualInspectionUiSnapshot.TotalLimitUm.init |
| ScannerFieldMm | PropertyDeclaration | L281–281 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ScannerFieldMm |
| get_ScannerFieldMm | GetAccessorDeclaration | L281–281 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ScannerFieldMm.get |
| set_ScannerFieldMm | InitAccessorDeclaration | L281–281 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ScannerFieldMm.init |
| LevelMetric | PropertyDeclaration | L282–282 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LevelMetric |
| get_LevelMetric | GetAccessorDeclaration | L282–282 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LevelMetric.get |
| set_LevelMetric | InitAccessorDeclaration | L282–282 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LevelMetric.init |
| LevelBoundsUm | PropertyDeclaration | L283–283 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelBoundsUm |
| get_LevelBoundsUm | GetAccessorDeclaration | L283–283 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelBoundsUm.get |
| set_LevelBoundsUm | InitAccessorDeclaration | L283–283 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LevelBoundsUm.init |
| LevelNames | PropertyDeclaration | L284–284 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelNames |
| get_LevelNames | GetAccessorDeclaration | L284–284 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelNames.get |
| set_LevelNames | InitAccessorDeclaration | L284–284 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LevelNames.init |
| LevelColors | PropertyDeclaration | L285–285 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelColors |
| get_LevelColors | GetAccessorDeclaration | L285–285 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelColors.get |
| set_LevelColors | InitAccessorDeclaration | L285–285 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LevelColors.init |
| CommonReviewLevelBoundsUm | PropertyDeclaration | L286–286 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelBoundsUm |
| get_CommonReviewLevelBoundsUm | GetAccessorDeclaration | L286–286 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelBoundsUm.get |
| set_CommonReviewLevelBoundsUm | InitAccessorDeclaration | L286–286 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelBoundsUm.init |
| CommonReviewLevelColors | PropertyDeclaration | L287–287 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelColors |
| get_CommonReviewLevelColors | GetAccessorDeclaration | L287–287 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelColors.get |
| set_CommonReviewLevelColors | InitAccessorDeclaration | L287–287 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelColors.init |
| ExpectedVersion | PropertyDeclaration | L292–292 | long Drilling.UI.Views.CManualInspectionUiRequest.ExpectedVersion |
| get_ExpectedVersion | GetAccessorDeclaration | L292–292 | long Drilling.UI.Views.CManualInspectionUiRequest.ExpectedVersion.get |
| set_ExpectedVersion | InitAccessorDeclaration | L292–292 | void Drilling.UI.Views.CManualInspectionUiRequest.ExpectedVersion.init |
| Keys | PropertyDeclaration | L293–293 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiRequest.Keys |
| get_Keys | GetAccessorDeclaration | L293–293 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiRequest.Keys.get |
| set_Keys | InitAccessorDeclaration | L293–293 | void Drilling.UI.Views.CManualInspectionUiRequest.Keys.init |
| CurrentCellNo | PropertyDeclaration | L295–295 | int? Drilling.UI.Views.CManualInspectionUiRequest.CurrentCellNo |
| get_CurrentCellNo | GetAccessorDeclaration | L295–295 | int? Drilling.UI.Views.CManualInspectionUiRequest.CurrentCellNo.get |
| set_CurrentCellNo | InitAccessorDeclaration | L295–295 | void Drilling.UI.Views.CManualInspectionUiRequest.CurrentCellNo.init |
| CellNos | PropertyDeclaration | L297–297 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Views.CManualInspectionUiRequest.CellNos |
| get_CellNos | GetAccessorDeclaration | L297–297 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Views.CManualInspectionUiRequest.CellNos.get |
| set_CellNos | InitAccessorDeclaration | L297–297 | void Drilling.UI.Views.CManualInspectionUiRequest.CellNos.init |
| FocusKey | PropertyDeclaration | L298–298 | string? Drilling.UI.Views.CManualInspectionUiRequest.FocusKey |
| get_FocusKey | GetAccessorDeclaration | L298–298 | string? Drilling.UI.Views.CManualInspectionUiRequest.FocusKey.get |
| set_FocusKey | InitAccessorDeclaration | L298–298 | void Drilling.UI.Views.CManualInspectionUiRequest.FocusKey.init |
| ReferenceKey | PropertyDeclaration | L299–299 | string? Drilling.UI.Views.CManualInspectionUiRequest.ReferenceKey |
| get_ReferenceKey | GetAccessorDeclaration | L299–299 | string? Drilling.UI.Views.CManualInspectionUiRequest.ReferenceKey.get |
| set_ReferenceKey | InitAccessorDeclaration | L299–299 | void Drilling.UI.Views.CManualInspectionUiRequest.ReferenceKey.init |
| ResultPath | PropertyDeclaration | L300–300 | string? Drilling.UI.Views.CManualInspectionUiRequest.ResultPath |
| get_ResultPath | GetAccessorDeclaration | L300–300 | string? Drilling.UI.Views.CManualInspectionUiRequest.ResultPath.get |
| set_ResultPath | InitAccessorDeclaration | L300–300 | void Drilling.UI.Views.CManualInspectionUiRequest.ResultPath.init |
| MeasurementMode | PropertyDeclaration | L301–301 | string Drilling.UI.Views.CManualInspectionUiRequest.MeasurementMode |
| get_MeasurementMode | GetAccessorDeclaration | L301–301 | string Drilling.UI.Views.CManualInspectionUiRequest.MeasurementMode.get |
| set_MeasurementMode | InitAccessorDeclaration | L301–301 | void Drilling.UI.Views.CManualInspectionUiRequest.MeasurementMode.init |
| Scenario | PropertyDeclaration | L302–302 | string Drilling.UI.Views.CManualInspectionUiRequest.Scenario |
| get_Scenario | GetAccessorDeclaration | L302–302 | string Drilling.UI.Views.CManualInspectionUiRequest.Scenario.get |
| set_Scenario | InitAccessorDeclaration | L302–302 | void Drilling.UI.Views.CManualInspectionUiRequest.Scenario.init |
| Fault | PropertyDeclaration | L303–303 | string Drilling.UI.Views.CManualInspectionUiRequest.Fault |
| get_Fault | GetAccessorDeclaration | L303–303 | string Drilling.UI.Views.CManualInspectionUiRequest.Fault.get |
| set_Fault | InitAccessorDeclaration | L303–303 | void Drilling.UI.Views.CManualInspectionUiRequest.Fault.init |
| Speed | PropertyDeclaration | L304–304 | double Drilling.UI.Views.CManualInspectionUiRequest.Speed |
| get_Speed | GetAccessorDeclaration | L304–304 | double Drilling.UI.Views.CManualInspectionUiRequest.Speed.get |
| set_Speed | InitAccessorDeclaration | L304–304 | void Drilling.UI.Views.CManualInspectionUiRequest.Speed.init |
| AllowManual | PropertyDeclaration | L305–305 | bool Drilling.UI.Views.CManualInspectionUiRequest.AllowManual |
| get_AllowManual | GetAccessorDeclaration | L305–305 | bool Drilling.UI.Views.CManualInspectionUiRequest.AllowManual.get |
| set_AllowManual | InitAccessorDeclaration | L305–305 | void Drilling.UI.Views.CManualInspectionUiRequest.AllowManual.init |
| Reason | PropertyDeclaration | L306–306 | string Drilling.UI.Views.CManualInspectionUiRequest.Reason |
| get_Reason | GetAccessorDeclaration | L306–306 | string Drilling.UI.Views.CManualInspectionUiRequest.Reason.get |
| set_Reason | InitAccessorDeclaration | L306–306 | void Drilling.UI.Views.CManualInspectionUiRequest.Reason.init |
| ForcedXUm | PropertyDeclaration | L308–308 | double? Drilling.UI.Views.CManualInspectionUiRequest.ForcedXUm |
| get_ForcedXUm | GetAccessorDeclaration | L308–308 | double? Drilling.UI.Views.CManualInspectionUiRequest.ForcedXUm.get |
| set_ForcedXUm | InitAccessorDeclaration | L308–308 | void Drilling.UI.Views.CManualInspectionUiRequest.ForcedXUm.init |
| ForcedYUm | PropertyDeclaration | L309–309 | double? Drilling.UI.Views.CManualInspectionUiRequest.ForcedYUm |
| get_ForcedYUm | GetAccessorDeclaration | L309–309 | double? Drilling.UI.Views.CManualInspectionUiRequest.ForcedYUm.get |
| set_ForcedYUm | InitAccessorDeclaration | L309–309 | void Drilling.UI.Views.CManualInspectionUiRequest.ForcedYUm.init |
| OffsetXUm | PropertyDeclaration | L311–311 | double? Drilling.UI.Views.CManualInspectionUiRequest.OffsetXUm |
| get_OffsetXUm | GetAccessorDeclaration | L311–311 | double? Drilling.UI.Views.CManualInspectionUiRequest.OffsetXUm.get |
| set_OffsetXUm | InitAccessorDeclaration | L311–311 | void Drilling.UI.Views.CManualInspectionUiRequest.OffsetXUm.init |
| OffsetYUm | PropertyDeclaration | L312–312 | double? Drilling.UI.Views.CManualInspectionUiRequest.OffsetYUm |
| get_OffsetYUm | GetAccessorDeclaration | L312–312 | double? Drilling.UI.Views.CManualInspectionUiRequest.OffsetYUm.get |
| set_OffsetYUm | InitAccessorDeclaration | L312–312 | void Drilling.UI.Views.CManualInspectionUiRequest.OffsetYUm.init |
| OffsetInitScope | PropertyDeclaration | L313–313 | string Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitScope |
| get_OffsetInitScope | GetAccessorDeclaration | L313–313 | string Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitScope.get |
| set_OffsetInitScope | InitAccessorDeclaration | L313–313 | void Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitScope.init |
| OffsetInitCellNo | PropertyDeclaration | L314–314 | int? Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitCellNo |
| get_OffsetInitCellNo | GetAccessorDeclaration | L314–314 | int? Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitCellNo.get |
| set_OffsetInitCellNo | InitAccessorDeclaration | L314–314 | void Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitCellNo.init |
| OffsetInitHeadNo | PropertyDeclaration | L315–315 | int? Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitHeadNo |
| get_OffsetInitHeadNo | GetAccessorDeclaration | L315–315 | int? Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitHeadNo.get |
| set_OffsetInitHeadNo | InitAccessorDeclaration | L315–315 | void Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitHeadNo.init |
| DeltaLimitUm | PropertyDeclaration | L316–316 | double? Drilling.UI.Views.CManualInspectionUiRequest.DeltaLimitUm |
| get_DeltaLimitUm | GetAccessorDeclaration | L316–316 | double? Drilling.UI.Views.CManualInspectionUiRequest.DeltaLimitUm.get |
| set_DeltaLimitUm | InitAccessorDeclaration | L316–316 | void Drilling.UI.Views.CManualInspectionUiRequest.DeltaLimitUm.init |
| TotalLimitUm | PropertyDeclaration | L317–317 | double? Drilling.UI.Views.CManualInspectionUiRequest.TotalLimitUm |
| get_TotalLimitUm | GetAccessorDeclaration | L317–317 | double? Drilling.UI.Views.CManualInspectionUiRequest.TotalLimitUm.get |
| set_TotalLimitUm | InitAccessorDeclaration | L317–317 | void Drilling.UI.Views.CManualInspectionUiRequest.TotalLimitUm.init |
| ScannerFieldMm | PropertyDeclaration | L318–318 | double? Drilling.UI.Views.CManualInspectionUiRequest.ScannerFieldMm |
| get_ScannerFieldMm | GetAccessorDeclaration | L318–318 | double? Drilling.UI.Views.CManualInspectionUiRequest.ScannerFieldMm.get |
| set_ScannerFieldMm | InitAccessorDeclaration | L318–318 | void Drilling.UI.Views.CManualInspectionUiRequest.ScannerFieldMm.init |
| LevelMetric | PropertyDeclaration | L319–319 | string? Drilling.UI.Views.CManualInspectionUiRequest.LevelMetric |
| get_LevelMetric | GetAccessorDeclaration | L319–319 | string? Drilling.UI.Views.CManualInspectionUiRequest.LevelMetric.get |
| set_LevelMetric | InitAccessorDeclaration | L319–319 | void Drilling.UI.Views.CManualInspectionUiRequest.LevelMetric.init |
| LevelBoundsUm | PropertyDeclaration | L320–320 | System.Collections.Generic.IReadOnlyList<double>? Drilling.UI.Views.CManualInspectionUiRequest.LevelBoundsUm |
| get_LevelBoundsUm | GetAccessorDeclaration | L320–320 | System.Collections.Generic.IReadOnlyList<double>? Drilling.UI.Views.CManualInspectionUiRequest.LevelBoundsUm.get |
| set_LevelBoundsUm | InitAccessorDeclaration | L320–320 | void Drilling.UI.Views.CManualInspectionUiRequest.LevelBoundsUm.init |
| LevelNames | PropertyDeclaration | L321–321 | System.Collections.Generic.IReadOnlyList<string>? Drilling.UI.Views.CManualInspectionUiRequest.LevelNames |
| get_LevelNames | GetAccessorDeclaration | L321–321 | System.Collections.Generic.IReadOnlyList<string>? Drilling.UI.Views.CManualInspectionUiRequest.LevelNames.get |
| set_LevelNames | InitAccessorDeclaration | L321–321 | void Drilling.UI.Views.CManualInspectionUiRequest.LevelNames.init |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Snapshot` · L11–11

[Drilling.UI/Views/CManualInspectionUiContract.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.IManualInspectionController.Snapshot |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:271:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Snapshot` · L11–11

[Drilling.UI/Views/CManualInspectionUiContract.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.IManualInspectionController.Snapshot.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:271:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `Changed` · L12–12

[Drilling.UI/Views/CManualInspectionUiContract.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.IManualInspectionController.Changed |
| 접근/수식자 | Public / event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:271:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAsync` · L13–14

[Drilling.UI/Views/CManualInspectionUiContract.cs:13–14](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L13-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.IManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:271:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1040–1040](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1040-L1040) | _controller.ExecuteAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `LoadCurrentRecipe` · L19–19

[Drilling.UI/Views/CManualInspectionUiContract.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `LoadResultFile` · L19–19

[Drilling.UI/Views/CManualInspectionUiContract.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Refresh` · L19–19

[Drilling.UI/Views/CManualInspectionUiContract.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Refresh |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `NewSimulation` · L19–19

[Drilling.UI/Views/CManualInspectionUiContract.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ImportSession` · L19–19

[Drilling.UI/Views/CManualInspectionUiContract.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ImportSession |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ExportSession` · L19–19

[Drilling.UI/Views/CManualInspectionUiContract.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ExportSession |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ExportCsv` · L20–20

[Drilling.UI/Views/CManualInspectionUiContract.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Move` · L20–20

[Drilling.UI/Views/CManualInspectionUiContract.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Move |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveMeasure` · L20–20

[Drilling.UI/Views/CManualInspectionUiContract.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveMeasureCorrect` · L20–20

[Drilling.UI/Views/CManualInspectionUiContract.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Measure` · L20–20

[Drilling.UI/Views/CManualInspectionUiContract.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Measure |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `RetryRemaining` · L20–20

[Drilling.UI/Views/CManualInspectionUiContract.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Stop` · L20–20

[Drilling.UI/Views/CManualInspectionUiContract.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Stop |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Calculate` · L21–21

[Drilling.UI/Views/CManualInspectionUiContract.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Calculate |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Validate` · L21–21

[Drilling.UI/Views/CManualInspectionUiContract.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Validate |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Apply` · L21–21

[Drilling.UI/Views/CManualInspectionUiContract.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Apply |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Rollback` · L21–21

[Drilling.UI/Views/CManualInspectionUiContract.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.Rollback |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `CopyReference` · L21–21

[Drilling.UI/Views/CManualInspectionUiContract.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.CopyReference |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `UndoCopy` · L21–21

[Drilling.UI/Views/CManualInspectionUiContract.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.UndoCopy |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `UpdateLimits` · L21–21

[Drilling.UI/Views/CManualInspectionUiContract.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetAllowManual` · L21–21

[Drilling.UI/Views/CManualInspectionUiContract.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.SetAllowManual |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `UpdateLevels` · L21–21

[Drilling.UI/Views/CManualInspectionUiContract.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ShowPoint` · L21–21

[Drilling.UI/Views/CManualInspectionUiContract.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ReturnToPreviousWorkspace` · L22–22

[Drilling.UI/Views/CManualInspectionUiContract.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `InitializeOffsets` · L22–22

[Drilling.UI/Views/CManualInspectionUiContract.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `CancelOffsetEdit` · L22–22

[Drilling.UI/Views/CManualInspectionUiContract.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ExportOffsetBundle` · L22–22

[Drilling.UI/Views/CManualInspectionUiContract.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ImportOffsetBundle` · L22–22

[Drilling.UI/Views/CManualInspectionUiContract.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `BulkApply` · L23–23

[Drilling.UI/Views/CManualInspectionUiContract.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.BulkApply |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `UndoOffsets` · L23–23

[Drilling.UI/Views/CManualInspectionUiContract.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `RedoOffsets` · L23–23

[Drilling.UI/Views/CManualInspectionUiContract.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ApplySelectedOffsets` · L23–23

[Drilling.UI/Views/CManualInspectionUiContract.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ExportFinalOffsets` · L23–23

[Drilling.UI/Views/CManualInspectionUiContract.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ExportFinalOffsets |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ForceMeasurement` · L23–23

[Drilling.UI/Views/CManualInspectionUiContract.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ExportCurrentOffsetCsv` · L23–23

[Drilling.UI/Views/CManualInspectionUiContract.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `LocateCurrentPosition` · L24–24

[Drilling.UI/Views/CManualInspectionUiContract.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `StageOffsetValue` · L24–24

[Drilling.UI/Views/CManualInspectionUiContract.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.StageOffsetValue |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `RecalculateOffsetsReplace` · L24–24

[Drilling.UI/Views/CManualInspectionUiContract.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.RecalculateOffsetsReplace |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `RecalculateOffsetsAccumulate` · L24–24

[Drilling.UI/Views/CManualInspectionUiContract.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION.RecalculateOffsetsAccumulate |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:565:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CellNo` · L34–34

[Drilling.UI/Views/CManualInspectionUiContract.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiCellLayout.CellNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellNo` · L34–34

[Drilling.UI/Views/CManualInspectionUiContract.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiCellLayout.CellNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CellNo` · L34–34

[Drilling.UI/Views/CManualInspectionUiContract.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCellLayout.CellNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ModelType` · L35–35

[Drilling.UI/Views/CManualInspectionUiContract.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiCellLayout.ModelType |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ModelType` · L35–35

[Drilling.UI/Views/CManualInspectionUiContract.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiCellLayout.ModelType.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ModelType` · L35–35

[Drilling.UI/Views/CManualInspectionUiContract.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCellLayout.ModelType.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BoundaryMm` · L36–36

[Drilling.UI/Views/CManualInspectionUiContract.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiLayoutVertex> Drilling.UI.Views.CManualInspectionUiCellLayout.BoundaryMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiLayoutVertex> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BoundaryMm` · L36–36

[Drilling.UI/Views/CManualInspectionUiContract.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiLayoutVertex> Drilling.UI.Views.CManualInspectionUiCellLayout.BoundaryMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiLayoutVertex> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BoundaryMm` · L36–36

[Drilling.UI/Views/CManualInspectionUiContract.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCellLayout.BoundaryMm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiLayoutVertex> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Enabled` · L37–37

[Drilling.UI/Views/CManualInspectionUiContract.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiCellLayout.Enabled |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Enabled` · L37–37

[Drilling.UI/Views/CManualInspectionUiContract.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiCellLayout.Enabled.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Enabled` · L37–37

[Drilling.UI/Views/CManualInspectionUiContract.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCellLayout.Enabled.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1610:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOperatorResult` · L43–43

[Drilling.UI/Views/CManualInspectionUiContract.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsOperatorResult |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsOperatorResult` · L43–43

[Drilling.UI/Views/CManualInspectionUiContract.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsOperatorResult.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsOperatorResult` · L43–43

[Drilling.UI/Views/CManualInspectionUiContract.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.IsOperatorResult.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OperatorReason` · L44–44

[Drilling.UI/Views/CManualInspectionUiContract.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.OperatorReason |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OperatorReason` · L44–44

[Drilling.UI/Views/CManualInspectionUiContract.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.OperatorReason.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OperatorReason` · L44–44

[Drilling.UI/Views/CManualInspectionUiContract.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.OperatorReason.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Key` · L45–45

[Drilling.UI/Views/CManualInspectionUiContract.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.Key |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Key` · L45–45

[Drilling.UI/Views/CManualInspectionUiContract.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.Key.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Key` · L45–45

[Drilling.UI/Views/CManualInspectionUiContract.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.Key.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CellNo` · L46–46

[Drilling.UI/Views/CManualInspectionUiContract.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.CellNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellNo` · L46–46

[Drilling.UI/Views/CManualInspectionUiContract.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.CellNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CellNo` · L46–46

[Drilling.UI/Views/CManualInspectionUiContract.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.CellNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HeadNo` · L47–47

[Drilling.UI/Views/CManualInspectionUiContract.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.HeadNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HeadNo` · L47–47

[Drilling.UI/Views/CManualInspectionUiContract.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.HeadNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_HeadNo` · L47–47

[Drilling.UI/Views/CManualInspectionUiContract.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.HeadNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShotNo` · L48–48

[Drilling.UI/Views/CManualInspectionUiContract.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.ShotNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShotNo` · L48–48

[Drilling.UI/Views/CManualInspectionUiContract.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.ShotNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ShotNo` · L48–48

[Drilling.UI/Views/CManualInspectionUiContract.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.ShotNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BeamNo` · L49–49

[Drilling.UI/Views/CManualInspectionUiContract.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.BeamNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BeamNo` · L49–49

[Drilling.UI/Views/CManualInspectionUiContract.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.BeamNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BeamNo` · L49–49

[Drilling.UI/Views/CManualInspectionUiContract.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.BeamNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Row` · L50–50

[Drilling.UI/Views/CManualInspectionUiContract.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.Row |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Row` · L50–50

[Drilling.UI/Views/CManualInspectionUiContract.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.Row.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Row` · L50–50

[Drilling.UI/Views/CManualInspectionUiContract.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.Row.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Column` · L51–51

[Drilling.UI/Views/CManualInspectionUiContract.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.Column |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Column` · L51–51

[Drilling.UI/Views/CManualInspectionUiContract.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiPoint.Column.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Column` · L51–51

[Drilling.UI/Views/CManualInspectionUiContract.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.Column.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMasked` · L52–52

[Drilling.UI/Views/CManualInspectionUiContract.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMasked |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMasked` · L52–52

[Drilling.UI/Views/CManualInspectionUiContract.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMasked.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMasked` · L52–52

[Drilling.UI/Views/CManualInspectionUiContract.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.IsMasked.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementOffsetInitialized` · L53–53

[Drilling.UI/Views/CManualInspectionUiContract.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementOffsetInitialized |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementOffsetInitialized` · L53–53

[Drilling.UI/Views/CManualInspectionUiContract.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementOffsetInitialized.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementOffsetInitialized` · L53–53

[Drilling.UI/Views/CManualInspectionUiContract.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementOffsetInitialized.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementStateCleared` · L54–54

[Drilling.UI/Views/CManualInspectionUiContract.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementStateCleared |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementStateCleared` · L54–54

[Drilling.UI/Views/CManualInspectionUiContract.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementStateCleared.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementStateCleared` · L54–54

[Drilling.UI/Views/CManualInspectionUiContract.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.IsMeasurementStateCleared.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanCopyReferenceState` · L55–55

[Drilling.UI/Views/CManualInspectionUiContract.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanCopyReferenceState |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanCopyReferenceState` · L55–55

[Drilling.UI/Views/CManualInspectionUiContract.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanCopyReferenceState.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CanCopyReferenceState` · L55–55

[Drilling.UI/Views/CManualInspectionUiContract.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.CanCopyReferenceState.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DesignXmm` · L56–56

[Drilling.UI/Views/CManualInspectionUiContract.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiPoint.DesignXmm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DesignXmm` · L56–56

[Drilling.UI/Views/CManualInspectionUiContract.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiPoint.DesignXmm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_DesignXmm` · L56–56

[Drilling.UI/Views/CManualInspectionUiContract.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.DesignXmm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DesignYmm` · L57–57

[Drilling.UI/Views/CManualInspectionUiContract.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiPoint.DesignYmm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DesignYmm` · L57–57

[Drilling.UI/Views/CManualInspectionUiContract.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiPoint.DesignYmm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_DesignYmm` · L57–57

[Drilling.UI/Views/CManualInspectionUiContract.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.DesignYmm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WorkingJudge` · L58–58

[Drilling.UI/Views/CManualInspectionUiContract.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.WorkingJudge |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_WorkingJudge` · L58–58

[Drilling.UI/Views/CManualInspectionUiContract.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.WorkingJudge.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_WorkingJudge` · L58–58

[Drilling.UI/Views/CManualInspectionUiContract.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.WorkingJudge.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OriginalJudge` · L59–59

[Drilling.UI/Views/CManualInspectionUiContract.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.OriginalJudge |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OriginalJudge` · L59–59

[Drilling.UI/Views/CManualInspectionUiContract.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.OriginalJudge.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OriginalJudge` · L59–59

[Drilling.UI/Views/CManualInspectionUiContract.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.OriginalJudge.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WorkingXUm` · L60–60

[Drilling.UI/Views/CManualInspectionUiContract.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.WorkingXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_WorkingXUm` · L60–60

[Drilling.UI/Views/CManualInspectionUiContract.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.WorkingXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_WorkingXUm` · L60–60

[Drilling.UI/Views/CManualInspectionUiContract.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.WorkingXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WorkingYUm` · L61–61

[Drilling.UI/Views/CManualInspectionUiContract.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.WorkingYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_WorkingYUm` · L61–61

[Drilling.UI/Views/CManualInspectionUiContract.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.WorkingYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_WorkingYUm` · L61–61

[Drilling.UI/Views/CManualInspectionUiContract.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.WorkingYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OriginalXUm` · L62–62

[Drilling.UI/Views/CManualInspectionUiContract.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.OriginalXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OriginalXUm` · L62–62

[Drilling.UI/Views/CManualInspectionUiContract.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.OriginalXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OriginalXUm` · L62–62

[Drilling.UI/Views/CManualInspectionUiContract.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.OriginalXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OriginalYUm` · L63–63

[Drilling.UI/Views/CManualInspectionUiContract.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.OriginalYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OriginalYUm` · L63–63

[Drilling.UI/Views/CManualInspectionUiContract.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.OriginalYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OriginalYUm` · L63–63

[Drilling.UI/Views/CManualInspectionUiContract.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.OriginalYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BaseXUm` · L64–64

[Drilling.UI/Views/CManualInspectionUiContract.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiPoint.BaseXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BaseXUm` · L64–64

[Drilling.UI/Views/CManualInspectionUiContract.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiPoint.BaseXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BaseXUm` · L64–64

[Drilling.UI/Views/CManualInspectionUiContract.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.BaseXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BaseYUm` · L65–65

[Drilling.UI/Views/CManualInspectionUiContract.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiPoint.BaseYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BaseYUm` · L65–65

[Drilling.UI/Views/CManualInspectionUiContract.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiPoint.BaseYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BaseYUm` · L65–65

[Drilling.UI/Views/CManualInspectionUiContract.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.BaseYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasAppliedOffset` · L67–67

[Drilling.UI/Views/CManualInspectionUiContract.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.HasAppliedOffset |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>An actual active offset row exists, including an explicitly saved zero row.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HasAppliedOffset` · L67–67

[Drilling.UI/Views/CManualInspectionUiContract.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.HasAppliedOffset.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_HasAppliedOffset` · L67–67

[Drilling.UI/Views/CManualInspectionUiContract.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.HasAppliedOffset.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AppliedLevel` · L68–68

[Drilling.UI/Views/CManualInspectionUiContract.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionUiPoint.AppliedLevel |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AppliedLevel` · L68–68

[Drilling.UI/Views/CManualInspectionUiContract.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionUiPoint.AppliedLevel.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AppliedLevel` · L68–68

[Drilling.UI/Views/CManualInspectionUiContract.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.AppliedLevel.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AppliedMetricUm` · L69–69

[Drilling.UI/Views/CManualInspectionUiContract.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.AppliedMetricUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AppliedMetricUm` · L69–69

[Drilling.UI/Views/CManualInspectionUiContract.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.AppliedMetricUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AppliedMetricUm` · L69–69

[Drilling.UI/Views/CManualInspectionUiContract.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.AppliedMetricUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayedMeasurementOrigin` · L70–70

[Drilling.UI/Views/CManualInspectionUiContract.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.DisplayedMeasurementOrigin |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayedMeasurementOrigin` · L70–70

[Drilling.UI/Views/CManualInspectionUiContract.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.DisplayedMeasurementOrigin.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_DisplayedMeasurementOrigin` · L70–70

[Drilling.UI/Views/CManualInspectionUiContract.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.DisplayedMeasurementOrigin.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementSourcePath` · L71–71

[Drilling.UI/Views/CManualInspectionUiContract.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementSourcePath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasurementSourcePath` · L71–71

[Drilling.UI/Views/CManualInspectionUiContract.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementSourcePath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasurementSourcePath` · L71–71

[Drilling.UI/Views/CManualInspectionUiContract.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.MeasurementSourcePath.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CandidateXUm` · L72–72

[Drilling.UI/Views/CManualInspectionUiContract.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CandidateXUm` · L72–72

[Drilling.UI/Views/CManualInspectionUiContract.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CandidateXUm` · L72–72

[Drilling.UI/Views/CManualInspectionUiContract.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.CandidateXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CandidateYUm` · L73–73

[Drilling.UI/Views/CManualInspectionUiContract.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CandidateYUm` · L73–73

[Drilling.UI/Views/CManualInspectionUiContract.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CandidateYUm` · L73–73

[Drilling.UI/Views/CManualInspectionUiContract.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.CandidateYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CandidateDeltaXUm` · L75–75

[Drilling.UI/Views/CManualInspectionUiContract.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>저장 후보의 현재값 대비 변화량입니다. Offset 파일 Draft 비교 표시에만 사용합니다.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CandidateDeltaXUm` · L75–75

[Drilling.UI/Views/CManualInspectionUiContract.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CandidateDeltaXUm` · L75–75

[Drilling.UI/Views/CManualInspectionUiContract.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CandidateDeltaYUm` · L76–76

[Drilling.UI/Views/CManualInspectionUiContract.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CandidateDeltaYUm` · L76–76

[Drilling.UI/Views/CManualInspectionUiContract.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CandidateDeltaYUm` · L76–76

[Drilling.UI/Views/CManualInspectionUiContract.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.CandidateDeltaYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceFinalXUm` · L78–78

[Drilling.UI/Views/CManualInspectionUiContract.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Manual-resolved absolute replacement value: current measured deviation, never B + deviation.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceFinalXUm` · L78–78

[Drilling.UI/Views/CManualInspectionUiContract.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceFinalXUm` · L78–78

[Drilling.UI/Views/CManualInspectionUiContract.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceFinalYUm` · L79–79

[Drilling.UI/Views/CManualInspectionUiContract.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceFinalYUm` · L79–79

[Drilling.UI/Views/CManualInspectionUiContract.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceFinalYUm` · L79–79

[Drilling.UI/Views/CManualInspectionUiContract.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceFinalYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceValueKind` · L80–80

[Drilling.UI/Views/CManualInspectionUiContract.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueKind |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceValueKind` · L80–80

[Drilling.UI/Views/CManualInspectionUiContract.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueKind.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceValueKind` · L80–80

[Drilling.UI/Views/CManualInspectionUiContract.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueKind.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceValueJudge` · L81–81

[Drilling.UI/Views/CManualInspectionUiContract.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueJudge |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceValueJudge` · L81–81

[Drilling.UI/Views/CManualInspectionUiContract.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueJudge.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceValueJudge` · L81–81

[Drilling.UI/Views/CManualInspectionUiContract.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueJudge.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceValueUnavailableReason` · L82–82

[Drilling.UI/Views/CManualInspectionUiContract.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueUnavailableReason |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceValueUnavailableReason` · L82–82

[Drilling.UI/Views/CManualInspectionUiContract.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueUnavailableReason.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceValueUnavailableReason` · L82–82

[Drilling.UI/Views/CManualInspectionUiContract.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceValueUnavailableReason.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Source` · L83–83

[Drilling.UI/Views/CManualInspectionUiContract.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.Source |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Source` · L83–83

[Drilling.UI/Views/CManualInspectionUiContract.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.Source.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Source` · L83–83

[Drilling.UI/Views/CManualInspectionUiContract.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.Source.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsProxy` · L84–84

[Drilling.UI/Views/CManualInspectionUiContract.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsProxy |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsProxy` · L84–84

[Drilling.UI/Views/CManualInspectionUiContract.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.IsProxy.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsProxy` · L84–84

[Drilling.UI/Views/CManualInspectionUiContract.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.IsProxy.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceKey` · L85–85

[Drilling.UI/Views/CManualInspectionUiContract.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceKey` · L85–85

[Drilling.UI/Views/CManualInspectionUiContract.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceKey` · L85–85

[Drilling.UI/Views/CManualInspectionUiContract.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.ReferenceKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementToken` · L86–86

[Drilling.UI/Views/CManualInspectionUiContract.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementToken |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasurementToken` · L86–86

[Drilling.UI/Views/CManualInspectionUiContract.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementToken.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasurementToken` · L86–86

[Drilling.UI/Views/CManualInspectionUiContract.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.MeasurementToken.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Details` · L87–87

[Drilling.UI/Views/CManualInspectionUiContract.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.Details |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Details` · L87–87

[Drilling.UI/Views/CManualInspectionUiContract.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.Details.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Details` · L87–87

[Drilling.UI/Views/CManualInspectionUiContract.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.Details.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanUseImportedForCorrection` · L88–88

[Drilling.UI/Views/CManualInspectionUiContract.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanUseImportedForCorrection |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanUseImportedForCorrection` · L88–88

[Drilling.UI/Views/CManualInspectionUiContract.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanUseImportedForCorrection.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CanUseImportedForCorrection` · L88–88

[Drilling.UI/Views/CManualInspectionUiContract.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiPoint.CanUseImportedForCorrection.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasWorkingMeasurement` · L94–94

[Drilling.UI/Views/CManualInspectionUiContract.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.HasWorkingMeasurement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// Measurement deviation coverage is independent of the inspection menu that produced it.
    /// Stored offsets alone cannot reconstruct an original deviation. Raw/operator/proxy values
    /// retain their provenance; these display properties do not change raw or eligibility.
    /// </summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 94 | Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 94 | Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Finite(WorkingXUm) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Finite(WorkingYUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasMeasurementHistory` · L95–96

[Drilling.UI/Views/CManualInspectionUiContract.cs:95–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L95-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.HasMeasurementHistory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `UsesAppliedMeasurement` · L99–99

[Drilling.UI/Views/CManualInspectionUiContract.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.UsesAppliedMeasurement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementXUm` · L100–100

[Drilling.UI/Views/CManualInspectionUiContract.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.MeasurementXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 100 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasWorkingMeasurement ? WorkingXUm : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementYUm` · L101–101

[Drilling.UI/Views/CManualInspectionUiContract.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiPoint.MeasurementYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasWorkingMeasurement ? WorkingYUm : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementErrorText` · L102–102

[Drilling.UI/Views/CManualInspectionUiContract.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementErrorText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 102 | Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pair(MeasurementXUm, MeasurementYUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementStatusText` · L103–104

[Drilling.UI/Views/CManualInspectionUiContract.cs:103–104](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L103-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementStatusText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: WorkingJudge=="ERROR"?"오류 상태 복사":WorkingJudge=="NG"?"NG · 값 없음":"미측정 상태 복사" |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: WorkingJudge=="NG"?"NG · 값 없음":"미측정 상태 복사" |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsMasked ? "Masking" : IsMeasurementStateCleared ? (WorkingJudge=="ERROR"?"오류 상태 복사":WorkingJudge=="NG"?"NG · 값 없음":"미측정 상태 복사") : IsMeasurementOffsetInitialized ? "초기화 · 미측정" : !HasWorkingMeasurement ? "미측정 · 편차 없음" : IsOperatorR |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsMeasurementStateCleared ? (WorkingJudge=="ERROR"?"오류 상태 복사":WorkingJudge=="NG"?"NG · 값 없음":"미측정 상태 복사") : IsMeasurementOffsetInitialized ? "초기화 · 미측정" : !HasWorkingMeasurement ? "미측정 · 편차 없음" : IsOperatorResult ? WorkingJudge +  |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsMeasurementOffsetInitialized ? "초기화 · 미측정" : !HasWorkingMeasurement ? "미측정 · 편차 없음" : IsOperatorResult ? WorkingJudge + " · 수동 확정" : WorkingJudge switch { "OK" => "OK · 측정됨", "NG" => "NG · 측정됨", "ERROR" => "수신 오류", "UNMEASURED"  |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: !HasWorkingMeasurement ? "미측정 · 편차 없음" : IsOperatorResult ? WorkingJudge + " · 수동 확정" : WorkingJudge switch { "OK" => "OK · 측정됨", "NG" => "NG · 측정됨", "ERROR" => "수신 오류", "UNMEASURED" => "미측정", _ => WorkingJudge } |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOperatorResult ? WorkingJudge + " · 수동 확정" : WorkingJudge switch { "OK" => "OK · 측정됨", "NG" => "NG · 측정됨", "ERROR" => "수신 오류", "UNMEASURED" => "미측정", _ => WorkingJudge } |
| 104 | switch-expression | 값별 결과식을 선택합니다: WorkingJudge switch { "OK" => "OK · 측정됨", "NG" => "NG · 측정됨", "ERROR" => "수신 오류", "UNMEASURED" => "미측정", _ => WorkingJudge } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MeasurementStatusText"]
 N0["L104 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementBasisText` · L105–106

[Drilling.UI/Views/CManualInspectionUiContract.cs:105–106](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L105-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementBasisText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 105 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsMeasurementStateCleared ? "대표의 빈 상태 · 저장 보정은 유지" : IsMeasurementOffsetInitialized ? "측정 Offset 초기화" : IsOperatorResult ? "사용자 확정 편차 · 원측정 보존" : HasWorkingMeasurement ? IsProxy ? "대표값 복사 편차" : "측정 결과 편차" : "유효 편차 없음" |
| 105 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsMeasurementOffsetInitialized ? "측정 Offset 초기화" : IsOperatorResult ? "사용자 확정 편차 · 원측정 보존" : HasWorkingMeasurement ? IsProxy ? "대표값 복사 편차" : "측정 결과 편차" : "유효 편차 없음" |
| 105 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOperatorResult ? "사용자 확정 편차 · 원측정 보존" : HasWorkingMeasurement ? IsProxy ? "대표값 복사 편차" : "측정 결과 편차" : "유효 편차 없음" |
| 106 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasWorkingMeasurement ? IsProxy ? "대표값 복사 편차" : "측정 결과 편차" : "유효 편차 없음" |
| 106 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsProxy ? "대표값 복사 편차" : "측정 결과 편차" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementSourceCode` · L107–107

[Drilling.UI/Views/CManualInspectionUiContract.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.MeasurementSourceCode |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 107 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsMeasurementStateCleared ? "MANUAL" : IsOperatorResult ? "OPERATOR" : UsesAppliedMeasurement ? "CORRECTION_BASED" : IsProxy ? "MANUAL" : Source |
| 107 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOperatorResult ? "OPERATOR" : UsesAppliedMeasurement ? "CORRECTION_BASED" : IsProxy ? "MANUAL" : Source |
| 107 | conditional-expression | 조건에 따라 결과식을 선택합니다: UsesAppliedMeasurement ? "CORRECTION_BASED" : IsProxy ? "MANUAL" : Source |
| 107 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsProxy ? "MANUAL" : Source |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanBeReference` · L108–108

[Drilling.UI/Views/CManualInspectionUiContract.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanBeReference |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 108 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanCopyAsReference` · L109–113

[Drilling.UI/Views/CManualInspectionUiContract.cs:109–113](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L109-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.CanCopyAsReference |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 109 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 111 | Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 111 | Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(ReferenceValueUnavailableReason) |
| 110 | conditional-expression | 조건에 따라 결과식을 선택합니다: ReferenceFinalXUm.HasValue &#124;&#124; ReferenceFinalYUm.HasValue ? Finite(ReferenceFinalXUm) && Finite(ReferenceFinalYUm) : HeadNo is >= 1 and <= 8 && !IsProxy && (Source == "MEASURED" &#124;&#124; CanUseImportedForCorrection) && HasWorkingMeasurem |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Finite(ReferenceFinalXUm) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Finite(ReferenceFinalYUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Identity` · L114–114

[Drilling.UI/Views/CManualInspectionUiContract.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.Identity |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WorkingErrorText` · L115–115

[Drilling.UI/Views/CManualInspectionUiContract.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.WorkingErrorText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 115 | Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pair(WorkingXUm, WorkingYUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OriginalErrorText` · L116–116

[Drilling.UI/Views/CManualInspectionUiContract.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.OriginalErrorText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 116 | Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pair(OriginalXUm, OriginalYUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BaseOffsetText` · L117–117

[Drilling.UI/Views/CManualInspectionUiContract.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.BaseOffsetText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 117 | Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pair(BaseXUm, BaseYUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CandidateOffsetText` · L118–119

[Drilling.UI/Views/CManualInspectionUiContract.cs:118–119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L118-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.CandidateOffsetText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 119 | Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 118 | conditional-expression | 조건에 따라 결과식을 선택합니다: CandidateXUm.HasValue && CandidateYUm.HasValue ? Pair(CandidateXUm, CandidateYUm) : "—" |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pair(CandidateXUm, CandidateYUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SourceText` · L120–121

[Drilling.UI/Views/CManualInspectionUiContract.cs:120–121](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L120-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.SourceText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 120 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsMeasurementStateCleared ? "빈 상태 복사" : IsMeasurementOffsetInitialized ? "초기화" : IsOperatorResult ? "사용자 수동 확정" : UsesAppliedMeasurement ? "보정기반 측정 · 적용 이력" : IsProxy ? "대표값 복사" : Source == "MEASURED" ? "직접 측정" : Source == "IMPORT |
| 120 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsMeasurementOffsetInitialized ? "초기화" : IsOperatorResult ? "사용자 수동 확정" : UsesAppliedMeasurement ? "보정기반 측정 · 적용 이력" : IsProxy ? "대표값 복사" : Source == "MEASURED" ? "직접 측정" : Source == "IMPORTED" ? "불러온 측정" : Source |
| 120 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOperatorResult ? "사용자 수동 확정" : UsesAppliedMeasurement ? "보정기반 측정 · 적용 이력" : IsProxy ? "대표값 복사" : Source == "MEASURED" ? "직접 측정" : Source == "IMPORTED" ? "불러온 측정" : Source |
| 120 | conditional-expression | 조건에 따라 결과식을 선택합니다: UsesAppliedMeasurement ? "보정기반 측정 · 적용 이력" : IsProxy ? "대표값 복사" : Source == "MEASURED" ? "직접 측정" : Source == "IMPORTED" ? "불러온 측정" : Source |
| 121 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsProxy ? "대표값 복사" : Source == "MEASURED" ? "직접 측정" : Source == "IMPORTED" ? "불러온 측정" : Source |
| 121 | conditional-expression | 조건에 따라 결과식을 선택합니다: Source == "MEASURED" ? "직접 측정" : Source == "IMPORTED" ? "불러온 측정" : Source |
| 121 | conditional-expression | 조건에 따라 결과식을 선택합니다: Source == "IMPORTED" ? "불러온 측정" : Source |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceText` · L122–122

[Drilling.UI/Views/CManualInspectionUiContract.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L122-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.ReferenceText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 122 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(ReferenceKey) |
| 122 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrEmpty(ReferenceKey) ? "—" : ReferenceKey |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Finite` · L123–123

[Drilling.UI/Views/CManualInspectionUiContract.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L123-L123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L123-L123) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L123-L123) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L149-L149) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L150-L150) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1067–1067](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1067-L1067) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1495–1495](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1495-L1495) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:148–149](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L148-L149) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L181-L181) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L181-L181) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L39-L39) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L39-L39) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L274-L274) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L362-L362) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L362-L362) | CManualInspectionUiPoint.Finite | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L94-L94) | Finite | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L94-L94) | Finite | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L111-L111) | Finite | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L111-L111) | Finite | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L124-L124) | Finite | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 123 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value.Value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Number` · L124–125

[Drilling.UI/Views/CManualInspectionUiContract.cs:124–125](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L124-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.Number(double?, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |
| sign | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L126-L126) | Number | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L126-L126) | Number | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:363–363](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L363-L363) | CManualInspectionUiPoint.Number | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:363–363](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L363-L363) | CManualInspectionUiPoint.Number | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 124 | Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 125 | value!.Value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Finite(value) |
| 124 | conditional-expression | 조건에 따라 결과식을 선택합니다: Finite(value) ? value!.Value.ToString(sign ? "+0.000;-0.000;0.000" : "0.000", CultureInfo.InvariantCulture) : "—" |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value!.Value.ToString(sign ? "+0.000;-0.000;0.000" : "0.000", CultureInfo.InvariantCulture) |
| 125 | conditional-expression | 조건에 따라 결과식을 선택합니다: sign ? "+0.000;-0.000;0.000" : "0.000" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Pair` · L126–126

[Drilling.UI/Views/CManualInspectionUiContract.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L126-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:1995:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double? | None | False /  |
| y | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1044–1044](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1044-L1044) | CManualInspectionUiPoint.Pair | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L102-L102) | Pair | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L115-L115) | Pair | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L116-L116) | Pair | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L117-L117) | Pair | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L119-L119) | Pair | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L140-L140) | CManualInspectionUiPoint.Pair | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L141-L141) | CManualInspectionUiPoint.Pair | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L142-L142) | CManualInspectionUiPoint.Pair | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:485–485](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L485-L485) | CManualInspectionUiPoint.Pair | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:541–541](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L541-L541) | CManualInspectionUiPoint.Pair | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:683–683](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L683-L683) | CManualInspectionUiPoint.Pair | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1012–1012](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1012-L1012) | CManualInspectionUiPoint.Pair | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 126 | Number | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Number(double?, bool) · Drilling.UI/Views/CManualInspectionUiContract.cs:124 |
| 126 | Number | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Number(double?, bool) · Drilling.UI/Views/CManualInspectionUiContract.cs:124 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(x, true) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(y, true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Key` · L131–131

[Drilling.UI/Views/CManualInspectionUiContract.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L131-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Key |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Key` · L131–131

[Drilling.UI/Views/CManualInspectionUiContract.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L131-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Key.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Key` · L131–131

[Drilling.UI/Views/CManualInspectionUiContract.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L131-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.Key.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Source` · L132–132

[Drilling.UI/Views/CManualInspectionUiContract.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L132-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Source |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Source` · L132–132

[Drilling.UI/Views/CManualInspectionUiContract.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L132-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Source.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Source` · L132–132

[Drilling.UI/Views/CManualInspectionUiContract.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L132-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.Source.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BaseXUm` · L133–133

[Drilling.UI/Views/CManualInspectionUiContract.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L133-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BaseXUm` · L133–133

[Drilling.UI/Views/CManualInspectionUiContract.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L133-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BaseXUm` · L133–133

[Drilling.UI/Views/CManualInspectionUiContract.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L133-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BaseYUm` · L134–134

[Drilling.UI/Views/CManualInspectionUiContract.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L134-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BaseYUm` · L134–134

[Drilling.UI/Views/CManualInspectionUiContract.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L134-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BaseYUm` · L134–134

[Drilling.UI/Views/CManualInspectionUiContract.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L134-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DeltaXUm` · L135–135

[Drilling.UI/Views/CManualInspectionUiContract.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L135-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DeltaXUm` · L135–135

[Drilling.UI/Views/CManualInspectionUiContract.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L135-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_DeltaXUm` · L135–135

[Drilling.UI/Views/CManualInspectionUiContract.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L135-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DeltaYUm` · L136–136

[Drilling.UI/Views/CManualInspectionUiContract.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L136-L136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DeltaYUm` · L136–136

[Drilling.UI/Views/CManualInspectionUiContract.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L136-L136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_DeltaYUm` · L136–136

[Drilling.UI/Views/CManualInspectionUiContract.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L136-L136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalXUm` · L137–137

[Drilling.UI/Views/CManualInspectionUiContract.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L137-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalXUm` · L137–137

[Drilling.UI/Views/CManualInspectionUiContract.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L137-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalXUm` · L137–137

[Drilling.UI/Views/CManualInspectionUiContract.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L137-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalYUm` · L138–138

[Drilling.UI/Views/CManualInspectionUiContract.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L138-L138)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalYUm` · L138–138

[Drilling.UI/Views/CManualInspectionUiContract.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L138-L138)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalYUm` · L138–138

[Drilling.UI/Views/CManualInspectionUiContract.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L138-L138)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Reason` · L139–139

[Drilling.UI/Views/CManualInspectionUiContract.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L139-L139)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Reason |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Reason` · L139–139

[Drilling.UI/Views/CManualInspectionUiContract.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L139-L139)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.Reason.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Reason` · L139–139

[Drilling.UI/Views/CManualInspectionUiContract.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L139-L139)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiCandidateRow.Reason.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BaseText` · L140–140

[Drilling.UI/Views/CManualInspectionUiContract.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L140-L140)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.BaseText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 140 | CManualInspectionUiPoint.Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(BaseXUm, BaseYUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DeltaText` · L141–141

[Drilling.UI/Views/CManualInspectionUiContract.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L141-L141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.DeltaText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 141 | CManualInspectionUiPoint.Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(DeltaXUm, DeltaYUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalText` · L142–142

[Drilling.UI/Views/CManualInspectionUiContract.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L142-L142)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiCandidateRow.FinalText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8287:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 142 | CManualInspectionUiPoint.Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(FinalXUm, FinalYUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Id` · L147–147

[Drilling.UI/Views/CManualInspectionUiContract.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L147-L147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRevision.Id |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8989:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Id` · L147–147

[Drilling.UI/Views/CManualInspectionUiContract.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L147-L147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRevision.Id.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8989:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Id` · L147–147

[Drilling.UI/Views/CManualInspectionUiContract.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L147-L147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRevision.Id.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8989:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CreatedAt` · L148–148

[Drilling.UI/Views/CManualInspectionUiContract.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L148-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRevision.CreatedAt |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8989:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CreatedAt` · L148–148

[Drilling.UI/Views/CManualInspectionUiContract.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L148-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRevision.CreatedAt.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8989:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CreatedAt` · L148–148

[Drilling.UI/Views/CManualInspectionUiContract.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L148-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRevision.CreatedAt.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8989:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Reason` · L149–149

[Drilling.UI/Views/CManualInspectionUiContract.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L149-L149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRevision.Reason |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8989:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Reason` · L149–149

[Drilling.UI/Views/CManualInspectionUiContract.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L149-L149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRevision.Reason.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8989:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Reason` · L149–149

[Drilling.UI/Views/CManualInspectionUiContract.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L149-L149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRevision.Reason.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8989:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayText` · L150–150

[Drilling.UI/Views/CManualInspectionUiContract.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L150-L150)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRevision.DisplayText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:8989:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Metric` · L159–168

[Drilling.UI/Views/CManualInspectionUiContract.cs:159–168](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L159-L168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:9510:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double? | None | False /  |
| y | double? | None | False /  |
| metric | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1776–1776](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1776-L1776) | CManualInspectionLevels.Metric | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1792–1792](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1792-L1792) | CManualInspectionLevels.Metric | False |
| [Drilling.UI/Views/CManualInspectionUiContract.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L172-L172) | Metric | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:414–414](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L414-L414) | CManualInspectionLevels.Metric | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L16-L16) | CManualInspectionLevels.Metric | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L17-L17) | CManualInspectionLevels.Metric | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 161 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 161 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 162 | Math.Abs | resolved | double System.Math.Abs(double) |
| 162 | Math.Abs | resolved | double System.Math.Abs(double) |
| 163 | Math.Max | resolved | double System.Math.Max(double, double) |
| 165 | Math.Max | resolved | double System.Math.Max(double, double) |
| 165 | Math.Min | resolved | double System.Math.Min(double, double) |
| 166 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 167 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(a) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(b) |
| 161 | if | 조건에 따라 분기합니다: if (x is not double a &#124;&#124; y is not double b &#124;&#124; !double.IsFinite(a) &#124;&#124; !double.IsFinite(b)) |
| 161 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 162 | assignment | 값을 대상에 대입합니다: a = Math.Abs(a) |
| 162 | assignment | 값을 대상에 대입합니다: b = Math.Abs(b) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(a) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(b) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(a, b) |
| 163 | if | 조건에 따라 분기합니다: if (metric == "MAX_AXIS") |
| 163 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Max(a, b); |
| 164 | if | 조건에 따라 분기합니다: if (metric != "RADIAL") |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(a, b) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(a, b) |
| 165 | local-declaration | 지역 변수를 선언합니다: var high = Math.Max(a, b); |
| 165 | local-declaration | 지역 변수를 선언합니다: var low = Math.Min(a, b); |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: high = Math.Max(a, b) |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: low = Math.Min(a, b) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(1 + (low / high) * (low / high)) |
| 166 | conditional-expression | 조건에 따라 결과식을 선택합니다: high == 0 ? 0 : high * Math.Sqrt(1 + (low / high) * (low / high)) |
| 166 | local-declaration | 지역 변수를 선언합니다: var value = high == 0 ? 0 : high * Math.Sqrt(1 + (low / high) * (low / high)); |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: value = high == 0 ? 0 : high * Math.Sqrt(1 + (low / high) * (low / high)) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 167 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(value) ? value : null |
| 167 | return | 호출자에게 값 또는 제어를 반환합니다: return double.IsFinite(value) ? value : null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Metric"]
 N0["L161 if"]
 M -->|포함| N0
 N1["L163 if"]
 M -->|포함| N1
 N2["L164 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Evaluate` · L170–177

[Drilling.UI/Views/CManualInspectionUiContract.cs:170–177](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L170-L177)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:9510:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double? | None | False /  |
| y | double? | None | False /  |
| metric | string | None | False /  |
| bounds | System.Collections.Generic.IReadOnlyList<double> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1419–1419](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1419-L1419) | CManualInspectionLevels.Evaluate | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1476–1476](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1476-L1476) | CManualInspectionLevels.Evaluate | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1775–1775](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1775-L1775) | CManualInspectionLevels.Evaluate | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1791–1791](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1791-L1791) | CManualInspectionLevels.Evaluate | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1892–1892](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1892-L1892) | CManualInspectionLevels.Evaluate | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1895–1895](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1895-L1895) | CManualInspectionLevels.Evaluate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1411–1412](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1411-L1412) | CManualInspectionLevels.Evaluate | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L32-L32) | CManualInspectionLevels.Evaluate | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L36-L36) | CManualInspectionLevels.Evaluate | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L14-L14) | CManualInspectionLevels.Evaluate | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L15-L15) | CManualInspectionLevels.Evaluate | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L18-L18) | CManualInspectionLevels.Evaluate | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L19-L19) | CManualInspectionLevels.Evaluate | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L20-L20) | CManualInspectionLevels.Evaluate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 172 | Metric | resolved | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:159 |
| 173 | bounds.Any | resolved | bool System.Collections.Generic.IEnumerable<double>.Any<double>(System.Func<double, bool>) |
| 173 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Metric(x, y, metric) |
| 172 | local-declaration | 지역 변수를 선언합니다: var value = Metric(x, y, metric); |
| 172 | variable-initializer | 변수의 초기값을 지정합니다: value = Metric(x, y, metric) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.Any(n => !double.IsFinite(n) &#124;&#124; n <= 0) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(n) |
| 173 | if | 조건에 따라 분기합니다: if (value is null &#124;&#124; bounds.Count != 3 &#124;&#124; bounds.Any(n => !double.IsFinite(n) &#124;&#124; n <= 0) &#124;&#124; bounds[0] >= bounds[1] &#124;&#124; bounds[1] >= bounds[2]) |
| 174 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 175 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < bounds.Count; i++) |
| 175 | if | 조건에 따라 분기합니다: if (value.Value <= bounds[i]) |
| 175 | return | 호출자에게 값 또는 제어를 반환합니다: return i; |
| 175 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 176 | return | 호출자에게 값 또는 제어를 반환합니다: return 3; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Evaluate"]
 N0["L173 if"]
 M -->|포함| N0
 N1["L175 for"]
 M -->|포함| N1
 N2["L175 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Version` · L186–186

[Drilling.UI/Views/CManualInspectionUiContract.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L186-L186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionUiSnapshot.Version |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Version` · L186–186

[Drilling.UI/Views/CManualInspectionUiContract.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L186-L186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionUiSnapshot.Version.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Version` · L186–186

[Drilling.UI/Views/CManualInspectionUiContract.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L186-L186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.Version.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RecipeId` · L187–187

[Drilling.UI/Views/CManualInspectionUiContract.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L187-L187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.RecipeId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RecipeId` · L187–187

[Drilling.UI/Views/CManualInspectionUiContract.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L187-L187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.RecipeId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RecipeId` · L187–187

[Drilling.UI/Views/CManualInspectionUiContract.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L187-L187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.RecipeId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RunId` · L188–188

[Drilling.UI/Views/CManualInspectionUiContract.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L188-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.RunId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RunId` · L188–188

[Drilling.UI/Views/CManualInspectionUiContract.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L188-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.RunId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RunId` · L188–188

[Drilling.UI/Views/CManualInspectionUiContract.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L188-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.RunId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CoordinateSignature` · L189–189

[Drilling.UI/Views/CManualInspectionUiContract.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L189-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.CoordinateSignature |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CoordinateSignature` · L189–189

[Drilling.UI/Views/CManualInspectionUiContract.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L189-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.CoordinateSignature.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CoordinateSignature` · L189–189

[Drilling.UI/Views/CManualInspectionUiContract.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L189-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CoordinateSignature.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ActiveRevisionId` · L190–190

[Drilling.UI/Views/CManualInspectionUiContract.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L190-L190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveRevisionId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ActiveRevisionId` · L190–190

[Drilling.UI/Views/CManualInspectionUiContract.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L190-L190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveRevisionId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ActiveRevisionId` · L190–190

[Drilling.UI/Views/CManualInspectionUiContract.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L190-L190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveRevisionId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasFinalOffsetSnapshot` · L192–192

[Drilling.UI/Views/CManualInspectionUiContract.cs:192–192](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L192-L192)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.HasFinalOffsetSnapshot |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>The saved model view is independent of unsaved measurements, candidates and file workspaces.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HasFinalOffsetSnapshot` · L192–192

[Drilling.UI/Views/CManualInspectionUiContract.cs:192–192](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L192-L192)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.HasFinalOffsetSnapshot.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_HasFinalOffsetSnapshot` · L192–192

[Drilling.UI/Views/CManualInspectionUiContract.cs:192–192](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L192-L192)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.HasFinalOffsetSnapshot.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalOffsetPoints` · L193–194

[Drilling.UI/Views/CManualInspectionUiContract.cs:193–194](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L193-L194)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetPoints |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 194 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalOffsetPoints` · L193–193

[Drilling.UI/Views/CManualInspectionUiContract.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L193-L193)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetPoints.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalOffsetPoints` · L193–193

[Drilling.UI/Views/CManualInspectionUiContract.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L193-L193)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetPoints.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalInitializedOffsetKeys` · L195–195

[Drilling.UI/Views/CManualInspectionUiContract.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L195-L195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 195 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalInitializedOffsetKeys` · L195–195

[Drilling.UI/Views/CManualInspectionUiContract.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L195-L195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalInitializedOffsetKeys` · L195–195

[Drilling.UI/Views/CManualInspectionUiContract.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L195-L195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlySet<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalInitializedPointKeys` · L196–196

[Drilling.UI/Views/CManualInspectionUiContract.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L196-L196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedPointKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 196 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalInitializedPointKeys` · L196–196

[Drilling.UI/Views/CManualInspectionUiContract.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L196-L196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedPointKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalInitializedPointKeys` · L196–196

[Drilling.UI/Views/CManualInspectionUiContract.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L196-L196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalInitializedPointKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlySet<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalAppliedPointKeys` · L197–197

[Drilling.UI/Views/CManualInspectionUiContract.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L197-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalAppliedPointKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 197 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalAppliedPointKeys` · L197–197

[Drilling.UI/Views/CManualInspectionUiContract.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L197-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Views.CManualInspectionUiSnapshot.FinalAppliedPointKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalAppliedPointKeys` · L197–197

[Drilling.UI/Views/CManualInspectionUiContract.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L197-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalAppliedPointKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlySet<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalOffsetFilePath` · L198–198

[Drilling.UI/Views/CManualInspectionUiContract.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L198-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFilePath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalOffsetFilePath` · L198–198

[Drilling.UI/Views/CManualInspectionUiContract.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L198-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFilePath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalOffsetFilePath` · L198–198

[Drilling.UI/Views/CManualInspectionUiContract.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L198-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFilePath.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalOffsetFileName` · L199–199

[Drilling.UI/Views/CManualInspectionUiContract.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L199-L199)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFileName |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalOffsetFileName` · L199–199

[Drilling.UI/Views/CManualInspectionUiContract.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L199-L199)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFileName.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalOffsetFileName` · L199–199

[Drilling.UI/Views/CManualInspectionUiContract.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L199-L199)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetFileName.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalOffsetSavedAt` · L200–200

[Drilling.UI/Views/CManualInspectionUiContract.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L200-L200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetSavedAt |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalOffsetSavedAt` · L200–200

[Drilling.UI/Views/CManualInspectionUiContract.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L200-L200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetSavedAt.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalOffsetSavedAt` · L200–200

[Drilling.UI/Views/CManualInspectionUiContract.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L200-L200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetSavedAt.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.DateTimeOffset? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalOffsetContentSha256` · L201–201

[Drilling.UI/Views/CManualInspectionUiContract.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L201-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetContentSha256 |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalOffsetContentSha256` · L201–201

[Drilling.UI/Views/CManualInspectionUiContract.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L201-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetContentSha256.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalOffsetContentSha256` · L201–201

[Drilling.UI/Views/CManualInspectionUiContract.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L201-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetContentSha256.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalOffsetRevisionId` · L202–202

[Drilling.UI/Views/CManualInspectionUiContract.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L202-L202)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRevisionId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalOffsetRevisionId` · L202–202

[Drilling.UI/Views/CManualInspectionUiContract.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L202-L202)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRevisionId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalOffsetRevisionId` · L202–202

[Drilling.UI/Views/CManualInspectionUiContract.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L202-L202)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRevisionId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalOffsetRowCount` · L203–203

[Drilling.UI/Views/CManualInspectionUiContract.cs:203–203](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L203-L203)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRowCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalOffsetRowCount` · L203–203

[Drilling.UI/Views/CManualInspectionUiContract.cs:203–203](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L203-L203)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRowCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalOffsetRowCount` · L203–203

[Drilling.UI/Views/CManualInspectionUiContract.cs:203–203](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L203-L203)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetRowCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalOffsetInitializedRowCount` · L204–204

[Drilling.UI/Views/CManualInspectionUiContract.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L204-L204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetInitializedRowCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalOffsetInitializedRowCount` · L204–204

[Drilling.UI/Views/CManualInspectionUiContract.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L204-L204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetInitializedRowCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalOffsetInitializedRowCount` · L204–204

[Drilling.UI/Views/CManualInspectionUiContract.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L204-L204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetInitializedRowCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalOffsetStatusText` · L205–205

[Drilling.UI/Views/CManualInspectionUiContract.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L205-L205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetStatusText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalOffsetStatusText` · L205–205

[Drilling.UI/Views/CManualInspectionUiContract.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L205-L205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetStatusText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalOffsetStatusText` · L205–205

[Drilling.UI/Views/CManualInspectionUiContract.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L205-L205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.FinalOffsetStatusText.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSaveVerificationCode` · L208–208

[Drilling.UI/Views/CManualInspectionUiContract.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L208-L208)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationCode |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastSaveVerificationCode` · L208–208

[Drilling.UI/Views/CManualInspectionUiContract.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L208-L208)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationCode.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LastSaveVerificationCode` · L208–208

[Drilling.UI/Views/CManualInspectionUiContract.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L208-L208)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationCode.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSaveVerificationText` · L209–209

[Drilling.UI/Views/CManualInspectionUiContract.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L209-L209)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastSaveVerificationText` · L209–209

[Drilling.UI/Views/CManualInspectionUiContract.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L209-L209)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LastSaveVerificationText` · L209–209

[Drilling.UI/Views/CManualInspectionUiContract.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L209-L209)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LastSaveVerificationText.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSavedRevisionId` · L210–210

[Drilling.UI/Views/CManualInspectionUiContract.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L210-L210)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSavedRevisionId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastSavedRevisionId` · L210–210

[Drilling.UI/Views/CManualInspectionUiContract.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L210-L210)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastSavedRevisionId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LastSavedRevisionId` · L210–210

[Drilling.UI/Views/CManualInspectionUiContract.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L210-L210)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LastSavedRevisionId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SourcePath` · L211–211

[Drilling.UI/Views/CManualInspectionUiContract.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L211-L211)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.SourcePath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SourcePath` · L211–211

[Drilling.UI/Views/CManualInspectionUiContract.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L211-L211)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.SourcePath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SourcePath` · L211–211

[Drilling.UI/Views/CManualInspectionUiContract.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L211-L211)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.SourcePath.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L212–212

[Drilling.UI/Views/CManualInspectionUiContract.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L212-L212)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSimulation` · L212–212

[Drilling.UI/Views/CManualInspectionUiContract.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L212-L212)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsSimulation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsSimulation` · L212–212

[Drilling.UI/Views/CManualInspectionUiContract.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L212-L212)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsSimulation.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsBusy` · L213–213

[Drilling.UI/Views/CManualInspectionUiContract.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L213-L213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsBusy |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsBusy` · L213–213

[Drilling.UI/Views/CManualInspectionUiContract.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L213-L213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsBusy.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsBusy` · L213–213

[Drilling.UI/Views/CManualInspectionUiContract.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L213-L213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsBusy.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ProgressStage` · L215–215

[Drilling.UI/Views/CManualInspectionUiContract.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L215-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressStage |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Presentation-only operation phase. It never asserts motion arrival or a successful save.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ProgressStage` · L215–215

[Drilling.UI/Views/CManualInspectionUiContract.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L215-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressStage.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ProgressStage` · L215–215

[Drilling.UI/Views/CManualInspectionUiContract.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L215-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressStage.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ProgressText` · L216–216

[Drilling.UI/Views/CManualInspectionUiContract.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L216-L216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ProgressText` · L216–216

[Drilling.UI/Views/CManualInspectionUiContract.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L216-L216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ProgressText` · L216–216

[Drilling.UI/Views/CManualInspectionUiContract.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L216-L216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ProgressText.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsProgressIndeterminate` · L217–217

[Drilling.UI/Views/CManualInspectionUiContract.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L217-L217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsProgressIndeterminate |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsProgressIndeterminate` · L217–217

[Drilling.UI/Views/CManualInspectionUiContract.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L217-L217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsProgressIndeterminate.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsProgressIndeterminate` · L217–217

[Drilling.UI/Views/CManualInspectionUiContract.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L217-L217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsProgressIndeterminate.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsReadOnly` · L218–218

[Drilling.UI/Views/CManualInspectionUiContract.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L218-L218)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsReadOnly |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsReadOnly` · L218–218

[Drilling.UI/Views/CManualInspectionUiContract.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L218-L218)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsReadOnly.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsReadOnly` · L218–218

[Drilling.UI/Views/CManualInspectionUiContract.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L218-L218)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsReadOnly.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanReturnToPreviousWorkspace` · L219–219

[Drilling.UI/Views/CManualInspectionUiContract.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L219-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanReturnToPreviousWorkspace |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanReturnToPreviousWorkspace` · L219–219

[Drilling.UI/Views/CManualInspectionUiContract.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L219-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanReturnToPreviousWorkspace.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CanReturnToPreviousWorkspace` · L219–219

[Drilling.UI/Views/CManualInspectionUiContract.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L219-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanReturnToPreviousWorkspace.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOffsetEditPending` · L220–220

[Drilling.UI/Views/CManualInspectionUiContract.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L220-L220)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsOffsetEditPending |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsOffsetEditPending` · L220–220

[Drilling.UI/Views/CManualInspectionUiContract.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L220-L220)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsOffsetEditPending.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsOffsetEditPending` · L220–220

[Drilling.UI/Views/CManualInspectionUiContract.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L220-L220)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsOffsetEditPending.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `PendingOffsetCellNo` · L221–221

[Drilling.UI/Views/CManualInspectionUiContract.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L221-L221)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionUiSnapshot.PendingOffsetCellNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_PendingOffsetCellNo` · L221–221

[Drilling.UI/Views/CManualInspectionUiContract.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L221-L221)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionUiSnapshot.PendingOffsetCellNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_PendingOffsetCellNo` · L221–221

[Drilling.UI/Views/CManualInspectionUiContract.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L221-L221)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.PendingOffsetCellNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetInitPending` · L222–222

[Drilling.UI/Views/CManualInspectionUiContract.cs:222–222](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L222-L222)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetInitPending |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetInitPending` · L222–222

[Drilling.UI/Views/CManualInspectionUiContract.cs:222–222](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L222-L222)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetInitPending.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetInitPending` · L222–222

[Drilling.UI/Views/CManualInspectionUiContract.cs:222–222](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L222-L222)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetInitPending.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetSummaryText` · L223–223

[Drilling.UI/Views/CManualInspectionUiContract.cs:223–223](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L223-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetSummaryText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetSummaryText` · L223–223

[Drilling.UI/Views/CManualInspectionUiContract.cs:223–223](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L223-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetSummaryText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetSummaryText` · L223–223

[Drilling.UI/Views/CManualInspectionUiContract.cs:223–223](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L223-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetSummaryText.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastMeasuredPointKey` · L224–224

[Drilling.UI/Views/CManualInspectionUiContract.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L224-L224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasuredPointKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastMeasuredPointKey` · L224–224

[Drilling.UI/Views/CManualInspectionUiContract.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L224-L224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasuredPointKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LastMeasuredPointKey` · L224–224

[Drilling.UI/Views/CManualInspectionUiContract.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L224-L224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasuredPointKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CurrentPositionPointKey` · L226–226

[Drilling.UI/Views/CManualInspectionUiContract.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L226-L226)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.CurrentPositionPointKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Point matching verified feedback or arrival in this workspace/frame. Locate refreshes the feedback; it is not continuously polled. Null means no match, never a nearest-point guess.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CurrentPositionPointKey` · L226–226

[Drilling.UI/Views/CManualInspectionUiContract.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L226-L226)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.CurrentPositionPointKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CurrentPositionPointKey` · L226–226

[Drilling.UI/Views/CManualInspectionUiContract.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L226-L226)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CurrentPositionPointKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementInProgress` · L228–228

[Drilling.UI/Views/CManualInspectionUiContract.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L228-L228)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsMeasurementInProgress |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Transient measurement targets; not a motor-arrival assertion or saved result.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementInProgress` · L228–228

[Drilling.UI/Views/CManualInspectionUiContract.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L228-L228)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.IsMeasurementInProgress.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementInProgress` · L228–228

[Drilling.UI/Views/CManualInspectionUiContract.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L228-L228)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.IsMeasurementInProgress.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ActiveMeasurementPointKey` · L229–229

[Drilling.UI/Views/CManualInspectionUiContract.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L229-L229)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ActiveMeasurementPointKey` · L229–229

[Drilling.UI/Views/CManualInspectionUiContract.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L229-L229)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ActiveMeasurementPointKey` · L229–229

[Drilling.UI/Views/CManualInspectionUiContract.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L229-L229)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ActiveMeasurementPointKeys` · L230–230

[Drilling.UI/Views/CManualInspectionUiContract.cs:230–230](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L230-L230)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ActiveMeasurementPointKeys` · L230–230

[Drilling.UI/Views/CManualInspectionUiContract.cs:230–230](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L230-L230)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ActiveMeasurementPointKeys` · L230–230

[Drilling.UI/Views/CManualInspectionUiContract.cs:230–230](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L230-L230)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ActiveMeasurementPointKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementSequence` · L231–231

[Drilling.UI/Views/CManualInspectionUiContract.cs:231–231](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L231-L231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionUiSnapshot.MeasurementSequence |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasurementSequence` · L231–231

[Drilling.UI/Views/CManualInspectionUiContract.cs:231–231](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L231-L231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionUiSnapshot.MeasurementSequence.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasurementSequence` · L231–231

[Drilling.UI/Views/CManualInspectionUiContract.cs:231–231](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L231-L231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.MeasurementSequence.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastMeasurementText` · L232–232

[Drilling.UI/Views/CManualInspectionUiContract.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L232-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasurementText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastMeasurementText` · L232–232

[Drilling.UI/Views/CManualInspectionUiContract.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L232-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasurementText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LastMeasurementText` · L232–232

[Drilling.UI/Views/CManualInspectionUiContract.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L232-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LastMeasurementText.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CellLayouts` · L233–233

[Drilling.UI/Views/CManualInspectionUiContract.cs:233–233](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L233-L233)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayouts |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellLayouts` · L233–233

[Drilling.UI/Views/CManualInspectionUiContract.cs:233–233](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L233-L233)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayouts.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CellLayouts` · L233–233

[Drilling.UI/Views/CManualInspectionUiContract.cs:233–233](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L233-L233)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayouts.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CellLayoutYDown` · L234–234

[Drilling.UI/Views/CManualInspectionUiContract.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L234-L234)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayoutYDown |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellLayoutYDown` · L234–234

[Drilling.UI/Views/CManualInspectionUiContract.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L234-L234)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayoutYDown.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CellLayoutYDown` · L234–234

[Drilling.UI/Views/CManualInspectionUiContract.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L234-L234)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CellLayoutYDown.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `GlassWidthMm` · L235–235

[Drilling.UI/Views/CManualInspectionUiContract.cs:235–235](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L235-L235)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.GlassWidthMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_GlassWidthMm` · L235–235

[Drilling.UI/Views/CManualInspectionUiContract.cs:235–235](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L235-L235)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.GlassWidthMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_GlassWidthMm` · L235–235

[Drilling.UI/Views/CManualInspectionUiContract.cs:235–235](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L235-L235)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.GlassWidthMm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `GlassHeightMm` · L236–236

[Drilling.UI/Views/CManualInspectionUiContract.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L236-L236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.GlassHeightMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_GlassHeightMm` · L236–236

[Drilling.UI/Views/CManualInspectionUiContract.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L236-L236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.GlassHeightMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_GlassHeightMm` · L236–236

[Drilling.UI/Views/CManualInspectionUiContract.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L236-L236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.GlassHeightMm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasIncomplete` · L237–237

[Drilling.UI/Views/CManualInspectionUiContract.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L237-L237)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.HasIncomplete |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HasIncomplete` · L237–237

[Drilling.UI/Views/CManualInspectionUiContract.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L237-L237)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.HasIncomplete.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_HasIncomplete` · L237–237

[Drilling.UI/Views/CManualInspectionUiContract.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L237-L237)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.HasIncomplete.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RemainingCount` · L238–238

[Drilling.UI/Views/CManualInspectionUiContract.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L238-L238)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.RemainingCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RemainingCount` · L238–238

[Drilling.UI/Views/CManualInspectionUiContract.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L238-L238)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.RemainingCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RemainingCount` · L238–238

[Drilling.UI/Views/CManualInspectionUiContract.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L238-L238)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.RemainingCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CompletedCount` · L239–239

[Drilling.UI/Views/CManualInspectionUiContract.cs:239–239](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L239-L239)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.CompletedCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CompletedCount` · L239–239

[Drilling.UI/Views/CManualInspectionUiContract.cs:239–239](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L239-L239)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.CompletedCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CompletedCount` · L239–239

[Drilling.UI/Views/CManualInspectionUiContract.cs:239–239](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L239-L239)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CompletedCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `TotalCount` · L240–240

[Drilling.UI/Views/CManualInspectionUiContract.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L240-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.TotalCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_TotalCount` · L240–240

[Drilling.UI/Views/CManualInspectionUiContract.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L240-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.TotalCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_TotalCount` · L240–240

[Drilling.UI/Views/CManualInspectionUiContract.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L240-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.TotalCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StageXmm` · L242–242

[Drilling.UI/Views/CManualInspectionUiContract.cs:242–242](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L242-L242)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.StageXmm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Last verified feedback or arrival. Locate refreshes it; this is not continuously polled. NaN means unknown.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StageXmm` · L242–242

[Drilling.UI/Views/CManualInspectionUiContract.cs:242–242](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L242-L242)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.StageXmm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_StageXmm` · L242–242

[Drilling.UI/Views/CManualInspectionUiContract.cs:242–242](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L242-L242)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.StageXmm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StageYmm` · L243–243

[Drilling.UI/Views/CManualInspectionUiContract.cs:243–243](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L243-L243)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.StageYmm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StageYmm` · L243–243

[Drilling.UI/Views/CManualInspectionUiContract.cs:243–243](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L243-L243)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.StageYmm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_StageYmm` · L243–243

[Drilling.UI/Views/CManualInspectionUiContract.cs:243–243](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L243-L243)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.StageYmm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StatusText` · L244–244

[Drilling.UI/Views/CManualInspectionUiContract.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L244-L244)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.StatusText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StatusText` · L244–244

[Drilling.UI/Views/CManualInspectionUiContract.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L244-L244)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.StatusText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_StatusText` · L244–244

[Drilling.UI/Views/CManualInspectionUiContract.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L244-L244)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.StatusText.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Message` · L245–245

[Drilling.UI/Views/CManualInspectionUiContract.cs:245–245](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L245-L245)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.Message |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Message` · L245–245

[Drilling.UI/Views/CManualInspectionUiContract.cs:245–245](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L245-L245)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.Message.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Message` · L245–245

[Drilling.UI/Views/CManualInspectionUiContract.cs:245–245](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L245-L245)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.Message.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `PersistenceText` · L246–246

[Drilling.UI/Views/CManualInspectionUiContract.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L246-L246)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.PersistenceText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_PersistenceText` · L246–246

[Drilling.UI/Views/CManualInspectionUiContract.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L246-L246)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.PersistenceText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_PersistenceText` · L246–246

[Drilling.UI/Views/CManualInspectionUiContract.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L246-L246)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.PersistenceText.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SyncPending` · L247–247

[Drilling.UI/Views/CManualInspectionUiContract.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L247-L247)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.SyncPending |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SyncPending` · L247–247

[Drilling.UI/Views/CManualInspectionUiContract.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L247-L247)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.SyncPending.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SyncPending` · L247–247

[Drilling.UI/Views/CManualInspectionUiContract.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L247-L247)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.SyncPending.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SynchronizationText` · L248–248

[Drilling.UI/Views/CManualInspectionUiContract.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L248-L248)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.SynchronizationText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SynchronizationText` · L248–248

[Drilling.UI/Views/CManualInspectionUiContract.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L248-L248)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.SynchronizationText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SynchronizationText` · L248–248

[Drilling.UI/Views/CManualInspectionUiContract.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L248-L248)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.SynchronizationText.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedResultCount` · L249–249

[Drilling.UI/Views/CManualInspectionUiContract.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L249-L249)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.ImportedResultCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ImportedResultCount` · L249–249

[Drilling.UI/Views/CManualInspectionUiContract.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L249-L249)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.ImportedResultCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ImportedResultCount` · L249–249

[Drilling.UI/Views/CManualInspectionUiContract.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L249-L249)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ImportedResultCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RecentResults` · L250–250

[Drilling.UI/Views/CManualInspectionUiContract.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L250-L250)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile> Drilling.UI.Views.CManualInspectionUiSnapshot.RecentResults |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RecentResults` · L250–250

[Drilling.UI/Views/CManualInspectionUiContract.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L250-L250)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile> Drilling.UI.Views.CManualInspectionUiSnapshot.RecentResults.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RecentResults` · L250–250

[Drilling.UI/Views/CManualInspectionUiContract.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L250-L250)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.RecentResults.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Points` · L251–251

[Drilling.UI/Views/CManualInspectionUiContract.cs:251–251](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L251-L251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionUiSnapshot.Points |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Points` · L251–251

[Drilling.UI/Views/CManualInspectionUiContract.cs:251–251](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L251-L251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionUiSnapshot.Points.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Points` · L251–251

[Drilling.UI/Views/CManualInspectionUiContract.cs:251–251](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L251-L251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.Points.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CandidateRows` · L252–252

[Drilling.UI/Views/CManualInspectionUiContract.cs:252–252](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L252-L252)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CandidateRows` · L252–252

[Drilling.UI/Views/CManualInspectionUiContract.cs:252–252](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L252-L252)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateRows.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CandidateRows` · L252–252

[Drilling.UI/Views/CManualInspectionUiContract.cs:252–252](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L252-L252)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateRows.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Revisions` · L253–253

[Drilling.UI/Views/CManualInspectionUiContract.cs:253–253](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L253-L253)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiRevision> Drilling.UI.Views.CManualInspectionUiSnapshot.Revisions |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiRevision> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Revisions` · L253–253

[Drilling.UI/Views/CManualInspectionUiContract.cs:253–253](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L253-L253)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiRevision> Drilling.UI.Views.CManualInspectionUiSnapshot.Revisions.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiRevision> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Revisions` · L253–253

[Drilling.UI/Views/CManualInspectionUiContract.cs:253–253](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L253-L253)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.Revisions.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiRevision> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CandidateStatus` · L254–254

[Drilling.UI/Views/CManualInspectionUiContract.cs:254–254](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L254-L254)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateStatus |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CandidateStatus` · L254–254

[Drilling.UI/Views/CManualInspectionUiContract.cs:254–254](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L254-L254)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateStatus.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CandidateStatus` · L254–254

[Drilling.UI/Views/CManualInspectionUiContract.cs:254–254](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L254-L254)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CandidateStatus.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ValidationPassed` · L255–255

[Drilling.UI/Views/CManualInspectionUiContract.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L255-L255)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationPassed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ValidationPassed` · L255–255

[Drilling.UI/Views/CManualInspectionUiContract.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L255-L255)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationPassed.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ValidationPassed` · L255–255

[Drilling.UI/Views/CManualInspectionUiContract.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L255-L255)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationPassed.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanApply` · L256–256

[Drilling.UI/Views/CManualInspectionUiContract.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L256-L256)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanApply |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanApply` · L256–256

[Drilling.UI/Views/CManualInspectionUiContract.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L256-L256)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanApply.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CanApply` · L256–256

[Drilling.UI/Views/CManualInspectionUiContract.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L256-L256)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanApply.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanRollback` · L257–257

[Drilling.UI/Views/CManualInspectionUiContract.cs:257–257](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L257-L257)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanRollback |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanRollback` · L257–257

[Drilling.UI/Views/CManualInspectionUiContract.cs:257–257](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L257-L257)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanRollback.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CanRollback` · L257–257

[Drilling.UI/Views/CManualInspectionUiContract.cs:257–257](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L257-L257)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanRollback.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanBulkApply` · L258–258

[Drilling.UI/Views/CManualInspectionUiContract.cs:258–258](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L258-L258)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanBulkApply |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanBulkApply` · L258–258

[Drilling.UI/Views/CManualInspectionUiContract.cs:258–258](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L258-L258)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanBulkApply.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CanBulkApply` · L258–258

[Drilling.UI/Views/CManualInspectionUiContract.cs:258–258](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L258-L258)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanBulkApply.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanUndoOffsets` · L259–259

[Drilling.UI/Views/CManualInspectionUiContract.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L259-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoOffsets |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanUndoOffsets` · L259–259

[Drilling.UI/Views/CManualInspectionUiContract.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L259-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoOffsets.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CanUndoOffsets` · L259–259

[Drilling.UI/Views/CManualInspectionUiContract.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L259-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoOffsets.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanRedoOffsets` · L260–260

[Drilling.UI/Views/CManualInspectionUiContract.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L260-L260)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanRedoOffsets |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanRedoOffsets` · L260–260

[Drilling.UI/Views/CManualInspectionUiContract.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L260-L260)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanRedoOffsets.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CanRedoOffsets` · L260–260

[Drilling.UI/Views/CManualInspectionUiContract.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L260-L260)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanRedoOffsets.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `UndoOffsetCount` · L261–261

[Drilling.UI/Views/CManualInspectionUiContract.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L261-L261)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.UndoOffsetCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_UndoOffsetCount` · L261–261

[Drilling.UI/Views/CManualInspectionUiContract.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L261-L261)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.UndoOffsetCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_UndoOffsetCount` · L261–261

[Drilling.UI/Views/CManualInspectionUiContract.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L261-L261)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.UndoOffsetCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RedoOffsetCount` · L262–262

[Drilling.UI/Views/CManualInspectionUiContract.cs:262–262](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L262-L262)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.RedoOffsetCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RedoOffsetCount` · L262–262

[Drilling.UI/Views/CManualInspectionUiContract.cs:262–262](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L262-L262)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.RedoOffsetCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RedoOffsetCount` · L262–262

[Drilling.UI/Views/CManualInspectionUiContract.cs:262–262](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L262-L262)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.RedoOffsetCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BulkEligibleCount` · L263–263

[Drilling.UI/Views/CManualInspectionUiContract.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L263-L263)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.BulkEligibleCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BulkEligibleCount` · L263–263

[Drilling.UI/Views/CManualInspectionUiContract.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L263-L263)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionUiSnapshot.BulkEligibleCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BulkEligibleCount` · L263–263

[Drilling.UI/Views/CManualInspectionUiContract.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L263-L263)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.BulkEligibleCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CellBulkEligibleCounts` · L264–264

[Drilling.UI/Views/CManualInspectionUiContract.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L264-L264)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<int, int> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligibleCounts |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<int, int> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 264 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellBulkEligibleCounts` · L264–264

[Drilling.UI/Views/CManualInspectionUiContract.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L264-L264)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<int, int> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligibleCounts.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<int, int> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CellBulkEligibleCounts` · L264–264

[Drilling.UI/Views/CManualInspectionUiContract.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L264-L264)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligibleCounts.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<int, int> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CellBulkEligiblePointKeys` · L266–267

[Drilling.UI/Views/CManualInspectionUiContract.cs:266–267](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L266-L267)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.IReadOnlyList<string>> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligiblePointKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.IReadOnlyList<string>> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Cell별 일괄 저장에 실제 포함되는 Point 키입니다. 미리보기와 CSV 저장 범위를 동일하게 표시할 때 사용합니다.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 267 | new Dictionary<int,IReadOnlyList<string>> | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.IReadOnlyList<string>>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,IReadOnlyList<string>>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellBulkEligiblePointKeys` · L266–266

[Drilling.UI/Views/CManualInspectionUiContract.cs:266–266](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L266-L266)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.IReadOnlyList<string>> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligiblePointKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.IReadOnlyList<string>> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CellBulkEligiblePointKeys` · L266–266

[Drilling.UI/Views/CManualInspectionUiContract.cs:266–266](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L266-L266)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkEligiblePointKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.IReadOnlyList<string>> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CellBulkSummaryTexts` · L268–268

[Drilling.UI/Views/CManualInspectionUiContract.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L268-L268)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<int, string> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkSummaryTexts |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<int, string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 268 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellBulkSummaryTexts` · L268–268

[Drilling.UI/Views/CManualInspectionUiContract.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L268-L268)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<int, string> Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkSummaryTexts.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<int, string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CellBulkSummaryTexts` · L268–268

[Drilling.UI/Views/CManualInspectionUiContract.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L268-L268)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CellBulkSummaryTexts.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<int, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BulkSummaryText` · L269–269

[Drilling.UI/Views/CManualInspectionUiContract.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L269-L269)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.BulkSummaryText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BulkSummaryText` · L269–269

[Drilling.UI/Views/CManualInspectionUiContract.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L269-L269)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.BulkSummaryText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BulkSummaryText` · L269–269

[Drilling.UI/Views/CManualInspectionUiContract.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L269-L269)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.BulkSummaryText.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetHistoryText` · L270–270

[Drilling.UI/Views/CManualInspectionUiContract.cs:270–270](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L270-L270)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetHistoryText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetHistoryText` · L270–270

[Drilling.UI/Views/CManualInspectionUiContract.cs:270–270](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L270-L270)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetHistoryText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetHistoryText` · L270–270

[Drilling.UI/Views/CManualInspectionUiContract.cs:270–270](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L270-L270)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.OffsetHistoryText.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanUndoCopy` · L271–271

[Drilling.UI/Views/CManualInspectionUiContract.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L271-L271)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoCopy |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanUndoCopy` · L271–271

[Drilling.UI/Views/CManualInspectionUiContract.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L271-L271)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoCopy.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CanUndoCopy` · L271–271

[Drilling.UI/Views/CManualInspectionUiContract.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L271-L271)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CanUndoCopy.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AllowManual` · L272–272

[Drilling.UI/Views/CManualInspectionUiContract.cs:272–272](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L272-L272)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.AllowManual |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AllowManual` · L272–272

[Drilling.UI/Views/CManualInspectionUiContract.cs:272–272](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L272-L272)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiSnapshot.AllowManual.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AllowManual` · L272–272

[Drilling.UI/Views/CManualInspectionUiContract.cs:272–272](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L272-L272)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.AllowManual.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ValidationErrors` · L273–273

[Drilling.UI/Views/CManualInspectionUiContract.cs:273–273](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L273-L273)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationErrors |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ValidationErrors` · L273–273

[Drilling.UI/Views/CManualInspectionUiContract.cs:273–273](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L273-L273)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationErrors.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ValidationErrors` · L273–273

[Drilling.UI/Views/CManualInspectionUiContract.cs:273–273](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L273-L273)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationErrors.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ValidationWarnings` · L274–274

[Drilling.UI/Views/CManualInspectionUiContract.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L274-L274)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationWarnings |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ValidationWarnings` · L274–274

[Drilling.UI/Views/CManualInspectionUiContract.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L274-L274)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationWarnings.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ValidationWarnings` · L274–274

[Drilling.UI/Views/CManualInspectionUiContract.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L274-L274)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ValidationWarnings.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaxCandidateDeltaUm` · L275–275

[Drilling.UI/Views/CManualInspectionUiContract.cs:275–275](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L275-L275)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateDeltaUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MaxCandidateDeltaUm` · L275–275

[Drilling.UI/Views/CManualInspectionUiContract.cs:275–275](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L275-L275)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateDeltaUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MaxCandidateDeltaUm` · L275–275

[Drilling.UI/Views/CManualInspectionUiContract.cs:275–275](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L275-L275)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateDeltaUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaxCandidateTotalUm` · L276–276

[Drilling.UI/Views/CManualInspectionUiContract.cs:276–276](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L276-L276)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateTotalUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MaxCandidateTotalUm` · L276–276

[Drilling.UI/Views/CManualInspectionUiContract.cs:276–276](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L276-L276)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateTotalUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MaxCandidateTotalUm` · L276–276

[Drilling.UI/Views/CManualInspectionUiContract.cs:276–276](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L276-L276)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.MaxCandidateTotalUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ToleranceXUm` · L277–277

[Drilling.UI/Views/CManualInspectionUiContract.cs:277–277](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L277-L277)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ToleranceXUm` · L277–277

[Drilling.UI/Views/CManualInspectionUiContract.cs:277–277](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L277-L277)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ToleranceXUm` · L277–277

[Drilling.UI/Views/CManualInspectionUiContract.cs:277–277](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L277-L277)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ToleranceYUm` · L278–278

[Drilling.UI/Views/CManualInspectionUiContract.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L278-L278)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ToleranceYUm` · L278–278

[Drilling.UI/Views/CManualInspectionUiContract.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L278-L278)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ToleranceYUm` · L278–278

[Drilling.UI/Views/CManualInspectionUiContract.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L278-L278)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ToleranceYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DeltaLimitUm` · L279–279

[Drilling.UI/Views/CManualInspectionUiContract.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L279-L279)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.DeltaLimitUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DeltaLimitUm` · L279–279

[Drilling.UI/Views/CManualInspectionUiContract.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L279-L279)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.DeltaLimitUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_DeltaLimitUm` · L279–279

[Drilling.UI/Views/CManualInspectionUiContract.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L279-L279)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.DeltaLimitUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `TotalLimitUm` · L280–280

[Drilling.UI/Views/CManualInspectionUiContract.cs:280–280](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L280-L280)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.TotalLimitUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_TotalLimitUm` · L280–280

[Drilling.UI/Views/CManualInspectionUiContract.cs:280–280](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L280-L280)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.TotalLimitUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_TotalLimitUm` · L280–280

[Drilling.UI/Views/CManualInspectionUiContract.cs:280–280](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L280-L280)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.TotalLimitUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScannerFieldMm` · L281–281

[Drilling.UI/Views/CManualInspectionUiContract.cs:281–281](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L281-L281)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ScannerFieldMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScannerFieldMm` · L281–281

[Drilling.UI/Views/CManualInspectionUiContract.cs:281–281](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L281-L281)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiSnapshot.ScannerFieldMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScannerFieldMm` · L281–281

[Drilling.UI/Views/CManualInspectionUiContract.cs:281–281](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L281-L281)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.ScannerFieldMm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LevelMetric` · L282–282

[Drilling.UI/Views/CManualInspectionUiContract.cs:282–282](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L282-L282)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LevelMetric |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LevelMetric` · L282–282

[Drilling.UI/Views/CManualInspectionUiContract.cs:282–282](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L282-L282)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiSnapshot.LevelMetric.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LevelMetric` · L282–282

[Drilling.UI/Views/CManualInspectionUiContract.cs:282–282](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L282-L282)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LevelMetric.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LevelBoundsUm` · L283–283

[Drilling.UI/Views/CManualInspectionUiContract.cs:283–283](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L283-L283)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelBoundsUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<double> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LevelBoundsUm` · L283–283

[Drilling.UI/Views/CManualInspectionUiContract.cs:283–283](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L283-L283)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelBoundsUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<double> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LevelBoundsUm` · L283–283

[Drilling.UI/Views/CManualInspectionUiContract.cs:283–283](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L283-L283)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LevelBoundsUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<double> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LevelNames` · L284–284

[Drilling.UI/Views/CManualInspectionUiContract.cs:284–284](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L284-L284)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelNames |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LevelNames` · L284–284

[Drilling.UI/Views/CManualInspectionUiContract.cs:284–284](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L284-L284)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelNames.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LevelNames` · L284–284

[Drilling.UI/Views/CManualInspectionUiContract.cs:284–284](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L284-L284)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LevelNames.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LevelColors` · L285–285

[Drilling.UI/Views/CManualInspectionUiContract.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L285-L285)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelColors |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LevelColors` · L285–285

[Drilling.UI/Views/CManualInspectionUiContract.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L285-L285)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.LevelColors.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LevelColors` · L285–285

[Drilling.UI/Views/CManualInspectionUiContract.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L285-L285)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.LevelColors.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CommonReviewLevelBoundsUm` · L286–286

[Drilling.UI/Views/CManualInspectionUiContract.cs:286–286](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L286-L286)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelBoundsUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<double> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CommonReviewLevelBoundsUm` · L286–286

[Drilling.UI/Views/CManualInspectionUiContract.cs:286–286](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L286-L286)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelBoundsUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<double> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CommonReviewLevelBoundsUm` · L286–286

[Drilling.UI/Views/CManualInspectionUiContract.cs:286–286](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L286-L286)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelBoundsUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<double> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CommonReviewLevelColors` · L287–287

[Drilling.UI/Views/CManualInspectionUiContract.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L287-L287)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelColors |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CommonReviewLevelColors` · L287–287

[Drilling.UI/Views/CManualInspectionUiContract.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L287-L287)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelColors.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CommonReviewLevelColors` · L287–287

[Drilling.UI/Views/CManualInspectionUiContract.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L287-L287)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiSnapshot.CommonReviewLevelColors.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:10766:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ExpectedVersion` · L292–292

[Drilling.UI/Views/CManualInspectionUiContract.cs:292–292](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L292-L292)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionUiRequest.ExpectedVersion |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ExpectedVersion` · L292–292

[Drilling.UI/Views/CManualInspectionUiContract.cs:292–292](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L292-L292)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionUiRequest.ExpectedVersion.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ExpectedVersion` · L292–292

[Drilling.UI/Views/CManualInspectionUiContract.cs:292–292](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L292-L292)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.ExpectedVersion.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Keys` · L293–293

[Drilling.UI/Views/CManualInspectionUiContract.cs:293–293](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L293-L293)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiRequest.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Keys` · L293–293

[Drilling.UI/Views/CManualInspectionUiContract.cs:293–293](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L293-L293)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionUiRequest.Keys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Keys` · L293–293

[Drilling.UI/Views/CManualInspectionUiContract.cs:293–293](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L293-L293)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.Keys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CurrentCellNo` · L295–295

[Drilling.UI/Views/CManualInspectionUiContract.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L295-L295)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionUiRequest.CurrentCellNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>The opened single Cell, if any. Overview bulk uses the explicit CellNos set; null never means all Cells.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CurrentCellNo` · L295–295

[Drilling.UI/Views/CManualInspectionUiContract.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L295-L295)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionUiRequest.CurrentCellNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CurrentCellNo` · L295–295

[Drilling.UI/Views/CManualInspectionUiContract.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L295-L295)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.CurrentCellNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CellNos` · L297–297

[Drilling.UI/Views/CManualInspectionUiContract.cs:297–297](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L297-L297)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Views.CManualInspectionUiRequest.CellNos |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Explicit bulk scope: the opened Cell, or Cells containing selected points in overview. Empty never means all Cells.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellNos` · L297–297

[Drilling.UI/Views/CManualInspectionUiContract.cs:297–297](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L297-L297)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Views.CManualInspectionUiRequest.CellNos.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CellNos` · L297–297

[Drilling.UI/Views/CManualInspectionUiContract.cs:297–297](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L297-L297)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.CellNos.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FocusKey` · L298–298

[Drilling.UI/Views/CManualInspectionUiContract.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L298-L298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiRequest.FocusKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FocusKey` · L298–298

[Drilling.UI/Views/CManualInspectionUiContract.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L298-L298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiRequest.FocusKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FocusKey` · L298–298

[Drilling.UI/Views/CManualInspectionUiContract.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L298-L298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.FocusKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceKey` · L299–299

[Drilling.UI/Views/CManualInspectionUiContract.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L299-L299)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiRequest.ReferenceKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceKey` · L299–299

[Drilling.UI/Views/CManualInspectionUiContract.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L299-L299)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiRequest.ReferenceKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceKey` · L299–299

[Drilling.UI/Views/CManualInspectionUiContract.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L299-L299)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.ReferenceKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultPath` · L300–300

[Drilling.UI/Views/CManualInspectionUiContract.cs:300–300](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L300-L300)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiRequest.ResultPath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultPath` · L300–300

[Drilling.UI/Views/CManualInspectionUiContract.cs:300–300](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L300-L300)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiRequest.ResultPath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ResultPath` · L300–300

[Drilling.UI/Views/CManualInspectionUiContract.cs:300–300](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L300-L300)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.ResultPath.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementMode` · L301–301

[Drilling.UI/Views/CManualInspectionUiContract.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L301-L301)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRequest.MeasurementMode |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasurementMode` · L301–301

[Drilling.UI/Views/CManualInspectionUiContract.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L301-L301)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRequest.MeasurementMode.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasurementMode` · L301–301

[Drilling.UI/Views/CManualInspectionUiContract.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L301-L301)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.MeasurementMode.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Scenario` · L302–302

[Drilling.UI/Views/CManualInspectionUiContract.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L302-L302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRequest.Scenario |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Scenario` · L302–302

[Drilling.UI/Views/CManualInspectionUiContract.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L302-L302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRequest.Scenario.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Scenario` · L302–302

[Drilling.UI/Views/CManualInspectionUiContract.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L302-L302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.Scenario.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Fault` · L303–303

[Drilling.UI/Views/CManualInspectionUiContract.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L303-L303)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRequest.Fault |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Fault` · L303–303

[Drilling.UI/Views/CManualInspectionUiContract.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L303-L303)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRequest.Fault.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Fault` · L303–303

[Drilling.UI/Views/CManualInspectionUiContract.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L303-L303)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.Fault.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Speed` · L304–304

[Drilling.UI/Views/CManualInspectionUiContract.cs:304–304](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L304-L304)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiRequest.Speed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Speed` · L304–304

[Drilling.UI/Views/CManualInspectionUiContract.cs:304–304](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L304-L304)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionUiRequest.Speed.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Speed` · L304–304

[Drilling.UI/Views/CManualInspectionUiContract.cs:304–304](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L304-L304)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.Speed.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AllowManual` · L305–305

[Drilling.UI/Views/CManualInspectionUiContract.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L305-L305)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiRequest.AllowManual |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AllowManual` · L305–305

[Drilling.UI/Views/CManualInspectionUiContract.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L305-L305)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionUiRequest.AllowManual.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AllowManual` · L305–305

[Drilling.UI/Views/CManualInspectionUiContract.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L305-L305)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.AllowManual.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Reason` · L306–306

[Drilling.UI/Views/CManualInspectionUiContract.cs:306–306](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L306-L306)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRequest.Reason |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Reason` · L306–306

[Drilling.UI/Views/CManualInspectionUiContract.cs:306–306](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L306-L306)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRequest.Reason.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Reason` · L306–306

[Drilling.UI/Views/CManualInspectionUiContract.cs:306–306](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L306-L306)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.Reason.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ForcedXUm` · L308–308

[Drilling.UI/Views/CManualInspectionUiContract.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L308-L308)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.ForcedXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Explicit DESIGN-µm deviation; both null approve an existing value without inventing a zero.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ForcedXUm` · L308–308

[Drilling.UI/Views/CManualInspectionUiContract.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L308-L308)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.ForcedXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ForcedXUm` · L308–308

[Drilling.UI/Views/CManualInspectionUiContract.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L308-L308)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.ForcedXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ForcedYUm` · L309–309

[Drilling.UI/Views/CManualInspectionUiContract.cs:309–309](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L309-L309)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.ForcedYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ForcedYUm` · L309–309

[Drilling.UI/Views/CManualInspectionUiContract.cs:309–309](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L309-L309)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.ForcedYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ForcedYUm` · L309–309

[Drilling.UI/Views/CManualInspectionUiContract.cs:309–309](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L309-L309)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.ForcedYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetXUm` · L311–311

[Drilling.UI/Views/CManualInspectionUiContract.cs:311–311](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L311-L311)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.OffsetXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>선택 Shot에 저장할 절대 DESIGN-µm Review Offset입니다. 저장 전 Cell Draft로만 사용합니다.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetXUm` · L311–311

[Drilling.UI/Views/CManualInspectionUiContract.cs:311–311](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L311-L311)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.OffsetXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetXUm` · L311–311

[Drilling.UI/Views/CManualInspectionUiContract.cs:311–311](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L311-L311)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.OffsetXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetYUm` · L312–312

[Drilling.UI/Views/CManualInspectionUiContract.cs:312–312](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L312-L312)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.OffsetYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetYUm` · L312–312

[Drilling.UI/Views/CManualInspectionUiContract.cs:312–312](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L312-L312)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.OffsetYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetYUm` · L312–312

[Drilling.UI/Views/CManualInspectionUiContract.cs:312–312](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L312-L312)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.OffsetYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetInitScope` · L313–313

[Drilling.UI/Views/CManualInspectionUiContract.cs:313–313](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L313-L313)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitScope |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetInitScope` · L313–313

[Drilling.UI/Views/CManualInspectionUiContract.cs:313–313](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L313-L313)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitScope.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetInitScope` · L313–313

[Drilling.UI/Views/CManualInspectionUiContract.cs:313–313](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L313-L313)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitScope.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetInitCellNo` · L314–314

[Drilling.UI/Views/CManualInspectionUiContract.cs:314–314](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L314-L314)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitCellNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetInitCellNo` · L314–314

[Drilling.UI/Views/CManualInspectionUiContract.cs:314–314](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L314-L314)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitCellNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetInitCellNo` · L314–314

[Drilling.UI/Views/CManualInspectionUiContract.cs:314–314](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L314-L314)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitCellNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetInitHeadNo` · L315–315

[Drilling.UI/Views/CManualInspectionUiContract.cs:315–315](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L315-L315)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitHeadNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetInitHeadNo` · L315–315

[Drilling.UI/Views/CManualInspectionUiContract.cs:315–315](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L315-L315)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitHeadNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetInitHeadNo` · L315–315

[Drilling.UI/Views/CManualInspectionUiContract.cs:315–315](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L315-L315)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.OffsetInitHeadNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DeltaLimitUm` · L316–316

[Drilling.UI/Views/CManualInspectionUiContract.cs:316–316](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L316-L316)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.DeltaLimitUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DeltaLimitUm` · L316–316

[Drilling.UI/Views/CManualInspectionUiContract.cs:316–316](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L316-L316)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.DeltaLimitUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_DeltaLimitUm` · L316–316

[Drilling.UI/Views/CManualInspectionUiContract.cs:316–316](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L316-L316)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.DeltaLimitUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `TotalLimitUm` · L317–317

[Drilling.UI/Views/CManualInspectionUiContract.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L317-L317)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.TotalLimitUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_TotalLimitUm` · L317–317

[Drilling.UI/Views/CManualInspectionUiContract.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L317-L317)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.TotalLimitUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_TotalLimitUm` · L317–317

[Drilling.UI/Views/CManualInspectionUiContract.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L317-L317)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.TotalLimitUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScannerFieldMm` · L318–318

[Drilling.UI/Views/CManualInspectionUiContract.cs:318–318](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L318-L318)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.ScannerFieldMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScannerFieldMm` · L318–318

[Drilling.UI/Views/CManualInspectionUiContract.cs:318–318](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L318-L318)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionUiRequest.ScannerFieldMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScannerFieldMm` · L318–318

[Drilling.UI/Views/CManualInspectionUiContract.cs:318–318](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L318-L318)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.ScannerFieldMm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LevelMetric` · L319–319

[Drilling.UI/Views/CManualInspectionUiContract.cs:319–319](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L319-L319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiRequest.LevelMetric |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LevelMetric` · L319–319

[Drilling.UI/Views/CManualInspectionUiContract.cs:319–319](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L319-L319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionUiRequest.LevelMetric.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LevelMetric` · L319–319

[Drilling.UI/Views/CManualInspectionUiContract.cs:319–319](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L319-L319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.LevelMetric.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LevelBoundsUm` · L320–320

[Drilling.UI/Views/CManualInspectionUiContract.cs:320–320](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L320-L320)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<double>? Drilling.UI.Views.CManualInspectionUiRequest.LevelBoundsUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<double>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LevelBoundsUm` · L320–320

[Drilling.UI/Views/CManualInspectionUiContract.cs:320–320](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L320-L320)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<double>? Drilling.UI.Views.CManualInspectionUiRequest.LevelBoundsUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<double>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LevelBoundsUm` · L320–320

[Drilling.UI/Views/CManualInspectionUiContract.cs:320–320](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L320-L320)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.LevelBoundsUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<double>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LevelNames` · L321–321

[Drilling.UI/Views/CManualInspectionUiContract.cs:321–321](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L321-L321)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string>? Drilling.UI.Views.CManualInspectionUiRequest.LevelNames |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LevelNames` · L321–321

[Drilling.UI/Views/CManualInspectionUiContract.cs:321–321](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L321-L321)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string>? Drilling.UI.Views.CManualInspectionUiRequest.LevelNames.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LevelNames` · L321–321

[Drilling.UI/Views/CManualInspectionUiContract.cs:321–321](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionUiContract.cs#L321-L321)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionUiRequest.LevelNames.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionUiContract.cs:17845:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionUiContract.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
