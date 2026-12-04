# Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 7ef646605449286dd93766c04e67bd9b6fdc799736d1cc57fac602fa8a91094f |
| 파일 분류 | code |
| 원본 크기/행 | 6,231 bytes / 130 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/2d3950836131a210dc95.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CSampleCellPreviewLabel | RecordDeclaration | 5–15 | CSampleCellPreviewLabel |
| CSampleInspectionShot | RecordDeclaration | 17–17 | CSampleInspectionShot |
| CSampleResultMotionProgress | RecordDeclaration | 18–20 | CSampleResultMotionProgress |
| CSampleReviewPointId | RecordStructDeclaration | 21–21 | CSampleReviewPointId |
| CSampleReviewMeasurement | RecordDeclaration | 22–25 | CSampleReviewMeasurement |
| ENSampleResultCopyAxes | EnumDeclaration | 26–26 | ENSampleResultCopyAxes |
| ENSampleOffsetMethod | EnumDeclaration | 27–27 | ENSampleOffsetMethod |
| ENSampleOffsetApplyMode | EnumDeclaration | 28–28 | ENSampleOffsetApplyMode |
| CSampleOffsetDisplayValue | RecordDeclaration | 29–29 | CSampleOffsetDisplayValue |
| CSampleOffsetApplyPreview | RecordDeclaration | 30–31 | CSampleOffsetApplyPreview |
| CSampleReviewResultFrame | RecordDeclaration | 32–49 | CSampleReviewResultFrame |
| CSampleInspectionTarget | RecordDeclaration | 51–55 | CSampleInspectionTarget |
| CSampleInspectionPreviewRequest | RecordDeclaration | 57–67 | CSampleInspectionPreviewRequest |
| CSampleInspectionPreview | RecordDeclaration | 69–79 | CSampleInspectionPreview |
| CSampleReviewViewerSnapshot | RecordDeclaration | 81–95 | CSampleReviewViewerSnapshot |
| ISampleInspectionPreviewProvider | InterfaceDeclaration | 97–130 | ISampleInspectionPreviewProvider |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Height | PropertyDeclaration | L12–12 | double Drilling.UI.Views.CSampleCellPreviewLabel.Height |
| IsSelected | PropertyDeclaration | L13–13 | bool Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected |
| get_IsSelected | GetAccessorDeclaration | L13–13 | bool Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected.get |
| set_IsSelected | InitAccessorDeclaration | L13–13 | void Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected.init |
| HasSelectedShots | PropertyDeclaration | L14–14 | bool Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots |
| get_HasSelectedShots | GetAccessorDeclaration | L14–14 | bool Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots.get |
| set_HasSelectedShots | InitAccessorDeclaration | L14–14 | void Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots.init |
| BeamNo | PropertyDeclaration | L24–24 | int Drilling.UI.Views.CSampleReviewMeasurement.BeamNo |
| get_BeamNo | GetAccessorDeclaration | L24–24 | int Drilling.UI.Views.CSampleReviewMeasurement.BeamNo.get |
| set_BeamNo | InitAccessorDeclaration | L24–24 | void Drilling.UI.Views.CSampleReviewMeasurement.BeamNo.init |
| X | EnumMemberDeclaration | L26–26 | Drilling.UI.Views.ENSampleResultCopyAxes.X |
| Y | EnumMemberDeclaration | L26–26 | Drilling.UI.Views.ENSampleResultCopyAxes.Y |
| XY | EnumMemberDeclaration | L26–26 | Drilling.UI.Views.ENSampleResultCopyAxes.XY |
| Direct | EnumMemberDeclaration | L27–27 | Drilling.UI.Views.ENSampleOffsetMethod.Direct |
| Rough | EnumMemberDeclaration | L27–27 | Drilling.UI.Views.ENSampleOffsetMethod.Rough |
| Fine | EnumMemberDeclaration | L27–27 | Drilling.UI.Views.ENSampleOffsetMethod.Fine |
| Replace | EnumMemberDeclaration | L28–28 | Drilling.UI.Views.ENSampleOffsetApplyMode.Replace |
| Accumulate | EnumMemberDeclaration | L28–28 | Drilling.UI.Views.ENSampleOffsetApplyMode.Accumulate |
| FilePath | PropertyDeclaration | L36–36 | string Drilling.UI.Views.CSampleReviewResultFrame.FilePath |
| get_FilePath | GetAccessorDeclaration | L36–36 | string Drilling.UI.Views.CSampleReviewResultFrame.FilePath.get |
| set_FilePath | InitAccessorDeclaration | L36–36 | void Drilling.UI.Views.CSampleReviewResultFrame.FilePath.init |
| InspectionSummary | PropertyDeclaration | L37–37 | string Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary |
| get_InspectionSummary | GetAccessorDeclaration | L37–37 | string Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary.get |
| set_InspectionSummary | InitAccessorDeclaration | L37–37 | void Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary.init |
| FileOffsetMethod | PropertyDeclaration | L38–38 | Drilling.UI.Views.ENSampleOffsetMethod? Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod |
| get_FileOffsetMethod | GetAccessorDeclaration | L38–38 | Drilling.UI.Views.ENSampleOffsetMethod? Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod.get |
| set_FileOffsetMethod | InitAccessorDeclaration | L38–38 | void Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod.init |
| RoughScope | PropertyDeclaration | L39–39 | string Drilling.UI.Views.CSampleReviewResultFrame.RoughScope |
| get_RoughScope | GetAccessorDeclaration | L39–39 | string Drilling.UI.Views.CSampleReviewResultFrame.RoughScope.get |
| set_RoughScope | InitAccessorDeclaration | L39–39 | void Drilling.UI.Views.CSampleReviewResultFrame.RoughScope.init |
| ResultStatus | PropertyDeclaration | L40–40 | string Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus |
| get_ResultStatus | GetAccessorDeclaration | L40–40 | string Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus.get |
| set_ResultStatus | InitAccessorDeclaration | L40–40 | void Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus.init |
| NativeOffsetMethod | PropertyDeclaration | L41–46 | Drilling.UI.Views.ENSampleOffsetMethod Drilling.UI.Views.CSampleReviewResultFrame.NativeOffsetMethod |
| GetShotBeam | MethodDeclaration | L47–48 | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) |
| RoughRepresentativeShotKeys | PropertyDeclaration | L66–66 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys |
| get_RoughRepresentativeShotKeys | GetAccessorDeclaration | L66–66 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys.get |
| set_RoughRepresentativeShotKeys | InitAccessorDeclaration | L66–66 | void Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys.init |
| Targets | PropertyDeclaration | L75–75 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.Targets |
| get_Targets | GetAccessorDeclaration | L75–75 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.Targets.get |
| set_Targets | InitAccessorDeclaration | L75–75 | void Drilling.UI.Views.CSampleInspectionPreview.Targets.init |
| DisplayShots | PropertyDeclaration | L76–76 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.DisplayShots |
| get_DisplayShots | GetAccessorDeclaration | L76–76 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.DisplayShots.get |
| set_DisplayShots | InitAccessorDeclaration | L76–76 | void Drilling.UI.Views.CSampleInspectionPreview.DisplayShots.init |
| SelectableShots | PropertyDeclaration | L77–77 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.SelectableShots |
| get_SelectableShots | GetAccessorDeclaration | L77–77 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.SelectableShots.get |
| set_SelectableShots | InitAccessorDeclaration | L77–77 | void Drilling.UI.Views.CSampleInspectionPreview.SelectableShots.init |
| Empty | MethodDeclaration | L78–78 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) |
| HasShotRows | PropertyDeclaration | L91–91 | bool Drilling.UI.Views.CSampleReviewViewerSnapshot.HasShotRows |
| Empty | MethodDeclaration | L93–94 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.CSampleReviewViewerSnapshot.Empty(string) |
| ReviewViewerCamera | PropertyDeclaration | L99–99 | object Drilling.UI.Views.ISampleInspectionPreviewProvider.ReviewViewerCamera |
| get_ReviewViewerCamera | GetAccessorDeclaration | L99–99 | object Drilling.UI.Views.ISampleInspectionPreviewProvider.ReviewViewerCamera.get |
| PrepareSampleInspectionPreviewAsync | MethodDeclaration | L100–100 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) |
| BuildSampleInspectionPreview | MethodDeclaration | L101–101 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) |
| BuildSampleReviewViewer | MethodDeclaration | L102–104 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleReviewViewer(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| RefreshSampleReviewViewerCamera | MethodDeclaration | L105–105 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.RefreshSampleReviewViewerCamera(double, double) |
| IsSampleReviewActive | PropertyDeclaration | L106–106 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.IsSampleReviewActive |
| get_IsSampleReviewActive | GetAccessorDeclaration | L106–106 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.IsSampleReviewActive.get |
| CanStopSampleReview | PropertyDeclaration | L107–107 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.CanStopSampleReview |
| get_CanStopSampleReview | GetAccessorDeclaration | L107–107 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.CanStopSampleReview.get |
| SampleResultMotion | PropertyDeclaration | L108–108 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultMotion |
| get_SampleResultMotion | GetAccessorDeclaration | L108–108 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultMotion.get |
| SampleReviewResults | PropertyDeclaration | L109–109 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResults |
| get_SampleReviewResults | GetAccessorDeclaration | L109–109 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResults.get |
| SampleReviewResultsChanged | EventFieldDeclaration | L110–110 | System.EventHandler? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResultsChanged |
| SampleResultDirectory | PropertyDeclaration | L111–111 | string Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultDirectory |
| get_SampleResultDirectory | GetAccessorDeclaration | L111–111 | string Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultDirectory.get |
| StartSampleReviewAsync | MethodDeclaration | L112–112 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.StartSampleReviewAsync(Drilling.UI.Views.CSampleInspectionPreviewRequest, string, string) |
| StopSampleReview | MethodDeclaration | L113–113 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.StopSampleReview() |
| OpenSampleResultAsync | MethodDeclaration | L114–114 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.OpenSampleResultAsync(string?, string, string) |
| CalculateSampleOffsetPreviewAsync | MethodDeclaration | L115–116 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> Drilling.UI.Views.ISampleInspectionPreviewProvider.CalculateSampleOffsetPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.ENSampleOffsetMethod, System.Threading.CancellationToken) |
| BuildSampleOffsetApplyPreviewAsync | MethodDeclaration | L117–118 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>, Drilling.UI.Views.ENSampleOffsetApplyMode) |
| SaveSampleOffsetApplyPreviewAsync | MethodDeclaration | L119–119 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.SaveSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleOffsetApplyPreview) |
| RunSampleOffsetHistoryActionAsync | MethodDeclaration | L120–120 | System.Threading.Tasks.Task<bool> Drilling.UI.Views.ISampleInspectionPreviewProvider.RunSampleOffsetHistoryActionAsync(bool) |
| EditSampleResultAsync | MethodDeclaration | L121–122 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.EditSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, double, double) |
| SetSampleResultJudgeAsync | MethodDeclaration | L123–124 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.SetSampleResultJudgeAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, string) |
| CopySampleResultAsync | MethodDeclaration | L125–126 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.CopySampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.ENSampleResultCopyAxes) |
| MoveSampleResultShotAsync | MethodDeclaration | L127–127 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.MoveSampleResultShotAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| ReinspectSampleResultAsync | MethodDeclaration | L128–129 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.ISampleInspectionPreviewProvider.ReinspectSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Height` · L12–12

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CSampleCellPreviewLabel.Height |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSelected` · L13–13

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSelected` · L13–13

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsSelected` · L13–13

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleCellPreviewLabel.IsSelected.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasSelectedShots` · L14–14

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HasSelectedShots` · L14–14

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_HasSelectedShots` · L14–14

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleCellPreviewLabel.HasSelectedShots.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BeamNo` · L24–24

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CSampleReviewMeasurement.BeamNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:726:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BeamNo` · L24–24

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CSampleReviewMeasurement.BeamNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:726:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BeamNo` · L24–24

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewMeasurement.BeamNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:726:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `X` · L26–26

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleResultCopyAxes.X |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleResultCopyAxes |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:857:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Y` · L26–26

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleResultCopyAxes.Y |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleResultCopyAxes |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:857:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `XY` · L26–26

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleResultCopyAxes.XY |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleResultCopyAxes |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:857:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Direct` · L27–27

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod.Direct |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:906:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Rough` · L27–27

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod.Rough |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:906:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Fine` · L27–27

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod.Fine |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:906:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Replace` · L28–28

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetApplyMode.Replace |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetApplyMode |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:964:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Accumulate` · L28–28

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetApplyMode.Accumulate |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetApplyMode |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:964:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FilePath` · L36–36

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.FilePath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FilePath` · L36–36

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.FilePath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FilePath` · L36–36

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewResultFrame.FilePath.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InspectionSummary` · L37–37

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InspectionSummary` · L37–37

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InspectionSummary` · L37–37

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewResultFrame.InspectionSummary.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FileOffsetMethod` · L38–38

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod? Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FileOffsetMethod` · L38–38

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod? Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FileOffsetMethod` · L38–38

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewResultFrame.FileOffsetMethod.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.ENSampleOffsetMethod? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RoughScope` · L39–39

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.RoughScope |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RoughScope` · L39–39

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.RoughScope.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RoughScope` · L39–39

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewResultFrame.RoughScope.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultStatus` · L40–40

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultStatus` · L40–40

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ResultStatus` · L40–40

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleReviewResultFrame.ResultStatus.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `NativeOffsetMethod` · L41–46

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:41–46](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L41-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod Drilling.UI.Views.CSampleReviewResultFrame.NativeOffsetMethod |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 41 | switch-expression | 값별 결과식을 선택합니다: Mode switch { "ROUGH" => ENSampleOffsetMethod.Rough, "FINE" => ENSampleOffsetMethod.Fine, _ => ENSampleOffsetMethod.Direct } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NativeOffsetMethod"]
 N0["L41 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetShotBeam` · L47–48

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47–48](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L47-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:1317:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CSampleReviewPointId | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L101-L101) | loaded.GetShotBeam | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L123-L123) | loaded.GetShotBeam | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L149-L149) | loaded.GetShotBeam | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L216-L216) | loaded.GetShotBeam | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L218-L218) | frame.GetShotBeam | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1375–1375](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1375-L1375) | frame!.GetShotBeam | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1381–1381](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1381-L1381) | frame.GetShotBeam | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 48 | Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Shots.GetValueOrDefault(point) |
| 48 | conditional-expression | 조건에 따라 결과식을 선택합니다: Shots.GetValueOrDefault(point) is { BeamNo: > 0 } measurement ? measurement.BeamNo : BeamNo |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RoughRepresentativeShotKeys` · L66–66

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyCollection<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2322:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RoughRepresentativeShotKeys` · L66–66

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyCollection<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2322:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RoughRepresentativeShotKeys` · L66–66

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleInspectionPreviewRequest.RoughRepresentativeShotKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2322:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyCollection<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Targets` · L75–75

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.Targets |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Targets` · L75–75

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.Targets.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Targets` · L75–75

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleInspectionPreview.Targets.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2693:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayShots` · L76–76

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.DisplayShots |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayShots` · L76–76

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.DisplayShots.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_DisplayShots` · L76–76

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleInspectionPreview.DisplayShots.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2693:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SelectableShots` · L77–77

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.SelectableShots |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SelectableShots` · L77–77

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> Drilling.UI.Views.CSampleInspectionPreview.SelectableShots.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SelectableShots` · L77–77

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CSampleInspectionPreview.SelectableShots.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2693:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Empty` · L78–78

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:2693:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| summary | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L58-L58) | CSampleInspectionPreview.Empty | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L88-L88) | CSampleInspectionPreview.Empty | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L260-L260) | CSampleInspectionPreview.Empty | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:905–905](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L905-L905) | CSampleInspectionPreview.Empty | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:940–940](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L940-L940) | CSampleInspectionPreview.Empty | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 78 | new | resolved | Drilling.UI.Views.CSampleInspectionPreview.CSampleInspectionPreview(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:69 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], summary) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasShotRows` · L91–91

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CSampleReviewViewerSnapshot.HasShotRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3235:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Empty` · L93–94

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:93–94](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L93-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.CSampleReviewViewerSnapshot.Empty(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewViewerSnapshot |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3235:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| summary | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L84-L84) | CSampleReviewViewerSnapshot.Empty | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 94 | new | resolved | Drilling.UI.Views.CSampleReviewViewerSnapshot.CSampleReviewViewerSnapshot(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string, int, string, object, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:81 |
| 94 | Array.Empty<object> | resolved | object[] System.Array.Empty<object>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], summary, 0, "SHOT VIEW", Array.Empty<object>(), 0) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.Empty<object>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReviewViewerCamera` · L99–99

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Views.ISampleInspectionPreviewProvider.ReviewViewerCamera |
| 접근/수식자 | Public /  |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReviewViewerCamera` · L99–99

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Views.ISampleInspectionPreviewProvider.ReviewViewerCamera.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrepareSampleInspectionPreviewAsync` · L100–100

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L183-L183) | provider.PrepareSampleInspectionPreviewAsync | True |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1082–1082](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1082-L1082) | provider.PrepareSampleInspectionPreviewAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleInspectionPreview` · L101–101

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:936–936](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L936-L936) | provider.BuildSampleInspectionPreview | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleReviewViewer` · L102–104

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:102–104](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L102-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleReviewViewer(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewViewerSnapshot |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| selectedCellNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L79-L79) | _provider.BuildSampleReviewViewer | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshSampleReviewViewerCamera` · L105–105

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.RefreshSampleReviewViewerCamera(double, double) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| viewportWidth | double | None | False /  |
| viewportHeight | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSampleReviewActive` · L106–106

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.IsSampleReviewActive |
| 접근/수식자 | Public /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSampleReviewActive` · L106–106

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.IsSampleReviewActive.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanStopSampleReview` · L107–107

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.CanStopSampleReview |
| 접근/수식자 | Public /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CanStopSampleReview` · L107–107

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.ISampleInspectionPreviewProvider.CanStopSampleReview.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleResultMotion` · L108–108

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultMotion |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.CSampleResultMotionProgress? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleResultMotion` · L108–108

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultMotion.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CSampleResultMotionProgress? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleReviewResults` · L109–109

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResults |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleReviewResults` · L109–109

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResults.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `SampleReviewResultsChanged` · L110–110

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleReviewResultsChanged |
| 접근/수식자 | Public / event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleResultDirectory` · L111–111

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultDirectory |
| 접근/수식자 | Public /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleResultDirectory` · L111–111

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.ISampleInspectionPreviewProvider.SampleResultDirectory.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StartSampleReviewAsync` · L112–112

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.StartSampleReviewAsync(Drilling.UI.Views.CSampleInspectionPreviewRequest, string, string) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| recipeId | string | None | False /  |
| runId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:987–987](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L987-L987) | provider.StartSampleReviewAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopSampleReview` · L113–113

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.StopSampleReview() |
| 접근/수식자 | Public /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1004–1004](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1004-L1004) | provider.StopSampleReview | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenSampleResultAsync` · L114–114

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.OpenSampleResultAsync(string?, string, string) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string? | None | False /  |
| recipeId | string | None | False /  |
| runId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1028–1028](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1028-L1028) | provider.OpenSampleResultAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CalculateSampleOffsetPreviewAsync` · L115–116

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:115–116](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L115-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> Drilling.UI.Views.ISampleInspectionPreviewProvider.CalculateSampleOffsetPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.ENSampleOffsetMethod, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| method | Drilling.UI.Views.ENSampleOffsetMethod | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L67-L67) | provider.CalculateSampleOffsetPreviewAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleOffsetApplyPreviewAsync` · L117–118

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:117–118](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L117-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>, Drilling.UI.Views.ENSampleOffsetApplyMode) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| calculated | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> | None | False /  |
| mode | Drilling.UI.Views.ENSampleOffsetApplyMode | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L129-L129) | provider.BuildSampleOffsetApplyPreviewAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveSampleOffsetApplyPreviewAsync` · L119–119

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.SaveSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleOffsetApplyPreview) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| preview | Drilling.UI.Views.CSampleOffsetApplyPreview | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L164-L164) | provider.SaveSampleOffsetApplyPreviewAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleOffsetHistoryActionAsync` · L120–120

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool> Drilling.UI.Views.ISampleInspectionPreviewProvider.RunSampleOffsetHistoryActionAsync(bool) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<bool> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| initialize | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L191-L191) | provider.RunSampleOffsetHistoryActionAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EditSampleResultAsync` · L121–122

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:121–122](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L121-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.EditSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, double, double) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L118-L118) | provider.EditSampleResultAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetSampleResultJudgeAsync` · L123–124

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:123–124](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L123-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.SetSampleResultJudgeAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, string) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |
| judge | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L96-L96) | provider.SetSampleResultJudgeAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CopySampleResultAsync` · L125–126

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:125–126](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L125-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.CopySampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.ENSampleResultCopyAxes) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L82-L82) | provider.CopySampleResultAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveSampleResultShotAsync` · L127–127

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.MoveSampleResultShotAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| point | Drilling.UI.Views.CSampleReviewPointId | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L37-L37) | provider.MoveSampleResultShotAsync | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReinspectSampleResultAsync` · L128–129

[Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:128–129](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs#L128-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.ISampleInspectionPreviewProvider.ReinspectSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:3735:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L41-L41) | provider.ReinspectSampleResultAsync | True |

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
