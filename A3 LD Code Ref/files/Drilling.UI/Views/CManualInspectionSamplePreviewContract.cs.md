# Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 9073893f8f6ff492edcd8cba24073ec5a0053e691ddb1da8173c4349b0b46cb4 |
| 파일 분류 | code |
| 원본 크기/행 | 7,059 bytes / 148 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/2d3950836131a210dc95.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CSampleCellPreviewLabel | RecordDeclaration | 6–16 | CSampleCellPreviewLabel |
| CSampleInspectionShot | RecordDeclaration | 18–18 | CSampleInspectionShot |
| CSampleResultMotionProgress | RecordDeclaration | 19–24 | CSampleResultMotionProgress |
| CSampleReinspectionReloadException | ClassDeclaration | 25–29 | CSampleReinspectionReloadException: IOException($"재검사 결과를 저장했지만 다시 열지 못했습니다.\n{savedPath}\n\n{innerException.Message}", innerException) |
| CSampleReviewPointId | RecordStructDeclaration | 30–30 | CSampleReviewPointId |
| CSampleReviewMeasurement | RecordDeclaration | 31–35 | CSampleReviewMeasurement |
| ENSampleResultCopyAxes | EnumDeclaration | 36–36 | ENSampleResultCopyAxes |
| ENSampleOffsetMethod | EnumDeclaration | 37–37 | ENSampleOffsetMethod |
| ENSampleOffsetApplyMode | EnumDeclaration | 38–38 | ENSampleOffsetApplyMode |
| CSampleOffsetDisplayValue | RecordDeclaration | 39–39 | CSampleOffsetDisplayValue |
| CSampleOffsetApplyPreview | RecordDeclaration | 40–41 | CSampleOffsetApplyPreview |
| CSampleReviewResultFrame | RecordDeclaration | 42–65 | CSampleReviewResultFrame |
| CSampleInspectionTarget | RecordDeclaration | 67–71 | CSampleInspectionTarget |
| CSampleInspectionPreviewRequest | RecordDeclaration | 73–83 | CSampleInspectionPreviewRequest |
| CSampleInspectionPreview | RecordDeclaration | 85–96 | CSampleInspectionPreview |
| CSampleReviewViewerSnapshot | RecordDeclaration | 98–112 | CSampleReviewViewerSnapshot |
| ISampleInspectionPreviewProvider | InterfaceDeclaration | 114–148 | ISampleInspectionPreviewProvider |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Height | PropertyDeclaration | L13–13 | double Drilling.UI.Views.CSampleCellPreviewLabel.Height |
| IsSelected | PropertyDeclaration | L14–14 | bool Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected |
| get_IsSelected | GetAccessorDeclaration | L14–14 | bool Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected.get |
| set_IsSelected | InitAccessorDeclaration | L14–14 | void Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected.init |
| HasSelectedShots | PropertyDeclaration | L15–15 | bool Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots |
| get_HasSelectedShots | GetAccessorDeclaration | L15–15 | bool Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots.get |
| set_HasSelectedShots | InitAccessorDeclaration | L15–15 | void Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots.init |
| DisplayResult | PropertyDeclaration | L23–23 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CSampleResultMotionProgress.DisplayResult |
| get_DisplayResult | GetAccessorDeclaration | L23–23 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CSampleResultMotionProgress.DisplayResult.get |
| set_DisplayResult | InitAccessorDeclaration | L23–23 | void Drilling.UI.Views.CSampleResultMotionProgress.DisplayResult.init |
| SavedPath | PropertyDeclaration | L28–28 | string Drilling.UI.Views.CSampleReinspectionReloadException.SavedPath |
| get_SavedPath | GetAccessorDeclaration | L28–28 | string Drilling.UI.Views.CSampleReinspectionReloadException.SavedPath.get |
| BeamNo | PropertyDeclaration | L33–33 | int Drilling.UI.Views.CSampleReviewMeasurement.BeamNo |
| get_BeamNo | GetAccessorDeclaration | L33–33 | int Drilling.UI.Views.CSampleReviewMeasurement.BeamNo.get |
| set_BeamNo | InitAccessorDeclaration | L33–33 | void Drilling.UI.Views.CSampleReviewMeasurement.BeamNo.init |
| IsDirectlyInspected | PropertyDeclaration | L34–34 | bool Drilling.UI.Views.CSampleReviewMeasurement.IsDirectlyInspected |
| get_IsDirectlyInspected | GetAccessorDeclaration | L34–34 | bool Drilling.UI.Views.CSampleReviewMeasurement.IsDirectlyInspected.get |
| set_IsDirectlyInspected | InitAccessorDeclaration | L34–34 | void Drilling.UI.Views.CSampleReviewMeasurement.IsDirectlyInspected.init |
| X | EnumMemberDeclaration | L36–36 | Drilling.UI.Views.ENSampleResultCopyAxes.X |
| Y | EnumMemberDeclaration | L36–36 | Drilling.UI.Views.ENSampleResultCopyAxes.Y |
| XY | EnumMemberDeclaration | L36–36 | Drilling.UI.Views.ENSampleResultCopyAxes.XY |
| Direct | EnumMemberDeclaration | L37–37 | Drilling.UI.Views.ENSampleOffsetMethod.Direct |
| Rough | EnumMemberDeclaration | L37–37 | Drilling.UI.Views.ENSampleOffsetMethod.Rough |
| Fine | EnumMemberDeclaration | L37–37 | Drilling.UI.Views.ENSampleOffsetMethod.Fine |
| Replace | EnumMemberDeclaration | L38–38 | Drilling.UI.Views.ENSampleOffsetApplyMode.Replace |
| Accumulate | EnumMemberDeclaration | L38–38 | Drilling.UI.Views.ENSampleOffsetApplyMode.Accumulate |
| FilePath | PropertyDeclaration | L46–46 | string Drilling.UI.Views.CSampleReviewResultFrame.FilePath |
| get_FilePath | GetAccessorDeclaration | L46–46 | string Drilling.UI.Views.CSampleReviewResultFrame.FilePath.get |
| set_FilePath | InitAccessorDeclaration | L46–46 | void Drilling.UI.Views.CSampleReviewResultFrame.FilePath.init |
| InspectionSummary | PropertyDeclaration | L47–47 | string Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary |
| get_InspectionSummary | GetAccessorDeclaration | L47–47 | string Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary.get |
| set_InspectionSummary | InitAccessorDeclaration | L47–47 | void Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary.init |
| FileOffsetMethod | PropertyDeclaration | L48–48 | Drilling.UI.Views.ENSampleOffsetMethod? Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod |
| get_FileOffsetMethod | GetAccessorDeclaration | L48–48 | Drilling.UI.Views.ENSampleOffsetMethod? Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod.get |
| set_FileOffsetMethod | InitAccessorDeclaration | L48–48 | void Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod.init |
| RoughScope | PropertyDeclaration | L49–49 | string Drilling.UI.Views.CSampleReviewResultFrame.RoughScope |
| get_RoughScope | GetAccessorDeclaration | L49–49 | string Drilling.UI.Views.CSampleReviewResultFrame.RoughScope.get |
| set_RoughScope | InitAccessorDeclaration | L49–49 | void Drilling.UI.Views.CSampleReviewResultFrame.RoughScope.init |
| ResultStatus | PropertyDeclaration | L50–50 | string Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus |
| get_ResultStatus | GetAccessorDeclaration | L50–50 | string Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus.get |
| set_ResultStatus | InitAccessorDeclaration | L50–50 | void Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus.init |
| NativeOffsetMethod | PropertyDeclaration | L51–56 | Drilling.UI.Views.ENSampleOffsetMethod Drilling.UI.Views.CSampleReviewResultFrame.NativeOffsetMethod |
| OffsetMethodLabel | PropertyDeclaration | L57–62 | string Drilling.UI.Views.CSampleReviewResultFrame.OffsetMethodLabel |
| GetShotBeam | MethodDeclaration | L63–64 | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) |
| RoughRepresentativeShotKeys | PropertyDeclaration | L82–82 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys |
| get_RoughRepresentativeShotKeys | GetAccessorDeclaration | L82–82 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys.get |
| set_RoughRepresentativeShotKeys | InitAccessorDeclaration | L82–82 | void Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys.init |
| Targets | PropertyDeclaration | L91–91 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.Targets |
| get_Targets | GetAccessorDeclaration | L91–91 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.Targets.get |
| set_Targets | InitAccessorDeclaration | L91–91 | void Drilling.UI.Views.CSampleInspectionPreview.Targets.init |
| DisplayShots | PropertyDeclaration | L92–92 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.DisplayShots |
| get_DisplayShots | GetAccessorDeclaration | L92–92 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.DisplayShots.get |
| set_DisplayShots | InitAccessorDeclaration | L92–92 | void Drilling.UI.Views.CSampleInspectionPreview.DisplayShots.init |
| SelectableShots | PropertyDeclaration | L93–93 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.SelectableShots |
| get_SelectableShots | GetAccessorDeclaration | L93–93 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.SelectableShots.get |
| set_SelectableShots | InitAccessorDeclaration | L93–93 | void Drilling.UI.Views.CSampleInspectionPreview.SelectableShots.init |
| ValidationMessage | PropertyDeclaration | L94–94 | string? Drilling.UI.Views.CSampleInspectionPreview.ValidationMessage |
| get_ValidationMessage | GetAccessorDeclaration | L94–94 | string? Drilling.UI.Views.CSampleInspectionPreview.ValidationMessage.get |
| set_ValidationMessage | InitAccessorDeclaration | L94–94 | void Drilling.UI.Views.CSampleInspectionPreview.ValidationMessage.init |
| Empty | MethodDeclaration | L95–95 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) |
| HasShotRows | PropertyDeclaration | L108–108 | bool Drilling.UI.Views.CSampleReviewViewerSnapshot.HasShotRows |
| Empty | MethodDeclaration | L110–111 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.CSampleReviewViewerSnapshot.Empty(string) |
| ReviewViewerCamera | PropertyDeclaration | L116–116 | object Drilling.UI.Views.ISampleInspectionPreviewProvider.ReviewViewerCamera |
| get_ReviewViewerCamera | GetAccessorDeclaration | L116–116 | object Drilling.UI.Views.ISampleInspectionPreviewProvider.ReviewViewerCamera.get |
| PrepareSampleInspectionPreviewAsync | MethodDeclaration | L117–117 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) |
| BuildSampleInspectionPreview | MethodDeclaration | L118–118 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) |
| BuildSampleReviewViewer | MethodDeclaration | L119–121 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleReviewViewer(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| RefreshSampleReviewViewerCamera | MethodDeclaration | L122–122 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.RefreshSampleReviewViewerCamera(double, double) |
| IsSampleReviewActive | PropertyDeclaration | L123–123 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.IsSampleReviewActive |
| get_IsSampleReviewActive | GetAccessorDeclaration | L123–123 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.IsSampleReviewActive.get |
| CanStopSampleReview | PropertyDeclaration | L124–124 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.CanStopSampleReview |
| get_CanStopSampleReview | GetAccessorDeclaration | L124–124 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.CanStopSampleReview.get |
| SampleResultMotion | PropertyDeclaration | L125–125 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultMotion |
| get_SampleResultMotion | GetAccessorDeclaration | L125–125 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultMotion.get |
| SampleReviewResults | PropertyDeclaration | L126–126 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResults |
| get_SampleReviewResults | GetAccessorDeclaration | L126–126 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResults.get |
| SampleReviewResultsChanged | EventFieldDeclaration | L127–127 | System.EventHandler? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResultsChanged |
| SampleResultDirectory | PropertyDeclaration | L128–128 | string Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultDirectory |
| get_SampleResultDirectory | GetAccessorDeclaration | L128–128 | string Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultDirectory.get |
| StartSampleReviewAsync | MethodDeclaration | L129–129 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.StartSampleReviewAsync(Drilling.UI.Views.CSampleInspectionPreviewRequest, string, string) |
| StopSampleReview | MethodDeclaration | L130–130 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.StopSampleReview() |
| OpenSampleResultAsync | MethodDeclaration | L131–131 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.OpenSampleResultAsync(string?, string, string) |
| CalculateSampleOffsetPreviewAsync | MethodDeclaration | L132–133 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> Drilling.UI.Views.ISampleInspectionPreviewProvider.CalculateSampleOffsetPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.ENSampleOffsetMethod, System.Threading.CancellationToken) |
| BuildSampleOffsetApplyPreviewAsync | MethodDeclaration | L134–135 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>, Drilling.UI.Views.ENSampleOffsetApplyMode) |
| SaveSampleOffsetApplyPreviewAsync | MethodDeclaration | L136–136 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.SaveSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleOffsetApplyPreview) |
| RunSampleOffsetHistoryActionAsync | MethodDeclaration | L137–137 | System.Threading.Tasks.Task<bool> Drilling.UI.Views.ISampleInspectionPreviewProvider.RunSampleOffsetHistoryActionAsync(bool) |
| EditSampleResultAsync | MethodDeclaration | L138–139 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.EditSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, double, double) |
| SetSampleResultJudgeAsync | MethodDeclaration | L140–141 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.SetSampleResultJudgeAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, string) |
| CopySampleResultAsync | MethodDeclaration | L142–143 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.CopySampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.ENSampleResultCopyAxes) |
| MoveSampleResultShotAsync | MethodDeclaration | L144–144 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.MoveSampleResultShotAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| FindSampleResultMarkAsync | MethodDeclaration | L145–145 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.ISampleInspectionPreviewProvider.FindSampleResultMarkAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| ReinspectSampleResultAsync | MethodDeclaration | L146–147 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.ISampleInspectionPreviewProvider.ReinspectSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Height` · L13–13

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CSampleCellPreviewLabel.Height |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:81:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSelected` · L14–14

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:81:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSelected` · L14–14

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:81:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsSelected` · L14–14

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:81:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasSelectedShots` · L15–15

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:81:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HasSelectedShots` · L15–15

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:81:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_HasSelectedShots` · L15–15

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:81:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayResult` · L23–23

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CSampleResultMotionProgress.DisplayResult |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:454:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayResult` · L23–23

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CSampleResultMotionProgress.DisplayResult.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:454:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_DisplayResult` · L23–23

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleResultMotionProgress.DisplayResult.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:454:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.CSampleReviewResultFrame? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SavedPath` · L28–28

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReinspectionReloadException.SavedPath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:727:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SavedPath` · L28–28

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReinspectionReloadException.SavedPath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:727:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BeamNo` · L33–33

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CSampleReviewMeasurement.BeamNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1080:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BeamNo` · L33–33

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CSampleReviewMeasurement.BeamNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1080:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BeamNo` · L33–33

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewMeasurement.BeamNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1080:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsDirectlyInspected` · L34–34

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleReviewMeasurement.IsDirectlyInspected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1080:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsDirectlyInspected` · L34–34

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleReviewMeasurement.IsDirectlyInspected.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1080:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsDirectlyInspected` · L34–34

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewMeasurement.IsDirectlyInspected.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1080:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `X` · L36–36

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleResultCopyAxes.X |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleResultCopyAxes |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1271:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Y` · L36–36

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleResultCopyAxes.Y |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleResultCopyAxes |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1271:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `XY` · L36–36

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleResultCopyAxes.XY |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleResultCopyAxes |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1271:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Direct` · L37–37

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod.Direct |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1320:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Rough` · L37–37

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod.Rough |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1320:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Fine` · L37–37

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod.Fine |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1320:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Replace` · L38–38

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetApplyMode.Replace |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetApplyMode |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1378:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Accumulate` · L38–38

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetApplyMode.Accumulate |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetApplyMode |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1378:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FilePath` · L46–46

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.FilePath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FilePath` · L46–46

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.FilePath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FilePath` · L46–46

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewResultFrame.FilePath.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InspectionSummary` · L47–47

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InspectionSummary` · L47–47

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InspectionSummary` · L47–47

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FileOffsetMethod` · L48–48

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod? Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FileOffsetMethod` · L48–48

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod? Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FileOffsetMethod` · L48–48

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.ENSampleOffsetMethod? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RoughScope` · L49–49

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.RoughScope |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RoughScope` · L49–49

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.RoughScope.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RoughScope` · L49–49

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewResultFrame.RoughScope.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultStatus` · L50–50

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultStatus` · L50–50

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ResultStatus` · L50–50

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `NativeOffsetMethod` · L51–56

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:51–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L51-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod Drilling.UI.Views.CSampleReviewResultFrame.NativeOffsetMethod |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 51 | switch-expression | 값별 결과식을 선택합니다: Mode switch { "ROUGH" => ENSampleOffsetMethod.Rough, "FINE" => ENSampleOffsetMethod.Fine, _ => ENSampleOffsetMethod.Direct } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NativeOffsetMethod"]
 N0["L51 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetMethodLabel` · L57–62

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:57–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L57-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.OffsetMethodLabel |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 57 | switch-expression | 값별 결과식을 선택합니다: NativeOffsetMethod switch { ENSampleOffsetMethod.Rough => "ROUGH", ENSampleOffsetMethod.Fine => "FINE", _ => "1:1" } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OffsetMethodLabel"]
 N0["L57 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetShotBeam` · L63–64

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63–64](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L63-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1731:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CSampleReviewPointId | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L102-L102) | loaded.GetShotBeam | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L125-L125) | loaded.GetShotBeam | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L152-L152) | loaded.GetShotBeam | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L237-L237) | loaded.GetShotBeam | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:239–239](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L239-L239) | frame.GetShotBeam | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L52-L52) | frame.GetShotBeam | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1545–1545](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1545-L1545) | frame!.GetShotBeam | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1551–1551](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1551-L1551) | frame.GetShotBeam | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 64 | Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Shots.GetValueOrDefault(point) |
| 64 | conditional-expression | 조건에 따라 결과식을 선택합니다: Shots.GetValueOrDefault(point) is { BeamNo: > 0 } measurement ? measurement.BeamNo : BeamNo |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RoughRepresentativeShotKeys` · L82–82

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyCollection<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2933:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RoughRepresentativeShotKeys` · L82–82

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyCollection<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2933:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RoughRepresentativeShotKeys` · L82–82

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2933:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyCollection<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Targets` · L91–91

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.Targets |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Targets` · L91–91

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.Targets.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Targets` · L91–91

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleInspectionPreview.Targets.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayShots` · L92–92

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.DisplayShots |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayShots` · L92–92

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.DisplayShots.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_DisplayShots` · L92–92

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleInspectionPreview.DisplayShots.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SelectableShots` · L93–93

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.SelectableShots |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SelectableShots` · L93–93

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.SelectableShots.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SelectableShots` · L93–93

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleInspectionPreview.SelectableShots.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ValidationMessage` · L94–94

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CSampleInspectionPreview.ValidationMessage |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ValidationMessage` · L94–94

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CSampleInspectionPreview.ValidationMessage.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ValidationMessage` · L94–94

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleInspectionPreview.ValidationMessage.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Empty` · L95–95

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3304:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| summary | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L89-L89) | CSampleInspectionPreview.Empty | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:402–402](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L402-L402) | CSampleInspectionPreview.Empty | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L90-L90) | CSampleInspectionPreview.Empty | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L308-L308) | CSampleInspectionPreview.Empty | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:994–994](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L994-L994) | CSampleInspectionPreview.Empty | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1029–1029](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1029-L1029) | CSampleInspectionPreview.Empty | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 95 | new | resolved | Drilling.UI.Views.CSampleInspectionPreview.CSampleInspectionPreview(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:85 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], summary) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasShotRows` · L108–108

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleReviewViewerSnapshot.HasShotRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3899:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Empty` · L110–111

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:110–111](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L110-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.CSampleReviewViewerSnapshot.Empty(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewViewerSnapshot |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3899:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| summary | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L115-L115) | CSampleReviewViewerSnapshot.Empty | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 111 | new | resolved | Drilling.UI.Views.CSampleReviewViewerSnapshot.CSampleReviewViewerSnapshot(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string, int, string, object, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:98 |
| 111 | Array.Empty<object> | resolved | object[] System.Array.Empty<object>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], summary, 0, "SHOT VIEW", Array.Empty<object>(), 0) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.Empty<object>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReviewViewerCamera` · L116–116

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Views.ISampleInspectionPreviewProvider.ReviewViewerCamera |
| 접근/수식자 | Public /  |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReviewViewerCamera` · L116–116

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Views.ISampleInspectionPreviewProvider.ReviewViewerCamera.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrepareSampleInspectionPreviewAsync` · L117–117

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L204-L204) | provider.PrepareSampleInspectionPreviewAsync | True |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1221–1221](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1221-L1221) | provider.PrepareSampleInspectionPreviewAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleInspectionPreview` · L118–118

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1025–1025](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1025-L1025) | provider.BuildSampleInspectionPreview | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleReviewViewer` · L119–121

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:119–121](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L119-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleReviewViewer(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewViewerSnapshot |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| selectedCellNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L79-L79) | _provider.BuildSampleReviewViewer | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshSampleReviewViewerCamera` · L122–122

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L122-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.RefreshSampleReviewViewerCamera(double, double) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| viewportWidth | double | None | False /  |
| viewportHeight | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSampleReviewActive` · L123–123

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L123-L123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.IsSampleReviewActive |
| 접근/수식자 | Public /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSampleReviewActive` · L123–123

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L123-L123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.IsSampleReviewActive.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanStopSampleReview` · L124–124

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L124-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.CanStopSampleReview |
| 접근/수식자 | Public /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanStopSampleReview` · L124–124

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L124-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.CanStopSampleReview.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleResultMotion` · L125–125

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultMotion |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.CSampleResultMotionProgress? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleResultMotion` · L125–125

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultMotion.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CSampleResultMotionProgress? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleReviewResults` · L126–126

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L126-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResults |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleReviewResults` · L126–126

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L126-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResults.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `SampleReviewResultsChanged` · L127–127

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResultsChanged |
| 접근/수식자 | Public / event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleResultDirectory` · L128–128

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L128-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultDirectory |
| 접근/수식자 | Public /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleResultDirectory` · L128–128

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L128-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultDirectory.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StartSampleReviewAsync` · L129–129

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L129-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.StartSampleReviewAsync(Drilling.UI.Views.CSampleInspectionPreviewRequest, string, string) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| recipeId | string | None | False /  |
| runId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1103–1103](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1103-L1103) | provider.StartSampleReviewAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopSampleReview` · L130–130

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L130-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.StopSampleReview() |
| 접근/수식자 | Public /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1126–1126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1126-L1126) | provider.StopSampleReview | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenSampleResultAsync` · L131–131

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L131-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.OpenSampleResultAsync(string?, string, string) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string? | None | False /  |
| recipeId | string | None | False /  |
| runId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1151–1151](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1151-L1151) | provider.OpenSampleResultAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CalculateSampleOffsetPreviewAsync` · L132–133

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:132–133](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L132-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> Drilling.UI.Views.ISampleInspectionPreviewProvider.CalculateSampleOffsetPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.ENSampleOffsetMethod, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| method | Drilling.UI.Views.ENSampleOffsetMethod | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L68-L68) | provider.CalculateSampleOffsetPreviewAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleOffsetApplyPreviewAsync` · L134–135

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:134–135](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L134-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>, Drilling.UI.Views.ENSampleOffsetApplyMode) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| calculated | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> | None | False /  |
| mode | Drilling.UI.Views.ENSampleOffsetApplyMode | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L147-L147) | provider.BuildSampleOffsetApplyPreviewAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveSampleOffsetApplyPreviewAsync` · L136–136

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L136-L136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.SaveSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleOffsetApplyPreview) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| preview | Drilling.UI.Views.CSampleOffsetApplyPreview | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L184-L184) | provider.SaveSampleOffsetApplyPreviewAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleOffsetHistoryActionAsync` · L137–137

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L137-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool> Drilling.UI.Views.ISampleInspectionPreviewProvider.RunSampleOffsetHistoryActionAsync(bool) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<bool> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| initialize | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L218-L218) | provider.RunSampleOffsetHistoryActionAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EditSampleResultAsync` · L138–139

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:138–139](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L138-L139)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.EditSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, double, double) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |
| xMm | double | None | False /  |
| yMm | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L194-L194) | provider.EditSampleResultAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetSampleResultJudgeAsync` · L140–141

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:140–141](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L140-L141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.SetSampleResultJudgeAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, string) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |
| judge | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L172-L172) | provider.SetSampleResultJudgeAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CopySampleResultAsync` · L142–143

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:142–143](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L142-L143)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.CopySampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.ENSampleResultCopyAxes) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| reference | Drilling.UI.Views.CSampleReviewPointId | None | False /  |
| targets | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |
| axes | Drilling.UI.Views.ENSampleResultCopyAxes | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L158-L158) | provider.CopySampleResultAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveSampleResultShotAsync` · L144–144

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L144-L144)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.MoveSampleResultShotAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| point | Drilling.UI.Views.CSampleReviewPointId | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L111-L111) | provider.MoveSampleResultShotAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindSampleResultMarkAsync` · L145–145

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L145-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.ISampleInspectionPreviewProvider.FindSampleResultMarkAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| point | Drilling.UI.Views.CSampleReviewPointId | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L60-L60) | provider.FindSampleResultMarkAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReinspectSampleResultAsync` · L146–147

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:146–147](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L146-L147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.ISampleInspectionPreviewProvider.ReinspectSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:4399:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L115-L115) | provider.ReinspectSampleResultAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
