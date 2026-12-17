# Drilling.UI/Menu/Menus/CManualInspectionController.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | a3ca8a4a3a3916f6fe670292c8d6c26aa48b2fbbe7951d34cfc6e103886d6a64 |
| 파일 분류 | code |
| 원본 크기/행 | 144,900 bytes / 2,022 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/b0c38bd64e12f3f62aad.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionController | ClassDeclaration | 22–2022 | CManualInspectionController: IManualInspectionController |
| RefreshScope | ClassDeclaration | 112–123 | RefreshScope: IDisposable |
| WorkspaceBookmark | RecordDeclaration | 766–768 | WorkspaceBookmark |
| SessionBundle | RecordDeclaration | 1806–1807 | SessionBundle |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _production | FieldDeclaration | L24–24 | Drilling.UI.Menu.Menus.IManualInspectionBackend Drilling.UI.Menu.Menus.CManualInspectionController._production |
| _backend | FieldDeclaration | L25–25 | Drilling.UI.Menu.Menus.IManualInspectionBackend Drilling.UI.Menu.Menus.CManualInspectionController._backend |
| _reviewLevelSettingsProvider | FieldDeclaration | L26–26 | System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS> Drilling.UI.Menu.Menus.CManualInspectionController._reviewLevelSettingsProvider |
| _engine | FieldDeclaration | L27–27 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController._engine |
| _previousWorkspace | FieldDeclaration | L28–28 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark? Drilling.UI.Menu.Menus.CManualInspectionController._previousWorkspace |
| _loadFailureRecovered | FieldDeclaration | L29–29 | bool Drilling.UI.Menu.Menus.CManualInspectionController._loadFailureRecovered |
| _offsetDraftRecoveryBlockedPath | FieldDeclaration | L30–30 | string? Drilling.UI.Menu.Menus.CManualInspectionController._offsetDraftRecoveryBlockedPath |
| _command | FieldDeclaration | L31–31 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._command |
| _report | FieldDeclaration | L32–32 | System.Action<string> Drilling.UI.Menu.Menus.CManualInspectionController._report |
| _presentationTime | FieldDeclaration | L33–33 | System.TimeProvider Drilling.UI.Menu.Menus.CManualInspectionController._presentationTime |
| _lastProgressTimestamp | FieldDeclaration | L34–34 | long Drilling.UI.Menu.Menus.CManualInspectionController._lastProgressTimestamp |
| _hasProgressTimestamp | FieldDeclaration | L35–35 | bool Drilling.UI.Menu.Menus.CManualInspectionController._hasProgressTimestamp |
| _pendingPointPublication | FieldDeclaration | L35–35 | bool Drilling.UI.Menu.Menus.CManualInspectionController._pendingPointPublication |
| _source | FieldDeclaration | L36–36 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._source |
| _cancellation | FieldDeclaration | L37–37 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CManualInspectionController._cancellation |
| _idle | FieldDeclaration | L38–38 | System.Threading.Tasks.TaskCompletionSource? Drilling.UI.Menu.Menus.CManualInspectionController._idle |
| _busy | FieldDeclaration | L39–39 | bool Drilling.UI.Menu.Menus.CManualInspectionController._busy |
| _allowManual | FieldDeclaration | L39–39 | bool Drilling.UI.Menu.Menus.CManualInspectionController._allowManual |
| _waitForControlStop | FieldDeclaration | L39–39 | bool Drilling.UI.Menu.Menus.CManualInspectionController._waitForControlStop |
| _sessionWriteGate | FieldDeclaration | L40–40 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._sessionWriteGate |
| _sessionWriteInProgress | FieldDeclaration | L41–41 | bool Drilling.UI.Menu.Menus.CManualInspectionController._sessionWriteInProgress |
| _checkpointDue | FieldDeclaration | L42–42 | bool Drilling.UI.Menu.Menus.CManualInspectionController._checkpointDue |
| _progressStage | FieldDeclaration | L43–43 | string Drilling.UI.Menu.Menus.CManualInspectionController._progressStage |
| _progressText | FieldDeclaration | L43–43 | string Drilling.UI.Menu.Menus.CManualInspectionController._progressText |
| _isProgressIndeterminate | FieldDeclaration | L44–44 | bool Drilling.UI.Menu.Menus.CManualInspectionController._isProgressIndeterminate |
| _version | FieldDeclaration | L45–45 | long Drilling.UI.Menu.Menus.CManualInspectionController._version |
| _measurementSequence | FieldDeclaration | L47–47 | long Drilling.UI.Menu.Menus.CManualInspectionController._measurementSequence |
| _lastMeasuredPointKey | FieldDeclaration | L48–48 | string? Drilling.UI.Menu.Menus.CManualInspectionController._lastMeasuredPointKey |
| _lastMeasurementText | FieldDeclaration | L49–49 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastMeasurementText |
| _isMeasurementInProgress | FieldDeclaration | L50–50 | bool Drilling.UI.Menu.Menus.CManualInspectionController._isMeasurementInProgress |
| _activeMeasurementPointKey | FieldDeclaration | L51–51 | string? Drilling.UI.Menu.Menus.CManualInspectionController._activeMeasurementPointKey |
| _activeMeasurementPointKeys | FieldDeclaration | L52–52 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.CManualInspectionController._activeMeasurementPointKeys |
| _status | FieldDeclaration | L53–53 | string Drilling.UI.Menu.Menus.CManualInspectionController._status |
| _message | FieldDeclaration | L53–53 | string Drilling.UI.Menu.Menus.CManualInspectionController._message |
| _persistence | FieldDeclaration | L53–53 | string Drilling.UI.Menu.Menus.CManualInspectionController._persistence |
| _stageX | FieldDeclaration | L54–54 | double Drilling.UI.Menu.Menus.CManualInspectionController._stageX |
| _stageY | FieldDeclaration | L54–54 | double Drilling.UI.Menu.Menus.CManualInspectionController._stageY |
| _currentPositionPointKey | FieldDeclaration | L55–55 | string? Drilling.UI.Menu.Menus.CManualInspectionController._currentPositionPointKey |
| _levelMetric | FieldDeclaration | L56–56 | string Drilling.UI.Menu.Menus.CManualInspectionController._levelMetric |
| _levelBounds | FieldDeclaration | L57–57 | double[] Drilling.UI.Menu.Menus.CManualInspectionController._levelBounds |
| _levelNames | FieldDeclaration | L58–58 | string[] Drilling.UI.Menu.Menus.CManualInspectionController._levelNames |
| _lastCheckpoint | FieldDeclaration | L59–59 | System.DateTimeOffset Drilling.UI.Menu.Menus.CManualInspectionController._lastCheckpoint |
| _simulationScenario | FieldDeclaration | L60–60 | string Drilling.UI.Menu.Menus.CManualInspectionController._simulationScenario |
| _stopRequestError | FieldDeclaration | L61–61 | string Drilling.UI.Menu.Menus.CManualInspectionController._stopRequestError |
| _syncPending | FieldDeclaration | L62–62 | bool Drilling.UI.Menu.Menus.CManualInspectionController._syncPending |
| _syncQueued | FieldDeclaration | L62–62 | bool Drilling.UI.Menu.Menus.CManualInspectionController._syncQueued |
| _explicitResultView | FieldDeclaration | L62–62 | bool Drilling.UI.Menu.Menus.CManualInspectionController._explicitResultView |
| _fileChangeVersion | FieldDeclaration | L65–65 | long Drilling.UI.Menu.Menus.CManualInspectionController._fileChangeVersion |
| _loadedFileChangeVersion | FieldDeclaration | L65–65 | long Drilling.UI.Menu.Menus.CManualInspectionController._loadedFileChangeVersion |
| _synchronizationText | FieldDeclaration | L66–66 | string Drilling.UI.Menu.Menus.CManualInspectionController._synchronizationText |
| _updateMonitor | FieldDeclaration | L67–67 | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor? Drilling.UI.Menu.Menus.CManualInspectionController._updateMonitor |
| _retired | FieldDeclaration | L68–68 | bool Drilling.UI.Menu.Menus.CManualInspectionController._retired |
| _finalOffsets | FieldDeclaration | L69–69 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsets |
| _finalUiPoints | FieldDeclaration | L70–70 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> Drilling.UI.Menu.Menus.CManualInspectionController._finalUiPoints |
| _finalInitializedPointKeys | FieldDeclaration | L71–71 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionController._finalInitializedPointKeys |
| _finalOffsetReadGate | FieldDeclaration | L72–72 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadGate |
| _finalOffsetReadQueued | FieldDeclaration | L73–73 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadQueued |
| _finalOffsetFollowupScheduled | FieldDeclaration | L73–73 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetFollowupScheduled |
| _finalOffsetStatus | FieldDeclaration | L74–74 | string Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetStatus |
| _lastSavedContext | FieldDeclaration | L75–75 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._lastSavedContext |
| _lastSaveVerificationCode | FieldDeclaration | L76–76 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastSaveVerificationCode |
| _lastSaveVerificationText | FieldDeclaration | L76–76 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastSaveVerificationText |
| _displayedImports | FieldDeclaration | L77–77 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> Drilling.UI.Menu.Menus.CManualInspectionController._displayedImports |
| _pointProjectionCache | FieldDeclaration | L78–78 | System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)> Drilling.UI.Menu.Menus.CManualInspectionController._pointProjectionCache |
| _projectionSource | FieldDeclaration | L79–79 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._projectionSource |
| _projectionContext | FieldDeclaration | L80–80 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._projectionContext |
| _projectionBases | FieldDeclaration | L81–81 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBases |
| _projectionRows | FieldDeclaration | L82–82 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionRows |
| _projectionImports | FieldDeclaration | L83–83 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionImports |
| _projectionOffsetEdit | FieldDeclaration | L84–84 | bool Drilling.UI.Menu.Menus.CManualInspectionController._projectionOffsetEdit |
| _projectionMetric | FieldDeclaration | L85–85 | string? Drilling.UI.Menu.Menus.CManualInspectionController._projectionMetric |
| _projectionBounds | FieldDeclaration | L86–86 | double[]? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBounds |
| _candidateUiSource | FieldDeclaration | L87–87 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiSource |
| _candidateUiRows | FieldDeclaration | L88–88 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiRows |
| Snapshot | PropertyDeclaration | L89–89 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot |
| get_Snapshot | GetAccessorDeclaration | L89–89 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.get |
| set_Snapshot | SetAccessorDeclaration | L89–89 | void Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.set |
| Changed | EventFieldDeclaration | L90–90 | System.EventHandler? Drilling.UI.Menu.Menus.CManualInspectionController.Changed |
| IsBusy | PropertyDeclaration | L91–91 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsBusy |
| BlocksNavigation | PropertyDeclaration | L93–93 | bool Drilling.UI.Menu.Menus.CManualInspectionController.BlocksNavigation |
| _refreshDepth | FieldDeclaration | L94–94 | int Drilling.UI.Menu.Menus.CManualInspectionController._refreshDepth |
| _refreshCompletion | FieldDeclaration | L95–95 | System.Threading.Tasks.TaskCompletionSource<bool>? Drilling.UI.Menu.Menus.CManualInspectionController._refreshCompletion |
| IsRefreshingData | PropertyDeclaration | L96–96 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsRefreshingData |
| IsRefreshingDataChanged | EventFieldDeclaration | L97–97 | System.EventHandler? Drilling.UI.Menu.Menus.CManualInspectionController.IsRefreshingDataChanged |
| PendingDataRefresh | PropertyDeclaration | L98–98 | System.Threading.Tasks.Task<bool>? Drilling.UI.Menu.Menus.CManualInspectionController.PendingDataRefresh |
| BeginDataRefresh | MethodDeclaration | L102–110 | System.IDisposable Drilling.UI.Menu.Menus.CManualInspectionController.BeginDataRefresh(System.Threading.CancellationToken) |
| Dispose | MethodDeclaration | L114–122 | void Drilling.UI.Menu.Menus.CManualInspectionController.RefreshScope.Dispose() |
| NotifyRefreshChanged | MethodDeclaration | L125–129 | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyRefreshChanged() |
| ChooseFile | PropertyDeclaration | L130–130 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile |
| get_ChooseFile | GetAccessorDeclaration | L130–130 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.get |
| set_ChooseFile | SetAccessorDeclaration | L130–130 | void Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.set |
| ShowDetails | PropertyDeclaration | L131–132 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails |
| get_ShowDetails | GetAccessorDeclaration | L131–131 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.get |
| set_ShowDetails | SetAccessorDeclaration | L131–131 | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.set |
| .ctor | ConstructorDeclaration | L134–143 | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) |
| EnsureLoaded | MethodDeclaration | L145–189 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) |
| EnableAutomaticUpdates | MethodDeclaration | L192–202 | void Drilling.UI.Menu.Menus.CManualInspectionController.EnableAutomaticUpdates() |
| DisableAutomaticUpdates | MethodDeclaration | L204–204 | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() |
| Retire | MethodDeclaration | L206–214 | void Drilling.UI.Menu.Menus.CManualInspectionController.Retire() |
| NotifyFilesChanged | MethodDeclaration | L221–224 | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() |
| NotifyExternalReviewChangedAsync | MethodDeclaration | L227–228 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) |
| SameSavedFrame | MethodDeclaration | L230–231 | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) |
| AcceptFinalOffsets | MethodDeclaration | L233–251 | void Drilling.UI.Menu.Menus.CManualInspectionController.AcceptFinalOffsets(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?) |
| RefreshFinalOffsets | MethodDeclaration | L253–299 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) |
| CurrentFrame | LocalFunctionStatement | L267–268 | bool CurrentFrame() |
| HasCurrentSaveConfirmation | PropertyDeclaration | L301–303 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasCurrentSaveConfirmation |
| BeginSaveConfirmation | MethodDeclaration | L304–308 | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() |
| VerifyLastSavedOffsets | MethodDeclaration | L309–329 | void Drilling.UI.Menu.Menus.CManualInspectionController.VerifyLastSavedOffsets() |
| SaveConfirmationSuffix | PropertyDeclaration | L330–330 | string Drilling.UI.Menu.Menus.CManualInspectionController.SaveConfirmationSuffix |
| ScheduleFinalOffsetFollowup | MethodDeclaration | L332–345 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() |
| SynchronizeExternalAsync | MethodDeclaration | L351–411 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) |
| ScheduleQueuedSynchronization | MethodDeclaration | L413–424 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleQueuedSynchronization() |
| ExecuteAsync | MethodDeclaration | L426–665 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| LoadSource | MethodDeclaration | L667–764 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) |
| CaptureBookmark | MethodDeclaration | L770–771 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark Drilling.UI.Menu.Menus.CManualInspectionController.CaptureBookmark() |
| OpenResultWorkspace | MethodDeclaration | L773–841 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.OpenResultWorkspace(string, System.Threading.CancellationToken, bool) |
| ReturnToPreviousWorkspace | MethodDeclaration | L843–938 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) |
| SameFrame | MethodDeclaration | L940–941 | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) |
| ReconcileDisplayedImports | MethodDeclaration | L943–956 | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) |
| ExpandSession | MethodDeclaration | L959–976 | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) |
| Extend | LocalFunctionStatement | L964–970 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| Current | MethodDeclaration | L978–989 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) |
| ReconnectEditableSource | MethodDeclaration | L991–1066 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) |
| Run | MethodDeclaration | L1068–1168 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Run(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| Received | LocalFunctionStatement | L1099–1114 | void Received(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| Progress | LocalFunctionStatement | L1115–1116 | void Progress(string) |
| ActiveTargets | LocalFunctionStatement | L1117–1126 | void ActiveTargets(System.Collections.Generic.IReadOnlyList<string>) |
| InitializeOffsets | MethodDeclaration | L1170–1183 | void Drilling.UI.Menu.Menus.CManualInspectionController.InitializeOffsets(Drilling.UI.Views.CManualInspectionUiRequest) |
| ApplyOffsetInitialization | MethodDeclaration | L1185–1191 | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) |
| RequireCurrentCell | MethodDeclaration | L1193–1197 | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) |
| IdleTransitionPreview | MethodDeclaration | L1199–1205 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() |
| CopyReference | MethodDeclaration | L1207–1232 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.CopyReference(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| StageOffsetValue | MethodDeclaration | L1234–1258 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StageOffsetValue(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| ForceMeasurement | MethodDeclaration | L1260–1273 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ForceMeasurement(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| BulkApply | MethodDeclaration | L1275–1308 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| RecalculateResultOffsets | MethodDeclaration | L1310–1355 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) |
| HasNewWorkingResult | MethodDeclaration | L1357–1359 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewWorkingResult(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| HasNewOutsideObservation | MethodDeclaration | L1361–1363 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewOutsideObservation(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| Apply | MethodDeclaration | L1365–1410 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) |
| Restore | MethodDeclaration | L1412–1433 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) |
| RequestStop | MethodDeclaration | L1435–1450 | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() |
| StopAsync | MethodDeclaration | L1451–1458 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() |
| UpdateLevels | MethodDeclaration | L1460–1470 | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) |
| ShowPoint | MethodDeclaration | L1472–1488 | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowPoint(string?) |
| ImportSession | MethodDeclaration | L1490–1513 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ImportSession(System.Threading.CancellationToken) |
| ExportSession | MethodDeclaration | L1515–1522 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportSession(System.Threading.CancellationToken) |
| ExportCsv | MethodDeclaration | L1524–1544 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCsv(System.Threading.CancellationToken) |
| Q | LocalFunctionStatement | L1528–1528 | string Q(object?) |
| ExportOffsetBundle | MethodDeclaration | L1546–1568 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportOffsetBundle(string?, System.Threading.CancellationToken) |
| ExportFinalOffsets | MethodDeclaration | L1570–1602 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportFinalOffsets(string?, System.Threading.CancellationToken) |
| ExportCurrentOffsetCsv | MethodDeclaration | L1604–1636 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCurrentOffsetCsv(string?, System.Threading.CancellationToken) |
| CreateCurrentOffsetCsvSaveDialog | MethodDeclaration | L1638–1641 | SaveFileDialog Drilling.UI.Menu.Menus.CManualInspectionController.CreateCurrentOffsetCsvSaveDialog(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) |
| ClearMeasurementReceipt | MethodDeclaration | L1643–1643 | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() |
| Bundle | MethodDeclaration | L1645–1645 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() |
| BundleWithSession | MethodDeclaration | L1646–1648 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.BundleWithSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) |
| ReadSessionFileAsync | MethodDeclaration | L1650–1659 | System.Threading.Tasks.Task<(byte[] Bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Bundle)> Drilling.UI.Menu.Menus.CManualInspectionController.ReadSessionFileAsync(string, System.Threading.CancellationToken) |
| ParseSession | MethodDeclaration | L1661–1674 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Drilling.UI.Menu.Menus.CManualInspectionController.ParseSession(byte[]) |
| SessionDigest | MethodDeclaration | L1676–1684 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionDigest(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) |
| WriteSessionFile | MethodDeclaration | L1686–1700 | void Drilling.UI.Menu.Menus.CManualInspectionController.WriteSessionFile(string, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions) |
| RestoreOptions | MethodDeclaration | L1702–1709 | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) |
| SessionPath | MethodDeclaration | L1710–1710 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() |
| SessionPathFor | MethodDeclaration | L1711–1713 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) |
| ArchiveCheckpoint | MethodDeclaration | L1714–1728 | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveCheckpoint(string) |
| ArchiveOffsetDraft | MethodDeclaration | L1729–1739 | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveOffsetDraft(byte[], string) |
| ArchiveMatches | MethodDeclaration | L1740–1753 | bool Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveMatches(string, System.ReadOnlySpan<byte>) |
| FlushDueCheckpointAsync | MethodDeclaration | L1755–1764 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) |
| SaveLocalSessionAsync | MethodDeclaration | L1765–1765 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() |
| SaveCapturedSessionAsync | MethodDeclaration | L1767–1787 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveCapturedSessionAsync(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) |
| SetProgress | MethodDeclaration | L1788–1793 | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) |
| YieldToPresentation | MethodDeclaration | L1794–1799 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() |
| IsOffsetDraftRecoveryBlocked | MethodDeclaration | L1800–1801 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) |
| JsonOptions | FieldDeclaration | L1802–1802 | System.Text.Json.JsonSerializerOptions Drilling.UI.Menu.Menus.CManualInspectionController.JsonOptions |
| CheckpointJsonOptions | FieldDeclaration | L1805–1805 | System.Text.Json.JsonSerializerOptions Drilling.UI.Menu.Menus.CManualInspectionController.CheckpointJsonOptions |
| PublishProgress | MethodDeclaration | L1809–1820 | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) |
| Publish | MethodDeclaration | L1822–1998 | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) |
| TraceObserverFailure | MethodDeclaration | L1999–2003 | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) |
| ReadCommonReviewLevels | MethodDeclaration | L2004–2009 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS Drilling.UI.Menu.Menus.CManualInspectionController.ReadCommonReviewLevels() |
| OnUi | MethodDeclaration | L2010–2014 | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) |
| DefaultChooseFile | MethodDeclaration | L2015–2021 | string? Drilling.UI.Menu.Menus.CManualInspectionController.DefaultChooseFile(bool, string?) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_production` · L24–24

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.IManualInspectionBackend Drilling.UI.Menu.Menus.CManualInspectionController._production |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.UI.Menu.Menus.IManualInspectionBackend |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_backend` · L25–25

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.IManualInspectionBackend Drilling.UI.Menu.Menus.CManualInspectionController._backend |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.IManualInspectionBackend |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_reviewLevelSettingsProvider` · L26–26

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS> Drilling.UI.Menu.Menus.CManualInspectionController._reviewLevelSettingsProvider |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_engine` · L27–27

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController._engine |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 27 | new | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: _engine = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_previousWorkspace` · L28–28

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark? Drilling.UI.Menu.Menus.CManualInspectionController._previousWorkspace |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_loadFailureRecovered` · L29–29

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._loadFailureRecovered |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetDraftRecoveryBlockedPath` · L30–30

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._offsetDraftRecoveryBlockedPath |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_command` · L31–31

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._command |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: _command = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_report` · L32–32

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string> Drilling.UI.Menu.Menus.CManualInspectionController._report |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Action<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_presentationTime` · L33–33

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeProvider Drilling.UI.Menu.Menus.CManualInspectionController._presentationTime |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.TimeProvider |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastProgressTimestamp` · L34–34

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._lastProgressTimestamp |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasProgressTimestamp` · L35–35

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._hasProgressTimestamp |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pendingPointPublication` · L35–35

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._pendingPointPublication |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_source` · L36–36

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._source |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cancellation` · L37–37

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CManualInspectionController._cancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_idle` · L38–38

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource? Drilling.UI.Menu.Menus.CManualInspectionController._idle |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_busy` · L39–39

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._busy |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_allowManual` · L39–39

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._allowManual |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_waitForControlStop` · L39–39

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._waitForControlStop |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sessionWriteGate` · L40–40

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._sessionWriteGate |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 40 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,1) |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: _sessionWriteGate=new(1,1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sessionWriteInProgress` · L41–41

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._sessionWriteInProgress |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_checkpointDue` · L42–42

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._checkpointDue |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_progressStage` · L43–43

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._progressStage |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: _progressStage="IDLE" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_progressText` · L43–43

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._progressText |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: _progressText="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_isProgressIndeterminate` · L44–44

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._isProgressIndeterminate |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_version` · L45–45

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._version |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementSequence` · L47–47

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._measurementSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastMeasuredPointKey` · L48–48

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._lastMeasuredPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastMeasurementText` · L49–49

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastMeasurementText |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: _lastMeasurementText="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_isMeasurementInProgress` · L50–50

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._isMeasurementInProgress |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeMeasurementPointKey` · L51–51

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._activeMeasurementPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeMeasurementPointKeys` · L52–52

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.CManualInspectionController._activeMeasurementPointKeys |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: _activeMeasurementPointKeys = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_status` · L53–53

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._status |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: _status = "현재 Recipe 또는 측정 결과를 불러오세요." |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_message` · L53–53

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._message |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: _message = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_persistence` · L53–53

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._persistence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: _persistence = "아직 저장된 작업 없음" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stageX` · L54–54

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionController._stageX |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: _stageX = double.NaN |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stageY` · L54–54

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionController._stageY |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: _stageY = double.NaN |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_currentPositionPointKey` · L55–55

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._currentPositionPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelMetric` · L56–56

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._levelMetric |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: _levelMetric = "MAX_AXIS" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelBounds` · L57–57

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double[] Drilling.UI.Menu.Menus.CManualInspectionController._levelBounds |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double[] |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: _levelBounds = [5, 10, 20] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelNames` · L58–58

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Menu.Menus.CManualInspectionController._levelNames |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: _levelNames = ["정상", "관찰", "주의", "점검"] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastCheckpoint` · L59–59

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.UI.Menu.Menus.CManualInspectionController._lastCheckpoint |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_simulationScenario` · L60–60

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._simulationScenario |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: _simulationScenario = "normal" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stopRequestError` · L61–61

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._stopRequestError |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: _stopRequestError = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncPending` · L62–62

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._syncPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncQueued` · L62–62

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._syncQueued |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_explicitResultView` · L62–62

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._explicitResultView |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fileChangeVersion` · L65–65

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._fileChangeVersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_loadedFileChangeVersion` · L65–65

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._loadedFileChangeVersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_synchronizationText` · L66–66

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._synchronizationText |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: _synchronizationText = "같은 Recipe·기판의 최근 측정과 활성 보정을 자동 확인합니다." |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_updateMonitor` · L67–67

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor? Drilling.UI.Menu.Menus.CManualInspectionController._updateMonitor |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_retired` · L68–68

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._retired |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsets` · L69–69

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsets |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalUiPoints` · L70–70

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> Drilling.UI.Menu.Menus.CManualInspectionController._finalUiPoints |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 70 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: _finalUiPoints=new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalInitializedPointKeys` · L71–71

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionController._finalInitializedPointKeys |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: _finalInitializedPointKeys=FrozenSet<string>.Empty |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetReadGate` · L72–72

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadGate |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 72 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,1) |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: _finalOffsetReadGate=new(1,1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetReadQueued` · L73–73

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadQueued |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetFollowupScheduled` · L73–73

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetFollowupScheduled |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetStatus` · L74–74

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetStatus |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: _finalOffsetStatus="최종 저장 보정 확인 전" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSavedContext` · L75–75

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._lastSavedContext |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSaveVerificationCode` · L76–76

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastSaveVerificationCode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: _lastSaveVerificationCode="NONE" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSaveVerificationText` · L76–76

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastSaveVerificationText |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: _lastSaveVerificationText="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_displayedImports` · L77–77

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> Drilling.UI.Menu.Menus.CManualInspectionController._displayedImports |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 77 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: _displayedImports = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pointProjectionCache` · L78–78

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)> Drilling.UI.Menu.Menus.CManualInspectionController._pointProjectionCache |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 78 | new | resolved | System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: _pointProjectionCache=new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionSource` · L79–79

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._projectionSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionContext` · L80–80

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._projectionContext |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionBases` · L81–81

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBases |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionRows` · L82–82

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionRows |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionImports` · L83–83

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionImports |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionOffsetEdit` · L84–84

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._projectionOffsetEdit |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionMetric` · L85–85

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._projectionMetric |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionBounds` · L86–86

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double[]? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBounds |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double[]? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_candidateUiSource` · L87–87

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_candidateUiRows` · L88–88

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiRows |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: _candidateUiRows=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Snapshot` · L89–89

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:186 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Snapshot` · L89–89

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Snapshot` · L89–89

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `Changed` · L90–90

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Menu.Menus.CManualInspectionController.Changed |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsBusy` · L91–91

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsBusy |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BlocksNavigation` · L93–93

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.BlocksNavigation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>결과 로드·동기화가 아니라 장비 제어 또는 Offset 저장 정리가 진행 중일 때만 화면 이동을 막습니다.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_refreshDepth` · L94–94

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionController._refreshDepth |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_refreshCompletion` · L95–95

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource<bool>? Drilling.UI.Menu.Menus.CManualInspectionController._refreshCompletion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource<bool>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsRefreshingData` · L96–96

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsRefreshingData |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `IsRefreshingDataChanged` · L97–97

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Menu.Menus.CManualInspectionController.IsRefreshingDataChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `PendingDataRefresh` · L98–98

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool>? Drilling.UI.Menu.Menus.CManualInspectionController.PendingDataRefresh |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<bool>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | conditional-expression | 조건에 따라 결과식을 선택합니다: BlocksNavigation &#124;&#124; _engine.IsBusy ? null : _refreshCompletion?.Task |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginDataRefresh` · L102–110

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:102–110](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L102-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.IDisposable Drilling.UI.Menu.Menus.CManualInspectionController.BeginDataRefresh(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.IDisposable |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L152-L152) | BeginDataRefresh | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L366-L366) | BeginDataRefresh | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:456–456](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L456-L456) | BeginDataRefresh | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 106 | new | resolved | System.Threading.Tasks.TaskCompletionSource<bool>.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 107 | NotifyRefreshChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyRefreshChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:125 |
| 109 | new RefreshScope | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.RefreshScope.RefreshScope(Drilling.UI.Menu.Menus.CManualInspectionController, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:112 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 104 | if | 조건에 따라 분기합니다: if (++_refreshDepth == 1) |
| 106 | assignment | 값을 대상에 대입합니다: _refreshCompletion = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifyRefreshChanged() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RefreshScope(this, token) |
| 109 | return | 호출자에게 값 또는 제어를 반환합니다: return new RefreshScope(this, token); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BeginDataRefresh"]
 N0["L104 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Dispose` · L114–122

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:114–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L114-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.RefreshScope.Dispose() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:6079:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 119 | completed.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource<bool>.TrySetResult(bool) |
| 121 | owner.NotifyRefreshChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyRefreshChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:125 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | if | 조건에 따라 분기합니다: if (--owner._refreshDepth != 0) |
| 116 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 117 | local-declaration | 지역 변수를 선언합니다: var completed = owner._refreshCompletion!; |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: completed = owner._refreshCompletion! |
| 118 | assignment | 값을 대상에 대입합니다: owner._refreshCompletion = null |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completed.TrySetResult(!token.IsCancellationRequested && !owner._retired && owner._source is { ReadOnly: false } && !owner.IsBusy) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.NotifyRefreshChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Dispose"]
 N0["L116 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifyRefreshChanged` · L125–129

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:125–129](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L125-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyRefreshChanged() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L107-L107) | NotifyRefreshChanged | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L121-L121) | owner.NotifyRefreshChanged | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 127 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 128 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1999 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 127 | try | 예외 처리 범위입니다: try |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("data refresh observer", error) |
| 128 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NotifyRefreshChanged"]
 N0["L127 try"]
 M -->|포함| N0
 N1["L128 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ChooseFile` · L130–130

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L130-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<bool, string?, string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ChooseFile` · L130–130

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L130-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Func<bool, string?, string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ChooseFile` · L130–130

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L130-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<bool, string?, string?> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowDetails` · L131–132

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:131–132](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L131-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Action<string, string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 132 | Popup.CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Popup.CRecipeConfirmDialog.ShowWarning(title, text) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowDetails` · L131–131

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L131-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Action<string, string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowDetails` · L131–131

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L131-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Action<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L134–143

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:134–143](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L134-L143)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| backend | Drilling.UI.Menu.Menus.IManualInspectionBackend | None | False /  |
| report | System.Action<string>? | None | True / null |
| presentationTime | System.TimeProvider? | None | True / null |
| reviewLevelSettingsProvider | System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:15–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L15-L18) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L30-L30) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L43-L43) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L57-L57) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L67-L67) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L77-L77) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L30-L30) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L64-L64) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L26-L26) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L82-L82) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L96-L96) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L108-L108) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L123-L123) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L143-L143) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L166-L166) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L179-L179) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L199-L199) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L212-L212) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L221-L221) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L29-L29) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L44-L44) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L60-L60) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L12-L12) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L18-L18) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L25-L25) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L31-L31) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L37-L37) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L43-L43) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L56-L56) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L47-L47) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L55-L55) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L71-L71) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs#L113-L113) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L183-L183) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L42-L42) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L52-L52) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L66-L66) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L76-L76) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L88-L88) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L88-L88) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L93-L93) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L102-L102) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L127-L127) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/PresentationCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L23-L23) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L56-L56) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L57-L57) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L58-L58) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L197-L197) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L210-L210) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L224-L224) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L236-L236) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L249-L249) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:352–352](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L352-L352) | new | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L13-L13) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L23-L23) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L35-L35) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L47-L47) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L59-L59) | new CManualInspectionController | False |
| [tests/ManualInspection/PerformanceHarness/Program.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/PerformanceHarness/Program.cs#L59-L59) | new CManualInspectionController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 142 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 138 | assignment | 값을 대상에 대입합니다: _production = _backend = backend |
| 138 | assignment | 값을 대상에 대입합니다: _backend = backend |
| 139 | assignment | 값을 대상에 대입합니다: _report = report ?? (_ => { }) |
| 140 | assignment | 값을 대상에 대입합니다: _presentationTime = presentationTime ?? TimeProvider.System |
| 141 | assignment | 값을 대상에 대입합니다: _reviewLevelSettingsProvider = reviewLevelSettingsProvider ?? (() => CReviewResultLevelSettings.Default) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureLoaded` · L145–189

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:145–189](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L145-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CRootView.cs:1685–1685](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L1685-L1685) | menu.ManualInspection.EnsureLoaded | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L149-L149) | EnsureLoaded | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:626–626](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L626-L626) | controller.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L30-L30) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L43-L43) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L57-L57) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L67-L67) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L71-L71) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L77-L77) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L30-L30) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L64-L64) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L26-L26) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L82-L82) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L96-L96) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L108-L108) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L123-L123) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L143-L143) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L166-L166) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L179-L179) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L199-L199) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L212-L212) | reopened.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L221-L221) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L29-L29) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L44-L44) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L52-L52) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L60-L60) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L12-L12) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L18-L18) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L21-L21) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L25-L25) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L31-L31) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L37-L37) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L43-L43) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L56-L56) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L15-L15) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L25-L25) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L31-L31) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L47-L47) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L55-L55) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L71-L71) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L195-L195) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L202-L202) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L66-L66) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L78-L78) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L81-L81) | d.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L86-L86) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L92-L92) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L100-L100) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L107-L107) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L13-L13) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L20-L20) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L28-L28) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L41-L41) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L42-L42) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L58-L58) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L109-L109) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L110-L110) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L111-L111) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L118-L118) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L119-L119) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs#L68-L68) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs#L21-L21) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L25-L25) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L36-L36) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L39-L39) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L50-L50) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L52-L52) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L60-L60) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L66-L66) | c.EnsureLoaded | False |
| [tests/ManualInspection/PerformanceHarness/Program.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/PerformanceHarness/Program.cs#L63-L63) | controller.EnsureLoaded | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 148 | dispatcher.CheckAccess | unresolved | None |
| 149 | dispatcher.InvokeAsync(()=>EnsureLoaded(token)).Task.Unwrap | unresolved | None |
| 149 | dispatcher.InvokeAsync | unresolved | None |
| 149 | EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 152 | BeginDataRefresh | resolved | System.IDisposable Drilling.UI.Menu.Menus.CManualInspectionController.BeginDataRefresh(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:102 |
| 158 | _command.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 159 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 160 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 161 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 164 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |
| 167 | _finalOffsetStatus.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 170 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 171 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |
| 177 | _cancellation.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 178 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 179 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 180 | _idle.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 180 | _command.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 184 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:351 |
| 187 | ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:426 |
| 188 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 147 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 148 | if | 조건에 따라 분기합니다: if (dispatcher is not null&&!dispatcher.CheckAccess()) |
| 149 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(()=>EnsureLoaded(token)).Task.Unwrap() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>EnsureLoaded(token)).Task.Unwrap() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>EnsureLoaded(token)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureLoaded(token) |
| 149 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 150 | if | 조건에 따라 분기합니다: if (_retired) |
| 150 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 151 | if | 조건에 따라 분기합니다: if (IsBusy &#124;&#124; (_source is not null && _backend != _production)) |
| 151 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginDataRefresh(token) |
| 152 | using-declaration | 정리할 자원을 선언합니다: using var refreshScope = BeginDataRefresh(token); |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: refreshScope = BeginDataRefresh(token) |
| 153 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 155 | local-declaration | 지역 변수를 선언합니다: var refresh = _syncPending &#124;&#124; _source.ReadOnly &#124;&#124; _fileChangeVersion != _loadedFileChangeVersion; |
| 155 | variable-initializer | 변수의 초기값을 지정합니다: refresh = _syncPending &#124;&#124; _source.ReadOnly &#124;&#124; _fileChangeVersion != _loadedFileChangeVersion |
| 156 | if | 조건에 따라 분기합니다: if (!refresh) |
| 158 | await | 비동기 완료를 기다립니다: await _command.WaitAsync(0,token) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.WaitAsync(0,token) |
| 158 | if | 조건에 따라 분기합니다: if (!await _command.WaitAsync(0,token)) |
| 158 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 159 | assignment | 값을 대상에 대입합니다: _busy=true |
| 159 | assignment | 값을 대상에 대입합니다: _idle=new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 160 | assignment | 값을 대상에 대입합니다: _cancellation=CancellationTokenSource.CreateLinkedTokenSource(token) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("PREPARING","현재 모델 기준을 확인하는 중") |
| 162 | try | 예외 처리 범위입니다: try |
| 164 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source,_cancellation.Token) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source,_cancellation.Token) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal) |
| 167 | if | 조건에 따라 분기합니다: if ((_finalOffsets is null&&!_finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal)) &#124;&#124; (HasCurrentSaveConfirmation&&_lastSaveVerificationCode is ("READ_FAILED" or "MISMATCH"))) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("VERIFYING_OFFSET","최종 보정값을 다시 확인하는 중") |
| 171 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(_cancellation.Token,true) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(_cancellation.Token,true) |
| 174 | assignment | 값을 대상에 대입합니다: refresh=true |
| 174 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 175 | finally | 종료 정리 구간입니다: finally |
| 177 | assignment | 값을 대상에 대입합니다: _busy=false |
| 177 | assignment | 값을 대상에 대입합니다: _cancellation=null |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cancellation.Dispose() |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("IDLE","",publish:false) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 179 | try | 예외 처리 범위입니다: try |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _idle.TrySetResult() |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.Release() |
| 180 | finally | 종료 정리 구간입니다: finally |
| 182 | assignment | 값을 대상에 대입합니다: refresh &#124;= _syncPending &#124;&#124; _fileChangeVersion != _loadedFileChangeVersion |
| 184 | await | 비동기 완료를 기다립니다: await SynchronizeExternalAsync(token) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync(token) |
| 184 | if | 조건에 따라 분기합니다: if (refresh) |
| 185 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 187 | await | 비동기 완료를 기다립니다: await ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe, new() { ExpectedVersion = Snapshot.Version }, token) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe, new() { ExpectedVersion = Snapshot.Version }, token) |
| 188 | assignment | 값을 대상에 대입합니다: ExpectedVersion = Snapshot.Version |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ExpectedVersion = Snapshot.Version } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureLoaded"]
 N0["L148 if"]
 M -->|포함| N0
 N1["L150 if"]
 M -->|포함| N1
 N2["L151 if"]
 M -->|포함| N2
 N3["L153 if"]
 M -->|포함| N3
 N4["L156 if"]
 N3 -->|포함| N4
 N5["L158 if"]
 N4 -->|포함| N5
 N6["L162 try"]
 N4 -->|포함| N6
 N7["L167 if"]
 N6 -->|포함| N7
 N8["L174 catch"]
 N6 -->|포함| N8
 N9["L175 finally"]
 N6 -->|포함| N9
 N10["L179 try"]
 N9 -->|포함| N10
 N11["L180 finally"]
 N10 -->|포함| N11
 N12["L184 if"]
 N3 -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnableAutomaticUpdates` · L192–202

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:192–202](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L192-L202)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.EnableAutomaticUpdates() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>File invalidation only; no catalogue/plan reload after a manual action.</summary>
````

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L19-L19) | controller.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L190-L190) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L190-L190) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L201-L201) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L34-L34) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L50-L50) | c.EnableAutomaticUpdates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 195 | new CManualInspectionUpdateMonitor | candidate | OverloadResolutionFailure |
| 199 | dispatcher.BeginInvoke | unresolved | None |
| 199 | new Action | unresolved | None |
| 201 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 194 | if | 조건에 따라 분기합니다: if (_updateMonitor is not null &#124;&#124; _production.WatchRoots.Count == 0) |
| 194 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 195 | assignment | 값을 대상에 대입합니다: _updateMonitor = new CManualInspectionUpdateMonitor(_production.WatchRoots, () => { var dispatcher = Application.Current?.Dispatcher; if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) return; dispatcher.BeginInvoke(Dispatch |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUpdateMonitor(_production.WatchRoots, () => { var dispatcher = Application.Current?.Dispatcher; if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) return; dispatcher.BeginInvoke(DispatcherPrior… |
| 195 | try | 예외 처리 범위입니다: try |
| 197 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 198 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) |
| 198 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvoke(DispatcherPriority.Background,new Action(NotifyFilesChanged)) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(NotifyFilesChanged) |
| 201 | assignment | 값을 대상에 대입합니다: _synchronizationText = "자동 갱신 연결 확인 필요 · 새로고침 사용 가능 · " + e.Message |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 201 | catch | 지정 예외를 처리합니다: catch (Exception e) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnableAutomaticUpdates"]
 N0["L194 if"]
 M -->|포함| N0
 N1["L195 try"]
 M -->|포함| N1
 N2["L198 if"]
 N1 -->|포함| N2
 N3["L201 catch"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisableAutomaticUpdates` · L204–204

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L204-L204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L209-L209) | DisableAutomaticUpdates | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L147-L147) | ManualInspection.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L197-L197) | c.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L206-L206) | c.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L44-L44) | c.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L60-L60) | c.DisableAutomaticUpdates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 204 | .Dispose | resolved | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Dispose() · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:63 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 204 | assignment | 값을 대상에 대입합니다: _updateMonitor = null |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Retire` · L206–214

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:206–214](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L206-L214)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.Retire() |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L31-L31) | ManualInspection.Retire | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 209 | DisableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |
| 212 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 213 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1999 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 208 | assignment | 값을 대상에 대입합니다: _retired = true |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisableAutomaticUpdates() |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 212 | try | 예외 처리 범위입니다: try |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("recipe change cancellation", error) |
| 213 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Retire"]
 N0["L212 try"]
 M -->|포함| N0
 N1["L213 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifyFilesChanged` · L221–224

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:221–224](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L221-L224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// Retain unknown external writes until tab entry/Refresh. Received already publishes our own
    /// measurement, so a delayed file callback must not read every result or final-offset map again.
    /// No CSV is deleted and no operation-time safety check is bypassed.
    /// </summary>
````

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L65-L65) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L67-L67) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L89-L89) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L98-L98) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L100-L100) | c2.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L107-L107) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L108-L108) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L115-L115) | c.NotifyFilesChanged | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 221 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2010 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { if(_backend==_production) _fileChangeVersion++; }) |
| 223 | if | 조건에 따라 분기합니다: if (_backend==_production) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NotifyFilesChanged"]
 N0["L223 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifyExternalReviewChangedAsync` · L227–228

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:227–228](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L227-L228)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Legacy Review completion notification. Reads saved results/offsets; never starts motion or applies a candidate.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:560–560](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L560-L560) | ManualInspection.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L14-L14) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L21-L21) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L28-L28) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L37-L37) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L45-L45) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L53-L53) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L56-L56) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L62-L62) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L69-L69) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L76-L76) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L82-L82) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L103-L103) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L109-L109) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L110-L110) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L117-L117) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L125-L125) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L134-L134) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L135-L135) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L143-L143) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L153-L153) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L154-L154) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L161-L161) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L162-L162) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L170-L170) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L170-L170) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L172-L172) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L80-L80) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L83-L83) | c.NotifyExternalReviewChangedAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 228 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:351 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync(cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SameSavedFrame` · L230–231

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:230–231](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L230-L231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| saved | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L236-L236) | SameSavedFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1938–1938](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1938-L1938) | SameSavedFrame | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AcceptFinalOffsets` · L233–251

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:233–251](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L233-L251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.AcceptFinalOffsets(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| saved | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 236 | SameSavedFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:230 |
| 236 | saved.ValuesByPointKey.Any | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.Any<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 237 | _source.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 237 | saved.ValuesByPointKey.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.ContainsKey(string) |
| 238 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 241 | new ReadOnlyDictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 241 | saved.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 242 | saved.InitializedOffsetKeys.ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 242 | saved.AppliedPointKeys.ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 244 | new ReadOnlyDictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>) |
| 244 | saved.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.UI.Views.CManualInspectionUiOffset>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.UI.Views.CManualInspectionUiOffset>, System.Collections.Generic.IEqualityComparer<string>?) |
| 245 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:30 |
| 246 | _source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 247 | saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))))).ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 247 | saved.ValuesByPointKey.Keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 247 | saved.InitializedOffsetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 247 | pointOffsetKeys.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<string, string>.GetValueOrDefault<string, string>(string) |
| 248 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 248 | key.Split('/').Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 248 | key.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 248 | part.StartsWith | resolved | bool string.StartsWith(char) |
| 248 | part.StartsWith | resolved | bool string.StartsWith(char) |
| 249 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 250 | .ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 235 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 235 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="이 연결은 별도 최종 저장 보정 조회를 제공하지 않습니다." |
| 235 | if | 조건에 따라 분기합니다: if (saved is null) |
| 235 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameSavedFrame(_source.Context,saved) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.Any(pair=>!pair.Value.IsFinite) |
| 236 | if | 조건에 따라 분기합니다: if (_source is null &#124;&#124; !SameSavedFrame(_source.Context,saved) &#124;&#124; saved.ValuesByPointKey.Any(pair=>!pair.Value.IsFinite) &#124;&#124; _source.Points.Any(point=>!saved.ValuesByPointKey.ContainsKey(point.Key))) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Any(point=>!saved.ValuesByPointKey.ContainsKey(point.Key)) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.ContainsKey(point.Key) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("최종 저장 보정의 모델·회차·좌표·전체 위치가 현재 작업과 다릅니다.") |
| 238 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("최종 저장 보정의 모델·회차·좌표·전체 위치가 현재 작업과 다릅니다."); |
| 239 | assignment | 값을 대상에 대입합니다: _finalOffsets=saved with { ValuesByPointKey=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal)), InitializedOffsetKeys=saved.InitializedOffse |
| 241 | assignment | 값을 대상에 대입합니다: ValuesByPointKey=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal)) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal)) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal) |
| 242 | assignment | 값을 대상에 대입합니다: InitializedOffsetKeys=saved.InitializedOffsetKeys.ToFrozenSet(StringComparer.Ordinal) |
| 242 | assignment | 값을 대상에 대입합니다: AppliedPointKeys=saved.AppliedPointKeys.ToFrozenSet(StringComparer.Ordinal) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.InitializedOffsetKeys.ToFrozenSet(StringComparer.Ordinal) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.AppliedPointKeys.ToFrozenSet(StringComparer.Ordinal) |
| 244 | assignment | 값을 대상에 대입합니다: _finalUiPoints=new ReadOnlyDictionary<string,CManualInspectionUiOffset>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key, pair=>new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm),StringComparer.Ordinal)) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string,CManualInspectionUiOffset>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key, pair=>new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm),StringComparer.Ordinal)) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.ToDictionary(pair=>pair.Key, pair=>new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm),StringComparer.Ordinal) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.ToDictionary(point=>point.Key,point=>point.OffsetKey,StringComparer.Ordinal) |
| 246 | local-declaration | 지역 변수를 선언합니다: var pointOffsetKeys=_source.Points.ToDictionary(point=>point.Key,point=>point.OffsetKey,StringComparer.Ordinal); |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: pointOffsetKeys=_source.Points.ToDictionary(point=>point.Key,point=>point.OffsetKey,StringComparer.Ordinal) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pointOffsetKeys.GetValueOrDefault(key) |
| 247 | assignment | 값을 대상에 대입합니다: _finalInitializedPointKeys=saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))))).ToFrozenSe… |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))))) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S')))) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S')) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Split('/') |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: part.StartsWith('C') |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: part.StartsWith('S') |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(saved.FilePath) |
| 249 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus=string.IsNullOrWhiteSpace(saved.FilePath)?"저장된 측정 보정 파일 없음 · 미적용 위치는 값 없음" : $"최종 저장 {saved.SavedAt?.ToLocalTime():MM-dd HH:mm:ss} · {saved.RowCount:N0}행 · Init {saved.InitializedRowCount:N0}행 · 미저장 작업 제외" |
| 249 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(saved.FilePath)?"저장된 측정 보정 파일 없음 · 미적용 위치는 값 없음" : $"최종 저장 {saved.SavedAt?.ToLocalTime():MM-dd HH:mm:ss} · {saved.RowCount:N0}행 · Init {saved.InitializedRowCount:N0}행 · 미저장 작업 제외" |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToLocalTime() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AcceptFinalOffsets"]
 N0["L235 if"]
 M -->|포함| N0
 N1["L236 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshFinalOffsets` · L253–299

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:253–299](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L253-L299)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |
| waitForFresh | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L171-L171) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L342-L342) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L367-L367) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:670–670](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L670-L670) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:762–762](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L762-L762) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:937–937](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L937-L937) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1064–1064](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1064-L1064) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1406–1406](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1406-L1406) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1429–1429](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1429-L1429) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1578–1578](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1578-L1578) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1613–1613](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1613-L1613) | RefreshFinalOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 256 | _finalOffsetReadGate.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 271 | backend.ReadSavedOffsetSnapshotAsync | candidate | OverloadResolutionFailure |
| 272 | CurrentFrame | resolved | bool CurrentFrame() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:267 |
| 273 | AcceptFinalOffsets | candidate | OverloadResolutionFailure |
| 278 | CurrentFrame | resolved | bool CurrentFrame() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:267 |
| 283 | CurrentFrame | resolved | bool CurrentFrame() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:267 |
| 291 | VerifyLastSavedOffsets | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.VerifyLastSavedOffsets() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:309 |
| 294 | _finalOffsetReadGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 295 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 296 | ScheduleFinalOffsetFollowup | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:332 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 255 | if | 조건에 따라 분기합니다: if (_source is null) |
| 255 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 256 | await | 비동기 완료를 기다립니다: await _finalOffsetReadGate.WaitAsync(waitForFresh?Timeout.Infinite:0,token) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.WaitAsync(waitForFresh?Timeout.Infinite:0,token) |
| 256 | conditional-expression | 조건에 따라 결과식을 선택합니다: waitForFresh?Timeout.Infinite:0 |
| 256 | if | 조건에 따라 분기합니다: if (!await _finalOffsetReadGate.WaitAsync(waitForFresh?Timeout.Infinite:0,token)) |
| 257 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=true |
| 257 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 258 | local-declaration | 지역 변수를 선언합니다: var publishCancelledRead=false; |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: publishCancelledRead=false |
| 259 | try | 예외 처리 범위입니다: try |
| 263 | variable-initializer | 변수의 초기값을 지정합니다: attempt=0 |
| 263 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt=0; attempt<2; attempt++) |
| 265 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 266 | local-declaration | 지역 변수를 선언합니다: var source=_source; |
| 266 | local-declaration | 지역 변수를 선언합니다: var backend=_backend; |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: source=_source |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: backend=_backend |
| 269 | try | 예외 처리 범위입니다: try |
| 271 | await | 비동기 완료를 기다립니다: await backend.ReadSavedOffsetSnapshotAsync(source,token) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.ReadSavedOffsetSnapshotAsync(source,token) |
| 271 | local-declaration | 지역 변수를 선언합니다: var saved=await backend.ReadSavedOffsetSnapshotAsync(source,token); |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: saved=await backend.ReadSavedOffsetSnapshotAsync(source,token) |
| 272 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentFrame() |
| 272 | if | 조건에 따라 분기합니다: if (!CurrentFrame()) |
| 272 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcceptFinalOffsets(saved) |
| 275 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 277 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 278 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 278 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="최종 저장 보정 확인 중지 · 다시 확인하세요." |
| 278 | assignment | 값을 대상에 대입합니다: publishCancelledRead=true |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentFrame() |
| 278 | if | 조건에 따라 분기합니다: if (CurrentFrame()) |
| 279 | throw | 예외를 발생/전달합니다: throw; |
| 281 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 283 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentFrame() |
| 283 | if | 조건에 따라 분기합니다: if (!CurrentFrame()) |
| 283 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 284 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 284 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="최종 저장 보정 확인 실패 · "+error.Message |
| 286 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 286 | if | 조건에 따라 분기합니다: if (!_finalOffsetReadQueued) |
| 289 | finally | 종료 정리 구간입니다: finally |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VerifyLastSavedOffsets() |
| 291 | try | 예외 처리 범위입니다: try |
| 292 | finally | 종료 정리 구간입니다: finally |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.Release() |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 295 | if | 조건에 따라 분기합니다: if (publishCancelledRead) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleFinalOffsetFollowup() |
| 296 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshFinalOffsets"]
 N0["L255 if"]
 M -->|포함| N0
 N1["L256 if"]
 M -->|포함| N1
 N2["L259 try"]
 M -->|포함| N2
 N3["L263 for"]
 N2 -->|포함| N3
 N4["L269 try"]
 N3 -->|포함| N4
 N5["L272 if"]
 N4 -->|포함| N5
 N6["L275 catch"]
 N4 -->|포함| N6
 N7["L278 if"]
 N6 -->|포함| N7
 N8["L281 catch"]
 N4 -->|포함| N8
 N9["L283 if"]
 N8 -->|포함| N9
 N10["L286 if"]
 N3 -->|포함| N10
 N11["L289 finally"]
 N2 -->|포함| N11
 N12["L291 try"]
 N11 -->|포함| N12
 N13["L292 finally"]
 N12 -->|포함| N13
 N14["L295 if"]
 N13 -->|포함| N14
 N15["L296 else"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CurrentFrame` · L267–268

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:267–268](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L267-L268)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool CurrentFrame() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:272–272](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L272-L272) | CurrentFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L278-L278) | CurrentFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:283–283](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L283-L283) | CurrentFrame | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasCurrentSaveConfirmation` · L301–303

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:301–303](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L301-L303)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasCurrentSaveConfirmation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginSaveConfirmation` · L304–308

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:304–308](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L304-L308)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1405–1405](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1405-L1405) | BeginSaveConfirmation | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1428–1428](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1428-L1428) | BeginSaveConfirmation | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 306 | assignment | 값을 대상에 대입합니다: _lastSavedContext=_engine.Context |
| 307 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode="PENDING" |
| 307 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText="CSV 저장됨 · 재확인 중" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `VerifyLastSavedOffsets` · L309–329

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:309–329](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L309-L329)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.VerifyLastSavedOffsets() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:291–291](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L291-L291) | VerifyLastSavedOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 314 | _finalOffsetStatus.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 321 | _engine.Points.Select(p=>p.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 321 | _engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 322 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 324 | values.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.All<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 324 | final.ValuesByPointKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 325 | Math.Abs | resolved | double System.Math.Abs(double) |
| 325 | Math.Abs | resolved | double System.Math.Abs(double) |
| 326 | initialized.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 326 | final.InitializedOffsetKeys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 311 | if | 조건에 따라 분기합니다: if (!HasCurrentSaveConfirmation) |
| 311 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 312 | if | 조건에 따라 분기합니다: if (_finalOffsets is not { } final) |
| 314 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode=_finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal)?"UNSUPPORTED":"READ_FAILED" |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal) |
| 314 | conditional-expression | 조건에 따라 결과식을 선택합니다: _finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal)?"UNSUPPORTED":"READ_FAILED" |
| 315 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText=_lastSaveVerificationCode=="UNSUPPORTED"?"CSV 저장됨 · 조회 미지원":"CSV 저장됨 · 재확인 실패" |
| 315 | conditional-expression | 조건에 따라 결과식을 선택합니다: _lastSaveVerificationCode=="UNSUPPORTED"?"CSV 저장됨 · 조회 미지원":"CSV 저장됨 · 재확인 실패" |
| 316 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 318 | if | 조건에 따라 분기합니다: if (final.RevisionId!=_lastSavedContext!.RevisionId) |
| 319 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode="SUPERSEDED" |
| 319 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText="CSV 저장됨 · 최신값 변경" |
| 319 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 320 | local-declaration | 지역 변수를 선언합니다: var values=_engine.ActiveOffsets; |
| 320 | variable-initializer | 변수의 초기값을 지정합니다: values=_engine.ActiveOffsets |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.OffsetKey) |
| 321 | local-declaration | 지역 변수를 선언합니다: var offsets=_engine.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 321 | variable-initializer | 변수의 초기값을 지정합니다: offsets=_engine.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 322 | local-declaration | 지역 변수를 선언합니다: var initialized=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal); |
| 322 | variable-initializer | 변수의 초기값을 지정합니다: initialized=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 323 | local-declaration | 지역 변수를 선언합니다: var same=_engine.Context?.RevisionId==_lastSavedContext.RevisionId && values.All(p=>final.ValuesByPointKey.TryGetValue(p.Key,out var actual) && Math.Abs(p.Value.XUm-actual.XUm)<=1e-7 && Math.Abs(p.Value.YUm-actual.YUm)<=1e-7) && i |
| 323 | variable-initializer | 변수의 초기값을 지정합니다: same=_engine.Context?.RevisionId==_lastSavedContext.RevisionId && values.All(p=>final.ValuesByPointKey.TryGetValue(p.Key,out var actual) && Math.Abs(p.Value.XUm-actual.XUm)<=1e-7 && Math.Abs(p.Value.YUm-actual.YUm)<=1e-7) && initi |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.ValuesByPointKey.TryGetValue(p.Key,out var actual) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.All(p=>final.ValuesByPointKey.TryGetValue(p.Key,out var actual) && Math.Abs(p.Value.XUm-actual.XUm)<=1e-7 && Math.Abs(p.Value.YUm-actual.YUm)<=1e-7) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.Value.XUm-actual.XUm) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.Value.YUm-actual.YUm) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.SetEquals(final.InitializedOffsetKeys.Where(offsets.Contains)) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.InitializedOffsetKeys.Where(offsets.Contains) |
| 327 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode=same?"VERIFIED":"MISMATCH" |
| 327 | conditional-expression | 조건에 따라 결과식을 선택합니다: same?"VERIFIED":"MISMATCH" |
| 328 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText=same?"저장·CSV 확인 완료":"CSV 저장됨 · 내용 불일치" |
| 328 | conditional-expression | 조건에 따라 결과식을 선택합니다: same?"저장·CSV 확인 완료":"CSV 저장됨 · 내용 불일치" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["VerifyLastSavedOffsets"]
 N0["L311 if"]
 M -->|포함| N0
 N1["L312 if"]
 M -->|포함| N1
 N2["L318 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SaveConfirmationSuffix` · L330–330

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:330–330](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L330-L330)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController.SaveConfirmationSuffix |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 330 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation ? " · "+_lastSaveVerificationText : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScheduleFinalOffsetFollowup` · L332–345

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:332–345](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L332-L345)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:296–296](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L296-L296) | ScheduleFinalOffsetFollowup | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1601–1601](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1601-L1601) | ScheduleFinalOffsetFollowup | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635–1635](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1635-L1635) | ScheduleFinalOffsetFollowup | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 338 | dispatcher.BeginInvoke | unresolved | None |
| 338 | new Action | unresolved | None |
| 342 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |
| 342 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 334 | if | 조건에 따라 분기합니다: if (!_finalOffsetReadQueued &#124;&#124; _finalOffsetFollowupScheduled) |
| 334 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 335 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 336 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 336 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) |
| 336 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 337 | assignment | 값을 대상에 대입합니다: _finalOffsetFollowupScheduled=true |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvoke(DispatcherPriority.Background,new Action(async()=> { _finalOffsetFollowupScheduled=false; if(!_finalOffsetReadQueued) return; try { await RefreshFinalOffsets(CancellationToken.None);Publish(reusePo… |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(async()=> { _finalOffsetFollowupScheduled=false; if(!_finalOffsetReadQueued) return; try { await RefreshFinalOffsets(CancellationToken.None);Publish(reusePoints:true); } catch(OperationCanceledException) { _fi… |
| 340 | assignment | 값을 대상에 대입합니다: _finalOffsetFollowupScheduled=false |
| 341 | if | 조건에 따라 분기합니다: if (!_finalOffsetReadQueued) |
| 341 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 342 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(CancellationToken.None) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(CancellationToken.None) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 342 | try | 예외 처리 범위입니다: try |
| 343 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 343 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScheduleFinalOffsetFollowup"]
 N0["L334 if"]
 M -->|포함| N0
 N1["L336 if"]
 M -->|포함| N1
 N2["L341 if"]
 M -->|포함| N2
 N3["L342 try"]
 M -->|포함| N3
 N4["L343 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SynchronizeExternalAsync` · L351–411

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:351–411](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L351-L411)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// Read-only refresh requested by another menu/file save or by tab activation. Do not reenter the
    /// mutable production adapter during motion/write, or replace pending work without confirmation.
    /// </summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L184-L184) | SynchronizeExternalAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L228-L228) | SynchronizeExternalAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L355-L355) | SynchronizeExternalAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:421–421](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L421-L421) | SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L15-L15) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L68-L68) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L97-L97) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L122-L122) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L126-L126) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L168-L168) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L180-L180) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L47-L47) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L63-L63) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L65-L65) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L77-L77) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L86-L86) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L90-L90) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L98-L98) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L108-L108) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L123-L123) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L134-L134) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L145-L145) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L156-L156) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L165-L165) | c.SynchronizeExternalAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | dispatcher.CheckAccess | unresolved | None |
| 355 | dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)).Task.Unwrap | unresolved | None |
| 355 | dispatcher.InvokeAsync | unresolved | None |
| 355 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:351 |
| 362 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 366 | BeginDataRefresh | resolved | System.IDisposable Drilling.UI.Menu.Menus.CManualInspectionController.BeginDataRefresh(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:102 |
| 367 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |
| 370 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 378 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 380 | _command.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 380 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 381 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 382 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 384 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 387 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:667 |
| 389 | DateTimeOffset.Now.ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 405 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1765 |
| 406 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 406 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 407 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 408 | .TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 408 | _command.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 409 | ScheduleQueuedSynchronization | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleQueuedSynchronization() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:413 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 353 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 353 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 354 | if | 조건에 따라 분기합니다: if (dispatcher is not null && !dispatcher.CheckAccess()) |
| 355 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)).Task.Unwrap() |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)).Task.Unwrap() |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync(cancellationToken) |
| 355 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 356 | if | 조건에 따라 분기합니다: if (_retired &#124;&#124; _source is null &#124;&#124; _backend != _production) |
| 356 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 358 | if | 조건에 따라 분기합니다: if (IsBusy &#124;&#124; _command.CurrentCount==0) |
| 360 | assignment | 값을 대상에 대입합니다: _syncPending=_syncQueued=true |
| 360 | assignment | 값을 대상에 대입합니다: _syncQueued=true |
| 361 | assignment | 값을 대상에 대입합니다: _synchronizationText="새 결과 확인 대기 · 화면 재진입 또는 새로고침에서 확인합니다." |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 362 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginDataRefresh(cancellationToken) |
| 366 | using-declaration | 정리할 자원을 선언합니다: using var refreshScope = BeginDataRefresh(cancellationToken); |
| 366 | variable-initializer | 변수의 초기값을 지정합니다: refreshScope = BeginDataRefresh(cancellationToken) |
| 367 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(cancellationToken) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(cancellationToken) |
| 368 | if | 조건에 따라 분기합니다: if (_retired) |
| 368 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 369 | if | 조건에 따라 분기합니다: if (_explicitResultView) |
| 370 | assignment | 값을 대상에 대입합니다: _synchronizationText = "선택한 파일 작업 유지 · 자동으로 다른 자료로 전환하지 않습니다. 원래 작업은 파일 메뉴에서 돌아가세요." |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 370 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 371 | assignment | 값을 대상에 대입합니다: _syncQueued = true |
| 372 | if | 조건에 따라 분기합니다: if (IsBusy &#124;&#124; _engine.HasIncompleteMeasurements &#124;&#124; _engine.Candidate is { State: not EN_MANUAL_CANDIDATE_STATE.Applied }) |
| 374 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 375 | assignment | 값을 대상에 대입합니다: _synchronizationText = IsBusy ? "새 결과 확인 대기 · 현재 동작 정리 후 갱신합니다." : _engine.HasIncompleteMeasurements ? "새 결과 확인 대기 · 미완료 측정은 보존했습니다. 잔여 측정을 먼저 완료하세요." : "새 결과 확인 대기 · 미적용 후보를 보존했습니다. 결과 새로고침에서 확인 후 갱신하세요." |
| 375 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsBusy ? "새 결과 확인 대기 · 현재 동작 정리 후 갱신합니다." : _engine.HasIncompleteMeasurements ? "새 결과 확인 대기 · 미완료 측정은 보존했습니다. 잔여 측정을 먼저 완료하세요." : "새 결과 확인 대기 · 미적용 후보를 보존했습니다. 결과 새로고침에서 확인 후 갱신하세요." |
| 376 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.HasIncompleteMeasurements ? "새 결과 확인 대기 · 미완료 측정은 보존했습니다. 잔여 측정을 먼저 완료하세요." : "새 결과 확인 대기 · 미적용 후보를 보존했습니다. 결과 새로고침에서 확인 후 갱신하세요." |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 378 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 380 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 380 | await | 비동기 완료를 기다립니다: await _command.WaitAsync(0, cancellationToken) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.WaitAsync(0, cancellationToken) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 380 | if | 조건에 따라 분기합니다: if (!await _command.WaitAsync(0, cancellationToken)) |
| 380 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 381 | assignment | 값을 대상에 대입합니다: _busy = true |
| 381 | assignment | 값을 대상에 대입합니다: _syncQueued = false |
| 381 | assignment | 값을 대상에 대입합니다: _idle = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("REFRESHING","최근 결과를 확인하는 중") |
| 383 | assignment | 값을 대상에 대입합니다: _stopRequestError = "" |
| 384 | assignment | 값을 대상에 대입합니다: _cancellation = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 385 | try | 예외 처리 범위입니다: try |
| 387 | await | 비동기 완료를 기다립니다: await LoadSource(null, _cancellation.Token, automatic: true) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(null, _cancellation.Token, automatic: true) |
| 388 | assignment | 값을 대상에 대입합니다: _syncPending = false |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Now.ToString("HH:mm:ss") |
| 389 | assignment | 값을 대상에 대입합니다: _synchronizationText = "최근 측정·활성 보정 동기화 " + DateTimeOffset.Now.ToString("HH:mm:ss") + " · 측정 없는 위치도 실제 적용값으로 Level 표시" |
| 392 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 394 | assignment | 값을 대상에 대입합니다: _source = _source with { ReadOnly = true } |
| 394 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 394 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 395 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 395 | assignment | 값을 대상에 대입합니다: _synchronizationText = "동기화 중지 · 다음 동작 때 현재 모델 기준을 다시 연결합니다." |
| 396 | throw | 예외를 발생/전달합니다: throw; |
| 398 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 400 | assignment | 값을 대상에 대입합니다: _source = _source with { ReadOnly = true } |
| 400 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 400 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 401 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 401 | assignment | 값을 대상에 대입합니다: _synchronizationText = "동기화 확인 필요 · " + e.Message |
| 403 | finally | 종료 정리 구간입니다: finally |
| 405 | assignment | 값을 대상에 대입합니다: _persistence = "자동 보관 실패 · " + e.Message |
| 405 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 405 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 405 | try | 예외 처리 범위입니다: try |
| 406 | assignment | 값을 대상에 대입합니다: _busy = false |
| 406 | assignment | 값을 대상에 대입합니다: _cancellation = null |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("IDLE","",publish:false) |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 407 | try | 예외 처리 범위입니다: try |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .TrySetResult() |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.Release() |
| 408 | finally | 종료 정리 구간입니다: finally |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleQueuedSynchronization() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SynchronizeExternalAsync"]
 N0["L354 if"]
 M -->|포함| N0
 N1["L356 if"]
 M -->|포함| N1
 N2["L358 if"]
 M -->|포함| N2
 N3["L368 if"]
 M -->|포함| N3
 N4["L369 if"]
 M -->|포함| N4
 N5["L372 if"]
 M -->|포함| N5
 N6["L380 if"]
 M -->|포함| N6
 N7["L385 try"]
 M -->|포함| N7
 N8["L392 catch"]
 N7 -->|포함| N8
 N9["L394 if"]
 N8 -->|포함| N9
 N10["L398 catch"]
 N7 -->|포함| N10
 N11["L400 if"]
 N10 -->|포함| N11
 N12["L403 finally"]
 N7 -->|포함| N12
 N13["L405 catch"]
 N12 -->|포함| N13
 N14["L405 try"]
 N12 -->|포함| N14
 N15["L407 try"]
 N12 -->|포함| N15
 N16["L408 finally"]
 N15 -->|포함| N16
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScheduleQueuedSynchronization` · L413–424

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:413–424](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L413-L424)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleQueuedSynchronization() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L409-L409) | ScheduleQueuedSynchronization | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 419 | dispatcher.BeginInvoke | unresolved | None |
| 419 | new Action | unresolved | None |
| 421 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:351 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 415 | if | 조건에 따라 분기합니다: if (!_syncQueued &#124;&#124; _engine.HasIncompleteMeasurements &#124;&#124; _engine.Candidate is { State: not EN_MANUAL_CANDIDATE_STATE.Applied }) |
| 416 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 417 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 417 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 418 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) |
| 418 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvoke(DispatcherPriority.Background, new Action(async () => { try { await SynchronizeExternalAsync(); } catch (OperationCanceledException) { } })) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(async () => { try { await SynchronizeExternalAsync(); } catch (OperationCanceledException) { } }) |
| 421 | await | 비동기 완료를 기다립니다: await SynchronizeExternalAsync() |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync() |
| 421 | try | 예외 처리 범위입니다: try |
| 422 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScheduleQueuedSynchronization"]
 N0["L415 if"]
 M -->|포함| N0
 N1["L418 if"]
 M -->|포함| N1
 N2["L421 try"]
 M -->|포함| N2
 N3["L422 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAsync` · L426–665

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:426–665](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L426-L665)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:187–188](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L187-L188) | ExecuteAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:431–431](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L431-L431) | ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L16-L16) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L17-L17) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L34-L34) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L23-L23) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L20-L20) | controller.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs#L82-L82) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L16-L16) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L158-L158) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L28-L28) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L289-L289) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:350–350](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L350-L350) | c.ExecuteAsync | False |
| [tests/ManualInspection/PerformanceHarness/Program.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/PerformanceHarness/Program.cs#L69-L69) | controller.ExecuteAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 430 | dispatcher.CheckAccess | unresolved | None |
| 431 | dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)).Task.Unwrap | unresolved | None |
| 431 | dispatcher.InvokeAsync | unresolved | None |
| 431 | ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:426 |
| 432 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 433 | RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1435 |
| 435 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 436 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 437 | _command.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 437 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 438 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 451 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 456 | BeginDataRefresh | resolved | System.IDisposable Drilling.UI.Menu.Menus.CManualInspectionController.BeginDataRefresh(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:102 |
| 458 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 461 | YieldToPresentation | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1794 |
| 472 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 475 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 479 | ReturnToPreviousWorkspace | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:843 |
| 480 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:667 |
| 483 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:667 |
| 485 | ReturnToPreviousWorkspace | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:843 |
| 487 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 488 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:667 |
| 490 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 492 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 494 | new CManualInspectionReplayBackend | candidate | OverloadResolutionFailure |
| 495 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:667 |
| 496 | ImportSession | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ImportSession(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1490 |
| 497 | ExportSession | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportSession(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1515 |
| 498 | ExportCsv | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCsv(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1524 |
| 500 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 501 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 504 | InitializeOffsets | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.InitializeOffsets(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1170 |
| 506 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 507 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 507 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 508 | Apply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1365 |
| 519 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 519 | beforeInit.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 519 | beforeInit.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 521 | actual.Values.All | unresolved | None |
| 521 | beforeInit.ActiveValuesByPointKey.TryGetValue | candidate | OverloadResolutionFailure |
| 522 | (actual.StoredInitializedOffsetKeys??new HashSet<string>()).SetEquals | unresolved | None |
| 522 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 525 | _engine.RestoreSession | candidate | OverloadResolutionFailure |
| 530 | _engine.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:675 |
| 531 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:667 |
| 536 | _engine.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:675 |
| 539 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |
| 546 | _engine.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:675 |
| 549 | ExportOffsetBundle | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportOffsetBundle(string?, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1546 |
| 551 | ExportFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportFinalOffsets(string?, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1570 |
| 553 | ExportCurrentOffsetCsv | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCurrentOffsetCsv(string?, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1604 |
| 555 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 556 | RequireCurrentCell | resolved | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1193 |
| 557 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 560 | _backend.ImportOffsetBundleAsync | candidate | OverloadResolutionFailure |
| 561 | _engine.BuildScopedOffsetReplacementCandidate | candidate | OverloadResolutionFailure |
| 562 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 563 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 565 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 566 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 570 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 570 | _engine.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:493 |
| 572 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 573 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 574 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 577 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 581 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 582 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1275 |
| 586 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 587 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1275 |
| 591 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1275 |
| 592 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1275 |
| 594 | RecalculateResultOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1310 |
| 596 | RecalculateResultOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1310 |
| 598 | Restore | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1412 |
| 599 | Restore | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1412 |
| 601 | CopyReference | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.CopyReference(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1207 |
| 603 | ForceMeasurement | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ForceMeasurement(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1260 |
| 605 | StageOffsetValue | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StageOffsetValue(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1234 |
| 607 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 607 | _engine.UndoReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UndoReferenceCopy() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:857 |
| 609 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 610 | _engine.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:220 |
| 610 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 610 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 611 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 612 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 616 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 618 | UpdateLevels | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1460 |
| 619 | ShowPoint | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowPoint(string?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1472 |
| 619 | request.Keys.FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 622 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 623 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 624 | _backend.ReadCurrentPositionAsync | candidate | OverloadResolutionFailure |
| 625 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 626 | _source!.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 627 | double.IsFinite | candidate | OverloadResolutionFailure |
| 627 | double.IsFinite | candidate | OverloadResolutionFailure |
| 628 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 636 | Run | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Run(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1068 |
| 637 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 653 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1765 |
| 654 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 654 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 657 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 658 | _report | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 659 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1999 |
| 661 | .TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 661 | _command.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 429 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 429 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 430 | if | 조건에 따라 분기합니다: if (dispatcher is not null && !dispatcher.CheckAccess()) |
| 431 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)).Task.Unwrap() |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)).Task.Unwrap() |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAsync(action, request, cancellationToken) |
| 431 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe가 변경되었습니다. 검사 화면을 다시 열어 주세요.") |
| 432 | if | 조건에 따라 분기합니다: if (_retired) |
| 432 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe가 변경되었습니다. 검사 화면을 다시 열어 주세요."); |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequestStop() |
| 433 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 433 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 434 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이동 후 측정 및 보정은 제공하지 않습니다. 이동 후 측정한 뒤 일괄 보정을 사용하세요.") |
| 435 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이동 후 측정 및 보정은 제공하지 않습니다. 이동 후 측정한 뒤 일괄 보정을 사용하세요."); |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("선택/확인 뒤 작업 기준이 바뀌었습니다. 현재 화면에서 다시 요청하세요.") |
| 436 | if | 조건에 따라 분기합니다: if (request.ExpectedVersion != Snapshot.Version) |
| 436 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("선택/확인 뒤 작업 기준이 바뀌었습니다. 현재 화면에서 다시 요청하세요."); |
| 437 | await | 비동기 완료를 기다립니다: await _command.WaitAsync(0, cancellationToken) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.WaitAsync(0, cancellationToken) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("다른 작업이 진행 중입니다.") |
| 437 | if | 조건에 따라 분기합니다: if (!await _command.WaitAsync(0, cancellationToken)) |
| 437 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("다른 작업이 진행 중입니다."); |
| 438 | assignment | 값을 대상에 대입합니다: _busy = true |
| 438 | assignment | 값을 대상에 대입합니다: _idle = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 439 | assignment | 값을 대상에 대입합니다: _stopRequestError = "" |
| 442 | assignment | 값을 대상에 대입합니다: _waitForControlStop = action is EN_MANUAL_INSPECTION_UI_ACTION.Move or EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure or EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect or EN_MANUAL_INSPECTION_UI_ACTION.Measure or EN_MANUAL_INSPECTI |
| 450 | assignment | 값을 대상에 대입합니다: _waitForControlStop &#124;= action==EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition |
| 451 | assignment | 값을 대상에 대입합니다: _cancellation = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 452 | local-declaration | 지역 변수를 선언합니다: var token = _cancellation.Token; |
| 452 | variable-initializer | 변수의 초기값을 지정합니다: token = _cancellation.Token |
| 453 | conditional-expression | 조건에 따라 결과식을 선택합니다: action is EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe or EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile or EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace or EN_MANUAL_INSPECT |
| 453 | using-declaration | 정리할 자원을 선언합니다: using var refreshScope = action is EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe or EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile or EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorks |
| 453 | variable-initializer | 변수의 초기값을 지정합니다: refreshScope = action is EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe or EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile or EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace or EN |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginDataRefresh(token) |
| 457 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=false |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("PREPARING","작업 기준을 확인하는 중") |
| 459 | try | 예외 처리 범위입니다: try |
| 461 | await | 비동기 완료를 기다립니다: await YieldToPresentation() |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: YieldToPresentation() |
| 462 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit && action is not (EN_MANUAL_INSPECTION_UI_ACTION.Validate or EN_MANUAL_INSPECTION_UI_ACTION.Apply or EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit or EN_MANUAL_INSPECTION_UI_ACTION.UpdateLi…) |
| 471 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell의 Offset은 아직 저장 전입니다. 현재 Cell 일괄 보정으로 저장하거나 편집 취소 후 이동·측정·파일 전환하세요.") |
| 472 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell의 Offset은 아직 저장 전입니다. 현재 Cell 일괄 보정으로 저장하거나 편집 취소 후 이동·측정·파일 전환하세요."); |
| 474 | if | 조건에 따라 분기합니다: if (action is not (EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint or EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv or EN_MANUAL_INSPECTION_UI_ACTION.ExportSession)) |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 476 | switch | 값에 따라 분기합니다: switch (action) |
| 478 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe: |
| 479 | await | 비동기 완료를 기다립니다: await ReturnToPreviousWorkspace(token) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReturnToPreviousWorkspace(token) |
| 479 | if | 조건에 따라 분기합니다: if (_previousWorkspace is not null) |
| 480 | await | 비동기 완료를 기다립니다: await LoadSource(null, token) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(null, token) |
| 480 | else | 앞 조건이 거짓인 경로입니다: else |
| 481 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 482 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Refresh: |
| 483 | await | 비동기 완료를 기다립니다: await LoadSource(_explicitResultView ? _source?.SourcePath : null, token, preserveFileWork:_explicitResultView) |
| 483 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(_explicitResultView ? _source?.SourcePath : null, token, preserveFileWork:_explicitResultView) |
| 483 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView ? _source?.SourcePath : null |
| 484 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace: |
| 485 | await | 비동기 완료를 기다립니다: await ReturnToPreviousWorkspace(token) |
| 485 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReturnToPreviousWorkspace(token) |
| 486 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile: |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(false, "csv") |
| 487 | local-declaration | 지역 변수를 선언합니다: var result = request.ResultPath ?? ChooseFile(false, "csv"); |
| 487 | variable-initializer | 변수의 초기값을 지정합니다: result = request.ResultPath ?? ChooseFile(false, "csv") |
| 488 | await | 비동기 완료를 기다립니다: await LoadSource(result, token) |
| 488 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(result, token) |
| 488 | if | 조건에 따라 분기합니다: if (result is not null) |
| 489 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation: |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("실제 설비 모드에서는 SIM 예제를 열 수 없습니다.") |
| 490 | if | 조건에 따라 분기합니다: if (!_production.IsSimulation) |
| 490 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("실제 설비 모드에서는 SIM 예제를 열 수 없습니다."); |
| 491 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements && _backend == _production) |
| 492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("실제 작업의 잔여 측정을 예제로 덮을 수 없습니다.") |
| 492 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("실제 작업의 잔여 측정을 예제로 덮을 수 없습니다."); |
| 493 | assignment | 값을 대상에 대입합니다: _simulationScenario = request.Scenario |
| 494 | assignment | 값을 대상에 대입합니다: _backend = new CManualInspectionReplayBackend(_simulationScenario, _production.StateDirectory) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReplayBackend(_simulationScenario, _production.StateDirectory) |
| 495 | await | 비동기 완료를 기다립니다: await LoadSource(null, token, keepBackend: true) |
| 495 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(null, token, keepBackend: true) |
| 496 | await | 비동기 완료를 기다립니다: await ImportSession(token) |
| 496 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ImportSession(token) |
| 496 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ImportSession: |
| 497 | await | 비동기 완료를 기다립니다: await ExportSession(token) |
| 497 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportSession(token) |
| 497 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportSession: |
| 498 | await | 비동기 완료를 기다립니다: await ExportCsv(token) |
| 498 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCsv(token) |
| 498 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv: |
| 499 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets: |
| 500 | await | 비동기 완료를 기다립니다: await Current(token) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 501 | local-declaration | 지역 변수를 선언합니다: var beforeInit=_engine.CaptureSession(); |
| 501 | local-declaration | 지역 변수를 선언합니다: var beforeInitAllowManual=_allowManual; |
| 501 | local-declaration | 지역 변수를 선언합니다: var initPrepared=false; |
| 501 | variable-initializer | 변수의 초기값을 지정합니다: beforeInit=_engine.CaptureSession() |
| 501 | variable-initializer | 변수의 초기값을 지정합니다: beforeInitAllowManual=_allowManual |
| 501 | variable-initializer | 변수의 초기값을 지정합니다: initPrepared=false |
| 502 | try | 예외 처리 범위입니다: try |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeOffsets(request) |
| 505 | assignment | 값을 대상에 대입합니다: initPrepared=true |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 506 | local-declaration | 지역 변수를 선언합니다: var initialCheck=_engine.ValidateCandidate(false); |
| 506 | variable-initializer | 변수의 초기값을 지정합니다: initialCheck=_engine.ValidateCandidate(false) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset Init을 적용하지 않았습니다.\n"+string.Join("\n",initialCheck.Errors)) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",initialCheck.Errors) |
| 507 | if | 조건에 따라 분기합니다: if (!initialCheck.Ok) |
| 507 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset Init을 적용하지 않았습니다.\n"+string.Join("\n",initialCheck.Errors)); |
| 508 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 508 | await | 비동기 완료를 기다립니다: await Apply(token,sourceVerified:true) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(token,sourceVerified:true) |
| 509 | assignment | 값을 대상에 대입합니다: _status=$"Cell #{request.CurrentCellNo} Offset Init 저장 완료 · 최신 Review Offset 값 없음 · 다른 Cell·보호 Offset 유지"+SaveConfirmationSuffix |
| 511 | catch | 지정 예외를 처리합니다: catch  |
| 515 | if | 조건에 따라 분기합니다: if (initPrepared&&_engine.Context?.RevisionId==beforeInit.Context.RevisionId) |
| 517 | try | 예외 처리 범위입니다: try |
| 519 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,beforeInit.Points.Select(p=>p.Key).ToArray()) |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,beforeInit.Points.Select(p=>p.Key).ToArray()) |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beforeInit.Points.Select(p=>p.Key).ToArray() |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beforeInit.Points.Select(p=>p.Key) |
| 519 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source!.SourcePath:null |
| 519 | local-declaration | 지역 변수를 선언합니다: var actual=await _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,beforeInit.Points.Select(p=>p.Key).ToArray()); |
| 519 | variable-initializer | 변수의 초기값을 지정합니다: actual=await _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,beforeInit.Points.Select(p=>p.Key).ToArray()) |
| 520 | local-declaration | 지역 변수를 선언합니다: var same=actual.Context==beforeInit.Context&&actual.Values.Count==beforeInit.ActiveValuesByPointKey.Count &&actual.Values.All(pair=>beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value)&&value==pair.Value) &&(actua |
| 520 | variable-initializer | 변수의 초기값을 지정합니다: same=actual.Context==beforeInit.Context&&actual.Values.Count==beforeInit.ActiveValuesByPointKey.Count &&actual.Values.All(pair=>beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value)&&value==pair.Value) &&(actual.St |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Values.All(pair=>beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value)&&value==pair.Value) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (actual.StoredInitializedOffsetKeys??new HashSet<string>()).SetEquals(_engine.ActiveInitializedOffsetKeys) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 523 | if | 조건에 따라 분기합니다: if (same) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RestoreSession(beforeInit,actual.Context,actual.Points,actual.Values,actual.FieldEvaluator,actual.StoredInitializedOffsetKeys) |
| 526 | assignment | 값을 대상에 대입합니다: _allowManual=beforeInitAllowManual |
| 528 | else | 앞 조건이 거짓인 경로입니다: else |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CancelOffsetReplacement() |
| 531 | await | 비동기 완료를 기다립니다: await LoadSource(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,keepBackend:true) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,keepBackend:true) |
| 531 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source!.SourcePath:null |
| 534 | catch | 지정 예외를 처리합니다: catch (Exception recoveryError) |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CancelOffsetReplacement() |
| 536 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 537 | assignment | 값을 대상에 대입합니다: _source=_source with{ReadOnly=true} |
| 537 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 537 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 538 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset Init 저장 상태를 확인할 수 없습니다. 기존값으로 복원하지 않았습니다. 최신 활성 CSV를 다시 확인하세요.",recoveryError) |
| 539 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset Init 저장 상태를 확인할 수 없습니다. 기존값으로 복원하지 않았습니다. 최신 활성 CSV를 다시 확인하세요.",recoveryError); |
| 542 | throw | 예외를 발생/전달합니다: throw; |
| 544 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 545 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit: |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CancelOffsetReplacement() |
| 547 | assignment | 값을 대상에 대입합니다: _status="통합 Offset 편집을 취소했습니다. 실제 활성 보정과 원측정은 그대로입니다." |
| 547 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 548 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle: |
| 549 | await | 비동기 완료를 기다립니다: await ExportOffsetBundle(request.ResultPath,token) |
| 549 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportOffsetBundle(request.ResultPath,token) |
| 550 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportFinalOffsets: |
| 551 | await | 비동기 완료를 기다립니다: await ExportFinalOffsets(request.ResultPath,token) |
| 551 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportFinalOffsets(request.ResultPath,token) |
| 552 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv: |
| 553 | await | 비동기 완료를 기다립니다: await ExportCurrentOffsetCsv(request.ResultPath,token) |
| 553 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCurrentOffsetCsv(request.ResultPath,token) |
| 554 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle: |
| 555 | await | 비동기 완료를 기다립니다: await Current(token) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireCurrentCell(request.CurrentCellNo) |
| 556 | local-declaration | 지역 변수를 선언합니다: var importCell=RequireCurrentCell(request.CurrentCellNo); |
| 556 | variable-initializer | 변수의 초기값을 지정합니다: importCell=RequireCurrentCell(request.CurrentCellNo) |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(false,"offset") |
| 557 | local-declaration | 지역 변수를 선언합니다: var importPath=request.ResultPath??ChooseFile(false,"offset"); |
| 557 | variable-initializer | 변수의 초기값을 지정합니다: importPath=request.ResultPath??ChooseFile(false,"offset") |
| 558 | if | 조건에 따라 분기합니다: if (importPath is not null) |
| 560 | await | 비동기 완료를 기다립니다: await _backend.ImportOffsetBundleAsync(_source!,importPath,token) |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ImportOffsetBundleAsync(_source!,importPath,token) |
| 560 | local-declaration | 지역 변수를 선언합니다: var absolute=await _backend.ImportOffsetBundleAsync(_source!,importPath,token); |
| 560 | variable-initializer | 변수의 초기값을 지정합니다: absolute=await _backend.ImportOffsetBundleAsync(_source!,importPath,token) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildScopedOffsetReplacementCandidate(importCell,absolute,_backend.ImportedInitializedOffsetKeys, "현재 Cell 통합 Offset 파일 · 절대값 교체 · "+Path.GetFileName(importPath)) |
| 562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(importPath) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 563 | local-declaration | 지역 변수를 선언합니다: var importedCheck=_engine.ValidateCandidate(false); |
| 563 | variable-initializer | 변수의 초기값을 지정합니다: importedCheck=_engine.ValidateCandidate(false) |
| 564 | assignment | 값을 대상에 대입합니다: _status=importedCheck.Ok ? $"Cell #{importCell}의 Offset을 작업값으로 열었습니다. 현재 Cell 일괄 보정으로 저장하세요. 다른 Cell은 유지합니다." : "통합 Offset 파일 작업값 · 저장 검증 확인 필요: "+string.Join("\n",importedCheck.Errors) |
| 564 | conditional-expression | 조건에 따라 결과식을 선택합니다: importedCheck.Ok ? $"Cell #{importCell}의 Offset을 작업값으로 열었습니다. 현재 Cell 일괄 보정으로 저장하세요. 다른 Cell은 유지합니다." : "통합 Offset 파일 작업값 · 저장 검증 확인 필요: "+string.Join("\n",importedCheck.Errors) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",importedCheck.Errors) |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_backend.ImportedOffsetDescription) |
| 566 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _status+=" · "+_backend.ImportedOffsetDescription |
| 566 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(_backend.ImportedOffsetDescription)) |
| 568 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 569 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Calculate: |
| 570 | assignment | 값을 대상에 대입합니다: _status = "현재 측정편차의 교체 후보입니다. 현재 Cell 일괄 보정으로 저장하세요." |
| 570 | await | 비동기 완료를 기다립니다: await Current(token) |
| 570 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildMeasurementReplacementCandidate(request.Keys) |
| 571 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Validate: |
| 572 | assignment | 값을 대상에 대입합니다: _allowManual = request.AllowManual |
| 572 | await | 비동기 완료를 기다립니다: await Current(token) |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(_allowManual) |
| 573 | local-declaration | 지역 변수를 선언합니다: var check = _engine.ValidateCandidate(_allowManual); |
| 573 | variable-initializer | 변수의 초기값을 지정합니다: check = _engine.ValidateCandidate(_allowManual) |
| 574 | assignment | 값을 대상에 대입합니다: _status = check.Ok ? "현재 후보 검증 통과 · 아직 활성 보정에 저장하지 않았습니다." : string.Join("\n", check.Errors) |
| 574 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", check.Errors) |
| 574 | conditional-expression | 조건에 따라 결과식을 선택합니다: check.Ok ? "현재 후보 검증 통과 · 아직 활성 보정에 저장하지 않았습니다." : string.Join("\n", check.Errors) |
| 575 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Apply: |
| 576 | if | 조건에 따라 분기합니다: if (_engine.Candidate is {IsOffsetReplacement:false,IsMeasurementReplacement:false}) |
| 577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이전 누적 방식 후보는 이 화면에서 적용하지 않습니다. 현재 Cell 일괄 보정을 다시 요청하세요.") |
| 577 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이전 누적 방식 후보는 이 화면에서 적용하지 않습니다. 현재 Cell 일괄 보정을 다시 요청하세요."); |
| 578 | assignment | 값을 대상에 대입합니다: _allowManual = request.AllowManual |
| 579 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이전 모델 전체 초안입니다. 편집 취소 후 현재 Cell에서 다시 가져오거나 초기화하세요.") |
| 581 | if | 조건에 따라 분기합니다: if (_engine.Candidate!.ReplacementCellNo is null) |
| 581 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이전 모델 전체 초안입니다. 편집 취소 후 현재 Cell에서 다시 가져오거나 초기화하세요."); |
| 582 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 584 | else | 앞 조건이 거짓인 경로입니다: else |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell 일괄 보정을 사용하세요.") |
| 586 | if | 조건에 따라 분기합니다: if (_engine.Candidate is null) |
| 586 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell 일괄 보정을 사용하세요."); |
| 587 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 589 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 590 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets: |
| 591 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 591 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 592 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 592 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 592 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.BulkApply: |
| 593 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RecalculateOffsetsReplace: |
| 594 | await | 비동기 완료를 기다립니다: await RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Replace) |
| 594 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Replace) |
| 595 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RecalculateOffsetsAccumulate: |
| 596 | await | 비동기 완료를 기다립니다: await RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Accumulate) |
| 596 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Accumulate) |
| 597 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Rollback: |
| 598 | await | 비동기 완료를 기다립니다: await Restore(token,false) |
| 598 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Restore(token,false) |
| 598 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets: |
| 599 | await | 비동기 완료를 기다립니다: await Restore(token,true) |
| 599 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Restore(token,true) |
| 599 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets: |
| 600 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.CopyReference: |
| 601 | await | 비동기 완료를 기다립니다: await CopyReference(request,token) |
| 601 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CopyReference(request,token) |
| 602 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement: |
| 603 | await | 비동기 완료를 기다립니다: await ForceMeasurement(request,token) |
| 603 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ForceMeasurement(request,token) |
| 604 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.StageOffsetValue: |
| 605 | await | 비동기 완료를 기다립니다: await StageOffsetValue(request,token) |
| 605 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageOffsetValue(request,token) |
| 606 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UndoCopy: |
| 607 | assignment | 값을 대상에 대입합니다: _status = "직전 대표 복사만 취소했습니다." |
| 607 | await | 비동기 완료를 기다립니다: await Current(token) |
| 607 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.UndoReferenceCopy() |
| 608 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits: |
| 609 | await | 비동기 완료를 기다립니다: await Current(token) |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Δ 한계를 입력하세요.") |
| 610 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Δ 한계를 입력하세요.") |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.SetLimits(new(request.DeltaLimitUm ?? throw new InvalidOperationException("Δ 한계를 입력하세요."), request.TotalLimitUm ?? throw new InvalidOperationException("총량 한계를 입력하세요."), request.ScannerFieldMm ?? throw new Invalid… |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(request.DeltaLimitUm ?? throw new InvalidOperationException("Δ 한계를 입력하세요."), request.TotalLimitUm ?? throw new InvalidOperationException("총량 한계를 입력하세요."), request.ScannerFieldMm ?? throw new InvalidOperationException… |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("총량 한계를 입력하세요.") |
| 611 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("총량 한계를 입력하세요.") |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Field를 입력하세요.") |
| 612 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Field를 입력하세요.") |
| 613 | assignment | 값을 대상에 대입합니다: _status = "입력 편차·최종값 한계를 저장했습니다. 현재 Cell 일괄 보정에서 다시 검사합니다." |
| 613 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 614 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.SetAllowManual: |
| 615 | assignment | 값을 대상에 대입합니다: _allowManual = request.AllowManual |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(_allowManual) |
| 616 | if | 조건에 따라 분기합니다: if (_engine.Candidate is not null) |
| 617 | assignment | 값을 대상에 대입합니다: _status = _allowManual ? "사유가 기록된 MANUAL 후보도 검증합니다." : "MANUAL 후보의 활성 적용을 허용하지 않습니다." |
| 617 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 617 | conditional-expression | 조건에 따라 결과식을 선택합니다: _allowManual ? "사유가 기록된 MANUAL 후보도 검증합니다." : "MANUAL 후보의 활성 적용을 허용하지 않습니다." |
| 618 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateLevels(request) |
| 618 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels: |
| 619 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowPoint(request.FocusKey ?? request.Keys.FirstOrDefault()) |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.FirstOrDefault() |
| 619 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint: |
| 620 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition: |
| 621 | assignment | 값을 대상에 대입합니다: _stageX=_stageY=double.NaN |
| 621 | assignment | 값을 대상에 대입합니다: _stageY=double.NaN |
| 621 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 622 | await | 비동기 완료를 기다립니다: await Current(token) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("LOCATING","현재 위치를 확인하는 중") |
| 624 | await | 비동기 완료를 기다립니다: await _backend.ReadCurrentPositionAsync(_source!,token) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ReadCurrentPositionAsync(_source!,token) |
| 624 | local-declaration | 지역 변수를 선언합니다: var position=await _backend.ReadCurrentPositionAsync(_source!,token); |
| 624 | variable-initializer | 변수의 초기값을 지정합니다: position=await _backend.ReadCurrentPositionAsync(_source!,token) |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source!.Points.Any(p=>p.Key==currentKey&&!p.Masked) |
| 626 | if | 조건에 따라 분기합니다: if (position.PointKey is {} currentKey && (!_source!.Points.Any(p=>p.Key==currentKey&&!p.Masked) &#124;&#124; !double.IsFinite(position.ReviewXmm)&#124;&#124;!double.IsFinite(position.StageYmm))) |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position.ReviewXmm) |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position.StageYmm) |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 작업과 일치하지 않는 위치 응답입니다. 포인트를 표시하지 않았습니다.") |
| 628 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 작업과 일치하지 않는 위치 응답입니다. 포인트를 표시하지 않았습니다."); |
| 629 | assignment | 값을 대상에 대입합니다: _stageX=position.ReviewXmm |
| 629 | assignment | 값을 대상에 대입합니다: _stageY=position.StageYmm |
| 629 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=position.PointKey |
| 630 | assignment | 값을 대상에 대입합니다: _status=position.PointKey is null?"현재 위치와 일치하는 측정 포인트가 없습니다.":"현재 위치를 지도에 표시했습니다. 이동·측정·보정은 하지 않았습니다." |
| 630 | conditional-expression | 조건에 따라 결과식을 선택합니다: position.PointKey is null?"현재 위치와 일치하는 측정 포인트가 없습니다.":"현재 위치를 지도에 표시했습니다. 이동·측정·보정은 하지 않았습니다." |
| 631 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 632 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Move: |
| 633 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure: |
| 634 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Measure: |
| 635 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining: |
| 636 | await | 비동기 완료를 기다립니다: await Run(action, request, token) |
| 636 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(action, request, token) |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("지원하지 않는 Manual Inspection 동작입니다.") |
| 637 | case | 분기값/패턴의 구간입니다: default: |
| 637 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("지원하지 않는 Manual Inspection 동작입니다."); |
| 639 | assignment | 값을 대상에 대입합니다: _message = _status |
| 641 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 642 | assignment | 값을 대상에 대입합니다: _status = "중지했습니다. 미완료 위치는 잔여 재실행으로 측정하세요. 자동 보정은 재개하지 않습니다." + (_stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "") |
| 643 | assignment | 값을 대상에 대입합니다: _message = _status |
| 643 | conditional-expression | 조건에 따라 결과식을 선택합니다: _stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "" |
| 644 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 646 | if | 조건에 따라 분기합니다: if (action is EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe or EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile or EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 648 | assignment | 값을 대상에 대입합니다: _source = _source with { ReadOnly = true } |
| 648 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 648 | if | 조건에 따라 분기합니다: if (_source is not null && !_loadFailureRecovered) |
| 649 | assignment | 값을 대상에 대입합니다: _status = e.Message |
| 649 | assignment | 값을 대상에 대입합니다: _message = e.Message |
| 649 | throw | 예외를 발생/전달합니다: throw; |
| 651 | finally | 종료 정리 구간입니다: finally |
| 653 | assignment | 값을 대상에 대입합니다: _persistence = "자동 보관 실패 · " + e.Message |
| 653 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 653 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 653 | if | 조건에 따라 분기합니다: if (action!=EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 653 | try | 예외 처리 범위입니다: try |
| 654 | assignment | 값을 대상에 대입합니다: _busy = false |
| 654 | assignment | 값을 대상에 대입합니다: _waitForControlStop = false |
| 654 | assignment | 값을 대상에 대입합니다: _cancellation = null |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("IDLE","",publish:false) |
| 655 | try | 예외 처리 범위입니다: try |
| 657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _report(_status) |
| 658 | if | 조건에 따라 분기합니다: if (!_retired) |
| 658 | try | 예외 처리 범위입니다: try |
| 659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("status reporter", error) |
| 659 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .TrySetResult() |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.Release() |
| 661 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAsync"]
 N0["L430 if"]
 M -->|포함| N0
 N1["L432 if"]
 M -->|포함| N1
 N2["L433 if"]
 M -->|포함| N2
 N3["L434 if"]
 M -->|포함| N3
 N4["L436 if"]
 M -->|포함| N4
 N5["L437 if"]
 M -->|포함| N5
 N6["L459 try"]
 M -->|포함| N6
 N7["L462 if"]
 N6 -->|포함| N7
 N8["L474 if"]
 N6 -->|포함| N8
 N9["L476 switch"]
 N6 -->|포함| N9
 N10["L479 if"]
 N9 -->|포함| N10
 N11["L480 else"]
 N10 -->|포함| N11
 N12["L488 if"]
 N9 -->|포함| N12
 N13["L490 if"]
 N9 -->|포함| N13
 N14["L491 if"]
 N9 -->|포함| N14
 N15["L502 try"]
 N9 -->|포함| N15
 N16["L507 if"]
 N15 -->|포함| N16
 N17["L511 catch"]
 N15 -->|포함| N17
 N18["L515 if"]
 N17 -->|포함| N18
 N19["L517 try"]
 N18 -->|포함| N19
 N20["L523 if"]
 N19 -->|포함| N20
 N21["L528 else"]
 N20 -->|포함| N21
 N22["L534 catch"]
 N19 -->|포함| N22
 N23["L536 if"]
 N22 -->|포함| N23
 N24["L537 if"]
 N22 -->|포함| N24
 N25["L558 if"]
 N9 -->|포함| N25
 N26["L566 if"]
 N25 -->|포함| N26
 N27["L576 if"]
 N9 -->|포함| N27
 N28["L579 if"]
 N9 -->|포함| N28
 N29["L581 if"]
 N28 -->|포함| N29
 N30["L584 else"]
 N28 -->|포함| N30
 N31["L586 if"]
 N30 -->|포함| N31
 N32["L616 if"]
 N9 -->|포함| N32
 N33["L626 if"]
 N9 -->|포함| N33
 N34["L641 catch"]
 N6 -->|포함| N34
 N35["L644 catch"]
 N6 -->|포함| N35
 N36["L646 if"]
 N35 -->|포함| N36
 N37["L648 if"]
 N36 -->|포함| N37
 N38["L651 finally"]
 N6 -->|포함| N38
 N39["L653 catch"]
 N38 -->|포함| N39
 N40["L653 if"]
 N38 -->|포함| N40
 N41["L653 try"]
 N38 -->|포함| N41
 N42["L655 try"]
 N38 -->|포함| N42
 N43["L658 if"]
 N44 -->|포함| N43
 N44["L658 try"]
 N42 -->|포함| N44
 N45["L659 catch"]
 N44 -->|포함| N45
 N46["L661 finally"]
 N42 -->|포함| N46
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadSource` · L667–764

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:667–764](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L667-L764)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| keepBackend | bool | None | True / false |
| automatic | bool | None | True / false |
| preserveFileWork | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L387-L387) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:480–480](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L480-L480) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:483–483](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L483-L483) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:488–488](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L488-L488) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:495–495](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L495-L495) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:531–531](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L531-L531) | LoadSource | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 670 | OpenResultWorkspace | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.OpenResultWorkspace(string, System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:773 |
| 670 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |
| 672 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1800 |
| 672 | SessionPath | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1710 |
| 672 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 673 | SaveCapturedSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveCapturedSessionAsync(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1767 |
| 675 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 676 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 679 | SameFrame | candidate | OverloadResolutionFailure |
| 680 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 681 | SameFrame | candidate | OverloadResolutionFailure |
| 682 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1643 |
| 683 | _engine.Load | candidate | OverloadResolutionFailure |
| 685 | SameSavedFrame | candidate | OverloadResolutionFailure |
| 687 | SessionPath | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1710 |
| 688 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 696 | _engine.RestoreSession | candidate | OverloadResolutionFailure |
| 696 | ExpandSession | candidate | OverloadResolutionFailure |
| 699 | ReadSessionFileAsync | resolved | System.Threading.Tasks.Task<(byte[] Bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Bundle)> Drilling.UI.Menu.Menus.CManualInspectionController.ReadSessionFileAsync(string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1650 |
| 700 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 701 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 704 | verified.RestoreSession | candidate | OverloadResolutionFailure |
| 704 | ExpandSession | candidate | OverloadResolutionFailure |
| 711 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 711 | ArchiveOffsetDraft | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveOffsetDraft(byte[], string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1729 |
| 713 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1800 |
| 716 | verified.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 717 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 718 | verified.RestoreSession | candidate | OverloadResolutionFailure |
| 720 | verified.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:930 |
| 723 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1702 |
| 724 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1800 |
| 726 | _engine.MergeImportedObservations | candidate | OverloadResolutionFailure |
| 726 | next.ImportedResults.ToDictionary | unresolved | None |
| 736 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 743 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 747 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 748 | new IOException | resolved | System.IO.IOException.IOException(string?, System.Exception?) |
| 753 | _engine.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 754 | _displayedImports.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Clear() |
| 755 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 762 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 669 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered = false |
| 670 | await | 비동기 완료를 기다립니다: await OpenResultWorkspace(path, token,preserveFileWork) |
| 670 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenResultWorkspace(path, token,preserveFileWork) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 670 | if | 조건에 따라 분기합니다: if (path is not null) |
| 670 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 671 | local-declaration | 지역 변수를 선언합니다: var fileChangeAtStart=_fileChangeVersion; |
| 671 | variable-initializer | 변수의 초기값을 지정합니다: fileChangeAtStart=_fileChangeVersion |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(SessionPath()) |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPath() |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 672 | conditional-expression | 조건에 따라 결과식을 선택합니다: _source is not null && !IsOffsetDraftRecoveryBlocked(SessionPath()) ? _engine.CaptureSession() : null |
| 672 | local-declaration | 지역 변수를 선언합니다: var previous = _source is not null && !IsOffsetDraftRecoveryBlocked(SessionPath()) ? _engine.CaptureSession() : null; |
| 672 | variable-initializer | 변수의 초기값을 지정합니다: previous = _source is not null && !IsOffsetDraftRecoveryBlocked(SessionPath()) ? _engine.CaptureSession() : null |
| 673 | await | 비동기 완료를 기다립니다: await SaveCapturedSessionAsync(previous) |
| 673 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveCapturedSessionAsync(previous) |
| 673 | if | 조건에 따라 분기합니다: if (previous is not null) |
| 674 | assignment | 값을 대상에 대입합니다: _backend = _production |
| 674 | if | 조건에 따라 분기합니다: if (!keepBackend) |
| 675 | assignment | 값을 대상에 대입합니다: _status = "실제 Recipe·Setting·보정·측정 위치를 확인하는 중…" |
| 675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 676 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(path, token) |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(path, token) |
| 676 | local-declaration | 지역 변수를 선언합니다: var next = await _backend.LoadAsync(path, token); |
| 676 | variable-initializer | 변수의 초기값을 지정합니다: next = await _backend.LoadAsync(path, token) |
| 677 | if | 조건에 따라 분기합니다: if (automatic && _source is not null && !_source.ReadOnly && next.ObservationFingerprint.Length > 0 && next.ObservationFingerprint == _source.ObservationFingerprint && SameFrame(_source.Context, next.Context)) |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(_source.Context, next.Context) |
| 680 | assignment | 값을 대상에 대입합니다: _source = next |
| 680 | assignment | 값을 대상에 대입합니다: _loadedFileChangeVersion=fileChangeAtStart |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 680 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(previous.Context, next.Context) |
| 681 | local-declaration | 지역 변수를 선언합니다: var sameFrame = previous is not null && SameFrame(previous.Context, next.Context); |
| 681 | variable-initializer | 변수의 초기값을 지정합니다: sameFrame = previous is not null && SameFrame(previous.Context, next.Context) |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 682 | if | 조건에 따라 분기합니다: if (!automatic &#124;&#124; !sameFrame) |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Load(next.Context, next.Points, next.Values, next.Limits, next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 684 | assignment | 값을 대상에 대입합니다: _source = next |
| 684 | assignment | 값을 대상에 대입합니다: _allowManual = false |
| 684 | assignment | 값을 대상에 대입합니다: _explicitResultView = path is not null |
| 685 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameSavedFrame(next.Context,_finalOffsets) |
| 685 | if | 조건에 따라 분기합니다: if (_finalOffsets is not null && !SameSavedFrame(next.Context,_finalOffsets)) |
| 686 | assignment | 값을 대상에 대입합니다: _stageX = _stageY = double.NaN |
| 686 | assignment | 값을 대상에 대입합니다: _stageY = double.NaN |
| 686 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPath() |
| 687 | local-declaration | 지역 변수를 선언합니다: var saved = SessionPath(); |
| 687 | variable-initializer | 변수의 초기값을 지정합니다: saved = SessionPath() |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(saved) |
| 688 | if | 조건에 따라 분기합니다: if (path is null && (sameFrame &#124;&#124; System.IO.File.Exists(saved))) |
| 690 | local-declaration | 지역 변수를 선언합니다: var backingUpOffsetDraft = false; |
| 690 | variable-initializer | 변수의 초기값을 지정합니다: backingUpOffsetDraft = false |
| 691 | local-declaration | 지역 변수를 선언합니다: var deferredOffsetDraft = false; |
| 691 | variable-initializer | 변수의 초기값을 지정합니다: deferredOffsetDraft = false |
| 692 | local-declaration | 지역 변수를 선언합니다: var deferredIncomplete = false; |
| 692 | variable-initializer | 변수의 초기값을 지정합니다: deferredIncomplete = false |
| 693 | try | 예외 처리 범위입니다: try |
| 695 | if | 조건에 따라 분기합니다: if (sameFrame) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RestoreSession(ExpandSession(previous!, next), next.Context, next.Points, next.Values, next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(previous!, next) |
| 697 | else | 앞 조건이 거짓인 경로입니다: else |
| 699 | assignment | 값을 대상에 대입합니다: var (bytes, loaded) = await ReadSessionFileAsync(saved, token) |
| 699 | await | 비동기 완료를 기다립니다: await ReadSessionFileAsync(saved, token) |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSessionFileAsync(saved, token) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("빈 보관 자료") |
| 700 | local-declaration | 지역 변수를 선언합니다: var bundle = loaded ?? throw new InvalidDataException("빈 보관 자료"); |
| 700 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("빈 보관 자료") |
| 700 | variable-initializer | 변수의 초기값을 지정합니다: bundle = loaded ?? throw new InvalidDataException("빈 보관 자료") |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 701 | local-declaration | 지역 변수를 선언합니다: var verified=new CManualInspectionWorkspace(); |
| 701 | variable-initializer | 변수의 초기값을 지정합니다: verified=new CManualInspectionWorkspace() |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.RestoreSession(ExpandSession(bundle.Session,next),next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(bundle.Session,next) |
| 705 | assignment | 값을 대상에 대입합니다: deferredOffsetDraft=_backend is not CManualInspectionReplayBackend && verified.HasPendingOffsetEdit |
| 706 | assignment | 값을 대상에 대입합니다: deferredIncomplete=_backend is not CManualInspectionReplayBackend && verified.HasIncompleteMeasurements |
| 707 | if | 조건에 따라 분기합니다: if (deferredOffsetDraft &#124;&#124; deferredIncomplete) |
| 709 | assignment | 값을 대상에 대입합니다: backingUpOffsetDraft = true |
| 710 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredIncomplete ? deferredOffsetDraft ? "startup-workspace" : "incomplete-operation" : "offset-draft" |
| 710 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredOffsetDraft ? "startup-workspace" : "incomplete-operation" |
| 710 | local-declaration | 지역 변수를 선언합니다: var kind = deferredIncomplete ? deferredOffsetDraft ? "startup-workspace" : "incomplete-operation" : "offset-draft"; |
| 710 | variable-initializer | 변수의 초기값을 지정합니다: kind = deferredIncomplete ? deferredOffsetDraft ? "startup-workspace" : "incomplete-operation" : "offset-draft" |
| 711 | await | 비동기 완료를 기다립니다: await Task.Run(() => ArchiveOffsetDraft(bytes, kind)) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => ArchiveOffsetDraft(bytes, kind)) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArchiveOffsetDraft(bytes, kind) |
| 712 | assignment | 값을 대상에 대입합니다: backingUpOffsetDraft = false |
| 713 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = null |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(saved) |
| 713 | if | 조건에 따라 분기합니다: if (IsOffsetDraftRecoveryBlocked(saved)) |
| 714 | if | 조건에 따라 분기합니다: if (deferredOffsetDraft) |
| 716 | assignment | 값을 대상에 대입합니다: restored=restored with { Candidate=restored.OffsetEditPreviousCandidate,OffsetEditPreviousCandidate=null } |
| 716 | assignment | 값을 대상에 대입합니다: Candidate=restored.OffsetEditPreviousCandidate |
| 716 | assignment | 값을 대상에 대입합니다: OffsetEditPreviousCandidate=null |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.CaptureSession() |
| 716 | local-declaration | 지역 변수를 선언합니다: var restored=verified.CaptureSession(); |
| 716 | variable-initializer | 변수의 초기값을 지정합니다: restored=verified.CaptureSession() |
| 717 | assignment | 값을 대상에 대입합니다: verified=new CManualInspectionWorkspace() |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.RestoreSession(restored,next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.ReleaseIncompleteOperation("최초 자동 로딩 · 미완료 원문 복구 보존 후 저장 모델의 idle 작업으로 시작") |
| 720 | if | 조건에 따라 분기합니다: if (deferredIncomplete) |
| 722 | assignment | 값을 대상에 대입합니다: _engine=verified |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(bundle) |
| 724 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = null |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(saved) |
| 724 | if | 조건에 따라 분기합니다: if (IsOffsetDraftRecoveryBlocked(saved)) |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MergeImportedObservations(next.Points, next.ImportedResults.ToDictionary(p => p.Key, p => p.Value.SavedAt)) |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ImportedResults.ToDictionary(p => p.Key, p => p.Value.SavedAt) |
| 727 | assignment | 값을 대상에 대입합니다: _status = deferredIncomplete ? "이전 미완료 작업 원문은 Recovery에 보존했습니다. 현재 저장된 모델에서 새 수동 작업을 시작할 수 있습니다." : deferredOffsetDraft ? "이전 미저장 Offset 편집 원문은 Recovery에 보존했습니다. 현재 저장된 모델 기준으로 열어 새 측정할 수 있습니다." : "최근 외부 측정과 같은 기준의 작업 상태를 함께 표시했습니 |
| 727 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredIncomplete ? "이전 미완료 작업 원문은 Recovery에 보존했습니다. 현재 저장된 모델에서 새 수동 작업을 시작할 수 있습니다." : deferredOffsetDraft ? "이전 미저장 Offset 편집 원문은 Recovery에 보존했습니다. 현재 저장된 모델 기준으로 열어 새 측정할 수 있습니다." : "최근 외부 측정과 같은 기준의 작업 상태를 함께 표시했습니다. 자동 동작은  |
| 729 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredOffsetDraft ? "이전 미저장 Offset 편집 원문은 Recovery에 보존했습니다. 현재 저장된 모델 기준으로 열어 새 측정할 수 있습니다." : "최근 외부 측정과 같은 기준의 작업 상태를 함께 표시했습니다. 자동 동작은 시작하지 않습니다." |
| 733 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 735 | assignment | 값을 대상에 대입합니다: _source = next with { ReadOnly = true } |
| 735 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 736 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = Path.GetFullPath(saved) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved) |
| 736 | if | 조건에 따라 분기합니다: if (!sameFrame) |
| 737 | throw | 예외를 발생/전달합니다: throw; |
| 739 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 742 | assignment | 값을 대상에 대입합니다: _source = next with { ReadOnly = true } |
| 742 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 743 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = Path.GetFullPath(saved) |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved) |
| 743 | if | 조건에 따라 분기합니다: if (!sameFrame) |
| 744 | assignment | 값을 대상에 대입합니다: _status = "보관 자료는 유지합니다. 다음 동작 때 현재 모델 기준을 연결해 새 측정할 수 있습니다.\n" + e.Message |
| 745 | if | 조건에 따라 분기합니다: if (backingUpOffsetDraft) |
| 747 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = Path.GetFullPath(saved) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved) |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("이전 보관 작업의 복구 백업에 실패하여 모델 열기를 중단했습니다. 원본 작업 파일을 보존했으며 저장·측정은 실행하지 않았습니다.\n" + e.Message, e) |
| 748 | throw | 예외를 발생/전달합니다: throw new IOException("이전 보관 작업의 복구 백업에 실패하여 모델 열기를 중단했습니다. 원본 작업 파일을 보존했으며 저장·측정은 실행하지 않았습니다.\n" + e.Message, e); |
| 752 | assignment | 값을 대상에 대입합니다: _status = next.Description + " · 현재 모델에서 편집·새 측정 가능" |
| 752 | else | 앞 조건이 거짓인 경로입니다: else |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.SeedConsumedMeasurements(_backend.ConsumedMeasurements) |
| 754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.Clear() |
| 754 | if | 조건에 따라 분기합니다: if (!sameFrame) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 756 | assignment | 값을 대상에 대입합니다: _syncPending = _engine.HasIncompleteMeasurements && next.ImportedResults.Count > 0 |
| 757 | assignment | 값을 대상에 대입합니다: _syncQueued &#124;= _syncPending |
| 757 | if | 조건에 따라 분기합니다: if (automatic) |
| 758 | assignment | 값을 대상에 대입합니다: _syncQueued = _syncPending |
| 758 | else | 앞 조건이 거짓인 경로입니다: else |
| 759 | assignment | 값을 대상에 대입합니다: _synchronizationText = path is null ? "최근 측정·현재 활성 보정 표시 · " + next.Description : "선택 결과 조회 · " + next.SourcePath |
| 759 | conditional-expression | 조건에 따라 결과식을 선택합니다: path is null ? "최근 측정·현재 활성 보정 표시 · " + next.Description : "선택 결과 조회 · " + next.SourcePath |
| 761 | assignment | 값을 대상에 대입합니다: _synchronizationText = "외부 결과 확인 대기 · 미완료 측정을 보존했습니다. 잔여 측정 후 갱신합니다." |
| 761 | if | 조건에 따라 분기합니다: if (_syncPending) |
| 762 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 763 | assignment | 값을 대상에 대입합니다: _loadedFileChangeVersion=fileChangeAtStart |
| 763 | if | 조건에 따라 분기합니다: if (!_source.ReadOnly) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadSource"]
 N0["L670 if"]
 M -->|포함| N0
 N1["L673 if"]
 M -->|포함| N1
 N2["L674 if"]
 M -->|포함| N2
 N3["L677 if"]
 M -->|포함| N3
 N4["L682 if"]
 M -->|포함| N4
 N5["L685 if"]
 M -->|포함| N5
 N6["L688 if"]
 M -->|포함| N6
 N7["L693 try"]
 N6 -->|포함| N7
 N8["L695 if"]
 N7 -->|포함| N8
 N9["L697 else"]
 N8 -->|포함| N9
 N10["L707 if"]
 N9 -->|포함| N10
 N11["L713 if"]
 N10 -->|포함| N11
 N12["L714 if"]
 N10 -->|포함| N12
 N13["L720 if"]
 N10 -->|포함| N13
 N14["L724 if"]
 N9 -->|포함| N14
 N15["L733 catch"]
 N7 -->|포함| N15
 N16["L736 if"]
 N15 -->|포함| N16
 N17["L739 catch"]
 N7 -->|포함| N17
 N18["L743 if"]
 N17 -->|포함| N18
 N19["L745 if"]
 N17 -->|포함| N19
 N20["L752 else"]
 N6 -->|포함| N20
 N21["L754 if"]
 M -->|포함| N21
 N22["L757 if"]
 M -->|포함| N22
 N23["L758 else"]
 N22 -->|포함| N23
 N24["L761 if"]
 M -->|포함| N24
 N25["L763 if"]
 M -->|포함| N25
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CaptureBookmark` · L770–771

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:770–771](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L770-L771)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark Drilling.UI.Menu.Menus.CManualInspectionController.CaptureBookmark() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:780–780](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L780-L780) | CaptureBookmark | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 770 | new | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark.WorkspaceBookmark(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Menu.Menus.CManualInspectionSource, Drilling.UI.Menu.Menus.IManualInspectionBackend, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>, string, string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:766 |
| 770 | Bundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1645 |
| 771 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>, System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bundle() |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_engine,_source!,_backend,Bundle(), new(_displayedImports,StringComparer.Ordinal),_status,_message) |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_displayedImports,StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenResultWorkspace` · L773–841

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:773–841](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L773-L841)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.OpenResultWorkspace(string, System.Threading.CancellationToken, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| preserveFileWork | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:670–670](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L670-L670) | OpenResultWorkspace | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 778 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 780 | CaptureBookmark | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark Drilling.UI.Menu.Menus.CManualInspectionController.CaptureBookmark() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:770 |
| 781 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1765 |
| 784 | _production.LoadAsync | candidate | OverloadResolutionFailure |
| 785 | SameFrame | candidate | OverloadResolutionFailure |
| 786 | _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal).SetEquals | candidate | OverloadResolutionFailure |
| 786 | _engine.Points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 786 | _engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 786 | next.Points.Select | unresolved | None |
| 788 | _engine.MergeImportedObservations | candidate | OverloadResolutionFailure |
| 788 | next.ImportedResults.ToDictionary | unresolved | None |
| 789 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 793 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 794 | separate.Load | candidate | OverloadResolutionFailure |
| 795 | separate.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 797 | SameFrame | candidate | OverloadResolutionFailure |
| 803 | ExpandSession | candidate | OverloadResolutionFailure |
| 803 | before.Engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 805 | separate.RestoreSession | candidate | OverloadResolutionFailure |
| 806 | separate.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 815 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1643 |
| 817 | _displayedImports.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Clear() |
| 817 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 830 | before.Backend.LoadAsync | candidate | OverloadResolutionFailure |
| 831 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 832 | before.Engine.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 832 | before.Engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 833 | SameFrame | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 775 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 777 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("중단·실패한 묶음 측정의 잔여 위치를 완료한 후 파일을 전환하세요. 파일 전환으로 미완료 범위를 지우지 않습니다.") |
| 778 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("중단·실패한 묶음 측정의 잔여 위치를 완료한 후 파일을 전환하세요. 파일 전환으로 미완료 범위를 지우지 않습니다."); |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CaptureBookmark() |
| 780 | conditional-expression | 조건에 따라 결과식을 선택합니다: _source is null ? null : CaptureBookmark() |
| 780 | local-declaration | 지역 변수를 선언합니다: var before = _source is null ? null : CaptureBookmark(); |
| 780 | variable-initializer | 변수의 초기값을 지정합니다: before = _source is null ? null : CaptureBookmark() |
| 781 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 781 | if | 조건에 따라 분기합니다: if (before is not null) |
| 782 | try | 예외 처리 범위입니다: try |
| 784 | await | 비동기 완료를 기다립니다: await _production.LoadAsync(path,token) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _production.LoadAsync(path,token) |
| 784 | local-declaration | 지역 변수를 선언합니다: var next = await _production.LoadAsync(path,token); |
| 784 | variable-initializer | 변수의 초기값을 지정합니다: next = await _production.LoadAsync(path,token) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(_source.Context,next.Context) |
| 785 | if | 조건에 따라 분기합니다: if (preserveFileWork && _explicitResultView && _source is not null && SameFrame(_source.Context,next.Context) && _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal).SetEquals(next.Points.Select(p=>p.Key))) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal).SetEquals(next.Points.Select(p=>p.Key)) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p.Key) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MergeImportedObservations(next.Points,next.ImportedResults.ToDictionary(p=>p.Key,p=>p.Value.SavedAt)) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ImportedResults.ToDictionary(p=>p.Key,p=>p.Value.SavedAt) |
| 789 | assignment | 값을 대상에 대입합니다: _source=next |
| 789 | assignment | 값을 대상에 대입합니다: _syncPending=_syncQueued=false |
| 789 | assignment | 값을 대상에 대입합니다: _syncQueued=false |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 790 | assignment | 값을 대상에 대입합니다: _status="같은 파일을 다시 읽었습니다. 현재 측정·복사·후보·설정과 파일 이전 복귀 지점은 유지합니다." |
| 791 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 793 | local-declaration | 지역 변수를 선언합니다: var separate = new CManualInspectionWorkspace(); |
| 793 | variable-initializer | 변수의 초기값을 지정합니다: separate = new CManualInspectionWorkspace() |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.Load(next.Context,next.Points,next.Values,next.Limits,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.SeedConsumedMeasurements(_production.ConsumedMeasurements) |
| 796 | if | 조건에 따라 분기합니다: if (before is not null && before.Engine.Context is { LineageValid:true } existingContext && SameFrame(existingContext,next.Context)) |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(existingContext,next.Context) |
| 801 | try | 예외 처리 범위입니다: try |
| 803 | assignment | 값을 대상에 대입합니다: Points=next.Points |
| 803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(before.Engine.CaptureSession(),next) |
| 803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Engine.CaptureSession() |
| 803 | local-declaration | 지역 변수를 선언합니다: var history=ExpandSession(before.Engine.CaptureSession(),next) with { Points=next.Points, Limits=next.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null }; |
| 803 | variable-initializer | 변수의 초기값을 지정합니다: history=ExpandSession(before.Engine.CaptureSession(),next) with { Points=next.Points, Limits=next.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null } |
| 804 | assignment | 값을 대상에 대입합니다: Limits=next.Limits |
| 804 | assignment | 값을 대상에 대입합니다: Candidate=null |
| 804 | assignment | 값을 대상에 대입합니다: Operation=null |
| 804 | assignment | 값을 대상에 대입합니다: OffsetEditPreviousCandidate=null |
| 805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.RestoreSession(history,next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.SeedConsumedMeasurements(_production.ConsumedMeasurements) |
| 808 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 809 | assignment | 값을 대상에 대입합니다: _persistence="파일의 현재 좌표 기준으로 시작 · 이전 적용 이력은 원래 작업에 보존 · "+error.Message |
| 813 | assignment | 값을 대상에 대입합니다: _previousWorkspace ??= before |
| 813 | if | 조건에 따라 분기합니다: if (!_explicitResultView && before is not null) |
| 814 | assignment | 값을 대상에 대입합니다: _backend = _production |
| 814 | assignment | 값을 대상에 대입합니다: _engine = separate |
| 814 | assignment | 값을 대상에 대입합니다: _source = next |
| 814 | assignment | 값을 대상에 대입합니다: _explicitResultView = true |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 816 | assignment | 값을 대상에 대입합니다: _allowManual = false |
| 816 | assignment | 값을 대상에 대입합니다: _stageX = _stageY = double.NaN |
| 816 | assignment | 값을 대상에 대입합니다: _stageY = double.NaN |
| 816 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.Clear() |
| 817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 818 | assignment | 값을 대상에 대입합니다: _syncPending = _syncQueued = false |
| 818 | assignment | 값을 대상에 대입합니다: _syncQueued = false |
| 819 | assignment | 값을 대상에 대입합니다: _synchronizationText = "불러온 파일 작업 · 현재 Recipe 기준 이동·측정·검증 후 보정 · " + next.SourcePath |
| 820 | assignment | 값을 대상에 대입합니다: _status = next.Description |
| 822 | catch | 지정 예외를 처리합니다: catch  |
| 824 | if | 조건에 따라 분기합니다: if (before is not null) |
| 828 | try | 예외 처리 범위입니다: try |
| 830 | await | 비동기 완료를 기다립니다: await before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, CancellationToken.None,before.Engine.Points.Select(p=>p.Key).ToArray()) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, CancellationToken.None,before.Engine.Points.Select(p=>p.Key).ToArray()) |
| 830 | local-declaration | 지역 변수를 선언합니다: var reloaded = await before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, CancellationToken.None,before.Engine.Points.Select(p=>p.Key).ToArray()); |
| 830 | variable-initializer | 변수의 초기값을 지정합니다: reloaded = await before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, CancellationToken.None,before.Engine.Points.Select(p=>p.Key).ToArray()) |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(before.Source.SourcePath) |
| 831 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Engine.Points.Select(p=>p.Key).ToArray() |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Engine.Points.Select(p=>p.Key) |
| 833 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered = SameFrame(before.Source.Context,reloaded.Context) |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(before.Source.Context,reloaded.Context) |
| 834 | assignment | 값을 대상에 대입합니다: _backend=before.Backend |
| 834 | assignment | 값을 대상에 대입합니다: _engine=before.Engine |
| 835 | assignment | 값을 대상에 대입합니다: _source = _loadFailureRecovered ? reloaded : before.Source with { ReadOnly=true } |
| 835 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 835 | conditional-expression | 조건에 따라 결과식을 선택합니다: _loadFailureRecovered ? reloaded : before.Source with { ReadOnly=true } |
| 837 | assignment | 값을 대상에 대입합니다: _source=before.Source with { ReadOnly=true } |
| 837 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 837 | catch | 지정 예외를 처리합니다: catch  |
| 839 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenResultWorkspace"]
 N0["L775 if"]
 M -->|포함| N0
 N1["L781 if"]
 M -->|포함| N1
 N2["L782 try"]
 M -->|포함| N2
 N3["L785 if"]
 N2 -->|포함| N3
 N4["L796 if"]
 N2 -->|포함| N4
 N5["L801 try"]
 N4 -->|포함| N5
 N6["L808 catch"]
 N5 -->|포함| N6
 N7["L813 if"]
 N2 -->|포함| N7
 N8["L822 catch"]
 N2 -->|포함| N8
 N9["L824 if"]
 N8 -->|포함| N9
 N10["L828 try"]
 N9 -->|포함| N10
 N11["L837 catch"]
 N10 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReturnToPreviousWorkspace` · L843–938

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:843–938](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L843-L938)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:479–479](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L479-L479) | ReturnToPreviousWorkspace | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:485–485](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L485-L485) | ReturnToPreviousWorkspace | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 845 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 849 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 851 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1765 |
| 852 | bookmark.Engine.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 852 | bookmark.Engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 856 | bookmark.Backend.LoadAsync | candidate | OverloadResolutionFailure |
| 857 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:940 |
| 857 | keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 857 | keys.Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 857 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 858 | bookmark.Backend.LoadAsync | candidate | OverloadResolutionFailure |
| 868 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 869 | _engine.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 869 | _engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 870 | SameFrame | candidate | OverloadResolutionFailure |
| 877 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:940 |
| 885 | new | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 889 | bookmark.Engine.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 890 | next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==p.Masked ? value with { Source=!p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared?"MANUAL_STATE":"IMPORTED",Prox… | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 890 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 890 | old.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 905 | restored.Load | candidate | OverloadResolutionFailure |
| 906 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:940 |
| 913 | ExpandSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:959 |
| 913 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 915 | restored.RestoreSession | candidate | OverloadResolutionFailure |
| 921 | restored.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 923 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1643 |
| 924 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1702 |
| 925 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>, System.Collections.Generic.IEqualityComparer<string>?) |
| 925 | ReconcileDisplayedImports | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:943 |
| 927 | restored.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 928 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 937 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다.") |
| 845 | local-declaration | 지역 변수를 선언합니다: var bookmark = _previousWorkspace ?? throw new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다."); |
| 845 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다.") |
| 845 | variable-initializer | 변수의 초기값을 지정합니다: bookmark = _previousWorkspace ?? throw new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다.") |
| 846 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 848 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 묶음 측정의 잔여 위치를 완료한 후 돌아가세요. 완료한 측정 결과는 자동 보관합니다.") |
| 849 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 묶음 측정의 잔여 위치를 완료한 후 돌아가세요. 완료한 측정 결과는 자동 보관합니다."); |
| 851 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Engine.Points.Select(p=>p.Key).ToArray() |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Engine.Points.Select(p=>p.Key) |
| 852 | local-declaration | 지역 변수를 선언합니다: var keys = bookmark.Engine.Points.Select(p=>p.Key).ToArray(); |
| 852 | variable-initializer | 변수의 초기값을 지정합니다: keys = bookmark.Engine.Points.Select(p=>p.Key).ToArray() |
| 853 | local-declaration | 지역 변수를 선언합니다: CManualInspectionSource next; |
| 854 | try | 예외 처리 범위입니다: try |
| 856 | assignment | 값을 대상에 대입합니다: next = await bookmark.Backend.LoadAsync(null,token) |
| 856 | await | 비동기 완료를 기다립니다: await bookmark.Backend.LoadAsync(null,token) |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Backend.LoadAsync(null,token) |
| 857 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(bookmark.Source.Context,next.Context) |
| 857 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any() |
| 857 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal) |
| 857 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p.Key) |
| 857 | if | 조건에 따라 분기합니다: if (SameFrame(bookmark.Source.Context,next.Context) && keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any()) |
| 858 | assignment | 값을 대상에 대입합니다: next=await bookmark.Backend.LoadAsync(null,token,keys) |
| 858 | await | 비동기 완료를 기다립니다: await bookmark.Backend.LoadAsync(null,token,keys) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Backend.LoadAsync(null,token,keys) |
| 860 | catch | 지정 예외를 처리합니다: catch  |
| 864 | try | 예외 처리 범위입니다: try |
| 866 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 868 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source.SourcePath:null |
| 868 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, CancellationToken.None,_engine.Points.Select(p=>p.Key).ToArray()) |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, CancellationToken.None,_engine.Points.Select(p=>p.Key).ToArray()) |
| 868 | local-declaration | 지역 변수를 선언합니다: var active = await _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, CancellationToken.None,_engine.Points.Select(p=>p.Key).ToArray()); |
| 868 | variable-initializer | 변수의 초기값을 지정합니다: active = await _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, CancellationToken.None,_engine.Points.Select(p=>p.Key).ToArray()) |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key).ToArray() |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key) |
| 870 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=SameFrame(_source.Context,active.Context) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(_source.Context,active.Context) |
| 871 | assignment | 값을 대상에 대입합니다: _source = _loadFailureRecovered ? active : _source with { ReadOnly=true } |
| 871 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 871 | conditional-expression | 조건에 따라 결과식을 선택합니다: _loadFailureRecovered ? active : _source with { ReadOnly=true } |
| 874 | assignment | 값을 대상에 대입합니다: _source=_source with { ReadOnly=true } |
| 874 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 874 | catch | 지정 예외를 처리합니다: catch  |
| 874 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 875 | throw | 예외를 발생/전달합니다: throw; |
| 877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(bookmark.Source.Context,next.Context) |
| 877 | local-declaration | 지역 변수를 선언합니다: var exact = SameFrame(bookmark.Source.Context,next.Context); |
| 877 | variable-initializer | 변수의 초기값을 지정합니다: exact = SameFrame(bookmark.Source.Context,next.Context) |
| 878 | local-declaration | 지역 변수를 선언합니다: var sameCoordinates = bookmark.Source.Context.RecipeId==next.Context.RecipeId && bookmark.Source.Context.RunId==next.Context.RunId && bookmark.Source.Context.CoordinateSignature==next.Context.CoordinateSignature; |
| 878 | variable-initializer | 변수의 초기값을 지정합니다: sameCoordinates = bookmark.Source.Context.RecipeId==next.Context.RecipeId && bookmark.Source.Context.RunId==next.Context.RunId && bookmark.Source.Context.CoordinateSignature==next.Context.CoordinateSignature |
| 881 | local-declaration | 지역 변수를 선언합니다: CManualInspectionWorkspace restored; |
| 882 | assignment | 값을 대상에 대입합니다: restored=bookmark.Engine |
| 882 | if | 조건에 따라 분기합니다: if (exact) |
| 883 | else | 앞 조건이 거짓인 경로입니다: else |
| 885 | assignment | 값을 대상에 대입합니다: restored=new() |
| 885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 886 | local-declaration | 지역 변수를 선언합니다: var display = next.Points; |
| 886 | variable-initializer | 변수의 초기값을 지정합니다: display = next.Points |
| 887 | if | 조건에 따라 분기합니다: if (sameCoordinates) |
| 889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Engine.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 889 | local-declaration | 지역 변수를 선언합니다: var old=bookmark.Engine.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal); |
| 889 | variable-initializer | 변수의 초기값을 지정합니다: old=bookmark.Engine.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.TryGetValue(p.Key,out var value) |
| 890 | assignment | 값을 대상에 대입합니다: display=next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==p. |
| 890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==… |
| 890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==… |
| 890 | conditional-expression | 조건에 따라 결과식을 선택합니다: old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==p.Masked ? value with { Source=! |
| 893 | assignment | 값을 대상에 대입합니다: Source=!p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared?"MANUAL_STATE":"IMPORTED" |
| 893 | assignment | 값을 대상에 대입합니다: ProxySource=null |
| 893 | conditional-expression | 조건에 따라 결과식을 선택합니다: !p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared?"MANUAL_STATE":"IMPORTED" |
| 894 | assignment | 값을 대상에 대입합니다: OperatorResult=null |
| 894 | assignment | 값을 대상에 대입합니다: ArchivedOperatorResult=value.OperatorResult??value.ArchivedOperatorResult |
| 894 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 895 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=p.IsMeasurementOffsetInitialized |
| 896 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=!p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared |
| 897 | assignment | 값을 대상에 대입합니다: StateCopySource=p.IsMeasurementOffsetInitialized?null:value.StateCopySource |
| 897 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?null:value.StateCopySource |
| 898 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=p.HasAppliedOffsetEvidence |
| 899 | assignment | 값을 대상에 대입합니다: Judge=p.IsMeasurementOffsetInitialized?"UNMEASURED":value.Judge |
| 899 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?"UNMEASURED":value.Judge |
| 900 | assignment | 값을 대상에 대입합니다: ErrorXUm=p.IsMeasurementOffsetInitialized?null:value.ErrorXUm |
| 900 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?null:value.ErrorXUm |
| 901 | assignment | 값을 대상에 대입합니다: ErrorYUm=p.IsMeasurementOffsetInitialized?null:value.ErrorYUm |
| 901 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?null:value.ErrorYUm |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Load(next.Context,display,next.Values,sameCoordinates?bookmark.Options.Session.Limits:next.Limits,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 905 | conditional-expression | 조건에 따라 결과식을 선택합니다: sameCoordinates?bookmark.Options.Session.Limits:next.Limits |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(fileContext,next.Context) |
| 906 | if | 조건에 따라 분기합니다: if (sameCoordinates && _engine.Context is { } fileContext && SameFrame(fileContext,next.Context)) |
| 911 | try | 예외 처리 범위입니다: try |
| 913 | assignment | 값을 대상에 대입합니다: Points=display |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(_engine.CaptureSession(),next) |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 913 | local-declaration | 지역 변수를 선언합니다: var history=ExpandSession(_engine.CaptureSession(),next) with { Points=display, Limits=bookmark.Options.Session.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null }; |
| 913 | variable-initializer | 변수의 초기값을 지정합니다: history=ExpandSession(_engine.CaptureSession(),next) with { Points=display, Limits=bookmark.Options.Session.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null } |
| 914 | assignment | 값을 대상에 대입합니다: Limits=bookmark.Options.Session.Limits |
| 914 | assignment | 값을 대상에 대입합니다: Candidate=null |
| 914 | assignment | 값을 대상에 대입합니다: Operation=null |
| 914 | assignment | 값을 대상에 대입합니다: OffsetEditPreviousCandidate=null |
| 915 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(history,next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 917 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 918 | assignment | 값을 대상에 대입합니다: _persistence="현재 모델 기준으로 복귀 · 이전 적용 이력은 원래 작업 파일에 보존 · "+error.Message |
| 921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.SeedConsumedMeasurements(bookmark.Backend.ConsumedMeasurements) |
| 922 | assignment | 값을 대상에 대입합니다: _backend=bookmark.Backend |
| 922 | assignment | 값을 대상에 대입합니다: _source=next |
| 922 | assignment | 값을 대상에 대입합니다: _engine=restored |
| 922 | assignment | 값을 대상에 대입합니다: _explicitResultView=false |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(bookmark.Options) |
| 925 | assignment | 값을 대상에 대입합니다: _displayedImports=new(bookmark.DisplayedImports,StringComparer.Ordinal) |
| 925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(bookmark.DisplayedImports,StringComparer.Ordinal) |
| 925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 926 | if | 조건에 따라 분기합니다: if (!exact && sameCoordinates) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Points.Where(p=>p.Source=="IMPORTED" && p.HasFiniteError) |
| 927 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in restored.Points.Where(p=>p.Source=="IMPORTED" && p.HasFiniteError)) |
| 928 | assignment | 값을 대상에 대입합니다: _displayedImports[point.Key]=new(bookmark.Source.SourcePath, point.ExternalObservedAt??point.OriginalMeasurement?.MeasuredAt??DateTimeOffset.MinValue, "이전 작업의 측정·복사값 · 활성 보정 변경으로 재측정 필요") |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(bookmark.Source.SourcePath, point.ExternalObservedAt??point.OriginalMeasurement?.MeasuredAt??DateTimeOffset.MinValue, "이전 작업의 측정·복사값 · 활성 보정 변경으로 재측정 필요") |
| 931 | assignment | 값을 대상에 대입합니다: _stageX=_stageY=double.NaN |
| 931 | assignment | 값을 대상에 대입합니다: _stageY=double.NaN |
| 931 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 932 | assignment | 값을 대상에 대입합니다: _syncPending=_syncQueued=false |
| 932 | assignment | 값을 대상에 대입합니다: _syncQueued=false |
| 932 | assignment | 값을 대상에 대입합니다: _previousWorkspace=null |
| 933 | assignment | 값을 대상에 대입합니다: _synchronizationText="파일 불러오기 전 작업으로 돌아왔습니다. 실제 장비 위치·활성 보정은 되돌리지 않습니다." |
| 934 | assignment | 값을 대상에 대입합니다: _status=exact ? "파일 이전의 선택 Recipe 작업·측정·후보·설정을 복구했습니다. 장비 이동은 하지 않았습니다." : sameCoordinates ? "원래 Recipe 화면으로 복귀 · 현재 활성 보정값을 반영했습니다. 이전 측정은 이력으로 보존하고 후보는 다시 측정·계산하세요." : "현재 Recipe·가공 회차로 복귀했습니다. 달라진 기준의 옛 측정·후보는 자동 재사용하지 않으며 이전 자 |
| 934 | conditional-expression | 조건에 따라 결과식을 선택합니다: exact ? "파일 이전의 선택 Recipe 작업·측정·후보·설정을 복구했습니다. 장비 이동은 하지 않았습니다." : sameCoordinates ? "원래 Recipe 화면으로 복귀 · 현재 활성 보정값을 반영했습니다. 이전 측정은 이력으로 보존하고 후보는 다시 측정·계산하세요." : "현재 Recipe·가공 회차로 복귀했습니다. 달라진 기준의 옛 측정·후보는 자동 재사용하지 않으며 이전 자동 보관 파일은 |
| 935 | conditional-expression | 조건에 따라 결과식을 선택합니다: sameCoordinates ? "원래 Recipe 화면으로 복귀 · 현재 활성 보정값을 반영했습니다. 이전 측정은 이력으로 보존하고 후보는 다시 측정·계산하세요." : "현재 Recipe·가공 회차로 복귀했습니다. 달라진 기준의 옛 측정·후보는 자동 재사용하지 않으며 이전 자동 보관 파일은 보존합니다." |
| 937 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReturnToPreviousWorkspace"]
 N0["L846 if"]
 M -->|포함| N0
 N1["L854 try"]
 M -->|포함| N1
 N2["L857 if"]
 N1 -->|포함| N2
 N3["L860 catch"]
 N1 -->|포함| N3
 N4["L864 try"]
 N3 -->|포함| N4
 N5["L866 if"]
 N4 -->|포함| N5
 N6["L874 catch"]
 N4 -->|포함| N6
 N7["L874 if"]
 N4 -->|포함| N7
 N8["L882 if"]
 M -->|포함| N8
 N9["L883 else"]
 N8 -->|포함| N9
 N10["L887 if"]
 N9 -->|포함| N10
 N11["L906 if"]
 N9 -->|포함| N11
 N12["L911 try"]
 N11 -->|포함| N12
 N13["L917 catch"]
 N12 -->|포함| N13
 N14["L926 if"]
 M -->|포함| N14
 N15["L927 foreach"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SameFrame` · L940–941

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:940–941](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L940-L941)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| left | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| right | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:857–857](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L857-L857) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:877–877](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L877-L877) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:906–906](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L906-L906) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1007–1007](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1007-L1007) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1011–1011](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1011-L1011) | SameFrame | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReconcileDisplayedImports` · L943–956

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:943–956](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L943-L956)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| next | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:925–925](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L925-L925) | ReconcileDisplayedImports | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1060–1060](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1060-L1060) | ReconcileDisplayedImports | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 945 | next.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 946 | new Dictionary<string, CManualInspectionImportedResult> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 947 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 949 | incoming.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 949 | next.ImportedResults.TryGetValue | unresolved | None |
| 953 | _displayedImports.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionImportedResult) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 945 | local-declaration | 지역 변수를 선언합니다: var incoming = next.Points.ToDictionary(p => p.Key, StringComparer.Ordinal); |
| 945 | variable-initializer | 변수의 초기값을 지정합니다: incoming = next.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |
| 946 | local-declaration | 지역 변수를 선언합니다: var reconciled = new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal); |
| 946 | variable-initializer | 변수의 초기값을 지정합니다: reconciled = new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |
| 947 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => p.Source == "IMPORTED" && p.ProxySource is null) |
| 947 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in _engine.Points.Where(p => p.Source == "IMPORTED" && p.ProxySource is null)) |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: incoming.TryGetValue(point.Key, out var fresh) |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ImportedResults.TryGetValue(point.Key, out var metadata) |
| 949 | if | 조건에 따라 분기합니다: if (incoming.TryGetValue(point.Key, out var fresh) && next.ImportedResults.TryGetValue(point.Key, out var metadata) && point.Judge == fresh.Judge && point.ErrorXUm == fresh.ErrorXUm && point.ErrorYUm == fresh.ErrorYUm && poi…) |
| 952 | assignment | 값을 대상에 대입합니다: reconciled[point.Key] = metadata |
| 953 | assignment | 값을 대상에 대입합니다: reconciled[point.Key] = kept |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.TryGetValue(point.Key, out var kept) |
| 953 | else | 앞 조건이 거짓인 경로입니다: else |
| 953 | if | 조건에 따라 분기합니다: if (_displayedImports.TryGetValue(point.Key, out var kept)) |
| 955 | assignment | 값을 대상에 대입합니다: _displayedImports = reconciled |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReconcileDisplayedImports"]
 N0["L947 foreach"]
 M -->|포함| N0
 N1["L949 if"]
 N0 -->|포함| N1
 N2["L953 else"]
 N1 -->|포함| N2
 N3["L953 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExpandSession` · L959–976

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:959–976](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L959-L976)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Add only newly visible, real Beam slots to a saved display; all old geometry is still verified by the engine.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| session | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION | None | False /  |
| next | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:913–913](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L913-L913) | ExpandSession | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1044–1044](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1044-L1044) | ExpandSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 961 | session.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 962 | next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 962 | next.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 962 | existing.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ContainsKey(string) |
| 973 | session.Points.Concat(added).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 973 | session.Points.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Concat<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 973 | Extend | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:964 |
| 974 | session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>() |
| 974 | session.Revisions.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>) |
| 974 | Extend | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:964 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 961 | local-declaration | 지역 변수를 선언합니다: var existing = session.Points.ToDictionary(p => p.Key, StringComparer.Ordinal); |
| 961 | variable-initializer | 변수의 초기값을 지정합니다: existing = session.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 962 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray() |
| 962 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Where(p => !existing.ContainsKey(p.Key)) |
| 962 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: existing.ContainsKey(p.Key) |
| 962 | local-declaration | 지역 변수를 선언합니다: var added = next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray(); |
| 962 | variable-initializer | 변수의 초기값을 지정합니다: added = next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray() |
| 963 | if | 조건에 따라 분기합니다: if (added.Length == 0) |
| 963 | return | 호출자에게 값 또는 제어를 반환합니다: return session; |
| 971 | return | 호출자에게 값 또는 제어를 반환합니다: return session with { Points = session.Points.Concat(added).ToArray(), ActiveValuesByPointKey = Extend(session.ActiveValuesByPointKey), Revisions = session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKe |
| 973 | assignment | 값을 대상에 대입합니다: Points = session.Points.Concat(added).ToArray() |
| 973 | assignment | 값을 대상에 대입합니다: ActiveValuesByPointKey = Extend(session.ActiveValuesByPointKey) |
| 973 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Concat(added).ToArray() |
| 973 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Concat(added) |
| 973 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Extend(session.ActiveValuesByPointKey) |
| 974 | assignment | 값을 대상에 대입합니다: Revisions = session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }).ToArray() |
| 974 | assignment | 값을 대상에 대입합니다: ValuesByPointKey = Extend(r.ValuesByPointKey) |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }).ToArray() |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }) |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Extend(r.ValuesByPointKey) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExpandSession"]
 N0["L963 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Extend` · L964–970

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:964–970](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L964-L970)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:973–973](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L973-L973) | Extend | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:974–974](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L974-L974) | Extend | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 966 | values.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 967 | session.Points.GroupBy(p => p.OffsetKey).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.ToDictionary<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, string>, System.Func<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 967 | session.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 967 | g.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 968 | byOffset.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.ToDictionary(p => p.Key, p => p.Value, StringComparer.Ordinal) |
| 966 | local-declaration | 지역 변수를 선언합니다: var result = values.ToDictionary(p => p.Key, p => p.Value, StringComparer.Ordinal); |
| 966 | variable-initializer | 변수의 초기값을 지정합니다: result = values.ToDictionary(p => p.Key, p => p.Value, StringComparer.Ordinal) |
| 967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.GroupBy(p => p.OffsetKey).ToDictionary(g => g.Key, g => values[g.First().Key], StringComparer.Ordinal) |
| 967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.GroupBy(p => p.OffsetKey) |
| 967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |
| 967 | local-declaration | 지역 변수를 선언합니다: var byOffset = session.Points.GroupBy(p => p.OffsetKey).ToDictionary(g => g.Key, g => values[g.First().Key], StringComparer.Ordinal); |
| 967 | variable-initializer | 변수의 초기값을 지정합니다: byOffset = session.Points.GroupBy(p => p.OffsetKey).ToDictionary(g => g.Key, g => values[g.First().Key], StringComparer.Ordinal) |
| 968 | assignment | 값을 대상에 대입합니다: result[point.Key] = byOffset.GetValueOrDefault(point.OffsetKey, next.Values[point.Key]) |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byOffset.GetValueOrDefault(point.OffsetKey, next.Values[point.Key]) |
| 968 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in added) |
| 969 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Extend"]
 N0["L968 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Current` · L978–989

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:978–989](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L978-L989)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:500–500](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L500-L500) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:555–555](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L555-L555) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:570–570](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L570-L570) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:572–572](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L572-L572) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:607–607](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L607-L607) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:609–609](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L609-L609) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:622–622](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L622-L622) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1070–1070](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1070-L1070) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1209–1209](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1209-L1209) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1236–1236](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1236-L1236) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1262–1262](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1262-L1262) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1286–1286](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1286-L1286) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1316–1316](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1316-L1316) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1367–1367](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1367-L1367) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1414–1414](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1414-L1414) | Current | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 980 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 981 | _backend.GuardOperation | candidate | OverloadResolutionFailure |
| 982 | ReconnectEditableSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:991 |
| 983 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |
| 986 | ReconnectEditableSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:991 |
| 987 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 Recipe를 불러오세요.") |
| 980 | if | 조건에 따라 분기합니다: if (_source is null) |
| 980 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 Recipe를 불러오세요."); |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.GuardOperation() |
| 982 | await | 비동기 완료를 기다립니다: await ReconnectEditableSource(token) |
| 982 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconnectEditableSource(token) |
| 982 | if | 조건에 따라 분기합니다: if (_source.ReadOnly &#124;&#124; _engine.Context?.LineageValid==false) |
| 983 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source!, token) |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source!, token) |
| 983 | try | 예외 처리 범위입니다: try |
| 984 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) when (!_engine.HasPendingOffsetEdit) |
| 986 | await | 비동기 완료를 기다립니다: await ReconnectEditableSource(token) |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconnectEditableSource(token) |
| 987 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source!,token) |
| 987 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source!,token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Current"]
 N0["L980 if"]
 M -->|포함| N0
 N1["L982 if"]
 M -->|포함| N1
 N2["L983 try"]
 M -->|포함| N2
 N3["L984 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReconnectEditableSource` · L991–1066

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:991–1066](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L991-L1066)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:982–982](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L982-L982) | ReconnectEditableSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:986–986](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L986-L986) | ReconnectEditableSource | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 993 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 997 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 998 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1003 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 1007 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:940 |
| 1008 | old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 1008 | old.Points.Select(p=>p.Key).Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1008 | old.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1008 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1009 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 1009 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1009 | old.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1009 | old.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1010 | next.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1011 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:940 |
| 1013 | old.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1013 | geometry.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 1016 | SessionPathFor | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1711 |
| 1017 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 1017 | ArchiveCheckpoint | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveCheckpoint(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1714 |
| 1021 | _engine.ConfirmEditableMeasurementContext | candidate | OverloadResolutionFailure |
| 1026 | Path.Combine | candidate | OverloadResolutionFailure |
| 1027 | BundleWithSession | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.BundleWithSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1646 |
| 1028 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 1030 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 1030 | SessionDigest | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionDigest(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1676 |
| 1031 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1031 | WriteSessionFile | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.WriteSessionFile(string, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1686 |
| 1034 | next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1034 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1035 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 1036 | replacement.Load | candidate | OverloadResolutionFailure |
| 1037 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1041 | ReadSessionFileAsync | resolved | System.Threading.Tasks.Task<(byte[] Bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Bundle)> Drilling.UI.Menu.Menus.CManualInspectionController.ReadSessionFileAsync(string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1650 |
| 1043 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1044 | replacement.RestoreSession | candidate | OverloadResolutionFailure |
| 1044 | ExpandSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:959 |
| 1045 | replacement.ConfirmEditableMeasurementContext | candidate | OverloadResolutionFailure |
| 1046 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1702 |
| 1052 | replacement.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1452 |
| 1052 | old.ConsumedMeasurementHistory.Select | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, System.Collections.Generic.KeyValuePair<string, string>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, System.Collections.Generic.KeyValuePair<string, string>>) |
| 1052 | new KeyValuePair<string,string> | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 1053 | replacement.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1452 |
| 1056 | connected.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 1058 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1643 |
| 1060 | ReconcileDisplayedImports | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:943 |
| 1064 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |
| 1065 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 993 | local-declaration | 지역 변수를 선언합니다: var before=_source!; |
| 993 | local-declaration | 지역 변수를 선언합니다: var old=_engine.CaptureSession(); |
| 993 | variable-initializer | 변수의 초기값을 지정합니다: before=_source! |
| 993 | variable-initializer | 변수의 초기값을 지정합니다: old=_engine.CaptureSession() |
| 994 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?before.SourcePath:null |
| 994 | local-declaration | 지역 변수를 선언합니다: var path=_explicitResultView?before.SourcePath:null; |
| 994 | variable-initializer | 변수의 초기값을 지정합니다: path=_explicitResultView?before.SourcePath:null |
| 995 | local-declaration | 지역 변수를 선언합니다: var nextExplicitResultView=_explicitResultView; |
| 995 | variable-initializer | 변수의 초기값을 지정합니다: nextExplicitResultView=_explicitResultView |
| 996 | local-declaration | 지역 변수를 선언합니다: CManualInspectionSource next; |
| 997 | assignment | 값을 대상에 대입합니다: next=await _backend.LoadAsync(path,token) |
| 997 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(path,token) |
| 997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(path,token) |
| 997 | try | 예외 처리 범위입니다: try |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 998 | catch | 지정 예외를 처리합니다: catch (Exception error) when (!string.IsNullOrWhiteSpace(path) && error is InvalidOperationException or IOException or UnauthorizedAccessException or JsonException or FormatException) |
| 1003 | assignment | 값을 대상에 대입합니다: next=await _backend.LoadAsync(null,token) |
| 1003 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(null,token) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(null,token) |
| 1004 | assignment | 값을 대상에 대입합니다: next=next with { SourcePath=before.SourcePath } |
| 1004 | assignment | 값을 대상에 대입합니다: SourcePath=before.SourcePath |
| 1004 | if | 조건에 따라 분기합니다: if (next.Context.RecipeId==before.Context.RecipeId) |
| 1005 | assignment | 값을 대상에 대입합니다: nextExplicitResultView=false |
| 1005 | else | 앞 조건이 거짓인 경로입니다: else |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(before.Context,next.Context) |
| 1007 | local-declaration | 지역 변수를 선언합니다: var same=SameFrame(before.Context,next.Context); |
| 1007 | variable-initializer | 변수의 초기값을 지정합니다: same=SameFrame(before.Context,next.Context) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any() |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p.Key) |
| 1008 | if | 조건에 따라 분기합니다: if (same && old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any()) |
| 1009 | assignment | 값을 대상에 대입합니다: next=await _backend.LoadAsync(string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path,token,old.Points.Select(p=>p.Key).ToArray()) |
| 1009 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path,token,old.Points.Select(p=>p.Key).ToArray()) |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path,token,old.Points.Select(p=>p.Key).ToArray()) |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(next.Context.SourceResultPath) |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key).ToArray() |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key) |
| 1009 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path |
| 1010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 1010 | local-declaration | 지역 변수를 선언합니다: var geometry=next.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal); |
| 1010 | variable-initializer | 변수의 초기값을 지정합니다: geometry=next.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(before.Context,next.Context) |
| 1011 | assignment | 값을 대상에 대입합니다: same=SameFrame(before.Context,next.Context) && old.Points.Count==next.Points.Count && old.Points.All(p=>geometry.TryGetValue(p.Key,out var n) && n.CellNo==p.CellNo && n.HeadNo==p.HeadNo && n.ShotNo==p.ShotNo && n.BeamNo==p.BeamNo  |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.TryGetValue(p.Key,out var n) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.All(p=>geometry.TryGetValue(p.Key,out var n) && n.CellNo==p.CellNo && n.HeadNo==p.HeadNo && n.ShotNo==p.ShotNo && n.BeamNo==p.BeamNo && n.Masked==p.Masked && n.XMm==p.XMm && n.YMm==p.YMm) |
| 1015 | assignment | 값을 대상에 대입합니다: LineageValid=true |
| 1015 | local-declaration | 지역 변수를 선언합니다: var context=next.Context with { LineageValid=true }; |
| 1015 | variable-initializer | 변수의 초기값을 지정합니다: context=next.Context with { LineageValid=true } |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPathFor(context,nextExplicitResultView?next.SourcePath:null) |
| 1016 | conditional-expression | 조건에 따라 결과식을 선택합니다: nextExplicitResultView?next.SourcePath:null |
| 1016 | local-declaration | 지역 변수를 선언합니다: var nextCheckpoint=SessionPathFor(context,nextExplicitResultView?next.SourcePath:null); |
| 1016 | variable-initializer | 변수의 초기값을 지정합니다: nextCheckpoint=SessionPathFor(context,nextExplicitResultView?next.SourcePath:null) |
| 1017 | await | 비동기 완료를 기다립니다: await Task.Run(() => ArchiveCheckpoint(nextCheckpoint)) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => ArchiveCheckpoint(nextCheckpoint)) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArchiveCheckpoint(nextCheckpoint) |
| 1018 | local-declaration | 지역 변수를 선언합니다: var connected=_engine; |
| 1018 | variable-initializer | 변수의 초기값을 지정합니다: connected=_engine |
| 1019 | if | 조건에 따라 분기합니다: if (same) |
| 1021 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ConfirmEditableMeasurementContext(context,next.StoredInitializedOffsetKeys) |
| 1023 | else | 앞 조건이 거짓인 경로입니다: else |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory, "Recovery") |
| 1026 | local-declaration | 지역 변수를 선언합니다: var recoveryDirectory = Path.Combine(_backend.StateDirectory, "Recovery"); |
| 1026 | variable-initializer | 변수의 초기값을 지정합니다: recoveryDirectory = Path.Combine(_backend.StateDirectory, "Recovery") |
| 1027 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BundleWithSession(old) |
| 1027 | local-declaration | 지역 변수를 선언합니다: var captured = BundleWithSession(old); |
| 1027 | variable-initializer | 변수의 초기값을 지정합니다: captured = BundleWithSession(old) |
| 1028 | await | 비동기 완료를 기다립니다: await Task.Run(() => { var recovery = Path.Combine(recoveryDirectory, SessionDigest(old) + ".json"); if (!System.IO.File.Exists(recovery)) WriteSessionFile(recovery, captured, JsonOptions); }) |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { var recovery = Path.Combine(recoveryDirectory, SessionDigest(old) + ".json"); if (!System.IO.File.Exists(recovery)) WriteSessionFile(recovery, captured, JsonOptions); }) |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(recoveryDirectory, SessionDigest(old) + ".json") |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionDigest(old) |
| 1030 | local-declaration | 지역 변수를 선언합니다: var recovery = Path.Combine(recoveryDirectory, SessionDigest(old) + ".json"); |
| 1030 | variable-initializer | 변수의 초기값을 지정합니다: recovery = Path.Combine(recoveryDirectory, SessionDigest(old) + ".json") |
| 1031 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(recovery) |
| 1031 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteSessionFile(recovery, captured, JsonOptions) |
| 1031 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(recovery)) |
| 1033 | local-declaration | 지역 변수를 선언합니다: var trusted=next.Context.LineageValid && !next.ReadOnly; |
| 1033 | variable-initializer | 변수의 초기값을 지정합니다: trusted=next.Context.LineageValid && !next.ReadOnly |
| 1034 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 1034 | assignment | 값을 대상에 대입합니다: ProxySource=null |
| 1034 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 1034 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray() |
| 1034 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }) |
| 1034 | conditional-expression | 조건에 따라 결과식을 선택합니다: trusted?next.Points:next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray() |
| 1034 | local-declaration | 지역 변수를 선언합니다: var points=trusted?next.Points:next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray(); |
| 1034 | variable-initializer | 변수의 초기값을 지정합니다: points=trusted?next.Points:next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray() |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 1035 | local-declaration | 지역 변수를 선언합니다: var replacement=new CManualInspectionWorkspace(); |
| 1035 | variable-initializer | 변수의 초기값을 지정합니다: replacement=new CManualInspectionWorkspace() |
| 1036 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.Load(context,points,next.Values,next.Limits,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 1037 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(nextCheckpoint) |
| 1037 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(nextCheckpoint)) |
| 1039 | try | 예외 처리 범위입니다: try |
| 1041 | await | 비동기 완료를 기다립니다: await ReadSessionFileAsync(nextCheckpoint, token) |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSessionFileAsync(nextCheckpoint, token) |
| 1041 | local-declaration | 지역 변수를 선언합니다: var saved = (await ReadSessionFileAsync(nextCheckpoint, token)).Bundle; |
| 1041 | variable-initializer | 변수의 초기값을 지정합니다: saved = (await ReadSessionFileAsync(nextCheckpoint, token)).Bundle |
| 1042 | if | 조건에 따라 분기합니다: if (saved is null &#124;&#124; saved.SchemaVersion!=1 &#124;&#124; saved.Simulation!=(_backend is CManualInspectionReplayBackend)) |
| 1043 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("이전 작업 형식 또는 실행 모드가 다릅니다.") |
| 1043 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("이전 작업 형식 또는 실행 모드가 다릅니다."); |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.RestoreSession(ExpandSession(saved.Session,next),context,points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(saved.Session,next) |
| 1045 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.ConfirmEditableMeasurementContext(context,next.StoredInitializedOffsetKeys) |
| 1046 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(saved) |
| 1048 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 1048 | throw | 예외를 발생/전달합니다: throw; |
| 1049 | catch | 지정 예외를 처리합니다: catch (Exception error) when (error is JsonException or InvalidOperationException or InvalidDataException or IOException or ArgumentException) |
| 1050 | assignment | 값을 대상에 대입합니다: _persistence="이전 작업 원문은 Recovery에 보존 · 현재 기준으로 새 측정 가능 · "+error.Message |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.SeedConsumedMeasurements(old.ConsumedMeasurementHistory.Select(v=>new KeyValuePair<string,string>(v.Key,v.Token))) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.ConsumedMeasurementHistory.Select(v=>new KeyValuePair<string,string>(v.Key,v.Token)) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyValuePair<string,string>(v.Key,v.Token) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.SeedConsumedMeasurements(old.AppliedMeasurements) |
| 1054 | assignment | 값을 대상에 대입합니다: connected=replacement |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: connected.SeedConsumedMeasurements(_backend.ConsumedMeasurements) |
| 1057 | assignment | 값을 대상에 대입합니다: _engine=connected |
| 1057 | assignment | 값을 대상에 대입합니다: _source=next with { Context=context,ReadOnly=false } |
| 1057 | assignment | 값을 대상에 대입합니다: Context=context |
| 1057 | assignment | 값을 대상에 대입합니다: ReadOnly=false |
| 1058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 1058 | if | 조건에 따라 분기합니다: if (!same) |
| 1059 | assignment | 값을 대상에 대입합니다: _explicitResultView=nextExplicitResultView |
| 1060 | assignment | 값을 대상에 대입합니다: _stageX=_stageY=double.NaN |
| 1060 | assignment | 값을 대상에 대입합니다: _stageY=double.NaN |
| 1060 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 1060 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(_source!) |
| 1061 | assignment | 값을 대상에 대입합니다: _synchronizationText="현재 모델 기준 재연결 · 이전 출처는 보존하며 새 측정 가능합니다." |
| 1062 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 1063 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 1063 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="새 작업 기준의 최종 저장 보정 확인 중" |
| 1063 | if | 조건에 따라 분기합니다: if (!same) |
| 1064 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 1064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 1065 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("모델·가공 회차·좌표 또는 활성 Offset이 바뀌어 새 기준으로 연결했습니다. 대상을 다시 확인하고 측정하세요.") |
| 1065 | if | 조건에 따라 분기합니다: if (!same) |
| 1065 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("모델·가공 회차·좌표 또는 활성 Offset이 바뀌어 새 기준으로 연결했습니다. 대상을 다시 확인하고 측정하세요."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReconnectEditableSource"]
 N0["L997 try"]
 M -->|포함| N0
 N1["L998 catch"]
 N0 -->|포함| N1
 N2["L1004 if"]
 N1 -->|포함| N2
 N3["L1005 else"]
 N2 -->|포함| N3
 N4["L1008 if"]
 M -->|포함| N4
 N5["L1019 if"]
 M -->|포함| N5
 N6["L1023 else"]
 N5 -->|포함| N6
 N7["L1031 if"]
 N6 -->|포함| N7
 N8["L1037 if"]
 N6 -->|포함| N8
 N9["L1039 try"]
 N8 -->|포함| N9
 N10["L1042 if"]
 N9 -->|포함| N10
 N11["L1048 catch"]
 N9 -->|포함| N11
 N12["L1049 catch"]
 N9 -->|포함| N12
 N13["L1058 if"]
 M -->|포함| N13
 N14["L1063 if"]
 M -->|포함| N14
 N15["L1065 if"]
 M -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Run` · L1068–1168

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1068–1168](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1068-L1168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Run(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:636–636](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L636-L636) | Run | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1070 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 1072 | .RemainingKeys.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1072 | request.Keys.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1073 | request.MeasurementMode.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1077 | keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row, int BeamNo)>.ToHashSet<(int CellNo, int HeadNo, int Row, int BeamNo)>() |
| 1077 | keys.Select(_engine.GetPoint).Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, (int CellNo, int HeadNo, int Row, int BeamNo)>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, (int CellNo, int HeadNo, int Row, int BeamNo)>) |
| 1077 | keys.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1078 | _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1078 | _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1078 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1078 | groups.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row, int BeamNo)>.Contains((int CellNo, int HeadNo, int Row, int BeamNo)) |
| 1081 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1088 | _engine.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1334 |
| 1088 | _engine.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1315 |
| 1095 | replay.Configure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Configure(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:30 |
| 1097 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 1098 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1765 |
| 1098 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 1127 | _backend.ExecuteFlyingAsync | candidate | OverloadResolutionFailure |
| 1130 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1137 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 1139 | _backend.ExecutePointAsync | candidate | OverloadResolutionFailure |
| 1141 | _engine.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1353 |
| 1142 | PublishProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |
| 1144 | Received | candidate | OverloadResolutionFailure |
| 1145 | FlushDueCheckpointAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1755 |
| 1147 | _engine.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1371 |
| 1149 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1154 | _engine.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1371 |
| 1159 | FlushDueCheckpointAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1755 |
| 1165 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1070 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1070 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1071 | local-declaration | 지역 변수를 선언합니다: var retry = action == EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining; |
| 1071 | variable-initializer | 변수의 초기값을 지정합니다: retry = action == EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining |
| 1072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .RemainingKeys.ToArray() |
| 1072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.ToArray() |
| 1072 | conditional-expression | 조건에 따라 결과식을 선택합니다: retry ? _engine.Operation?.RemainingKeys.ToArray() ?? [] : request.Keys.ToArray() |
| 1072 | local-declaration | 지역 변수를 선언합니다: var keys = retry ? _engine.Operation?.RemainingKeys.ToArray() ?? [] : request.Keys.ToArray(); |
| 1072 | variable-initializer | 변수의 초기값을 지정합니다: keys = retry ? _engine.Operation?.RemainingKeys.ToArray() ?? [] : request.Keys.ToArray() |
| 1073 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.MeasurementMode.Equals("FLYING", StringComparison.OrdinalIgnoreCase) |
| 1073 | local-declaration | 지역 변수를 선언합니다: var flying = !retry && request.MeasurementMode.Equals("FLYING", StringComparison.OrdinalIgnoreCase) && action != EN_MANUAL_INSPECTION_UI_ACTION.Move && action != EN_MANUAL_INSPECTION_UI_ACTION.Measure; |
| 1073 | variable-initializer | 변수의 초기값을 지정합니다: flying = !retry && request.MeasurementMode.Equals("FLYING", StringComparison.OrdinalIgnoreCase) && action != EN_MANUAL_INSPECTION_UI_ACTION.Move && action != EN_MANUAL_INSPECTION_UI_ACTION.Measure |
| 1075 | if | 조건에 따라 분기합니다: if (flying) |
| 1077 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet() |
| 1077 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)) |
| 1077 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(_engine.GetPoint) |
| 1077 | local-declaration | 지역 변수를 선언합니다: var groups = keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet(); |
| 1077 | variable-initializer | 변수의 초기값을 지정합니다: groups = keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet() |
| 1078 | assignment | 값을 대상에 대입합니다: keys = _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray() |
| 1078 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray() |
| 1078 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key) |
| 1078 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))) |
| 1078 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo)) |
| 1080 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && keys.Length != 1) |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 위치 측정은 확인된 한 위치에서만 실행합니다.") |
| 1081 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 위치 측정은 확인된 한 위치에서만 실행합니다."); |
| 1082 | conditional-expression | 조건에 따라 결과식을 선택합니다: retry ? EN_MANUAL_OPERATION_KIND.MoveMeasure : action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flying ? EN_MANU |
| 1082 | local-declaration | 지역 변수를 선언합니다: var kind = retry ? EN_MANUAL_OPERATION_KIND.MoveMeasure : action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flyin |
| 1082 | switch-expression | 값별 결과식을 선택합니다: action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flying ? EN_MANUAL_OPERATION_KIND.Flying : EN_MANUAL_OPERATION_ |
| 1082 | variable-initializer | 변수의 초기값을 지정합니다: kind = retry ? EN_MANUAL_OPERATION_KIND.MoveMeasure : action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flying ?  |
| 1086 | conditional-expression | 조건에 따라 결과식을 선택합니다: flying ? EN_MANUAL_OPERATION_KIND.Flying : EN_MANUAL_OPERATION_KIND.MoveMeasure |
| 1088 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BeginOperation(_engine.PreviewOperation(kind, keys, retry)) |
| 1088 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewOperation(kind, keys, retry) |
| 1088 | local-declaration | 지역 변수를 선언합니다: var operation = _engine.BeginOperation(_engine.PreviewOperation(kind, keys, retry)); |
| 1088 | variable-initializer | 변수의 초기값을 지정합니다: operation = _engine.BeginOperation(_engine.PreviewOperation(kind, keys, retry)) |
| 1089 | assignment | 값을 대상에 대입합니다: _hasProgressTimestamp = false |
| 1089 | assignment | 값을 대상에 대입합니다: _pendingPointPublication = false |
| 1090 | assignment | 값을 대상에 대입합니다: _isMeasurementInProgress = kind != EN_MANUAL_OPERATION_KIND.Move |
| 1091 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = null |
| 1092 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = [] |
| 1093 | try | 예외 처리 범위입니다: try |
| 1095 | assignment | 값을 대상에 대입합니다: Keys = keys |
| 1095 | assignment | 값을 대상에 대입합니다: Fault = retry ? "NONE" : request.Fault |
| 1095 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replay.Configure(request with { Keys = keys, Fault = retry ? "NONE" : request.Fault }) |
| 1095 | conditional-expression | 조건에 따라 결과식을 선택합니다: retry ? "NONE" : request.Fault |
| 1095 | if | 조건에 따라 분기합니다: if (_backend is CManualInspectionReplayBackend replay) |
| 1096 | assignment | 값을 대상에 대입합니다: _status = $"{kind} · {operation.Keys.Count:N0}점 · 완료 후 정리 확인까지 탭을 잠급니다." |
| 1097 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING",kind==EN_MANUAL_OPERATION_KIND.Move?"이동 준비 중":"측정 준비 중",publish:false) |
| 1097 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING" |
| 1097 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind==EN_MANUAL_OPERATION_KIND.Move?"이동 준비 중":"측정 준비 중" |
| 1098 | assignment | 값을 대상에 대입합니다: _checkpointDue=false |
| 1098 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 1127 | await | 비동기 완료를 기다립니다: await _backend.ExecuteFlyingAsync(_source!, keys, Received, Progress, ActiveTargets,FlushDueCheckpointAsync, token) |
| 1127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExecuteFlyingAsync(_source!, keys, Received, Progress, ActiveTargets,FlushDueCheckpointAsync, token) |
| 1127 | if | 조건에 따라 분기합니다: if (flying) |
| 1128 | else | 앞 조건이 거짓인 경로입니다: else |
| 1128 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in operation.Keys) |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1131 | if | 조건에 따라 분기합니다: if (_isMeasurementInProgress) |
| 1133 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = key |
| 1134 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = [key] |
| 1137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 1139 | await | 비동기 완료를 기다립니다: await _backend.ExecutePointAsync(_source!, key, kind, Progress, token) |
| 1139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExecutePointAsync(_source!, key, kind, Progress, token) |
| 1139 | local-declaration | 지역 변수를 선언합니다: var value = await _backend.ExecutePointAsync(_source!, key, kind, Progress, token); |
| 1139 | variable-initializer | 변수의 초기값을 지정합니다: value = await _backend.ExecutePointAsync(_source!, key, kind, Progress, token) |
| 1140 | if | 조건에 따라 분기합니다: if (kind == EN_MANUAL_OPERATION_KIND.Move) |
| 1141 | assignment | 값을 대상에 대입합니다: _stageX = value.ReviewXmm |
| 1141 | assignment | 값을 대상에 대입합니다: _stageY = value.StageYmm |
| 1141 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=key |
| 1141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MarkOperationPointCompleted(operation.Id, key) |
| 1142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishProgress(pointsChanged: false, force: _engine.Operation!.CompletedKeys.Count == 1 &#124;&#124; _engine.Operation.CompletedKeys.Count == operation.Keys.Count) |
| 1144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Received(value) |
| 1144 | else | 앞 조건이 거짓인 경로입니다: else |
| 1145 | await | 비동기 완료를 기다립니다: await FlushDueCheckpointAsync(CancellationToken.None) |
| 1145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushDueCheckpointAsync(CancellationToken.None) |
| 1147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CompleteOperation(operation.Id) |
| 1147 | local-declaration | 지역 변수를 선언합니다: var completed = _engine.CompleteOperation(operation.Id); |
| 1147 | variable-initializer | 변수의 초기값을 지정합니다: completed = _engine.CompleteOperation(operation.Id) |
| 1148 | assignment | 값을 대상에 대입합니다: _status = "측정/이동 완료 · 보정 저장 없음 · 필요할 때 일괄 보정을 사용하세요." + (completed.Errors.Count > 0 ? "\n" + string.Join("\n", completed.Errors) : "") |
| 1149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", completed.Errors) |
| 1149 | conditional-expression | 조건에 따라 결과식을 선택합니다: completed.Errors.Count > 0 ? "\n" + string.Join("\n", completed.Errors) : "" |
| 1151 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 1153 | if | 조건에 따라 분기합니다: if (_engine.Operation?.State == EN_MANUAL_OPERATION_STATE.Running) |
| 1154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CompleteOperation(operation.Id, e is OperationCanceledException ? EN_MANUAL_OPERATION_STATE.Stopped : EN_MANUAL_OPERATION_STATE.Error, e.Message) |
| 1154 | conditional-expression | 조건에 따라 결과식을 선택합니다: e is OperationCanceledException ? EN_MANUAL_OPERATION_STATE.Stopped : EN_MANUAL_OPERATION_STATE.Error |
| 1155 | throw | 예외를 발생/전달합니다: throw; |
| 1157 | finally | 종료 정리 구간입니다: finally |
| 1159 | await | 비동기 완료를 기다립니다: await FlushDueCheckpointAsync(CancellationToken.None) |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushDueCheckpointAsync(CancellationToken.None) |
| 1159 | try | 예외 처리 범위입니다: try |
| 1160 | finally | 종료 정리 구간입니다: finally |
| 1162 | assignment | 값을 대상에 대입합니다: _isMeasurementInProgress = false |
| 1163 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = null |
| 1164 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = [] |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Run"]
 N0["L1075 if"]
 M -->|포함| N0
 N1["L1080 if"]
 M -->|포함| N1
 N2["L1082 switch-expression"]
 M -->|포함| N2
 N3["L1093 try"]
 M -->|포함| N3
 N4["L1095 if"]
 N3 -->|포함| N4
 N5["L1127 if"]
 N3 -->|포함| N5
 N6["L1128 else"]
 N5 -->|포함| N6
 N7["L1128 foreach"]
 N5 -->|포함| N7
 N8["L1131 if"]
 N6 -->|포함| N8
 N9["L1140 if"]
 N6 -->|포함| N9
 N10["L1144 else"]
 N9 -->|포함| N10
 N11["L1151 catch"]
 N3 -->|포함| N11
 N12["L1153 if"]
 N11 -->|포함| N12
 N13["L1157 finally"]
 N3 -->|포함| N13
 N14["L1159 try"]
 N13 -->|포함| N14
 N15["L1160 finally"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Received` · L1099–1114

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1099–1114](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1099-L1114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Received(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Menu.Menus.CManualInspectionMeasurement | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1099 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2010 |
| 1101 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1102 | _engine.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:249 |
| 1104 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1104 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1104 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1104 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1104 | CManualInspectionUiPoint.Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:128 |
| 1106 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1107 | _engine.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1353 |
| 1110 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 1111 | PublishProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |
| 1113 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { token.ThrowIfCancellationRequested(); _engine.RecordMeasurement(value.Key, value.Measurement, operation.Id); _lastMeasuredPointKey=value.Key; _measurementSequence++; _lastMeasurementText=$"{_engine.GetPoint(… |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RecordMeasurement(value.Key, value.Measurement, operation.Id) |
| 1103 | assignment | 값을 대상에 대입합니다: _lastMeasuredPointKey=value.Key |
| 1104 | assignment | 값을 대상에 대입합니다: _lastMeasurementText=$"{_engine.GetPoint(value.Key).CellNo} Cell · H{_engine.GetPoint(value.Key).HeadNo:00} · S{_engine.GetPoint(value.Key).ShotNo} · B{_engine.GetPoint(value.Key).BeamNo} · {value.Measurement.Judge} · ΔX/Y {CManua |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(value.Measurement.ErrorXUm,value.Measurement.ErrorYUm) |
| 1105 | if | 조건에 따라 분기합니다: if (value.Measurement.Judge is not ("OK" or "NG")) |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{value.Key}: 유효한 측정 응답이 없습니다.") |
| 1106 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{value.Key}: 유효한 측정 응답이 없습니다."); |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MarkOperationPointCompleted(operation.Id, value.Key) |
| 1108 | assignment | 값을 대상에 대입합니다: _stageX = value.ReviewXmm |
| 1108 | assignment | 값을 대상에 대입합니다: _stageY = value.StageYmm |
| 1108 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=value.Key |
| 1109 | assignment | 값을 대상에 대입합니다: _status = $"{_engine.Operation!.CompletedKeys.Count:N0} / {operation.Keys.Count:N0}점 · {value.Key} · {value.Measurement.Judge}" |
| 1110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("MEASURING",_engine.Operation.CompletedKeys.Count==operation.Keys.Count?"측정 결과 수신 · 정리 중":_status,indeterminate:false,publish:false) |
| 1110 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.Operation.CompletedKeys.Count==operation.Keys.Count?"측정 결과 수신 · 정리 중":_status |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishProgress(pointsChanged: true, force: _engine.Operation.CompletedKeys.Count == 1 &#124;&#124; _engine.Operation.CompletedKeys.Count == operation.Keys.Count) |
| 1113 | assignment | 값을 대상에 대입합니다: _checkpointDue=true |
| 1113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 1113 | if | 조건에 따라 분기합니다: if (DateTimeOffset.UtcNow - _lastCheckpoint > TimeSpan.FromSeconds(2)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Received"]
 N0["L1105 if"]
 M -->|포함| N0
 N1["L1113 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Progress` · L1115–1116

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1115–1116](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1115-L1116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Progress(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1115 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2010 |
| 1115 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 1116 | PublishProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1115 | assignment | 값을 대상에 대입합니다: _status = text |
| 1115 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING" |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { _status = text;SetProgress(kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING",text, indeterminate:operation.Keys.Count==1,publish:false);PublishProgress(pointsChanged: false); }) |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING",text, indeterminate:operation.Keys.Count==1,publish:false) |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishProgress(pointsChanged: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ActiveTargets` · L1117–1126

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1117–1126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1117-L1126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ActiveTargets(System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| active | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1117 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2010 |
| 1120 | active.Distinct(StringComparer.Ordinal).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1120 | active.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1121 | current.Except(operation.Keys,StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 1121 | current.Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1122 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1125 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { if (_engine.Operation?.Id != operation.Id &#124;&#124; !_isMeasurementInProgress) return; var current = active.Distinct(StringComparer.Ordinal).ToArray(); if (current.Except(operation.Keys,StringComparer.Ordinal).Any(… |
| 1119 | if | 조건에 따라 분기합니다: if (_engine.Operation?.Id != operation.Id &#124;&#124; !_isMeasurementInProgress) |
| 1119 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Distinct(StringComparer.Ordinal).ToArray() |
| 1120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Distinct(StringComparer.Ordinal) |
| 1120 | local-declaration | 지역 변수를 선언합니다: var current = active.Distinct(StringComparer.Ordinal).ToArray(); |
| 1120 | variable-initializer | 변수의 초기값을 지정합니다: current = active.Distinct(StringComparer.Ordinal).ToArray() |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Except(operation.Keys,StringComparer.Ordinal).Any() |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Except(operation.Keys,StringComparer.Ordinal) |
| 1121 | if | 조건에 따라 분기합니다: if (current.Except(operation.Keys,StringComparer.Ordinal).Any()) |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 Flying 작업에 없는 측정 대상 표시를 받았습니다.") |
| 1122 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 Flying 작업에 없는 측정 대상 표시를 받았습니다."); |
| 1123 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = null |
| 1124 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = current |
| 1125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ActiveTargets"]
 N0["L1119 if"]
 M -->|포함| N0
 N1["L1121 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InitializeOffsets` · L1170–1183

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1170–1183](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1170-L1183)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.InitializeOffsets(Drilling.UI.Views.CManualInspectionUiRequest) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:504–504](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L504-L504) | InitializeOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1174 | IdleTransitionPreview | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1199 |
| 1175 | ApplyOffsetInitialization | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1185 |
| 1176 | sandbox.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 1177 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1177 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1180 | _engine.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:930 |
| 1182 | ApplyOffsetInitialization | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1185 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IdleTransitionPreview() |
| 1174 | local-declaration | 지역 변수를 선언합니다: var sandbox=IdleTransitionPreview(); |
| 1174 | variable-initializer | 변수의 초기값을 지정합니다: sandbox=IdleTransitionPreview() |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyOffsetInitialization(sandbox,request) |
| 1176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.ValidateCandidate(false) |
| 1176 | local-declaration | 지역 변수를 선언합니다: var check=sandbox.ValidateCandidate(false); |
| 1176 | variable-initializer | 변수의 초기값을 지정합니다: check=sandbox.ValidateCandidate(false) |
| 1177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset Init을 적용하지 않았습니다. 기존 작업과 파일을 유지합니다.\n"+string.Join("\n",check.Errors)) |
| 1177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",check.Errors) |
| 1177 | if | 조건에 따라 분기합니다: if (!check.Ok) |
| 1177 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset Init을 적용하지 않았습니다. 기존 작업과 파일을 유지합니다.\n"+string.Join("\n",check.Errors)); |
| 1178 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 1180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ReleaseIncompleteOperation("명시 Offset Init 요청으로 미완료 작업 전환") |
| 1182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyOffsetInitialization(_engine,request) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InitializeOffsets"]
 N0["L1177 if"]
 M -->|포함| N0
 N1["L1178 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyOffsetInitialization` · L1185–1191

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1185–1191](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1185-L1191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| engine | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1175–1175](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1175-L1175) | ApplyOffsetInitialization | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1182–1182](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1182-L1182) | ApplyOffsetInitialization | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1188 | engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1188 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1189 | engine.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:632 |
| 1189 | engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1187 | local-declaration | 지역 변수를 선언합니다: var cell=request.CurrentCellNo; |
| 1187 | variable-initializer | 변수의 초기값을 지정합니다: cell=request.CurrentCellNo |
| 1188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Points.Any(p=>p.CellNo==cell.Value) |
| 1188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("초기화할 현재 Cell 하나를 먼저 선택하세요.") |
| 1188 | if | 조건에 따라 분기합니다: if (cell is not >0&#124;&#124;!engine.Points.Any(p=>p.CellNo==cell.Value)) |
| 1188 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("초기화할 현재 Cell 하나를 먼저 선택하세요."); |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildScopedOffsetReplacementCandidate(cell.Value,engine.ActiveOffsets,engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal), "현재 Cell 측정 보정 초기화 · 보호 설정/다른 Cell 유지",true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyOffsetInitialization"]
 N0["L1188 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireCurrentCell` · L1193–1197

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1193–1197](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1193-L1197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:556–556](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L556-L556) | RequireCurrentCell | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1237–1237](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1237-L1237) | RequireCurrentCell | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1315–1315](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1315-L1315) | RequireCurrentCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1195 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1195 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(p=>p.CellNo==cell.Value) |
| 1195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("작업할 현재 Cell 하나를 먼저 선택하세요. 전체 Cell 보기에서는 저장하지 않습니다.") |
| 1195 | if | 조건에 따라 분기합니다: if (cell is not >0&#124;&#124;!_engine.Points.Any(p=>p.CellNo==cell.Value)) |
| 1195 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("작업할 현재 Cell 하나를 먼저 선택하세요. 전체 Cell 보기에서는 저장하지 않습니다."); |
| 1196 | return | 호출자에게 값 또는 제어를 반환합니다: return cell.Value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireCurrentCell"]
 N0["L1195 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IdleTransitionPreview` · L1199–1205

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1199–1205](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1199-L1205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1174–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1174-L1174) | IdleTransitionPreview | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1214–1214](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1214-L1214) | IdleTransitionPreview | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1267–1267](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1267-L1267) | IdleTransitionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1201 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 1202 | preview.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1485 |
| 1202 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 1203 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1204 | preview.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:930 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 1201 | local-declaration | 지역 변수를 선언합니다: var preview=new CManualInspectionWorkspace(); |
| 1201 | variable-initializer | 변수의 초기값을 지정합니다: preview=new CManualInspectionWorkspace() |
| 1202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 1202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.RestoreSession(_engine.CaptureSession(),_engine.Context!,_engine.Points,_engine.ActiveOffsets,_source!.FieldEvaluator, _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal)) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.ReleaseIncompleteOperation("명시 수동 작업 전환 사전검증") |
| 1204 | return | 호출자에게 값 또는 제어를 반환합니다: return preview; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CopyReference` · L1207–1232

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1207–1232](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1207-L1232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.CopyReference(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:601–601](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L601-L601) | CopyReference | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1209 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 1210 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1210 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1214 | IdleTransitionPreview | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1199 |
| 1215 | sandbox.CanCopyMeasurementReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyMeasurementReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:880 |
| 1215 | sandbox.PreviewMeasurementReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:889 |
| 1216 | sandbox.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:774 |
| 1217 | _engine.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:930 |
| 1219 | _engine.CanCopyMeasurementReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyMeasurementReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:880 |
| 1221 | _engine.PreviewMeasurementReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:889 |
| 1222 | _engine.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:905 |
| 1228 | _engine.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:774 |
| 1229 | _engine.ConfirmMeasurementReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmMeasurementReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:849 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1209 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(request.Reason) |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("대표 복사 사유를 입력하세요.") |
| 1210 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(request.Reason)) |
| 1210 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("대표 복사 사유를 입력하세요."); |
| 1211 | local-declaration | 지역 변수를 선언합니다: var reference=request.ReferenceKey ?? ""; |
| 1211 | variable-initializer | 변수의 초기값을 지정합니다: reference=request.ReferenceKey ?? "" |
| 1212 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IdleTransitionPreview() |
| 1214 | local-declaration | 지역 변수를 선언합니다: var sandbox=IdleTransitionPreview(); |
| 1214 | variable-initializer | 변수의 초기값을 지정합니다: sandbox=IdleTransitionPreview() |
| 1215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.CanCopyMeasurementReferenceState(reference) |
| 1215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.PreviewMeasurementReferenceStateCopy(reference,request.Keys) |
| 1215 | if | 조건에 따라 분기합니다: if (sandbox.CanCopyMeasurementReferenceState(reference)) |
| 1216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.PreviewMeasurementReferenceCopy(reference,request.Keys) |
| 1216 | else | 앞 조건이 거짓인 경로입니다: else |
| 1217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ReleaseIncompleteOperation("명시 대표 복사 요청으로 미완료 작업 전환") |
| 1219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CanCopyMeasurementReferenceState(reference) |
| 1219 | if | 조건에 따라 분기합니다: if (_engine.CanCopyMeasurementReferenceState(reference)) |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReferenceStateCopy(reference,request.Keys) |
| 1221 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewMeasurementReferenceStateCopy(reference,request.Keys); |
| 1221 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewMeasurementReferenceStateCopy(reference,request.Keys) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ConfirmReferenceStateCopy(preview,request.Keys,request.Reason) |
| 1223 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 1224 | assignment | 값을 대상에 대입합니다: _status=$"{preview.Targets.Count:N0}점에 대표의 {preview.Judge} 빈 상태를 반영했습니다. 실제 모델 Offset·원측정·파일은 유지합니다." |
| 1226 | else | 앞 조건이 거짓인 경로입니다: else |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReferenceCopy(reference,request.Keys) |
| 1228 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewMeasurementReferenceCopy(reference,request.Keys); |
| 1228 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewMeasurementReferenceCopy(reference,request.Keys) |
| 1229 | assignment | 값을 대상에 대입합니다: _allowManual=true |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ConfirmMeasurementReferenceCopy(preview,request.Keys,request.Reason) |
| 1230 | assignment | 값을 대상에 대입합니다: _status=$"대표 측정편차·판정 {preview.Targets.Count:N0}점 복사 · 아직 CSV에 저장하지 않았습니다. 현재 Cell 일괄 보정으로 반영하세요. 원측정은 보존합니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CopyReference"]
 N0["L1210 if"]
 M -->|포함| N0
 N1["L1212 if"]
 M -->|포함| N1
 N2["L1215 if"]
 N1 -->|포함| N2
 N3["L1216 else"]
 N2 -->|포함| N3
 N4["L1219 if"]
 M -->|포함| N4
 N5["L1226 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StageOffsetValue` · L1234–1258

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1234–1258](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1234-L1258)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StageOffsetValue(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:605–605](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L605-L605) | StageOffsetValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1236 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 1237 | RequireCurrentCell | resolved | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1193 |
| 1238 | request.Keys.Distinct(StringComparer.Ordinal).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1238 | request.Keys.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1239 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1240 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1241 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1242 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1242 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1243 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1245 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 1246 | _engine.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1250 | _engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1250 | _engine.ActiveInitializedOffsetKeys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1251 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1251 | request.Reason.Trim | resolved | string string.Trim() |
| 1252 | _engine.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:632 |
| 1253 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1254 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 1257 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1236 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireCurrentCell(request.CurrentCellNo) |
| 1237 | local-declaration | 지역 변수를 선언합니다: var cell=RequireCurrentCell(request.CurrentCellNo); |
| 1237 | variable-initializer | 변수의 초기값을 지정합니다: cell=RequireCurrentCell(request.CurrentCellNo) |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal).ToArray() |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal) |
| 1238 | local-declaration | 지역 변수를 선언합니다: var keys=request.Keys.Distinct(StringComparer.Ordinal).ToArray(); |
| 1238 | variable-initializer | 변수의 초기값을 지정합니다: keys=request.Keys.Distinct(StringComparer.Ordinal).ToArray() |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset을 수정할 Shot 한 점을 선택하세요.") |
| 1239 | if | 조건에 따라 분기합니다: if (keys.Length!=1) |
| 1239 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset을 수정할 Shot 한 점을 선택하세요."); |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(keys[0]) |
| 1240 | local-declaration | 지역 변수를 선언합니다: var point=_engine.GetPoint(keys[0]); |
| 1240 | variable-initializer | 변수의 초기값을 지정합니다: point=_engine.GetPoint(keys[0]) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell의 유효한 Shot을 선택하세요.") |
| 1241 | if | 조건에 따라 분기합니다: if (point.CellNo!=cell&#124;&#124;point.Masked) |
| 1241 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell의 유효한 Shot을 선택하세요."); |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 1242 | if | 조건에 따라 분기합니다: if (request.OffsetXUm is not double x&#124;&#124;request.OffsetYUm is not double y&#124;&#124;!double.IsFinite(x)&#124;&#124;!double.IsFinite(y)) |
| 1243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("최종 Offset X/Y를 유효한 숫자로 입력하세요.") |
| 1243 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("최종 Offset X/Y를 유효한 숫자로 입력하세요."); |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(x,y) |
| 1245 | local-declaration | 지역 변수를 선언합니다: var final=new ST_MANUAL_OFFSET(x,y); |
| 1245 | variable-initializer | 변수의 초기값을 지정합니다: final=new ST_MANUAL_OFFSET(x,y) |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.ToDictionary( p=>p.Key, p=>p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key], StringComparer.Ordinal) |
| 1246 | local-declaration | 지역 변수를 선언합니다: var values=_engine.Points.ToDictionary( p=>p.Key, p=>p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key], StringComparer.Ordinal); |
| 1246 | variable-initializer | 변수의 초기값을 지정합니다: values=_engine.Points.ToDictionary( p=>p.Key, p=>p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key], StringComparer.Ordinal) |
| 1248 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key] |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey) |
| 1250 | local-declaration | 지역 변수를 선언합니다: var initialized=_engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 1250 | variable-initializer | 변수의 초기값을 지정합니다: initialized=_engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(request.Reason) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Reason.Trim() |
| 1251 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(request.Reason)?"사용자 선택 Shot 절대 Offset 편집":request.Reason.Trim() |
| 1251 | local-declaration | 지역 변수를 선언합니다: var reason=string.IsNullOrWhiteSpace(request.Reason)?"사용자 선택 Shot 절대 Offset 편집":request.Reason.Trim(); |
| 1251 | variable-initializer | 변수의 초기값을 지정합니다: reason=string.IsNullOrWhiteSpace(request.Reason)?"사용자 선택 Shot 절대 Offset 편집":request.Reason.Trim() |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildScopedOffsetReplacementCandidate(cell,values,initialized,reason,false,"OFFSET_EDIT", new HashSet<string>([point.OffsetKey],StringComparer.Ordinal)) |
| 1253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>([point.OffsetKey],StringComparer.Ordinal) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 1254 | local-declaration | 지역 변수를 선언합니다: var check=_engine.ValidateCandidate(false); |
| 1254 | variable-initializer | 변수의 초기값을 지정합니다: check=_engine.ValidateCandidate(false) |
| 1255 | assignment | 값을 대상에 대입합니다: _status=check.Ok ? $"{point.Key}의 최종 Offset을 Cell #{cell} Draft로 열었습니다. SAVE OFFSET으로 저장하세요." : "Offset Draft 검증 확인 필요: "+string.Join("\n",check.Errors) |
| 1255 | conditional-expression | 조건에 따라 결과식을 선택합니다: check.Ok ? $"{point.Key}의 최종 Offset을 Cell #{cell} Draft로 열었습니다. SAVE OFFSET으로 저장하세요." : "Offset Draft 검증 확인 필요: "+string.Join("\n",check.Errors) |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",check.Errors) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StageOffsetValue"]
 N0["L1239 if"]
 M -->|포함| N0
 N1["L1241 if"]
 M -->|포함| N1
 N2["L1242 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ForceMeasurement` · L1260–1273

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1260–1273](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1260-L1273)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ForceMeasurement(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:603–603](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L603-L603) | ForceMeasurement | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1262 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 1263 | request.Keys.Select(_engine.GetPoint).Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1263 | request.Keys.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1264 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1267 | IdleTransitionPreview | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1199 |
| 1267 | preview.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:333 |
| 1268 | _engine.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:930 |
| 1270 | _engine.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:333 |
| 1272 | request.Keys.Distinct(StringComparer.Ordinal).Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 1272 | request.Keys.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1262 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Select(_engine.GetPoint).Any(p=>!p.HasFiniteError&#124;&#124;p.IsMeasurementOffsetInitialized&#124;&#124;p.IsMeasurementStateCleared) |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Select(_engine.GetPoint) |
| 1263 | if | 조건에 따라 분기합니다: if (request.ForcedXUm is null&&request.ForcedYUm is null&&request.Keys.Select(_engine.GetPoint).Any(p=>!p.HasFiniteError&#124;&#124;p.IsMeasurementOffsetInitialized&#124;&#124;p.IsMeasurementStateCleared)) |
| 1264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 측정편차가 없습니다. 편차 X/Y를 직접 입력하세요. 기존 저장 Offset을 편차로 승인하지 않습니다.") |
| 1264 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 측정편차가 없습니다. 편차 X/Y를 직접 입력하세요. 기존 저장 Offset을 편차로 승인하지 않습니다."); |
| 1265 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 1267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IdleTransitionPreview() |
| 1267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.RecordMeasurementOperatorResults(request.Keys,request.ForcedXUm,request.ForcedYUm,request.Reason) |
| 1267 | local-declaration | 지역 변수를 선언합니다: var preview=IdleTransitionPreview(); |
| 1267 | variable-initializer | 변수의 초기값을 지정합니다: preview=IdleTransitionPreview() |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ReleaseIncompleteOperation("명시 수동 측정 완료 요청으로 미완료 작업 전환") |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RecordMeasurementOperatorResults(request.Keys,request.ForcedXUm,request.ForcedYUm,request.Reason) |
| 1271 | assignment | 값을 대상에 대입합니다: _allowManual=true |
| 1272 | assignment | 값을 대상에 대입합니다: _status=$"{request.Keys.Distinct(StringComparer.Ordinal).Count():N0}점 수동 OK 완료 · 원측정 보존 · 현재 Cell 일괄 보정에서 검사 후 저장" |
| 1272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal).Count() |
| 1272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ForceMeasurement"]
 N0["L1263 if"]
 M -->|포함| N0
 N1["L1265 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkApply` · L1275–1308

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1275–1308](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1275-L1308)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:582–582](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L582-L582) | BulkApply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:587–587](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L587-L587) | BulkApply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:591–591](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L591-L591) | BulkApply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:592–592](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L592-L592) | BulkApply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1279 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1281 | requestedCells.Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 1281 | requestedCells.Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 1281 | requestedCells.Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1282 | cells.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1282 | cells.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1282 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1283 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1284 | request.CellNos.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1285 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1286 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 1287 | cells.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1287 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1288 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1289 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1289 | cells.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 1292 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1293 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 1294 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1294 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1295 | Apply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1365 |
| 1298 | cells.ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1299 | _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1299 | _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1299 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1299 | scopeCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1300 | _engine.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:370 |
| 1301 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1302 | _engine.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:493 |
| 1303 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 1304 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1304 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1306 | Apply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1365 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell 범위가 유효하지 않습니다.") |
| 1279 | if | 조건에 따라 분기합니다: if (request.CurrentCellNo is <0) |
| 1279 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell 범위가 유효하지 않습니다."); |
| 1280 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.CurrentCellNo is >0?new[]{request.CurrentCellNo.Value}:request.CellNos |
| 1280 | local-declaration | 지역 변수를 선언합니다: IEnumerable<int> requestedCells=request.CurrentCellNo is >0?new[]{request.CurrentCellNo.Value}:request.CellNos; |
| 1280 | variable-initializer | 변수의 초기값을 지정합니다: requestedCells=request.CurrentCellNo is >0?new[]{request.CurrentCellNo.Value}:request.CellNos |
| 1281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedCells.Distinct().Order().ToArray() |
| 1281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedCells.Distinct().Order() |
| 1281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedCells.Distinct() |
| 1281 | local-declaration | 지역 변수를 선언합니다: var cells=requestedCells.Distinct().Order().ToArray(); |
| 1281 | variable-initializer | 변수의 초기값을 지정합니다: cells=requestedCells.Distinct().Order().ToArray() |
| 1282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Any(cell=>cell<=0) |
| 1282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell)) |
| 1282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(point=>point.CellNo==cell) |
| 1282 | if | 조건에 따라 분기합니다: if (cells.Length==0&#124;&#124;cells.Any(cell=>cell<=0)&#124;&#124;cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell))) |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("일괄 보정할 Cell을 선택하세요. 전체 Cell 보기에서는 선택한 Cell들만 저장합니다.") |
| 1283 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("일괄 보정할 Cell을 선택하세요. 전체 Cell 보기에서는 선택한 Cell들만 저장합니다."); |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.CellNos.Any(cell=>cell!=request.CurrentCellNo.Value) |
| 1284 | if | 조건에 따라 분기합니다: if (request.CurrentCellNo is >0&&request.CellNos.Any(cell=>cell!=request.CurrentCellNo.Value)) |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("열린 Cell과 선택 Cell 범위가 다릅니다. 대상을 다시 확인하세요.") |
| 1285 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("열린 Cell과 선택 Cell 범위가 다릅니다. 대상을 다시 확인하세요."); |
| 1286 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell)) |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(point=>point.CellNo==cell) |
| 1287 | if | 조건에 따라 분기합니다: if (cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell))) |
| 1288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 모델의 Cell 범위가 바뀌었습니다. 다시 선택하세요.") |
| 1288 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 모델의 Cell 범위가 바뀌었습니다. 다시 선택하세요."); |
| 1289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ",cells.Select(cell=>$"#{cell}")) |
| 1289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Select(cell=>$"#{cell}") |
| 1289 | local-declaration | 지역 변수를 선언합니다: var scope=string.Join(", ",cells.Select(cell=>$"#{cell}")); |
| 1289 | variable-initializer | 변수의 초기값을 지정합니다: scope=string.Join(", ",cells.Select(cell=>$"#{cell}")) |
| 1290 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("미저장 Offset 파일은 해당 Cell 하나만 저장하세요. 편집 중인 범위를 다른 Cell로 확대하지 않습니다.") |
| 1292 | if | 조건에 따라 분기합니다: if (cells.Length!=1&#124;&#124;_engine.Candidate!.ReplacementCellNo!=cells[0]) |
| 1292 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("미저장 Offset 파일은 해당 Cell 하나만 저장하세요. 편집 중인 범위를 다른 Cell로 확대하지 않습니다."); |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 1293 | local-declaration | 지역 변수를 선언합니다: var editCheck=_engine.ValidateCandidate(false); |
| 1293 | variable-initializer | 변수의 초기값을 지정합니다: editCheck=_engine.ValidateCandidate(false) |
| 1294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell의 Offset을 저장하지 않았습니다.\n"+string.Join("\n",editCheck.Errors)) |
| 1294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",editCheck.Errors) |
| 1294 | if | 조건에 따라 분기합니다: if (!editCheck.Ok) |
| 1294 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell의 Offset을 저장하지 않았습니다.\n"+string.Join("\n",editCheck.Errors)); |
| 1295 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 1295 | await | 비동기 완료를 기다립니다: await Apply(token,sourceVerified:true) |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(token,sourceVerified:true) |
| 1296 | assignment | 값을 대상에 대입합니다: _status=$"Cell {scope} 작업 Offset 저장 · 다른 Cell·보호 Offset 보존"+SaveConfirmationSuffix |
| 1296 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.ToHashSet() |
| 1298 | local-declaration | 지역 변수를 선언합니다: var scopeCells=cells.ToHashSet(); |
| 1298 | variable-initializer | 변수의 초기값을 지정합니다: scopeCells=cells.ToHashSet() |
| 1299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray() |
| 1299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key) |
| 1299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)) |
| 1299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scopeCells.Contains(p.CellNo) |
| 1299 | local-declaration | 지역 변수를 선언합니다: var cellKeys=_engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray(); |
| 1299 | variable-initializer | 변수의 초기값을 지정합니다: cellKeys=_engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray() |
| 1300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReplacement(cellKeys) |
| 1300 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewMeasurementReplacement(cellKeys); |
| 1300 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewMeasurementReplacement(cellKeys) |
| 1301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Cell {scope}에 일괄 보정할 결과가 없습니다. NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 수치한계 {preview.ExcludedNumeric:N0} / 이미 누적됨 {pr… |
| 1301 | if | 조건에 따라 분기합니다: if (preview.Keys.Count==0) |
| 1301 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Cell {scope}에 일괄 보정할 결과가 없습니다. NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 수치한계 {preview.ExcludedNumeric:N0} / 이미 누적됨 {previe |
| 1302 | assignment | 값을 대상에 대입합니다: _allowManual=preview.ManualCount>0 |
| 1302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildMeasurementReplacementCandidate(preview.Keys) |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(_allowManual) |
| 1303 | local-declaration | 지역 변수를 선언합니다: var validation=_engine.ValidateCandidate(_allowManual); |
| 1303 | variable-initializer | 변수의 초기값을 지정합니다: validation=_engine.ValidateCandidate(_allowManual) |
| 1304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("일괄 보정을 저장하지 않았습니다.\n"+string.Join("\n",validation.Errors)) |
| 1304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",validation.Errors) |
| 1304 | if | 조건에 따라 분기합니다: if (!validation.Ok) |
| 1304 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("일괄 보정을 저장하지 않았습니다.\n"+string.Join("\n",validation.Errors)); |
| 1306 | await | 비동기 완료를 기다립니다: await Apply(token, sourceVerified: true) |
| 1306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(token, sourceVerified: true) |
| 1307 | assignment | 값을 대상에 대입합니다: _status=$"Cell {scope} 일괄 보정 {preview.Keys.Count:N0}점 저장 · NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 수치한계 {preview.ExcludedNumeric:N0} / 이미 누적됨 {preview.Excluded |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BulkApply"]
 N0["L1279 if"]
 M -->|포함| N0
 N1["L1282 if"]
 M -->|포함| N1
 N2["L1284 if"]
 M -->|포함| N2
 N3["L1287 if"]
 M -->|포함| N3
 N4["L1290 if"]
 M -->|포함| N4
 N5["L1292 if"]
 N4 -->|포함| N5
 N6["L1294 if"]
 N4 -->|포함| N6
 N7["L1301 if"]
 M -->|포함| N7
 N8["L1304 if"]
 M -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RecalculateResultOffsets` · L1310–1355

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1310–1355](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1310-L1355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| mode | Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:594–594](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L594-L594) | RecalculateResultOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:596–596](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L596-L596) | RecalculateResultOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1313 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1314 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1315 | RequireCurrentCell | resolved | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1193 |
| 1316 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 1317 | _engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1317 | _engine.Points.Where(point=>point.CellNo==cell).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1317 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1318 | _source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet | unresolved | None |
| 1318 | _source.ImportedResults.Keys .Where | unresolved | None |
| 1319 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1321 | _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1321 | _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1321 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1322 | originalResultKeys.Contains | unresolved | None |
| 1322 | HasNewOutsideObservation | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewOutsideObservation(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1361 |
| 1326 | _engine.BuildFineResultRecalculationCandidate | candidate | OverloadResolutionFailure |
| 1327 | candidate.Rows.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Count<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1335 | _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1335 | _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1335 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1335 | HasNewWorkingResult | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewWorkingResult(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1357 |
| 1337 | _engine.PreviewResultRecalculation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewResultRecalculation(System.Collections.Generic.IEnumerable<string>?, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:376 |
| 1341 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1344 | _engine.BuildResultRecalculationCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildResultRecalculationCandidate(int, System.Collections.Generic.IEnumerable<string>, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:515 |
| 1351 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 1352 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1352 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_source?.SourcePath) |
| 1313 | if | 조건에 따라 분기합니다: if (!_explicitResultView&#124;&#124;string.IsNullOrWhiteSpace(_source?.SourcePath)) |
| 1314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 검사 결과 파일을 여세요. 현재 Offset만 연 상태에서는 결과 재계산을 실행하지 않습니다.") |
| 1314 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 검사 결과 파일을 여세요. 현재 Offset만 연 상태에서는 결과 재계산을 실행하지 않습니다."); |
| 1315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireCurrentCell(request.CurrentCellNo) |
| 1315 | local-declaration | 지역 변수를 선언합니다: var cell=RequireCurrentCell(request.CurrentCellNo); |
| 1315 | variable-initializer | 변수의 초기값을 지정합니다: cell=RequireCurrentCell(request.CurrentCellNo) |
| 1316 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray() |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key) |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell) |
| 1317 | local-declaration | 지역 변수를 선언합니다: var cellKeys=_engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray(); |
| 1317 | variable-initializer | 변수의 초기값을 지정합니다: cellKeys=_engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray() |
| 1318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet(StringComparer.Ordinal) |
| 1318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)) |
| 1318 | local-declaration | 지역 변수를 선언합니다: var originalResultKeys=_source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet(StringComparer.Ordinal); |
| 1318 | variable-initializer | 변수의 초기값을 지정합니다: originalResultKeys=_source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet(StringComparer.Ordinal) |
| 1319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(point=>point.Key==key&&point.CellNo==cell) |
| 1320 | local-declaration | 지역 변수를 선언합니다: var fineResult=_source.ResultType is "FINE" or "AUTO"; |
| 1320 | variable-initializer | 변수의 초기값을 지정합니다: fineResult=_source.ResultType is "FINE" or "AUTO" |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray() |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key) |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)) |
| 1321 | conditional-expression | 조건에 따라 결과식을 선택합니다: fineResult?_engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray():[] |
| 1321 | local-declaration | 지역 변수를 선언합니다: var extraMeasuredKeys=fineResult?_engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray():[]; |
| 1321 | variable-initializer | 변수의 초기값을 지정합니다: extraMeasuredKeys=fineResult?_engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray():[] |
| 1322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalResultKeys.Contains(point.Key) |
| 1322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasNewOutsideObservation(point) |
| 1323 | local-declaration | 지역 변수를 선언합니다: string calculationText; |
| 1323 | local-declaration | 지역 변수를 선언합니다: int appliedCount; |
| 1324 | if | 조건에 따라 분기합니다: if (fineResult&&extraMeasuredKeys.Length==0) |
| 1326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildFineResultRecalculationCandidate(cell,originalResultKeys,mode) |
| 1326 | local-declaration | 지역 변수를 선언합니다: var candidate=_engine.BuildFineResultRecalculationCandidate(cell,originalResultKeys,mode); |
| 1326 | variable-initializer | 변수의 초기값을 지정합니다: candidate=_engine.BuildFineResultRecalculationCandidate(cell,originalResultKeys,mode) |
| 1327 | assignment | 값을 대상에 대입합니다: appliedCount=candidate.Rows.Count(row=>row.Source is "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Count(row=>row.Source is "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1328 | assignment | 값을 대상에 대입합니다: calculationText=$"원래 Fine {_source.ResultLineCount:N0}줄 결과를 같은 X열 전체에 Y방향 보간 · {appliedCount:N0} Shot" |
| 1330 | else | 앞 조건이 거짓인 경로입니다: else |
| 1334 | conditional-expression | 조건에 따라 결과식을 선택합니다: fineResult ?_engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() :cellKeys |
| 1334 | local-declaration | 지역 변수를 선언합니다: var population=fineResult ?_engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() :cellKeys; |
| 1334 | variable-initializer | 변수의 초기값을 지정합니다: population=fineResult ?_engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() :cellKeys |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasNewWorkingResult(point) |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewResultRecalculation(population,mode) |
| 1337 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewResultRecalculation(population,mode); |
| 1337 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewResultRecalculation(population,mode) |
| 1338 | if | 조건에 따라 분기합니다: if (preview.Keys.Count==0) |
| 1340 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1340 | local-declaration | 지역 변수를 선언합니다: var action=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신"; |
| 1340 | variable-initializer | 변수의 초기값을 지정합니다: action=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Cell #{cell}에 보정값을 {action}할 OK 검사 결과가 없습니다.\n" +$"NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 이미 누적됨 {preview.ExcludedCo… |
| 1341 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Cell #{cell}에 보정값을 {action}할 OK 검사 결과가 없습니다.\n" +$"NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 이미 누적됨 {preview.ExcludedConsum |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildResultRecalculationCandidate(cell,preview.Keys,mode) |
| 1345 | assignment | 값을 대상에 대입합니다: appliedCount=preview.Keys.Count |
| 1346 | assignment | 값을 대상에 대입합니다: calculationText=fineResult ?$"Fine 원래 Line 밖 추가 검사 감지 · 전체 보간 없이 새로 검사·수정한 {appliedCount:N0} Shot만 1:1 반영" :$"OK 검사 결과 {appliedCount:N0} Shot을 1:1 반영" |
| 1346 | conditional-expression | 조건에 따라 결과식을 선택합니다: fineResult ?$"Fine 원래 Line 밖 추가 검사 감지 · 전체 보간 없이 새로 검사·수정한 {appliedCount:N0} Shot만 1:1 반영" :$"OK 검사 결과 {appliedCount:N0} Shot을 1:1 반영" |
| 1350 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 1351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 1351 | local-declaration | 지역 변수를 선언합니다: var validation=_engine.ValidateCandidate(false); |
| 1351 | variable-initializer | 변수의 초기값을 지정합니다: validation=_engine.ValidateCandidate(false) |
| 1352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("검사 결과 보정값 미리보기를 만들지 못했습니다.\n"+string.Join("\n",validation.Errors)) |
| 1352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",validation.Errors) |
| 1352 | if | 조건에 따라 분기합니다: if (!validation.Ok) |
| 1352 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("검사 결과 보정값 미리보기를 만들지 못했습니다.\n"+string.Join("\n",validation.Errors)); |
| 1353 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1353 | local-declaration | 지역 변수를 선언합니다: var modeText=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신"; |
| 1353 | variable-initializer | 변수의 초기값을 지정합니다: modeText=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1354 | assignment | 값을 대상에 대입합니다: _status=$"Cell #{cell} 보정값 재계산 및 {modeText} 미리보기 완료 · {calculationText} · 아직 저장되지 않음" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RecalculateResultOffsets"]
 N0["L1313 if"]
 M -->|포함| N0
 N1["L1324 if"]
 M -->|포함| N1
 N2["L1330 else"]
 N1 -->|포함| N2
 N3["L1338 if"]
 N2 -->|포함| N3
 N4["L1352 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasNewWorkingResult` · L1357–1359

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1357–1359](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1357-L1359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewWorkingResult(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1335–1335](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1335-L1335) | HasNewWorkingResult | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasNewOutsideObservation` · L1361–1363

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1361–1363](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1361-L1363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewOutsideObservation(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1322–1322](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1322-L1322) | HasNewOutsideObservation | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L1365–1410

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1365–1410](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1365-L1410)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |
| sourceVerified | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:508–508](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L508-L508) | Apply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1295–1295](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1295-L1295) | Apply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1306–1306](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1306-L1306) | Apply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1367 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 1368 | _engine.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1095 |
| 1372 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 1372 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1765 |
| 1372 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 1373 | snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1373 | snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 1373 | snapshot.Rows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1375 | _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1375 | _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1375 | _engine.Revisions.Last | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Last<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, bool>) |
| 1375 | changedShots.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1376 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string Kind, string RecipeId, string RunId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys, System.Collections.Generic.IReadOnlyList<int> InitializationCellNos, string? InputResultPath, string? OffsetEditBaseRevision, bool IsMeasurementReplacement, int? ReplacementCellNo, System.Collections.Generic.IEnumerable<<anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>> FileObservations, System.Linq.IOrderedEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> Tokens>>(<anonymous type: string Kind, string RecipeId, string RunId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys, System.Collections.Generic.IReadOnlyList<int> InitializationCellNos, string? InputResultPath, string? OffsetEditBaseRevision, bool IsMeasurementReplacement, int? ReplacementCellNo, System.Collections.Generic.IEnumerable<<anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>> FileObservations, System.Linq.IOrderedEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> Tokens>, System.Text.Json.JsonSerializerOptions?) |
| 1381 | snapshot.Rows.Where(r=>_engine.GetPoint(r.Key).AdoptedFileMeasurement is not null) .Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>>) |
| 1381 | snapshot.Rows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1381 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1382 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1383 | snapshot.Rows.Select(r => new { r.Key, r.MeasurementToken, r.Source, r.ReferenceKey, r.Reason, r.Final, OperatorResult=_engine.GetPoint(r.Key).OperatorResult, // A representative can be remeasured after the copy. Audit the raw captured by // that copy, not a newer raw currently displayed at the same reference key. ReferenceRaw = r.Source == "MANUAL… | resolved | System.Linq.IOrderedEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> System.Collections.Generic.IEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>>.OrderBy<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>, string>(System.Func<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>, string>) |
| 1383 | snapshot.Rows.Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>>) |
| 1384 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1387 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1390 | _backend.SaveCumulativeAsync | candidate | OverloadResolutionFailure |
| 1392 | _backend.SaveAsync | candidate | OverloadResolutionFailure |
| 1393 | _engine.CommitApplied | candidate | OverloadResolutionFailure |
| 1397 | snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1397 | snapshot.Rows.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 1401 | _engine.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1401 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1402 | _source.Points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1402 | _source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1403 | _source.AppliedOffsetKeys.Concat(_source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key)).ToHashSet | unresolved | None |
| 1403 | _source.AppliedOffsetKeys.Concat | unresolved | None |
| 1403 | _source.Points.Where(p => written.Contains(p.OffsetKey)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1403 | _source.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1403 | written.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1405 | BeginSaveConfirmation | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:304 |
| 1406 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |
| 1409 | _engine.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1219 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1367 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1367 | if | 조건에 따라 분기합니다: if (!sourceVerified) |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CreateApplySnapshot(_allowManual) |
| 1368 | local-declaration | 지역 변수를 선언합니다: var snapshot = _engine.CreateApplySnapshot(_allowManual); |
| 1368 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = _engine.CreateApplySnapshot(_allowManual) |
| 1369 | local-declaration | 지역 변수를 선언합니다: var committed=false; |
| 1369 | variable-initializer | 변수의 초기값을 지정합니다: committed=false |
| 1370 | try | 예외 처리 범위입니다: try |
| 1372 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("SAVING","보정값을 저장하는 중",publish:false) |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 1373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey) |
| 1373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP") |
| 1373 | local-declaration | 지역 변수를 선언합니다: var changedShots=snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 1373 | variable-initializer | 변수의 초기값을 지정합니다: changedShots=snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1374 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? snapshot.InitializedOffsetKeys : _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray() |
| 1374 | local-declaration | 지역 변수를 선언합니다: var initialized=snapshot.IsOffsetReplacement ? snapshot.InitializedOffsetKeys : _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray(); |
| 1374 | variable-initializer | 변수의 초기값을 지정합니다: initialized=snapshot.IsOffsetReplacement ? snapshot.InitializedOffsetKeys : _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray() |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray() |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)) |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId) |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: changedShots.Contains(k) |
| 1376 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION" |
| 1376 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE" |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { Kind = snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION", snapshot.RecipeId, snapshot.RunId, InitializedOff… |
| 1376 | local-declaration | 지역 변수를 선언합니다: var identity = JsonSerializer.Serialize(new { Kind = snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION", snapshot.RecipeId, snapshot.RunId, Initializ |
| 1376 | variable-initializer | 변수의 초기값을 지정합니다: identity = JsonSerializer.Serialize(new { Kind = snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION", snapshot.RecipeId, snapshot.RunId, InitializedOf |
| 1379 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? snapshot.BaseRevisionId : null |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(r=>_engine.GetPoint(r.Key).AdoptedFileMeasurement is not null) |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(r=>_engine.GetPoint(r.Key).AdoptedFileMeasurement is not null) .Select(r=>new { r.Key,Receipt=_engine.GetPoint(r.Key).AdoptedFileMeasurement }) |
| 1382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r => new { r.Key, r.MeasurementToken, r.Source, r.ReferenceKey, r.Reason, r.Final, OperatorResult=_engine.GetPoint(r.Key).OperatorResult, // A representative can be remeasured after the copy. Audit t… |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r => new { r.Key, r.MeasurementToken, r.Source, r.ReferenceKey, r.Reason, r.Final, OperatorResult=_engine.GetPoint(r.Key).OperatorResult, // A representative can be remeasured after the copy. Audit t… |
| 1384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1387 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Source == "MANUAL" ? _engine.GetPoint(r.Key).ProxySource?.ReferenceMeasurementToken : r.MeasurementToken |
| 1389 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot.Replacement |
| 1389 | local-declaration | 지역 변수를 선언합니다: var revision = snapshot.IsOffsetReplacement ? await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snaps |
| 1389 | variable-initializer | 변수의 초기값을 지정합니다: revision = snapshot.IsOffsetReplacement ? await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot. |
| 1390 | await | 비동기 완료를 기다립니다: await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue,token,snapshot. |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue,token,snaps… |
| 1392 | await | 비동기 완료를 기다립니다: await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, token, snapshot.ConsumedMeasurements) |
| 1392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, token, snapshot.ConsumedMeasurements) |
| 1393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CommitApplied(snapshot, revision, "Manual Inspection 검증된 보정 적용", _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null) |
| 1394 | conditional-expression | 조건에 따라 결과식을 선택합니다: _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null |
| 1395 | assignment | 값을 대상에 대입합니다: committed=true |
| 1396 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? changedShots : snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1396 | local-declaration | 지역 변수를 선언합니다: var written = snapshot.IsOffsetReplacement ? changedShots : snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 1396 | variable-initializer | 변수의 초기값을 지정합니다: written = snapshot.IsOffsetReplacement ? changedShots : snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r=>r.OffsetKey) |
| 1398 | assignment | 값을 대상에 대입합니다: _source = _source! with { Context = _engine.Context!, Values = _engine.ActiveOffsets, Points=_engine.Points.ToArray(),StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal), AppliedOffset |
| 1400 | assignment | 값을 대상에 대입합니다: Context = _engine.Context! |
| 1400 | assignment | 값을 대상에 대입합니다: Values = _engine.ActiveOffsets |
| 1401 | assignment | 값을 대상에 대입합니다: Points=_engine.Points.ToArray() |
| 1401 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.ToArray() |
| 1401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p.Key) |
| 1402 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys = snapshot.IsOffsetReplacement && !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue &#124;&#124; snapshot.InitializeAllReviewRows ? _source.Points.Select(p=>p.Key).ToHashSet(StringComparer.O |
| 1402 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement && !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue &#124;&#124; snapshot.InitializeAllReviewRows ? _source.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) : _source.Ap |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.AppliedOffsetKeys.Concat(_source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key)).ToHashSet(StringComparer.Ordinal) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.AppliedOffsetKeys.Concat(_source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key)) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Where(p => written.Contains(p.OffsetKey)) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: written.Contains(p.OffsetKey) |
| 1405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginSaveConfirmation() |
| 1406 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(CancellationToken.None,true) |
| 1406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(CancellationToken.None,true) |
| 1407 | assignment | 값을 대상에 대입합니다: _status = "모델 통합 Offset 저장 완료 · 보호 Offset·기존 파일/원측정 이력 보존"+SaveConfirmationSuffix |
| 1409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.AbortApply(snapshot) |
| 1409 | catch | 지정 예외를 처리합니다: catch  |
| 1409 | if | 조건에 따라 분기합니다: if (!committed) |
| 1409 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Apply"]
 N0["L1367 if"]
 M -->|포함| N0
 N1["L1370 try"]
 M -->|포함| N1
 N2["L1409 catch"]
 N1 -->|포함| N2
 N3["L1409 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Restore` · L1412–1433

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1412–1433](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1412-L1433)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |
| redo | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:598–598](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L598-L598) | Restore | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:599–599](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L599-L599) | Restore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1414 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:978 |
| 1414 | _engine.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1229 |
| 1414 | _engine.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1226 |
| 1418 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 1418 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1765 |
| 1418 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |
| 1419 | _backend.SaveAsync | candidate | OverloadResolutionFailure |
| 1420 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string Kind, string RecipeId, string RunId, string BaseRevisionId, string RestoreTargetRevisionId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys>>(<anonymous type: string Kind, string RecipeId, string RunId, string BaseRevisionId, string RestoreTargetRevisionId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys>, System.Text.Json.JsonSerializerOptions?) |
| 1422 | _engine.CommitRestored | candidate | OverloadResolutionFailure |
| 1425 | _engine.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1426 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1427 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1643 |
| 1428 | BeginSaveConfirmation | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:304 |
| 1429 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |
| 1432 | _engine.AbortRestore | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortRestore(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1300 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1414 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CreateRestoreNextSnapshot() |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CreateRestorePreviousSnapshot() |
| 1414 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?_engine.CreateRestoreNextSnapshot():_engine.CreateRestorePreviousSnapshot() |
| 1414 | local-declaration | 지역 변수를 선언합니다: var snapshot = redo?_engine.CreateRestoreNextSnapshot():_engine.CreateRestorePreviousSnapshot(); |
| 1414 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = redo?_engine.CreateRestoreNextSnapshot():_engine.CreateRestorePreviousSnapshot() |
| 1415 | local-declaration | 지역 변수를 선언합니다: var committed=false; |
| 1415 | variable-initializer | 변수의 초기값을 지정합니다: committed=false |
| 1416 | try | 예외 처리 범위입니다: try |
| 1418 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("SAVING","저장 보정값을 복원하는 중",publish:false) |
| 1418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 1419 | await | 비동기 완료를 기다립니다: await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snapshot.Initial |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snapshot.Ini… |
| 1419 | local-declaration | 지역 변수를 선언합니다: var revision = await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, s |
| 1419 | variable-initializer | 변수의 초기값을 지정합니다: revision = await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snaps |
| 1420 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?"REDO":"UNDO" |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snapshot.InitializedOffsetKeys,snapshot.InitializationOffsetKeys }) |
| 1422 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?"사용자 요청 · 보정 다시 적용":"사용자 요청 · 보정 되돌리기" |
| 1422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CommitRestored(snapshot, revision, redo?"사용자 요청 · 보정 다시 적용":"사용자 요청 · 보정 되돌리기", _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null) |
| 1423 | conditional-expression | 조건에 따라 결과식을 선택합니다: _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null |
| 1424 | assignment | 값을 대상에 대입합니다: committed=true |
| 1425 | assignment | 값을 대상에 대입합니다: Context = _engine.Context! |
| 1425 | assignment | 값을 대상에 대입합니다: Values = _engine.ActiveOffsets |
| 1425 | assignment | 값을 대상에 대입합니다: Points=_engine.Points.ToArray() |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.ToArray() |
| 1425 | assignment | 값을 대상에 대입합니다: _source = _source! with { Context = _engine.Context!, Values = _engine.ActiveOffsets,Points=_engine.Points.ToArray(), StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) } |
| 1426 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginSaveConfirmation() |
| 1429 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(CancellationToken.None,true) |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(CancellationToken.None,true) |
| 1430 | assignment | 값을 대상에 대입합니다: _status=(redo?"보정을 다시 적용했습니다.":"이전 보정으로 되돌렸습니다.")+$" 되돌리기 {_engine.UndoCount}/10 · 다시 적용 {_engine.RedoCount}회 · 원측정 이력 보존"+SaveConfirmationSuffix |
| 1430 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?"보정을 다시 적용했습니다.":"이전 보정으로 되돌렸습니다." |
| 1432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.AbortRestore(snapshot) |
| 1432 | catch | 지정 예외를 처리합니다: catch  |
| 1432 | if | 조건에 따라 분기합니다: if (!committed) |
| 1432 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Restore"]
 N0["L1416 try"]
 M -->|포함| N0
 N1["L1432 catch"]
 N0 -->|포함| N1
 N2["L1432 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequestStop` · L1435–1450

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1435–1450](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1435-L1450)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:433–433](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L433-L433) | RequestStop | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1456–1456](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1456-L1456) | RequestStop | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L54-L54) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs#L12-L12) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs#L16-L16) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/PresentationCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L62-L62) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L44-L44) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L61-L61) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L92-L92) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/SyncCases.cs#L147-L147) | c.RequestStop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1439 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 1440 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 1441 | errors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1441 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1999 |
| 1442 | _backend.Stop | candidate | OverloadResolutionFailure |
| 1443 | errors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1443 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1999 |
| 1444 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1449 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 1449 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 1439 | local-declaration | 지역 변수를 선언합니다: var errors = new List<string>(); |
| 1439 | variable-initializer | 변수의 초기값을 지정합니다: errors = new List<string>() |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 1440 | try | 예외 처리 범위입니다: try |
| 1441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errors.Add("취소 전달: " + error.Message) |
| 1441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("cancellation callback", error) |
| 1441 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.Stop() |
| 1442 | if | 조건에 따라 분기합니다: if (_engine.Operation?.State == EN_MANUAL_OPERATION_STATE.Running) |
| 1442 | try | 예외 처리 범위입니다: try |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errors.Add("장비 STOP: " + error.Message) |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("device STOP request", error) |
| 1443 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1444 | assignment | 값을 대상에 대입합니다: _stopRequestError = string.Join(" / ", errors) |
| 1444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" / ", errors) |
| 1444 | if | 조건에 따라 분기합니다: if (errors.Count > 0) |
| 1445 | assignment | 값을 대상에 대입합니다: _status = "STOP 요청 · 이동/측정 정리 완료를 기다립니다." + (_stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "") |
| 1446 | conditional-expression | 조건에 따라 결과식을 선택합니다: _stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "" |
| 1449 | assignment | 값을 대상에 대입합니다: _message = _status |
| 1449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(IsBusy?"STOPPING":"IDLE",IsBusy?"중지 요청 · 정리 완료를 기다리는 중":"",publish:false) |
| 1449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 1449 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsBusy?"STOPPING":"IDLE" |
| 1449 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsBusy?"중지 요청 · 정리 완료를 기다리는 중":"" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequestStop"]
 N0["L1440 try"]
 M -->|포함| N0
 N1["L1441 catch"]
 N0 -->|포함| N1
 N2["L1442 if"]
 N3 -->|포함| N2
 N3["L1442 try"]
 M -->|포함| N3
 N4["L1443 catch"]
 N3 -->|포함| N4
 N5["L1444 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopAsync` · L1451–1458

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1451–1458](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1451-L1458)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:2778–2778](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2778-L2778) | ManualInspection.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L110-L110) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L133-L133) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L146-L146) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L53-L53) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs#L52-L52) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/PresentationCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L66-L66) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/Program.cs#L61-L61) | c.StopAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1456 | RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1435 |
| 1457 | cleanup.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 1457 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1453 | if | 조건에 따라 분기합니다: if (!IsBusy) |
| 1453 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1454 | local-declaration | 지역 변수를 선언합니다: var waitForCleanup = _waitForControlStop &#124;&#124; _engine.IsBusy &#124;&#124; _sessionWriteInProgress; |
| 1454 | variable-initializer | 변수의 초기값을 지정합니다: waitForCleanup = _waitForControlStop &#124;&#124; _engine.IsBusy &#124;&#124; _sessionWriteInProgress |
| 1455 | local-declaration | 지역 변수를 선언합니다: var cleanup = _idle; |
| 1455 | variable-initializer | 변수의 초기값을 지정합니다: cleanup = _idle |
| 1456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequestStop() |
| 1457 | await | 비동기 완료를 기다립니다: await cleanup.Task.WaitAsync(TimeSpan.FromSeconds(15)) |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cleanup.Task.WaitAsync(TimeSpan.FromSeconds(15)) |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(15) |
| 1457 | if | 조건에 따라 분기합니다: if (waitForCleanup && cleanup is not null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopAsync"]
 N0["L1453 if"]
 M -->|포함| N0
 N1["L1457 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateLevels` · L1460–1470

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1460–1470](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1460-L1470)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:618–618](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L618-L618) | UpdateLevels | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1704–1704](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1704-L1704) | UpdateLevels | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1463 | request.LevelNames.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 1463 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1463 | n.Trim | resolved | string string.Trim() |
| 1464 | request.LevelNames.Select(n => n.Trim()).Distinct(StringComparer.OrdinalIgnoreCase).Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 1464 | request.LevelNames.Select(n => n.Trim()).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1464 | request.LevelNames.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 1464 | n.Trim | resolved | string string.Trim() |
| 1465 | request.LevelBoundsUm.Any | resolved | bool System.Collections.Generic.IEnumerable<double>.Any<double>(System.Func<double, bool>) |
| 1465 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1467 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1468 | request.LevelBoundsUm.ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 1468 | request.LevelNames.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1462 | if | 조건에 따라 분기합니다: if (request.LevelMetric is not ("MAX_AXIS" or "RADIAL") &#124;&#124; request.LevelBoundsUm is not { Count: 3 } &#124;&#124; request.LevelNames is not { Count: 4 } &#124;&#124; request.LevelNames.Any(n => string.IsNullOrWhiteSpace(n) &#124;&#124; n.Trim().Length > …) |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Any(n => string.IsNullOrWhiteSpace(n) &#124;&#124; n.Trim().Length > 20) |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(n) |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: n.Trim() |
| 1464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Select(n => n.Trim()).Distinct(StringComparer.OrdinalIgnoreCase).Count() |
| 1464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Select(n => n.Trim()).Distinct(StringComparer.OrdinalIgnoreCase) |
| 1464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Select(n => n.Trim()) |
| 1464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: n.Trim() |
| 1465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelBoundsUm.Any(x => !double.IsFinite(x) &#124;&#124; x <= 0) |
| 1465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("표시 레벨은 유효한 지표·증가하는 경계3개·이름4개가 필요합니다.") |
| 1467 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("표시 레벨은 유효한 지표·증가하는 경계3개·이름4개가 필요합니다."); |
| 1468 | assignment | 값을 대상에 대입합니다: _levelMetric = request.LevelMetric |
| 1468 | assignment | 값을 대상에 대입합니다: _levelBounds = request.LevelBoundsUm.ToArray() |
| 1468 | assignment | 값을 대상에 대입합니다: _levelNames = request.LevelNames.ToArray() |
| 1468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelBoundsUm.ToArray() |
| 1468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.ToArray() |
| 1469 | assignment | 값을 대상에 대입합니다: _status = "표시 레벨만 변경했습니다. 원측정/판정/활성 보정은 바꾸지 않았습니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateLevels"]
 N0["L1462 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowPoint` · L1472–1488

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1472–1488](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1472-L1488)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowPoint(string?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:619–619](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L619-L619) | ShowPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1474 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1475 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 1475 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 1476 | Snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1479 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |
| 1480 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 1481 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1482 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1482 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1483 | _displayedImports.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionImportedResult) |
| 1483 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1485 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1485 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, System.Text.Json.JsonSerializerOptions?) |
| 1485 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 1486 | _engine.History.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY, bool>) |
| 1486 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1486 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>(Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY, System.Text.Json.JsonSerializerOptions?) |
| 1487 | ShowDetails | resolved · 동적 구현 선택 가능 | void System.Action<string, string>.Invoke(string, string) |
| 1487 | text.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(key) |
| 1474 | if | 조건에 따라 분기합니다: if (key is null) |
| 1474 | local-declaration | 지역 변수를 선언합니다: var p = _engine.GetPoint(key); |
| 1474 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1474 | variable-initializer | 변수의 초기값을 지정합니다: p = _engine.GetPoint(key) |
| 1475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 1475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine($"{p.Key}\nDESIGN {p.XMm:R}/{p.YMm:R} mm\n원시 기록의 작업 판정 {p.Judge} · {p.Source}") |
| 1475 | local-declaration | 지역 변수를 선언합니다: var text = new StringBuilder(); |
| 1475 | variable-initializer | 변수의 초기값을 지정합니다: text = new StringBuilder() |
| 1476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot.Points.FirstOrDefault(point => point.Key == key) |
| 1476 | local-declaration | 지역 변수를 선언합니다: var display = Snapshot.Points.FirstOrDefault(point => point.Key == key); |
| 1476 | variable-initializer | 변수의 초기값을 지정합니다: display = Snapshot.Points.FirstOrDefault(point => point.Key == key) |
| 1477 | if | 조건에 따라 분기합니다: if (display is not null) |
| 1479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) |
| 1479 | local-declaration | 지역 변수를 선언합니다: var level = CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds); |
| 1479 | variable-initializer | 변수의 초기값을 지정합니다: level = CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) |
| 1480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine($"표시 상태: {display.MeasurementStatusText}\n표시 편차: {display.MeasurementErrorText} µm · {(level.HasValue && !display.IsMasked ? $"L{level.Value + 1}" : "Level 없음")}\n근거: {display.MeasurementBasisText}") |
| 1480 | conditional-expression | 조건에 따라 결과식을 선택합니다: level.HasValue && !display.IsMasked ? $"L{level.Value + 1}" : "Level 없음" |
| 1481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine("보정에 사용된 측정 이력을 표시합니다. 아래 원측정/raw는 그대로 보존하며 표시 편차를 추가 보정으로 재누적하지 않습니다.") |
| 1481 | if | 조건에 따라 분기합니다: if (display.UsesAppliedMeasurement) |
| 1482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(display.MeasurementSourcePath) |
| 1482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine("표시 근거 파일: " + display.MeasurementSourcePath) |
| 1482 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(display.MeasurementSourcePath)) |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.TryGetValue(key, out var imported) |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine("최근 결과 파일: " + imported.Path) |
| 1483 | if | 조건에 따라 분기합니다: if (_displayedImports.TryGetValue(key, out var imported)) |
| 1485 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine(JsonSerializer.Serialize(p, new JsonSerializerOptions { WriteIndented = true })) |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(p, new JsonSerializerOptions { WriteIndented = true }) |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 1486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.History.Where(h => h.Key == key) |
| 1486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine(JsonSerializer.Serialize(item)) |
| 1486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(item) |
| 1486 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in _engine.History.Where(h => h.Key == key)) |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowDetails("원측정·변경 이력 · DESIGN µm / 원시 단위 명시", text.ToString()) |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.ToString() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowPoint"]
 N0["L1474 if"]
 M -->|포함| N0
 N1["L1477 if"]
 M -->|포함| N1
 N2["L1481 if"]
 N1 -->|포함| N2
 N3["L1482 if"]
 N1 -->|포함| N3
 N4["L1483 if"]
 N1 -->|포함| N4
 N5["L1486 foreach"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportSession` · L1490–1513

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1490–1513](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1490-L1513)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ImportSession(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:496–496](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L496-L496) | ImportSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1492 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1493 | ReadSessionFileAsync | resolved | System.Threading.Tasks.Task<(byte[] Bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Bundle)> Drilling.UI.Menu.Menus.CManualInspectionController.ReadSessionFileAsync(string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1650 |
| 1494 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1495 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1498 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1499 | new CManualInspectionReplayBackend | candidate | OverloadResolutionFailure |
| 1503 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 1503 | bundle.Session.Points.Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1503 | bundle.Session.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1504 | _engine.RestoreSession | candidate | OverloadResolutionFailure |
| 1505 | _engine.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 1506 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1643 |
| 1506 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1702 |
| 1512 | _displayedImports.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Clear() |
| 1512 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(false, "json") |
| 1492 | if | 조건에 따라 분기합니다: if (file is null) |
| 1492 | local-declaration | 지역 변수를 선언합니다: var file = ChooseFile(false, "json"); |
| 1492 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1492 | variable-initializer | 변수의 초기값을 지정합니다: file = ChooseFile(false, "json") |
| 1493 | await | 비동기 완료를 기다립니다: await ReadSessionFileAsync(file, token) |
| 1493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSessionFileAsync(file, token) |
| 1493 | local-declaration | 지역 변수를 선언합니다: var bundle = (await ReadSessionFileAsync(file, token)).Bundle ?? throw new InvalidDataException("세션 파일이 비어 있습니다."); |
| 1493 | variable-initializer | 변수의 초기값을 지정합니다: bundle = (await ReadSessionFileAsync(file, token)).Bundle ?? throw new InvalidDataException("세션 파일이 비어 있습니다.") |
| 1494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("세션 파일이 비어 있습니다.") |
| 1494 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("세션 파일이 비어 있습니다.") |
| 1495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("지원하지 않는 네이티브 세션 버전입니다.") |
| 1495 | if | 조건에 따라 분기합니다: if (bundle.SchemaVersion != 1) |
| 1495 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("지원하지 않는 네이티브 세션 버전입니다."); |
| 1496 | if | 조건에 따라 분기합니다: if (bundle.Simulation) |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("실제 설비 모드에 SIM 세션을 적용할 수 없습니다.") |
| 1498 | if | 조건에 따라 분기합니다: if (!_production.IsSimulation) |
| 1498 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("실제 설비 모드에 SIM 세션을 적용할 수 없습니다."); |
| 1499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReplayBackend(bundle.Scenario, _production.StateDirectory, bundle.Session) |
| 1499 | local-declaration | 지역 변수를 선언합니다: var simulation = new CManualInspectionReplayBackend(bundle.Scenario, _production.StateDirectory, bundle.Session); |
| 1499 | variable-initializer | 변수의 초기값을 지정합니다: simulation = new CManualInspectionReplayBackend(bundle.Scenario, _production.StateDirectory, bundle.Session) |
| 1500 | assignment | 값을 대상에 대입합니다: _backend = simulation |
| 1502 | assignment | 값을 대상에 대입합니다: _backend = _production |
| 1502 | else | 앞 조건이 거짓인 경로입니다: else |
| 1503 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()) |
| 1503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()) |
| 1503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Session.Points.Select(p => p.Key).ToArray() |
| 1503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Session.Points.Select(p => p.Key) |
| 1503 | local-declaration | 지역 변수를 선언합니다: var next = await _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()); |
| 1503 | variable-initializer | 변수의 초기값을 지정합니다: next = await _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()) |
| 1504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RestoreSession(bundle.Session, next.Context, next.Points, next.Values, next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 1505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.SeedConsumedMeasurements(_backend.ConsumedMeasurements) |
| 1506 | assignment | 값을 대상에 대입합니다: _source = next |
| 1506 | assignment | 값을 대상에 대입합니다: _status = "실제 Recipe/Run/보정과 대조해 세션을 불러왔습니다. 자동 동작은 재개하지 않습니다." |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(bundle) |
| 1507 | assignment | 값을 대상에 대입합니다: _explicitResultView = false |
| 1508 | assignment | 값을 대상에 대입합니다: _stageX = _stageY = double.NaN |
| 1508 | assignment | 값을 대상에 대입합니다: _stageY = double.NaN |
| 1508 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 1509 | assignment | 값을 대상에 대입합니다: _syncPending = _engine.HasIncompleteMeasurements && next.ImportedResults.Count > 0 |
| 1510 | assignment | 값을 대상에 대입합니다: _syncQueued = _syncPending |
| 1511 | assignment | 값을 대상에 대입합니다: _synchronizationText = "현재 세션 연결 · 최근 측정·활성 보정 자동 확인" |
| 1512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.Clear() |
| 1512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ImportSession"]
 N0["L1492 if"]
 M -->|포함| N0
 N1["L1495 if"]
 M -->|포함| N1
 N2["L1496 if"]
 M -->|포함| N2
 N3["L1498 if"]
 N2 -->|포함| N3
 N4["L1502 else"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportSession` · L1515–1522

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1515–1522](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1515-L1522)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportSession(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:497–497](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L497-L497) | ExportSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1517 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1518 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1519 | Bundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1645 |
| 1520 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 1520 | WriteSessionFile | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.WriteSessionFile(string, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1686 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("내보낼 작업 상태가 없습니다.") |
| 1517 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1517 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("내보낼 작업 상태가 없습니다."); |
| 1518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true, "json") |
| 1518 | if | 조건에 따라 분기합니다: if (file is null) |
| 1518 | local-declaration | 지역 변수를 선언합니다: var file = ChooseFile(true, "json"); |
| 1518 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1518 | variable-initializer | 변수의 초기값을 지정합니다: file = ChooseFile(true, "json") |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bundle() |
| 1519 | local-declaration | 지역 변수를 선언합니다: var captured=Bundle(); |
| 1519 | variable-initializer | 변수의 초기값을 지정합니다: captured=Bundle() |
| 1520 | await | 비동기 완료를 기다립니다: await Task.Run(() => WriteSessionFile(file, captured, JsonOptions), token) |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => WriteSessionFile(file, captured, JsonOptions), token) |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteSessionFile(file, captured, JsonOptions) |
| 1521 | assignment | 값을 대상에 대입합니다: _status = "현재 세션을 JSON으로 내보냈습니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportSession"]
 N0["L1517 if"]
 M -->|포함| N0
 N1["L1518 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportCsv` · L1524–1544

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1524–1544](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1524-L1544)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCsv(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:498–498](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L498-L498) | ExportCsv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1526 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1527 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1529 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder(string?) |
| 1530 | .Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 1531 | Snapshot.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1534 | candidates.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(string) |
| 1536 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |
| 1541 | sb.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1541 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1541 | row.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<object?>.Select<object?, string>(System.Func<object?, string>) |
| 1543 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Text.Encoding, System.Threading.CancellationToken) |
| 1543 | sb.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 1543 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("내보낼 결과가 없습니다.") |
| 1526 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1526 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("내보낼 결과가 없습니다."); |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true, "csv") |
| 1527 | if | 조건에 따라 분기합니다: if (file is null) |
| 1527 | local-declaration | 지역 변수를 선언합니다: var file = ChooseFile(true, "csv"); |
| 1527 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1527 | variable-initializer | 변수의 초기값을 지정합니다: file = ChooseFile(true, "csv") |
| 1529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder("KEY,CELL,HEAD,SHOT,BEAM,ROW,COLUMN,DESIGN_X_MM,DESIGN_Y_MM,WORK_JUDGE,WORK_DX_DESIGN_UM,WORK_DY_DESIGN_UM,ORIGINAL_JUDGE,ORIGINAL_DX_DESIGN_UM,ORIGINAL_DY_DESIGN_UM,STATE_SOURCE,REFERENCE_KEY,BASE_X_DE… |
| 1529 | local-declaration | 지역 변수를 선언합니다: var sb = new StringBuilder("KEY,CELL,HEAD,SHOT,BEAM,ROW,COLUMN,DESIGN_X_MM,DESIGN_Y_MM,WORK_JUDGE,WORK_DX_DESIGN_UM,WORK_DY_DESIGN_UM,ORIGINAL_JUDGE,ORIGINAL_DX_DESIGN_UM,ORIGINAL_DY_DESIGN_UM,STATE_SOURCE,REFERENCE_KEY,BASE_X_DES |
| 1529 | variable-initializer | 변수의 초기값을 지정합니다: sb = new StringBuilder("KEY,CELL,HEAD,SHOT,BEAM,ROW,COLUMN,DESIGN_X_MM,DESIGN_Y_MM,WORK_JUDGE,WORK_DX_DESIGN_UM,WORK_DY_DESIGN_UM,ORIGINAL_JUDGE,ORIGINAL_DX_DESIGN_UM,ORIGINAL_DY_DESIGN_UM,STATE_SOURCE,REFERENCE_KEY,BASE_X_DESIGN_ |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Rows.ToDictionary(r => r.Key) |
| 1530 | local-declaration | 지역 변수를 선언합니다: var bases = _engine.ActiveOffsets; |
| 1530 | local-declaration | 지역 변수를 선언합니다: var candidates = _engine.Candidate?.Rows.ToDictionary(r => r.Key) ?? []; |
| 1530 | variable-initializer | 변수의 초기값을 지정합니다: bases = _engine.ActiveOffsets |
| 1530 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _engine.Candidate?.Rows.ToDictionary(r => r.Key) ?? [] |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot.Points.ToDictionary(point => point.Key, StringComparer.Ordinal) |
| 1531 | local-declaration | 지역 변수를 선언합니다: var displayPoints = Snapshot.Points.ToDictionary(point => point.Key, StringComparer.Ordinal); |
| 1531 | variable-initializer | 변수의 초기값을 지정합니다: displayPoints = Snapshot.Points.ToDictionary(point => point.Key, StringComparer.Ordinal) |
| 1532 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in _engine.Points) |
| 1534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.GetValueOrDefault(p.Key) |
| 1534 | local-declaration | 지역 변수를 선언합니다: var b = bases[p.Key]; |
| 1534 | local-declaration | 지역 변수를 선언합니다: var f = candidates.GetValueOrDefault(p.Key)?.Final; |
| 1534 | variable-initializer | 변수의 초기값을 지정합니다: b = bases[p.Key] |
| 1534 | variable-initializer | 변수의 초기값을 지정합니다: f = candidates.GetValueOrDefault(p.Key)?.Final |
| 1535 | local-declaration | 지역 변수를 선언합니다: var display = displayPoints[p.Key]; |
| 1535 | variable-initializer | 변수의 초기값을 지정합니다: display = displayPoints[p.Key] |
| 1536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) |
| 1536 | conditional-expression | 조건에 따라 결과식을 선택합니다: display.HasMeasurementHistory ? CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) : null |
| 1536 | local-declaration | 지역 변수를 선언합니다: var level = display.HasMeasurementHistory ? CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) : null; |
| 1536 | variable-initializer | 변수의 초기값을 지정합니다: level = display.HasMeasurementHistory ? CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) : null |
| 1537 | local-declaration | 지역 변수를 선언합니다: object?[] row = [p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.Row+1,p.Column+1,p.XMm,p.YMm,p.Judge,p.ErrorXUm,p.ErrorYUm, p.OriginalMeasurement?.Judge,p.OriginalMeasurement?.ErrorXUm,p.OriginalMeasurement?.ErrorYUm,p.Source,p.Proxy |
| 1537 | variable-initializer | 변수의 초기값을 지정합니다: row = [p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.Row+1,p.Column+1,p.XMm,p.YMm,p.Judge,p.ErrorXUm,p.ErrorYUm, p.OriginalMeasurement?.Judge,p.OriginalMeasurement?.ErrorXUm,p.OriginalMeasurement?.ErrorYUm,p.Source,p.ProxySource?.Re |
| 1540 | conditional-expression | 조건에 따라 결과식을 선택합니다: level.HasValue ? $"L{level.Value+1}" : "" |
| 1541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sb.AppendLine(string.Join(",", row.Select(Q))) |
| 1541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", row.Select(Q)) |
| 1541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Select(Q) |
| 1543 | assignment | 값을 대상에 대입합니다: _status = "작업·원측정·보정 기준을 구분한 CSV를 내보냈습니다." |
| 1543 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(file, sb.ToString(), new UTF8Encoding(true), token) |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(file, sb.ToString(), new UTF8Encoding(true), token) |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sb.ToString() |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportCsv"]
 N0["L1526 if"]
 M -->|포함| N0
 N1["L1527 if"]
 M -->|포함| N1
 N2["L1532 foreach"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Q` · L1528–1528

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1528–1528](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1528-L1528)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Q(object?) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | object? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1528 | (value is double d ? d.ToString("R", CultureInfo.InvariantCulture) : value?.ToString() ?? "").Replace | resolved | string string.Replace(string, string?) |
| 1528 | d.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1528 | .ToString | resolved · 동적 구현 선택 가능 | string? object.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (value is double d ? d.ToString("R", CultureInfo.InvariantCulture) : value?.ToString() ?? "").Replace("\"", "\"\"") |
| 1528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: d.ToString("R", CultureInfo.InvariantCulture) |
| 1528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 1528 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is double d ? d.ToString("R", CultureInfo.InvariantCulture) : value?.ToString() ?? "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportOffsetBundle` · L1546–1568

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1546–1568](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1546-L1568)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportOffsetBundle(string?, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| requestedPath | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:549–549](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L549-L549) | ExportOffsetBundle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1548 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1549 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1551 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |
| 1553 | _engine.Candidate!.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1559 | edit.InitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1560 | _source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1560 | _source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1560 | initialized.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1561 | edit.InitializationOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1563 | _backend.ExportOffsetBundleAsync | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 모델을 불러오세요.") |
| 1548 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1548 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 모델을 불러오세요."); |
| 1549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true,"json") |
| 1549 | local-declaration | 지역 변수를 선언합니다: var path=requestedPath??ChooseFile(true,"json"); |
| 1549 | variable-initializer | 변수의 초기값을 지정합니다: path=requestedPath??ChooseFile(true,"json") |
| 1550 | if | 조건에 따라 분기합니다: if (path is null) |
| 1550 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1551 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source,token) |
| 1551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source,token) |
| 1552 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.HasPendingOffsetEdit ? _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) : _engine.ActiveOffsets |
| 1552 | local-declaration | 지역 변수를 선언합니다: var values=_engine.HasPendingOffsetEdit ? _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) : _engine.ActiveOffsets; |
| 1552 | variable-initializer | 변수의 초기값을 지정합니다: values=_engine.HasPendingOffsetEdit ? _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) : _engine.ActiveOffsets |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) |
| 1555 | local-declaration | 지역 변수를 선언합니다: var exportSource=_source; |
| 1555 | variable-initializer | 변수의 초기값을 지정합니다: exportSource=_source |
| 1556 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 1558 | local-declaration | 지역 변수를 선언합니다: var edit=_engine.Candidate!; |
| 1558 | variable-initializer | 변수의 초기값을 지정합니다: edit=_engine.Candidate! |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1559 | local-declaration | 지역 변수를 선언합니다: var initialized=edit.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal); |
| 1559 | variable-initializer | 변수의 초기값을 지정합니다: initialized=edit.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1560 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=true |
| 1560 | assignment | 값을 대상에 대입합니다: Points=_source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray() |
| 1560 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray() |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }) |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Contains(p.OffsetKey) |
| 1560 | assignment | 값을 대상에 대입합니다: exportSource=_source with { HasExplicitMeasurementState=true,Points=_source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray(), InitializationCellNos=edit.InitializationCellNos, |
| 1561 | assignment | 값을 대상에 대입합니다: InitializationCellNos=edit.InitializationCellNos |
| 1561 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=edit.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1563 | await | 비동기 완료를 기다립니다: await _backend.ExportOffsetBundleAsync(exportSource,values,path, _engine.HasPendingOffsetEdit, _engine.HasPendingOffsetEdit && (_engine.Candidate!.InitializeAllReviewRows &#124;&#124; !_engine.Candidate.IsMeasurementOffsetInitialization),to |
| 1563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExportOffsetBundleAsync(exportSource,values,path, _engine.HasPendingOffsetEdit, _engine.HasPendingOffsetEdit && (_engine.Candidate!.InitializeAllReviewRows &#124;&#124; !_engine.Candidate.IsMeasurementOffsetInitialization… |
| 1566 | assignment | 값을 대상에 대입합니다: _status=_engine.HasPendingOffsetEdit?"통합 Offset 작업파일을 내보냈습니다 · 미저장 표시 · 실제 활성 보정 변경 없음" :"현재 적용된 모델 통합 Offset과 보호 설정 참고값·최종 좌표를 파일 하나로 내보냈습니다. 미적용 측정 후보는 제외했습니다." |
| 1566 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.HasPendingOffsetEdit?"통합 Offset 작업파일을 내보냈습니다 · 미저장 표시 · 실제 활성 보정 변경 없음" :"현재 적용된 모델 통합 Offset과 보호 설정 참고값·최종 좌표를 파일 하나로 내보냈습니다. 미적용 측정 후보는 제외했습니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportOffsetBundle"]
 N0["L1548 if"]
 M -->|포함| N0
 N1["L1550 if"]
 M -->|포함| N1
 N2["L1556 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportFinalOffsets` · L1570–1602

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1570–1602](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1570-L1602)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportFinalOffsets(string?, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| requestedPath | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:551–551](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L551-L551) | ExportFinalOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1572 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1578 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |
| 1579 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1580 | string.Concat | resolved | string string.Concat<char>(System.Collections.Generic.IEnumerable<char>) |
| 1580 | _source.Context.RecipeId.Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 1580 | Path.GetInvalidFileNameChars().Contains | resolved | bool System.ReadOnlySpan<char>.Contains<char>(char) |
| 1580 | Path.GetInvalidFileNameChars | resolved | char[] System.IO.Path.GetInvalidFileNameChars() |
| 1581 | .ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 1582 | new SaveFileDialog | unresolved | None |
| 1583 | dialog.ShowDialog | unresolved | None |
| 1585 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1588 | _finalOffsetReadGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 1591 | _backend.ExportFinalOffsetBundleAsync | candidate | OverloadResolutionFailure |
| 1592 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1593 | AcceptFinalOffsets | candidate | OverloadResolutionFailure |
| 1601 | _finalOffsetReadGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 1601 | ScheduleFinalOffsetFollowup | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:332 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 모델을 불러오세요.") |
| 1572 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1572 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 모델을 불러오세요."); |
| 1573 | local-declaration | 지역 변수를 선언합니다: var path=requestedPath; |
| 1573 | variable-initializer | 변수의 초기값을 지정합니다: path=requestedPath |
| 1574 | if | 조건에 따라 분기합니다: if (path is null) |
| 1576 | if | 조건에 따라 분기합니다: if (ChooseFile==DefaultChooseFile) |
| 1578 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 1578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 1579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(_finalOffsetStatus) |
| 1579 | if | 조건에 따라 분기합니다: if (_finalOffsets is null) |
| 1579 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(_finalOffsetStatus); |
| 1580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Concat(_source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch)) |
| 1580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch) |
| 1580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars().Contains(ch) |
| 1580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars() |
| 1580 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.GetInvalidFileNameChars().Contains(ch)?'_':ch |
| 1580 | local-declaration | 지역 변수를 선언합니다: var name=string.Concat(_source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch)); |
| 1580 | variable-initializer | 변수의 초기값을 지정합니다: name=string.Concat(_source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch)) |
| 1581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("yyyyMMddHHmmssfff",CultureInfo.InvariantCulture) |
| 1581 | local-declaration | 지역 변수를 선언합니다: var revision=_finalOffsets.SavedAt?.ToString("yyyyMMddHHmmssfff",CultureInfo.InvariantCulture)??"initial"; |
| 1581 | variable-initializer | 변수의 초기값을 지정합니다: revision=_finalOffsets.SavedAt?.ToString("yyyyMMddHHmmssfff",CultureInfo.InvariantCulture)??"initial" |
| 1582 | assignment | 값을 대상에 대입합니다: Filter="최종 저장 Offset (*.json)&#124;*.json" |
| 1582 | assignment | 값을 대상에 대입합니다: DefaultExt=".json" |
| 1582 | assignment | 값을 대상에 대입합니다: FileName=$"{name}_final_r{revision}.json" |
| 1582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SaveFileDialog { Filter="최종 저장 Offset (*.json)&#124;*.json",DefaultExt=".json",FileName=$"{name}_final_r{revision}.json" } |
| 1582 | local-declaration | 지역 변수를 선언합니다: var dialog=new SaveFileDialog { Filter="최종 저장 Offset (*.json)&#124;*.json",DefaultExt=".json",FileName=$"{name}_final_r{revision}.json" }; |
| 1582 | variable-initializer | 변수의 초기값을 지정합니다: dialog=new SaveFileDialog { Filter="최종 저장 Offset (*.json)&#124;*.json",DefaultExt=".json",FileName=$"{name}_final_r{revision}.json" } |
| 1583 | assignment | 값을 대상에 대입합니다: path=dialog.ShowDialog()==true?dialog.FileName:null |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 1583 | conditional-expression | 조건에 따라 결과식을 선택합니다: dialog.ShowDialog()==true?dialog.FileName:null |
| 1585 | assignment | 값을 대상에 대입합니다: path=ChooseFile(true,"json") |
| 1585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true,"json") |
| 1585 | else | 앞 조건이 거짓인 경로입니다: else |
| 1587 | if | 조건에 따라 분기합니다: if (path is null) |
| 1587 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1588 | await | 비동기 완료를 기다립니다: await _finalOffsetReadGate.WaitAsync(token) |
| 1588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.WaitAsync(token) |
| 1589 | try | 예외 처리 범위입니다: try |
| 1591 | await | 비동기 완료를 기다립니다: await _backend.ExportFinalOffsetBundleAsync(_source,path,token) |
| 1591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExportFinalOffsetBundleAsync(_source,path,token) |
| 1591 | local-declaration | 지역 변수를 선언합니다: var saved=await _backend.ExportFinalOffsetBundleAsync(_source,path,token); |
| 1591 | variable-initializer | 변수의 초기값을 지정합니다: saved=await _backend.ExportFinalOffsetBundleAsync(_source,path,token) |
| 1592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("최종 저장 보정 내보내기 결과를 확인할 수 없습니다.") |
| 1592 | if | 조건에 따라 분기합니다: if (saved is null) |
| 1592 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("최종 저장 보정 내보내기 결과를 확인할 수 없습니다."); |
| 1593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcceptFinalOffsets(saved) |
| 1594 | assignment | 값을 대상에 대입합니다: _status="현재 모델의 최종 저장 누적 Offset·보호 설정 참고값·최종 좌표를 내보냈습니다. 작업 중인 미저장 후보와 원측정은 유지했습니다." |
| 1596 | catch | 지정 예외를 처리합니다: catch  |
| 1598 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 1598 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="최종 저장 보정 내보내기 실패 · 최신 기준을 다시 확인하세요." |
| 1599 | throw | 예외를 발생/전달합니다: throw; |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.Release() |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleFinalOffsetFollowup() |
| 1601 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportFinalOffsets"]
 N0["L1572 if"]
 M -->|포함| N0
 N1["L1574 if"]
 M -->|포함| N1
 N2["L1576 if"]
 N1 -->|포함| N2
 N3["L1579 if"]
 N2 -->|포함| N3
 N4["L1585 else"]
 N2 -->|포함| N4
 N5["L1587 if"]
 M -->|포함| N5
 N6["L1589 try"]
 M -->|포함| N6
 N7["L1592 if"]
 N6 -->|포함| N7
 N8["L1596 catch"]
 N6 -->|포함| N8
 N9["L1601 finally"]
 N6 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportCurrentOffsetCsv` · L1604–1636

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1604–1636](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1604-L1636)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCurrentOffsetCsv(string?, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| requestedPath | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:553–553](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L553-L553) | ExportCurrentOffsetCsv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1606 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1613 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:253 |
| 1614 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1615 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1616 | CreateCurrentOffsetCsvSaveDialog | resolved | SaveFileDialog Drilling.UI.Menu.Menus.CManualInspectionController.CreateCurrentOffsetCsvSaveDialog(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1638 |
| 1617 | dialog.ShowDialog | unresolved | None |
| 1620 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1623 | _finalOffsetReadGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 1628 | _backend.ExportCurrentOffsetCsvAsync | candidate | OverloadResolutionFailure |
| 1629 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1630 | AcceptFinalOffsets | candidate | OverloadResolutionFailure |
| 1631 | StringComparer.OrdinalIgnoreCase.Equals | resolved | bool System.StringComparer.Equals(string?, string?) |
| 1631 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 1631 | Path.GetFullPath | candidate | OverloadResolutionFailure |
| 1635 | _finalOffsetReadGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 1635 | ScheduleFinalOffsetFollowup | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:332 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 모델을 불러오세요.") |
| 1606 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1606 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 모델을 불러오세요."); |
| 1607 | local-declaration | 지역 변수를 선언합니다: var path=requestedPath; |
| 1607 | variable-initializer | 변수의 초기값을 지정합니다: path=requestedPath |
| 1608 | local-declaration | 지역 변수를 선언합니다: var overwriteConfirmed=false; |
| 1608 | variable-initializer | 변수의 초기값을 지정합니다: overwriteConfirmed=false |
| 1609 | if | 조건에 따라 분기합니다: if (path is null) |
| 1611 | if | 조건에 따라 분기합니다: if (ChooseFile==DefaultChooseFile) |
| 1613 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 1613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 1614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_finalOffsets.FilePath) |
| 1614 | if | 조건에 따라 분기합니다: if (_finalOffsets is null &#124;&#124; string.IsNullOrWhiteSpace(_finalOffsets.FilePath)) |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 모델에 내보낼 최종 Review Offset CSV가 없습니다.") |
| 1615 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 모델에 내보낼 최종 Review Offset CSV가 없습니다."); |
| 1616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateCurrentOffsetCsvSaveDialog(_finalOffsets) |
| 1616 | local-declaration | 지역 변수를 선언합니다: var dialog=CreateCurrentOffsetCsvSaveDialog(_finalOffsets); |
| 1616 | variable-initializer | 변수의 초기값을 지정합니다: dialog=CreateCurrentOffsetCsvSaveDialog(_finalOffsets) |
| 1617 | assignment | 값을 대상에 대입합니다: path=dialog.ShowDialog()==true?dialog.FileName:null |
| 1617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 1617 | conditional-expression | 조건에 따라 결과식을 선택합니다: dialog.ShowDialog()==true?dialog.FileName:null |
| 1618 | assignment | 값을 대상에 대입합니다: overwriteConfirmed=path is not null |
| 1620 | assignment | 값을 대상에 대입합니다: path=ChooseFile(true,"csv") |
| 1620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true,"csv") |
| 1620 | else | 앞 조건이 거짓인 경로입니다: else |
| 1622 | if | 조건에 따라 분기합니다: if (path is null) |
| 1622 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1623 | await | 비동기 완료를 기다립니다: await _finalOffsetReadGate.WaitAsync(token) |
| 1623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.WaitAsync(token) |
| 1624 | try | 예외 처리 범위입니다: try |
| 1628 | await | 비동기 완료를 기다립니다: await _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed) |
| 1628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed) |
| 1628 | local-declaration | 지역 변수를 선언합니다: var saved=await _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed); |
| 1628 | variable-initializer | 변수의 초기값을 지정합니다: saved=await _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed) |
| 1629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Offset CSV 내보내기 결과를 확인할 수 없습니다.") |
| 1629 | if | 조건에 따라 분기합니다: if (saved is null) |
| 1629 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Offset CSV 내보내기 결과를 확인할 수 없습니다."); |
| 1630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcceptFinalOffsets(saved) |
| 1631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StringComparer.OrdinalIgnoreCase.Equals(Path.GetFullPath(path),Path.GetFullPath(saved.FilePath)) |
| 1631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 1631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved.FilePath) |
| 1631 | local-declaration | 지역 변수를 선언합니다: var same=StringComparer.OrdinalIgnoreCase.Equals(Path.GetFullPath(path),Path.GetFullPath(saved.FilePath)); |
| 1631 | variable-initializer | 변수의 초기값을 지정합니다: same=StringComparer.OrdinalIgnoreCase.Equals(Path.GetFullPath(path),Path.GetFullPath(saved.FilePath)) |
| 1632 | assignment | 값을 대상에 대입합니다: _status=same?"기존 최종 Offset CSV를 확인했습니다. 원본 파일·작업값은 유지합니다." :"현재 모델의 최종 Offset CSV 전체를 내보냈습니다. 미저장 작업값·원측정은 포함하지 않습니다." |
| 1632 | conditional-expression | 조건에 따라 결과식을 선택합니다: same?"기존 최종 Offset CSV를 확인했습니다. 원본 파일·작업값은 유지합니다." :"현재 모델의 최종 Offset CSV 전체를 내보냈습니다. 미저장 작업값·원측정은 포함하지 않습니다." |
| 1635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.Release() |
| 1635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleFinalOffsetFollowup() |
| 1635 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportCurrentOffsetCsv"]
 N0["L1606 if"]
 M -->|포함| N0
 N1["L1609 if"]
 M -->|포함| N1
 N2["L1611 if"]
 N1 -->|포함| N2
 N3["L1614 if"]
 N2 -->|포함| N3
 N4["L1620 else"]
 N2 -->|포함| N4
 N5["L1622 if"]
 M -->|포함| N5
 N6["L1624 try"]
 M -->|포함| N6
 N7["L1629 if"]
 N6 -->|포함| N7
 N8["L1635 finally"]
 N6 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateCurrentOffsetCsvSaveDialog` · L1638–1641

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1638–1641](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1638-L1641)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | SaveFileDialog Drilling.UI.Menu.Menus.CManualInspectionController.CreateCurrentOffsetCsvSaveDialog(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | SaveFileDialog |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| saved | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1616–1616](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1616-L1616) | CreateCurrentOffsetCsvSaveDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1639 | new | unresolved | None |
| 1640 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1641 | Path.GetFileNameWithoutExtension | resolved | string? System.IO.Path.GetFileNameWithoutExtension(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1639 | assignment | 값을 대상에 대입합니다: Filter="현재 Offset CSV (*.csv)&#124;*.csv" |
| 1639 | assignment | 값을 대상에 대입합니다: DefaultExt=".csv" |
| 1639 | assignment | 값을 대상에 대입합니다: AddExtension=true |
| 1639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { Filter="현재 Offset CSV (*.csv)&#124;*.csv",DefaultExt=".csv",AddExtension=true, InitialDirectory=Path.GetDirectoryName(saved.FilePath), FileName=Path.GetFileNameWithoutExtension(saved.FileName)+"_export.csv",OverwriteP… |
| 1640 | assignment | 값을 대상에 대입합니다: InitialDirectory=Path.GetDirectoryName(saved.FilePath) |
| 1640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(saved.FilePath) |
| 1641 | assignment | 값을 대상에 대입합니다: FileName=Path.GetFileNameWithoutExtension(saved.FileName)+"_export.csv" |
| 1641 | assignment | 값을 대상에 대입합니다: OverwritePrompt=true |
| 1641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(saved.FileName) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearMeasurementReceipt` · L1643–1643

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1643–1643](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1643-L1643)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:682–682](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L682-L682) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:815–815](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L815-L815) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:923–923](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L923-L923) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1058–1058](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1058-L1058) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1427–1427](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1427-L1427) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1506–1506](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1506-L1506) | ClearMeasurementReceipt | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1643 | assignment | 값을 대상에 대입합니다: _lastMeasuredPointKey=null |
| 1643 | assignment | 값을 대상에 대입합니다: _lastMeasurementText="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Bundle` · L1645–1645

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1645–1645](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1645-L1645)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:770–770](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L770-L770) | Bundle | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1519–1519](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1519-L1519) | Bundle | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1773–1773](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1773-L1773) | Bundle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1645 | BundleWithSession | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.BundleWithSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1646 |
| 1645 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BundleWithSession(_engine.CaptureSession()) |
| 1645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BundleWithSession` · L1646–1648

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1646–1648](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1646-L1648)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.BundleWithSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| session | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1027–1027](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1027-L1027) | BundleWithSession | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1645–1645](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1645-L1645) | BundleWithSession | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1773–1773](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1773-L1773) | BundleWithSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1647 | new | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle.SessionBundle(int, bool, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, bool, string, double[], string[]) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1806 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, _backend is CManualInspectionReplayBackend, _simulationScenario, session, _allowManual, _levelMetric, _levelBounds, _levelNames) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSessionFileAsync` · L1650–1659

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1650–1659](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1650-L1659)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<(byte[] Bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Bundle)> Drilling.UI.Menu.Menus.CManualInspectionController.ReadSessionFileAsync(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Threading.Tasks.Task<(byte[] Bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Bundle)> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:699–699](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L699-L699) | ReadSessionFileAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1041–1041](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1041-L1041) | ReadSessionFileAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1493–1493](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1493-L1493) | ReadSessionFileAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1651 | Task.Run | resolved | System.Threading.Tasks.Task<(byte[] bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? bundle)> System.Threading.Tasks.Task.Run<(byte[] bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? bundle)>(System.Func<System.Threading.Tasks.Task<(byte[] bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? bundle)>?>, System.Threading.CancellationToken) |
| 1654 | System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<byte[]> System.Threading.Tasks.Task<byte[]>.ConfigureAwait(bool) |
| 1654 | System.IO.File.ReadAllBytesAsync | resolved | System.Threading.Tasks.Task<byte[]> System.IO.File.ReadAllBytesAsync(string, System.Threading.CancellationToken) |
| 1655 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1656 | ParseSession | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Drilling.UI.Menu.Menus.CManualInspectionController.ParseSession(byte[]) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1661 |
| 1657 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { // Preserve the exact disk image until draft recovery has been decided. var bytes = await System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait(false); token.ThrowIfCancellationRequested(); … |
| 1654 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait(false) |
| 1654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait(false) |
| 1654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytesAsync(path, token) |
| 1654 | local-declaration | 지역 변수를 선언합니다: var bytes = await System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait(false); |
| 1654 | variable-initializer | 변수의 초기값을 지정합니다: bytes = await System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait(false) |
| 1655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseSession(bytes) |
| 1656 | local-declaration | 지역 변수를 선언합니다: var bundle = ParseSession(bytes); |
| 1656 | variable-initializer | 변수의 초기값을 지정합니다: bundle = ParseSession(bytes) |
| 1657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1658 | return | 호출자에게 값 또는 제어를 반환합니다: return (bytes, bundle); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseSession` · L1661–1674

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1661–1674](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1661-L1674)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Drilling.UI.Menu.Menus.CManualInspectionController.ParseSession(byte[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bytes | byte[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1656–1656](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1656-L1656) | ParseSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1664 | json.StartsWith | resolved | bool System.ReadOnlySpan<byte>.StartsWith<byte>(System.ReadOnlySpan<byte>) |
| 1666 | json.StartsWith | resolved | bool System.ReadOnlySpan<byte>.StartsWith<byte>(System.ReadOnlySpan<byte>) |
| 1666 | json.StartsWith | resolved | bool System.ReadOnlySpan<byte>.StartsWith<byte>(System.ReadOnlySpan<byte>) |
| 1667 | json.StartsWith | resolved | bool System.ReadOnlySpan<byte>.StartsWith<byte>(System.ReadOnlySpan<byte>) |
| 1667 | json.StartsWith | resolved | bool System.ReadOnlySpan<byte>.StartsWith<byte>(System.ReadOnlySpan<byte>) |
| 1670 | new StreamReader | resolved | System.IO.StreamReader.StreamReader(System.IO.Stream, System.Text.Encoding?, bool) |
| 1670 | new MemoryStream | resolved | System.IO.MemoryStream.MemoryStream(byte[], bool) |
| 1671 | JsonSerializer.Deserialize<SessionBundle> | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(string, System.Text.Json.JsonSerializerOptions?) |
| 1671 | reader.ReadToEnd | resolved · 동적 구현 선택 가능 | string System.IO.StreamReader.ReadToEnd() |
| 1673 | JsonSerializer.Deserialize<SessionBundle> | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(System.ReadOnlySpan<byte>, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1663 | local-declaration | 지역 변수를 선언합니다: ReadOnlySpan<byte> json = bytes; |
| 1663 | variable-initializer | 변수의 초기값을 지정합니다: json = bytes |
| 1664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.StartsWith(Encoding.UTF8.Preamble) |
| 1664 | if | 조건에 따라 분기합니다: if (json.StartsWith(Encoding.UTF8.Preamble)) |
| 1665 | assignment | 값을 대상에 대입합니다: json = json[Encoding.UTF8.Preamble.Length..] |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.StartsWith(Encoding.Unicode.Preamble) |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.StartsWith(Encoding.BigEndianUnicode.Preamble) |
| 1666 | else | 앞 조건이 거짓인 경로입니다: else |
| 1666 | if | 조건에 따라 분기합니다: if (json.StartsWith(Encoding.Unicode.Preamble) &#124;&#124; json.StartsWith(Encoding.BigEndianUnicode.Preamble) &#124;&#124; json.StartsWith(Encoding.UTF32.Preamble) &#124;&#124; json.StartsWith(new byte[] { 0, 0, 0xfe, 0xff })) |
| 1667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.StartsWith(Encoding.UTF32.Preamble) |
| 1667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.StartsWith(new byte[] { 0, 0, 0xfe, 0xff }) |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamReader(new MemoryStream(bytes, writable: false), Encoding.UTF8, detectEncodingFromByteOrderMarks: true) |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MemoryStream(bytes, writable: false) |
| 1670 | using-declaration | 정리할 자원을 선언합니다: using var reader = new StreamReader(new MemoryStream(bytes, writable: false), Encoding.UTF8, detectEncodingFromByteOrderMarks: true); |
| 1670 | variable-initializer | 변수의 초기값을 지정합니다: reader = new StreamReader(new MemoryStream(bytes, writable: false), Encoding.UTF8, detectEncodingFromByteOrderMarks: true) |
| 1671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<SessionBundle>(reader.ReadToEnd()) |
| 1671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.ReadToEnd() |
| 1671 | return | 호출자에게 값 또는 제어를 반환합니다: return JsonSerializer.Deserialize<SessionBundle>(reader.ReadToEnd()); |
| 1673 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<SessionBundle>(json) |
| 1673 | return | 호출자에게 값 또는 제어를 반환합니다: return JsonSerializer.Deserialize<SessionBundle>(json); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ParseSession"]
 N0["L1664 if"]
 M -->|포함| N0
 N1["L1666 else"]
 N0 -->|포함| N1
 N2["L1666 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SessionDigest` · L1676–1684

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1676–1684](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1676-L1684)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionDigest(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| session | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1030–1030](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1030-L1030) | SessionDigest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1679 | SHA256.Create | resolved | System.Security.Cryptography.SHA256 System.Security.Cryptography.SHA256.Create() |
| 1680 | new CryptoStream | resolved | System.Security.Cryptography.CryptoStream.CryptoStream(System.IO.Stream, System.Security.Cryptography.ICryptoTransform, System.Security.Cryptography.CryptoStreamMode) |
| 1681 | JsonSerializer.Serialize | resolved | void System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(System.IO.Stream, Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, System.Text.Json.JsonSerializerOptions?) |
| 1682 | sink.FlushFinalBlock | resolved | void System.Security.Cryptography.CryptoStream.FlushFinalBlock() |
| 1683 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.Create() |
| 1679 | using-declaration | 정리할 자원을 선언합니다: using var hash = SHA256.Create(); |
| 1679 | variable-initializer | 변수의 초기값을 지정합니다: hash = SHA256.Create() |
| 1680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CryptoStream(Stream.Null, hash, CryptoStreamMode.Write) |
| 1680 | using-declaration | 정리할 자원을 선언합니다: using var sink = new CryptoStream(Stream.Null, hash, CryptoStreamMode.Write); |
| 1680 | variable-initializer | 변수의 초기값을 지정합니다: sink = new CryptoStream(Stream.Null, hash, CryptoStreamMode.Write) |
| 1681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(sink, session) |
| 1682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sink.FlushFinalBlock() |
| 1683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(hash.Hash!) |
| 1683 | return | 호출자에게 값 또는 제어를 반환합니다: return Convert.ToHexString(hash.Hash!); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WriteSessionFile` · L1686–1700

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1686–1700](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1686-L1700)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.WriteSessionFile(string, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| captured | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle | None | False /  |
| options | System.Text.Json.JsonSerializerOptions | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1031–1031](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1031-L1031) | WriteSessionFile | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1520–1520](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1520-L1520) | WriteSessionFile | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1779–1779](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1779-L1779) | WriteSessionFile | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1688 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1688 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1689 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 1689 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 1692 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 1693 | JsonSerializer.Serialize | resolved | void System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(System.IO.Stream, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions?) |
| 1694 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 1698 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1698 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(path)!) |
| 1688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 1689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 1689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 1689 | local-declaration | 지역 변수를 선언합니다: var temporary = path + "." + Guid.NewGuid().ToString("N") + ".tmp"; |
| 1689 | variable-initializer | 변수의 초기값을 지정합니다: temporary = path + "." + Guid.NewGuid().ToString("N") + ".tmp" |
| 1690 | try | 예외 처리 범위입니다: try |
| 1692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(temporary, FileMode.CreateNew, FileAccess.Write, FileShare.None) |
| 1692 | variable-initializer | 변수의 초기값을 지정합니다: stream = new FileStream(temporary, FileMode.CreateNew, FileAccess.Write, FileShare.None) |
| 1692 | using | 자원 사용과 정리 범위를 지정합니다: using (var stream = new FileStream(temporary, FileMode.CreateNew, FileAccess.Write, FileShare.None)) |
| 1693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(stream, captured, options) |
| 1694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporary, path, overwrite: true) |
| 1696 | finally | 종료 정리 구간입니다: finally |
| 1698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporary) |
| 1698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporary) |
| 1698 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporary)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WriteSessionFile"]
 N0["L1690 try"]
 M -->|포함| N0
 N1["L1692 using"]
 N0 -->|포함| N1
 N2["L1696 finally"]
 N0 -->|포함| N2
 N3["L1698 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreOptions` · L1702–1709

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1702–1709](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1702-L1709)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bundle | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:723–723](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L723-L723) | RestoreOptions | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:924–924](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L924-L924) | RestoreOptions | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1046–1046](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1046-L1046) | RestoreOptions | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1506–1506](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1506-L1506) | RestoreOptions | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1704 | UpdateLevels | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1460 |
| 1704 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1704 | assignment | 값을 대상에 대입합니다: LevelMetric = bundle.LevelMetric |
| 1704 | assignment | 값을 대상에 대입합니다: LevelBoundsUm = bundle.LevelBounds |
| 1704 | assignment | 값을 대상에 대입합니다: LevelNames = bundle.LevelNames |
| 1704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateLevels(new() { LevelMetric = bundle.LevelMetric, LevelBoundsUm = bundle.LevelBounds, LevelNames = bundle.LevelNames }) |
| 1704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { LevelMetric = bundle.LevelMetric, LevelBoundsUm = bundle.LevelBounds, LevelNames = bundle.LevelNames } |
| 1705 | assignment | 값을 대상에 대입합니다: _allowManual = bundle.AllowManual |
| 1705 | assignment | 값을 대상에 대입합니다: _levelMetric = bundle.LevelMetric |
| 1706 | assignment | 값을 대상에 대입합니다: _levelBounds = bundle.LevelBounds |
| 1706 | if | 조건에 따라 분기합니다: if (bundle.LevelBounds?.Length == 3) |
| 1707 | assignment | 값을 대상에 대입합니다: _levelNames = bundle.LevelNames |
| 1707 | if | 조건에 따라 분기합니다: if (bundle.LevelNames?.Length == 4) |
| 1708 | assignment | 값을 대상에 대입합니다: _simulationScenario = bundle.Scenario |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreOptions"]
 N0["L1706 if"]
 M -->|포함| N0
 N1["L1707 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SessionPath` · L1710–1710

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1710–1710](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1710-L1710)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:672–672](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L672-L672) | SessionPath | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:687–687](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L687-L687) | SessionPath | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1770–1770](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1770-L1770) | SessionPath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1710 | SessionPathFor | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1711 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPathFor(_engine.Context!,_explicitResultView?_source?.SourcePath:null) |
| 1710 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source?.SourcePath:null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SessionPathFor` · L1711–1713

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1711–1713](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1711-L1713)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| path | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1016–1016](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1016-L1016) | SessionPathFor | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1710–1710](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1710-L1710) | SessionPathFor | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1711 | Path.Combine | candidate | OverloadResolutionFailure |
| 1712 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory,"Sessions", CManualInspectionBackend.Digest(context.RecipeId+"&#124;"+context.RunId+"&#124;"+context.CoordinateSignature+"&#124;"+context.RevisionId +(path is not null?"&#124;FILE:"+path:""))+".json") |
| 1712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(context.RecipeId+"&#124;"+context.RunId+"&#124;"+context.CoordinateSignature+"&#124;"+context.RevisionId +(path is not null?"&#124;FILE:"+path:"")) |
| 1713 | conditional-expression | 조건에 따라 결과식을 선택합니다: path is not null?"&#124;FILE:"+path:"" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ArchiveCheckpoint` · L1714–1728

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1714–1728](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1714-L1728)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveCheckpoint(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1017–1017](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1017-L1017) | ArchiveCheckpoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1716 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1717 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 1718 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 1718 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(byte[]) |
| 1719 | Path.Combine | candidate | OverloadResolutionFailure |
| 1719 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1720 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 1721 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1723 | ArchiveMatches | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveMatches(string, System.ReadOnlySpan<byte>) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1740 |
| 1723 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 1726 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 1727 | file.Write | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Write(System.ReadOnlySpan<byte>) |
| 1727 | file.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 1716 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 1716 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(path) |
| 1717 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(path); |
| 1717 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(path) |
| 1718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(bytes)) |
| 1718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(bytes) |
| 1718 | local-declaration | 지역 변수를 선언합니다: var hash=Convert.ToHexString(SHA256.HashData(bytes)); |
| 1718 | variable-initializer | 변수의 초기값을 지정합니다: hash=Convert.ToHexString(SHA256.HashData(bytes)) |
| 1719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory,"Recovery") |
| 1719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 1719 | local-declaration | 지역 변수를 선언합니다: var directory=Path.Combine(_backend.StateDirectory,"Recovery"); |
| 1719 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.Combine(_backend.StateDirectory,"Recovery") |
| 1720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,"checkpoint-"+hash+".json") |
| 1720 | local-declaration | 지역 변수를 선언합니다: var destination=Path.Combine(directory,"checkpoint-"+hash+".json"); |
| 1720 | variable-initializer | 변수의 초기값을 지정합니다: destination=Path.Combine(directory,"checkpoint-"+hash+".json") |
| 1721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(destination) |
| 1721 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(destination)) |
| 1723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArchiveMatches(destination, bytes) |
| 1723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("복구 보관 파일의 내용이 일치하지 않습니다.") |
| 1723 | if | 조건에 따라 분기합니다: if (!ArchiveMatches(destination, bytes)) |
| 1723 | throw | 예외를 발생/전달합니다: throw new IOException("복구 보관 파일의 내용이 일치하지 않습니다."); |
| 1724 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(destination,FileMode.CreateNew,FileAccess.Write,FileShare.Read) |
| 1726 | using-declaration | 정리할 자원을 선언합니다: using var file=new FileStream(destination,FileMode.CreateNew,FileAccess.Write,FileShare.Read); |
| 1726 | variable-initializer | 변수의 초기값을 지정합니다: file=new FileStream(destination,FileMode.CreateNew,FileAccess.Write,FileShare.Read) |
| 1727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Write(bytes) |
| 1727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Flush(true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ArchiveCheckpoint"]
 N0["L1716 if"]
 M -->|포함| N0
 N1["L1721 if"]
 M -->|포함| N1
 N2["L1723 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ArchiveOffsetDraft` · L1729–1739

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1729–1739](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1729-L1739)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveOffsetDraft(byte[], string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bytes | byte[] | None | False /  |
| kind | string | None | True / "offset-draft" |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:711–711](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L711-L711) | ArchiveOffsetDraft | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1731 | Path.Combine | candidate | OverloadResolutionFailure |
| 1732 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1733 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 1733 | DateTimeOffset.Now.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 1734 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 1734 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 1735 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 1736 | file.Write | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Write(System.ReadOnlySpan<byte>) |
| 1736 | file.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |
| 1737 | ArchiveMatches | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveMatches(string, System.ReadOnlySpan<byte>) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1740 |
| 1738 | new IOException | resolved | System.IO.IOException.IOException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory, "Recovery") |
| 1731 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(_backend.StateDirectory, "Recovery"); |
| 1731 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(_backend.StateDirectory, "Recovery") |
| 1732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 1733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) |
| 1733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, kind + "-" + DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) + "-" + Guid.NewGuid().ToString("N") + ".json") |
| 1733 | local-declaration | 지역 변수를 선언합니다: var destination = Path.Combine(directory, kind + "-" + DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) + "-" + Guid.NewGuid().ToString("N") + ".json"); |
| 1733 | variable-initializer | 변수의 초기값을 지정합니다: destination = Path.Combine(directory, kind + "-" + DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) + "-" + Guid.NewGuid().ToString("N") + ".json") |
| 1734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 1734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 1735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(destination, FileMode.CreateNew, FileAccess.Write, FileShare.Read) |
| 1735 | variable-initializer | 변수의 초기값을 지정합니다: file = new FileStream(destination, FileMode.CreateNew, FileAccess.Write, FileShare.Read) |
| 1735 | using | 자원 사용과 정리 범위를 지정합니다: using (var file = new FileStream(destination, FileMode.CreateNew, FileAccess.Write, FileShare.Read)) |
| 1736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Write(bytes) |
| 1736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Flush(true) |
| 1737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArchiveMatches(destination, bytes) |
| 1737 | if | 조건에 따라 분기합니다: if (!ArchiveMatches(destination, bytes)) |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("미저장 Offset 복구 백업의 원문 검증에 실패했습니다.") |
| 1738 | throw | 예외를 발생/전달합니다: throw new IOException("미저장 Offset 복구 백업의 원문 검증에 실패했습니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ArchiveOffsetDraft"]
 N0["L1735 using"]
 M -->|포함| N0
 N1["L1737 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ArchiveMatches` · L1740–1753

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1740–1753](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1740-L1753)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveMatches(string, System.ReadOnlySpan<byte>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| original | System.ReadOnlySpan<byte> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1723–1723](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1723-L1723) | ArchiveMatches | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1737–1737](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1737-L1737) | ArchiveMatches | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1742 | System.IO.File.OpenRead | resolved | System.IO.FileStream System.IO.File.OpenRead(string) |
| 1747 | Math.Min | resolved | int System.Math.Min(int, int) |
| 1748 | file.ReadExactly | resolved | void System.IO.Stream.ReadExactly(System.Span<byte>) |
| 1749 | block.SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.OpenRead(path) |
| 1742 | using-declaration | 정리할 자원을 선언합니다: using var file = System.IO.File.OpenRead(path); |
| 1742 | variable-initializer | 변수의 초기값을 지정합니다: file = System.IO.File.OpenRead(path) |
| 1743 | if | 조건에 따라 분기합니다: if (file.Length != original.Length) |
| 1743 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1744 | local-declaration | 지역 변수를 선언합니다: Span<byte> buffer = stackalloc byte[8192]; |
| 1744 | variable-initializer | 변수의 초기값을 지정합니다: buffer = stackalloc byte[8192] |
| 1745 | while | 조건을 먼저 확인하며 반복합니다: while (!original.IsEmpty) |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(buffer.Length, original.Length) |
| 1747 | local-declaration | 지역 변수를 선언합니다: var block = buffer[..Math.Min(buffer.Length, original.Length)]; |
| 1747 | variable-initializer | 변수의 초기값을 지정합니다: block = buffer[..Math.Min(buffer.Length, original.Length)] |
| 1748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.ReadExactly(block) |
| 1749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: block.SequenceEqual(original[..block.Length]) |
| 1749 | if | 조건에 따라 분기합니다: if (!block.SequenceEqual(original[..block.Length])) |
| 1749 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1750 | assignment | 값을 대상에 대입합니다: original = original[block.Length..] |
| 1752 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ArchiveMatches"]
 N0["L1743 if"]
 M -->|포함| N0
 N1["L1745 while"]
 M -->|포함| N1
 N2["L1749 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FlushDueCheckpointAsync` · L1755–1764

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1755–1764](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1755-L1764)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1145–1145](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1145-L1145) | FlushDueCheckpointAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1159–1159](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1159-L1159) | FlushDueCheckpointAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1759–1759](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1759-L1759) | FlushDueCheckpointAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1758 | dispatcher.CheckAccess | unresolved | None |
| 1759 | dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)).Task.Unwrap | unresolved | None |
| 1759 | dispatcher.InvokeAsync | unresolved | None |
| 1759 | FlushDueCheckpointAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1755 |
| 1762 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1765 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1757 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 1757 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 1758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 1758 | if | 조건에 따라 분기합니다: if (dispatcher is not null&&!dispatcher.CheckAccess()) |
| 1759 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)).Task.Unwrap() |
| 1759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)).Task.Unwrap() |
| 1759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)) |
| 1759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushDueCheckpointAsync(token) |
| 1759 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1760 | if | 조건에 따라 분기합니다: if (!_checkpointDue) |
| 1760 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1761 | assignment | 값을 대상에 대입합니다: _checkpointDue=false |
| 1762 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1762 | try | 예외 처리 범위입니다: try |
| 1763 | assignment | 값을 대상에 대입합니다: _checkpointDue=true |
| 1763 | catch | 지정 예외를 처리합니다: catch  |
| 1763 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FlushDueCheckpointAsync"]
 N0["L1758 if"]
 M -->|포함| N0
 N1["L1760 if"]
 M -->|포함| N1
 N2["L1762 try"]
 M -->|포함| N2
 N3["L1763 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveLocalSessionAsync` · L1765–1765

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1765–1765](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1765-L1765)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:405–405](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L405-L405) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:653–653](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L653-L653) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:781–781](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L781-L781) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:851–851](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L851-L851) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1098–1098](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1098-L1098) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1372–1372](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1372-L1372) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1418–1418](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1418-L1418) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1762–1762](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1762-L1762) | SaveLocalSessionAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1765 | SaveCapturedSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveCapturedSessionAsync(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1767 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveCapturedSessionAsync(null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveCapturedSessionAsync` · L1767–1787

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1767–1787](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1767-L1787)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveCapturedSessionAsync(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| session | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:673–673](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L673-L673) | SaveCapturedSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1765–1765](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1765-L1765) | SaveCapturedSessionAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1770 | SessionPath | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1710 |
| 1770 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1800 |
| 1773 | Bundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1645 |
| 1773 | BundleWithSession | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.BundleWithSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1646 |
| 1775 | _sessionWriteGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync() |
| 1778 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |
| 1778 | YieldToPresentation | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1794 |
| 1779 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 1779 | WriteSessionFile | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.WriteSessionFile(string, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1686 |
| 1780 | DateTimeOffset.Now.ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 1784 | _sessionWriteGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 1785 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1769 | if | 조건에 따라 분기합니다: if (_source is null&#124;&#124;_source.ReadOnly) |
| 1769 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPath() |
| 1770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(path) |
| 1770 | if | 조건에 따라 분기합니다: if (IsOffsetDraftRecoveryBlocked(path)) |
| 1770 | local-declaration | 지역 변수를 선언합니다: var path=SessionPath(); |
| 1770 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1770 | variable-initializer | 변수의 초기값을 지정합니다: path=SessionPath() |
| 1773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bundle() |
| 1773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BundleWithSession(session) |
| 1773 | conditional-expression | 조건에 따라 결과식을 선택합니다: session is null ? Bundle() : BundleWithSession(session) |
| 1773 | local-declaration | 지역 변수를 선언합니다: var captured = session is null ? Bundle() : BundleWithSession(session); |
| 1773 | variable-initializer | 변수의 초기값을 지정합니다: captured = session is null ? Bundle() : BundleWithSession(session) |
| 1774 | local-declaration | 지역 변수를 선언합니다: var previous = (_progressStage, _progressText, _isProgressIndeterminate); |
| 1774 | variable-initializer | 변수의 초기값을 지정합니다: previous = (_progressStage, _progressText, _isProgressIndeterminate) |
| 1775 | assignment | 값을 대상에 대입합니다: _sessionWriteInProgress=true |
| 1775 | await | 비동기 완료를 기다립니다: await _sessionWriteGate.WaitAsync() |
| 1775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessionWriteGate.WaitAsync() |
| 1776 | try | 예외 처리 범위입니다: try |
| 1778 | await | 비동기 완료를 기다립니다: await YieldToPresentation() |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("SAVING","작업 결과를 자동 보관하는 중") |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: YieldToPresentation() |
| 1779 | await | 비동기 완료를 기다립니다: await Task.Run(() => WriteSessionFile(path, captured, CheckpointJsonOptions)) |
| 1779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => WriteSessionFile(path, captured, CheckpointJsonOptions)) |
| 1779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteSessionFile(path, captured, CheckpointJsonOptions) |
| 1780 | assignment | 값을 대상에 대입합니다: _lastCheckpoint=DateTimeOffset.UtcNow |
| 1780 | assignment | 값을 대상에 대입합니다: _persistence="자동 보관 "+DateTimeOffset.Now.ToString("HH:mm:ss") |
| 1780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Now.ToString("HH:mm:ss") |
| 1782 | finally | 종료 정리 구간입니다: finally |
| 1784 | assignment | 값을 대상에 대입합니다: _sessionWriteInProgress=false |
| 1784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessionWriteGate.Release() |
| 1785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(previous._progressStage,previous._progressText,previous._isProgressIndeterminate,publish:false) |
| 1785 | if | 조건에 따라 분기합니다: if (_progressStage=="SAVING") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveCapturedSessionAsync"]
 N0["L1769 if"]
 M -->|포함| N0
 N1["L1770 if"]
 M -->|포함| N1
 N2["L1776 try"]
 M -->|포함| N2
 N3["L1782 finally"]
 N2 -->|포함| N3
 N4["L1785 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetProgress` · L1788–1793

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1788–1793](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1788-L1793)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stage | string | None | False /  |
| text | string | None | False /  |
| indeterminate | bool | None | True / true |
| publish | bool | None | True / true |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L161-L161) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L170-L170) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:178–178](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L178-L178) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L382-L382) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L406-L406) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:458–458](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L458-L458) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:623–623](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L623-L623) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:654–654](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L654-L654) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1097–1097](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1097-L1097) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1110–1110](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1110-L1110) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1115–1116](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1115-L1116) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1372–1372](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1372-L1372) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1418–1418](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1418-L1418) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1449–1449](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1449-L1449) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1778–1778](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1778-L1778) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1785–1785](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1785-L1785) | SetProgress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1792 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1790 | if | 조건에 따라 분기합니다: if (_progressStage=="STOPPING"&&stage!="IDLE") |
| 1790 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1791 | assignment | 값을 대상에 대입합니다: _progressStage=stage |
| 1791 | assignment | 값을 대상에 대입합니다: _progressText=text |
| 1791 | assignment | 값을 대상에 대입합니다: _isProgressIndeterminate=stage!="IDLE"&&indeterminate |
| 1792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 1792 | if | 조건에 따라 분기합니다: if (publish) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetProgress"]
 N0["L1790 if"]
 M -->|포함| N0
 N1["L1792 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `YieldToPresentation` · L1794–1799

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1794–1799](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1794-L1799)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L461-L461) | YieldToPresentation | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1778–1778](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1778-L1778) | YieldToPresentation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1797 | dispatcher.CheckAccess | unresolved | None |
| 1798 | dispatcher.InvokeAsync | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1796 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 1796 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 1797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 1797 | if | 조건에 따라 분기합니다: if (dispatcher is not null&&!dispatcher.HasShutdownStarted&&dispatcher.CheckAccess()) |
| 1798 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(()=>{},DispatcherPriority.Background) |
| 1798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>{},DispatcherPriority.Background) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["YieldToPresentation"]
 N0["L1797 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsOffsetDraftRecoveryBlocked` · L1800–1801

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1800–1801](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1800-L1801)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:672–672](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L672-L672) | IsOffsetDraftRecoveryBlocked | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:713–713](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L713-L713) | IsOffsetDraftRecoveryBlocked | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:724–724](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L724-L724) | IsOffsetDraftRecoveryBlocked | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1770–1770](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1770-L1770) | IsOffsetDraftRecoveryBlocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1801 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 1801 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(Path.GetFullPath(path), _offsetDraftRecoveryBlockedPath, StringComparison.OrdinalIgnoreCase) |
| 1801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `JsonOptions` · L1802–1802

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1802–1802](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1802-L1802)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.Json.JsonSerializerOptions Drilling.UI.Menu.Menus.CManualInspectionController.JsonOptions |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Text.Json.JsonSerializerOptions |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1802 | new | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1802 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 1802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { WriteIndented = true } |
| 1802 | variable-initializer | 변수의 초기값을 지정합니다: JsonOptions = new() { WriteIndented = true } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CheckpointJsonOptions` · L1805–1805

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1805–1805](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1805-L1805)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.Json.JsonSerializerOptions Drilling.UI.Menu.Menus.CManualInspectionController.CheckpointJsonOptions |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Text.Json.JsonSerializerOptions |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1805 | new | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1805 | assignment | 값을 대상에 대입합니다: WriteIndented = false |
| 1805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { WriteIndented = false } |
| 1805 | variable-initializer | 변수의 초기값을 지정합니다: CheckpointJsonOptions = new() { WriteIndented = false } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PublishProgress` · L1809–1820

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809–1820](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1809-L1820)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| pointsChanged | bool | None | False /  |
| force | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1111–1112](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1111-L1112) | PublishProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1116–1116](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1116-L1116) | PublishProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1142–1143](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1142-L1143) | PublishProgress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1815 | _presentationTime.GetTimestamp | resolved · 동적 구현 선택 가능 | long System.TimeProvider.GetTimestamp() |
| 1817 | _presentationTime.GetElapsedTime | resolved | System.TimeSpan System.TimeProvider.GetElapsedTime(long, long) |
| 1817 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 1819 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1814 | assignment | 값을 대상에 대입합니다: _pendingPointPublication &#124;= pointsChanged |
| 1815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _presentationTime.GetTimestamp() |
| 1815 | local-declaration | 지역 변수를 선언합니다: var now = _presentationTime.GetTimestamp(); |
| 1815 | variable-initializer | 변수의 초기값을 지정합니다: now = _presentationTime.GetTimestamp() |
| 1816 | if | 조건에 따라 분기합니다: if (!force && _hasProgressTimestamp && _presentationTime.GetElapsedTime(_lastProgressTimestamp, now) < TimeSpan.FromMilliseconds(80)) |
| 1817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _presentationTime.GetElapsedTime(_lastProgressTimestamp, now) |
| 1817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(80) |
| 1817 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1818 | assignment | 값을 대상에 대입합니다: _lastProgressTimestamp = now |
| 1818 | assignment | 값을 대상에 대입합니다: _hasProgressTimestamp = true |
| 1819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: !_pendingPointPublication) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PublishProgress"]
 N0["L1816 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Publish` · L1822–1998

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822–1998](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1822-L1998)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| reusePoints | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L142-L142) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L179-L179) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L201-L201) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L295-L295) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L342-L342) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L362-L362) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L370-L370) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:378–378](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L378-L378) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L380-L380) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:407–407](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L407-L407) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:475–475](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L475-L475) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:657–657](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L657-L657) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:675–675](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L675-L675) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1098–1098](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1098-L1098) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1125–1125](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1125-L1125) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1137–1137](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1137-L1137) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1165–1165](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1165-L1165) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1372–1372](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1372-L1372) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1418–1418](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1418-L1418) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1449–1449](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1449-L1449) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1792–1792](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1792-L1792) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1819–1819](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1819-L1819) | Publish | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1825 | ReadCommonReviewLevels | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS Drilling.UI.Menu.Menus.CManualInspectionController.ReadCommonReviewLevels() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2004 |
| 1827 | candidate!.Rows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1828 | candidate!.Rows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1832 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 1833 | new Dictionary<int,IReadOnlyList<string>> | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.IReadOnlyList<string>>.Dictionary() |
| 1834 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 1838 | _engine.PreviewMeasurementReplacementByCell | resolved | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW> Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacementByCell() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:384 |
| 1847 | cells.Values.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>() |
| 1848 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW.ST_MANUAL_BULK_PREVIEW(System.Collections.Generic.IReadOnlyList<string>, int, int, int, int, int, int, int, int) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:228 |
| 1848 | all.SelectMany(p=>p.Keys).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1848 | all.SelectMany | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.SelectMany<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, System.Collections.Generic.IEnumerable<string>>) |
| 1848 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1848 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1848 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1849 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1849 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1849 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1849 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1849 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1850 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1855 | candidate.Rows.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Count<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1858 | .Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1859 | .InitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1860 | .InitializationOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1861 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1864 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.UI.Views.CManualInspectionUiCandidateRow> System.Array.AsReadOnly<Drilling.UI.Views.CManualInspectionUiCandidateRow>(Drilling.UI.Views.CManualInspectionUiCandidateRow[]) |
| 1864 | candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.Reason}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 1864 | candidate.Rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 1864 | new CManualInspectionUiCandidateRow | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow.CManualInspectionUiCandidateRow() · Drilling.UI/Views/CManualInspectionUiContract.cs:131 |
| 1867 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1867 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1868 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1868 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1869 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1870 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1872 | _pointProjectionCache.Clear | resolved | void System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)>.Clear() |
| 1876 | Array.AsReadOnly | candidate | OverloadResolutionFailure |
| 1876 | _engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied)return cached.View; var b = bases.GetValueOrDefault(p.Key); var candidateRow = candidates.GetValueOrDefault(p.Key); var f = candidateRow?.Fin… | unresolved | None |
| 1876 | _engine.Points.Select | candidate | OverloadResolutionFailure |
| 1878 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1879 | _pointProjectionCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)>.TryGetValue(string, out (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)) |
| 1879 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1880 | bases.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(string) |
| 1880 | candidates.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(string) |
| 1882 | resetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1883 | initializedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1885 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1894 | _engine.ResolveMeasurementReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveMeasurementReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:763 |
| 1896 | new CManualInspectionUiPoint | resolved | Drilling.UI.Views.CManualInspectionUiPoint.CManualInspectionUiPoint() · Drilling.UI/Views/CManualInspectionUiContract.cs:43 |
| 1900 | _engine.CanCopyMeasurementReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyMeasurementReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:880 |
| 1906 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1908 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1908 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |
| 1909 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1909 | CManualInspectionLevels.Metric | resolved | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:161 |
| 1911 | _displayedImports.GetValueOrDefault | resolved | Drilling.UI.Menu.Menus.CManualInspectionImportedResult? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.GetValueOrDefault<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>(string) |
| 1912 | _displayedImports.GetValueOrDefault | resolved | Drilling.UI.Menu.Menus.CManualInspectionImportedResult? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.GetValueOrDefault<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>(string) |
| 1924 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |
| 1925 | CManualInspectionLevels.Metric | resolved | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:161 |
| 1935 | points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])).All | resolved | bool System.Collections.Generic.IEnumerable<bool>.All<bool>(System.Func<bool, bool>) |
| 1935 | points.Select | resolved | System.Collections.Generic.IEnumerable<bool> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, bool>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, bool>) |
| 1935 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1938 | SameSavedFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:230 |
| 1939 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:186 |
| 1942 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 1965 | .RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType)).ToArray | unresolved | None |
| 1965 | .RecentResults.Select | unresolved | None |
| 1965 | new CManualInspectionUiResultFile | candidate | OverloadResolutionFailure |
| 1966 | r.SavedAt.ToLocalTime | unresolved | None |
| 1971 | _engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiRevision[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision>.ToArray<Drilling.UI.Views.CManualInspectionUiRevision>() |
| 1971 | _engine.Revisions.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.UI.Views.CManualInspectionUiRevision>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.UI.Views.CManualInspectionUiRevision>) |
| 1971 | new CManualInspectionUiRevision | resolved | Drilling.UI.Views.CManualInspectionUiRevision.CManualInspectionUiRevision() · Drilling.UI/Views/CManualInspectionUiContract.cs:147 |
| 1971 | r.CreatedAt.ToLocalTime().ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 1971 | r.CreatedAt.ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |
| 1972 | .State.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1972 | .State.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |
| 1988 | _levelBounds.ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 1988 | _levelNames.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1995 | changed.GetInvocationList | resolved · 동적 구현 선택 가능 | System.Delegate[] System.MulticastDelegate.GetInvocationList() |
| 1996 | observer | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 1997 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1999 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1824 | local-declaration | 지역 변수를 선언합니다: var c = _engine.Context; |
| 1824 | local-declaration | 지역 변수를 선언합니다: var candidate = _engine.Candidate; |
| 1824 | local-declaration | 지역 변수를 선언합니다: var bases = _engine.ActiveOffsets; |
| 1824 | variable-initializer | 변수의 초기값을 지정합니다: c = _engine.Context |
| 1824 | variable-initializer | 변수의 초기값을 지정합니다: candidate = _engine.Candidate |
| 1824 | variable-initializer | 변수의 초기값을 지정합니다: bases = _engine.ActiveOffsets |
| 1825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadCommonReviewLevels() |
| 1825 | local-declaration | 지역 변수를 선언합니다: var commonReviewLevels = ReadCommonReviewLevels(); |
| 1825 | variable-initializer | 변수의 초기값을 지정합니다: commonReviewLevels = ReadCommonReviewLevels() |
| 1826 | local-declaration | 지역 변수를 선언합니다: var offsetEdit=_engine.HasPendingOffsetEdit; |
| 1826 | variable-initializer | 변수의 초기값을 지정합니다: offsetEdit=_engine.HasPendingOffsetEdit |
| 1827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate!.Rows.Any(row=>row.Source=="OFFSET_EDIT") |
| 1827 | local-declaration | 지역 변수를 선언합니다: var directOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source=="OFFSET_EDIT"); |
| 1827 | variable-initializer | 변수의 초기값을 지정합니다: directOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source=="OFFSET_EDIT") |
| 1828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate!.Rows.Any(row=>row.Source is "RESULT_REPLACE" or "RESULT_ACCUMULATE" or "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1828 | local-declaration | 지역 변수를 선언합니다: var resultOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source is "RESULT_REPLACE" or "RESULT_ACCUMULATE" or "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE"); |
| 1828 | variable-initializer | 변수의 초기값을 지정합니다: resultOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source is "RESULT_REPLACE" or "RESULT_ACCUMULATE" or "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1830 | local-declaration | 지역 변수를 선언합니다: var preserveWorkingResult=directOffsetEdit&#124;&#124;resultOffsetEdit; |
| 1830 | variable-initializer | 변수의 초기값을 지정합니다: preserveWorkingResult=directOffsetEdit&#124;&#124;resultOffsetEdit |
| 1831 | local-declaration | 지역 변수를 선언합니다: ST_MANUAL_BULK_PREVIEW? bulk=null; |
| 1831 | variable-initializer | 변수의 초기값을 지정합니다: bulk=null |
| 1832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>() |
| 1832 | local-declaration | 지역 변수를 선언합니다: var cellBulkCounts=new Dictionary<int,int>(); |
| 1832 | variable-initializer | 변수의 초기값을 지정합니다: cellBulkCounts=new Dictionary<int,int>() |
| 1833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,IReadOnlyList<string>>() |
| 1833 | local-declaration | 지역 변수를 선언합니다: var cellBulkKeys=new Dictionary<int,IReadOnlyList<string>>(); |
| 1833 | variable-initializer | 변수의 초기값을 지정합니다: cellBulkKeys=new Dictionary<int,IReadOnlyList<string>>() |
| 1834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>() |
| 1834 | local-declaration | 지역 변수를 선언합니다: var cellBulkTexts=new Dictionary<int,string>(); |
| 1834 | variable-initializer | 변수의 초기값을 지정합니다: cellBulkTexts=new Dictionary<int,string>() |
| 1835 | if | 조건에 따라 분기합니다: if (_source is not null && !offsetEdit && !IsBusy) |
| 1836 | try | 예외 처리 범위입니다: try |
| 1838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReplacementByCell() |
| 1838 | local-declaration | 지역 변수를 선언합니다: var cells=_engine.PreviewMeasurementReplacementByCell(); |
| 1838 | variable-initializer | 변수의 초기값을 지정합니다: cells=_engine.PreviewMeasurementReplacementByCell() |
| 1839 | foreach | 컬렉션 요소를 순회합니다: foreach(var (cellNo,cell) in cells) { cellBulkCounts[cellNo]=cell.Keys.Count; cellBulkKeys[cellNo]=cell.Keys; cellBulkTexts[cellNo]=$"Cell #{cellNo} {cell.Keys.Count:N0}점 · NG {cell.ExcludedNg:N0} / 미측정 {cell.ExcludedUnmeasured:N0 |
| 1841 | assignment | 값을 대상에 대입합니다: cellBulkCounts[cellNo]=cell.Keys.Count |
| 1842 | assignment | 값을 대상에 대입합니다: cellBulkKeys[cellNo]=cell.Keys |
| 1843 | assignment | 값을 대상에 대입합니다: cellBulkTexts[cellNo]=$"Cell #{cellNo} {cell.Keys.Count:N0}점 · NG {cell.ExcludedNg:N0} / 미측정 {cell.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {cell.ExcludedInvalid:N0} / 수치한계 {cell.ExcludedNumeric:N0} / 이미 누적됨 {cell.ExcludedConsumed:N0 |
| 1847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.ToArray() |
| 1847 | local-declaration | 지역 변수를 선언합니다: var all=cells.Values.ToArray(); |
| 1847 | variable-initializer | 변수의 초기값을 지정합니다: all=cells.Values.ToArray() |
| 1848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.SelectMany(p=>p.Keys).ToArray() |
| 1848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.SelectMany(p=>p.Keys) |
| 1848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.Total) |
| 1848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedMasked) |
| 1848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedNg) |
| 1848 | assignment | 값을 대상에 대입합니다: bulk=new(all.SelectMany(p=>p.Keys).ToArray(),all.Sum(p=>p.Total),all.Sum(p=>p.ExcludedMasked),all.Sum(p=>p.ExcludedNg), all.Sum(p=>p.ExcludedUnmeasured),all.Sum(p=>p.ExcludedConsumed),all.Sum(p=>p.ExcludedUnchanged),all.Sum(p=>p.E |
| 1848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(all.SelectMany(p=>p.Keys).ToArray(),all.Sum(p=>p.Total),all.Sum(p=>p.ExcludedMasked),all.Sum(p=>p.ExcludedNg), all.Sum(p=>p.ExcludedUnmeasured),all.Sum(p=>p.ExcludedConsumed),all.Sum(p=>p.ExcludedUnchanged),all.Sum(p… |
| 1849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedUnmeasured) |
| 1849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedConsumed) |
| 1849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedUnchanged) |
| 1849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedInvalid) |
| 1849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ManualCount) |
| 1850 | assignment | 값을 대상에 대입합니다: ExcludedNumeric=all.Sum(p=>p.ExcludedNumeric) |
| 1850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedNumeric) |
| 1852 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 1853 | if | 조건에 따라 분기합니다: if (offsetEdit&&candidate!.ReplacementCellNo is int pendingCell&&!IsBusy) |
| 1855 | assignment | 값을 대상에 대입합니다: cellBulkCounts[pendingCell]=candidate.Rows.Count(row=>row.CellNo==pendingCell&&row.Source!="OFFSET_KEEP") |
| 1855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Count(row=>row.CellNo==pendingCell&&row.Source!="OFFSET_KEEP") |
| 1856 | assignment | 값을 대상에 대입합니다: cellBulkTexts[pendingCell]=$"Cell #{pendingCell} {(candidate.IsMeasurementOffsetInitialization?"초기화":directOffsetEdit?"선택 Offset 편집":resultOffsetEdit?"검사 결과 재계산":"가져온 Offset")} · 현재 Cell 일괄 보정으로 저장" |
| 1856 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidate.IsMeasurementOffsetInitialization?"초기화":directOffsetEdit?"선택 Offset 편집":resultOffsetEdit?"검사 결과 재계산":"가져온 Offset" |
| 1856 | conditional-expression | 조건에 따라 결과식을 선택합니다: directOffsetEdit?"선택 Offset 편집":resultOffsetEdit?"검사 결과 재계산":"가져온 Offset" |
| 1856 | conditional-expression | 조건에 따라 결과식을 선택합니다: resultOffsetEdit?"검사 결과 재계산":"가져온 Offset" |
| 1858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) |
| 1858 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints?[]:candidate?.Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) ?? [] |
| 1858 | local-declaration | 지역 변수를 선언합니다: var candidates = reusePoints?[]:candidate?.Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) ?? []; |
| 1858 | variable-initializer | 변수의 초기값을 지정합니다: candidates = reusePoints?[]:candidate?.Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) ?? [] |
| 1859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1859 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints?[]:candidate?.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1859 | local-declaration | 지역 변수를 선언합니다: var initializedKeys=reusePoints?[]:candidate?.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? []; |
| 1859 | variable-initializer | 변수의 초기값을 지정합니다: initializedKeys=reusePoints?[]:candidate?.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1860 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints?[]:candidate?.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1860 | local-declaration | 지역 변수를 선언합니다: var resetKeys=reusePoints?[]:candidate?.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? []; |
| 1860 | variable-initializer | 변수의 초기값을 지정합니다: resetKeys=reusePoints?[]:candidate?.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_candidateUiSource,candidate?.Rows) |
| 1861 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_candidateUiSource,candidate?.Rows)) |
| 1863 | assignment | 값을 대상에 대입합니다: _candidateUiSource=candidate?.Rows |
| 1864 | assignment | 값을 대상에 대입합니다: _candidateUiRows=candidate is null?[]:Array.AsReadOnly(candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXU |
| 1864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Fin… |
| 1864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.R… |
| 1864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.R… |
| 1864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.Reason} |
| 1864 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidate is null?[]:Array.AsReadOnly(candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,Fin |
| 1865 | assignment | 값을 대상에 대입합니다: Key=r.Key |
| 1865 | assignment | 값을 대상에 대입합니다: Source=r.Source |
| 1865 | assignment | 값을 대상에 대입합니다: BaseXUm=r.Base.XUm |
| 1865 | assignment | 값을 대상에 대입합니다: BaseYUm=r.Base.YUm |
| 1865 | assignment | 값을 대상에 대입합니다: DeltaXUm=r.Delta.XUm |
| 1865 | assignment | 값을 대상에 대입합니다: DeltaYUm=r.Delta.YUm |
| 1865 | assignment | 값을 대상에 대입합니다: FinalXUm=r.Final.XUm |
| 1865 | assignment | 값을 대상에 대입합니다: FinalYUm=r.Final.YUm |
| 1865 | assignment | 값을 대상에 대입합니다: Reason=r.Reason |
| 1867 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionSource,_source) |
| 1867 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionContext,c) |
| 1867 | if | 조건에 따라 분기합니다: if (!reusePoints&&(!ReferenceEquals(_projectionSource,_source)&#124;&#124;!ReferenceEquals(_projectionContext,c) &#124;&#124;!ReferenceEquals(_projectionBases,bases)&#124;&#124;!ReferenceEquals(_projectionRows,candidate?.Rows) &#124;&#124;!ReferenceEquals(_project…) |
| 1868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionBases,bases) |
| 1868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionRows,candidate?.Rows) |
| 1869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionImports,_displayedImports) |
| 1870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionBounds,_levelBounds) |
| 1872 | assignment | 값을 대상에 대입합니다: _projectionSource=_source |
| 1872 | assignment | 값을 대상에 대입합니다: _projectionContext=c |
| 1872 | assignment | 값을 대상에 대입합니다: _projectionBases=bases |
| 1872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointProjectionCache.Clear() |
| 1873 | assignment | 값을 대상에 대입합니다: _projectionRows=candidate?.Rows |
| 1873 | assignment | 값을 대상에 대입합니다: _projectionImports=_displayedImports |
| 1873 | assignment | 값을 대상에 대입합니다: _projectionOffsetEdit=offsetEdit |
| 1874 | assignment | 값을 대상에 대입합니다: _projectionMetric=_levelMetric |
| 1874 | assignment | 값을 대상에 대입합니다: _projectionBounds=_levelBounds |
| 1876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==ap… |
| 1876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied)return cach… |
| 1876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied)return cach… |
| 1876 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints ? Snapshot.Points : Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source, |
| 1876 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<CManualInspectionUiPoint> points = reusePoints ? Snapshot.Points : Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Ke |
| 1876 | variable-initializer | 변수의 초기값을 지정합니다: points = reusePoints ? Snapshot.Points : Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cache |
| 1878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1878 | local-declaration | 지역 변수를 선언합니다: var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; |
| 1878 | variable-initializer | 변수의 초기값을 지정합니다: applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true |
| 1879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointProjectionCache.TryGetValue(p.Key,out var cached) |
| 1879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(cached.Source,p) |
| 1879 | if | 조건에 따라 분기합니다: if (_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied) |
| 1879 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.View; |
| 1880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bases.GetValueOrDefault(p.Key) |
| 1880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.GetValueOrDefault(p.Key) |
| 1880 | local-declaration | 지역 변수를 선언합니다: var b = bases.GetValueOrDefault(p.Key); |
| 1880 | local-declaration | 지역 변수를 선언합니다: var candidateRow = candidates.GetValueOrDefault(p.Key); |
| 1880 | local-declaration | 지역 변수를 선언합니다: var f = candidateRow?.Final; |
| 1880 | variable-initializer | 변수의 초기값을 지정합니다: b = bases.GetValueOrDefault(p.Key) |
| 1880 | variable-initializer | 변수의 초기값을 지정합니다: candidateRow = candidates.GetValueOrDefault(p.Key) |
| 1880 | variable-initializer | 변수의 초기값을 지정합니다: f = candidateRow?.Final |
| 1881 | local-declaration | 지역 변수를 선언합니다: var editing=offsetEdit && (candidate!.ReplacementCellNo is not int scope&#124;&#124;p.CellNo==scope) && (!candidate.IsMeasurementOffsetInitialization &#124;&#124; candidate.InitializeAllReviewRows &#124;&#124; resetKeys.Contains(p.OffsetKey)); |
| 1881 | variable-initializer | 변수의 초기값을 지정합니다: editing=offsetEdit && (candidate!.ReplacementCellNo is not int scope&#124;&#124;p.CellNo==scope) && (!candidate.IsMeasurementOffsetInitialization &#124;&#124; candidate.InitializeAllReviewRows &#124;&#124; resetKeys.Contains(p.OffsetKey)) |
| 1882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: resetKeys.Contains(p.OffsetKey) |
| 1883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initializedKeys.Contains(p.OffsetKey) |
| 1883 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing&&!preserveWorkingResult ? initializedKeys.Contains(p.OffsetKey) : p.IsMeasurementOffsetInitialized |
| 1883 | local-declaration | 지역 변수를 선언합니다: var initialized=editing&&!preserveWorkingResult ? initializedKeys.Contains(p.OffsetKey) : p.IsMeasurementOffsetInitialized; |
| 1883 | variable-initializer | 변수의 초기값을 지정합니다: initialized=editing&&!preserveWorkingResult ? initializedKeys.Contains(p.OffsetKey) : p.IsMeasurementOffsetInitialized |
| 1884 | assignment | 값을 대상에 대입합니다: b=workingOffset |
| 1884 | if | 조건에 따라 분기합니다: if (offsetEdit&&!preserveWorkingResult && f is { } workingOffset) |
| 1885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1885 | local-declaration | 지역 변수를 선언합니다: var correctionBased = !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true && !(p.Judge is "OK" or "NG" && p.HasFiniteError); |
| 1885 | variable-initializer | 변수의 초기값을 지정합니다: correctionBased = !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true && !(p.Judge is "OK" or "NG" && p.HasFiniteError) |
| 1887 | local-declaration | 지역 변수를 선언합니다: ST_MANUAL_REFERENCE_VALUE? reference = null; |
| 1887 | variable-initializer | 변수의 초기값을 지정합니다: reference = null |
| 1888 | local-declaration | 지역 변수를 선언합니다: var referenceReason = ""; |
| 1888 | variable-initializer | 변수의 초기값을 지정합니다: referenceReason = "" |
| 1889 | assignment | 값을 대상에 대입합니다: referenceReason = "빈 상태는 복사할 수 있으며 실제 모델 Offset은 유지합니다." |
| 1889 | if | 조건에 따라 분기합니다: if (p.IsMeasurementStateCleared) |
| 1890 | assignment | 값을 대상에 대입합니다: referenceReason = "초기화·미측정 상태에는 복사할 값이 없습니다." |
| 1890 | else | 앞 조건이 거짓인 경로입니다: else |
| 1890 | if | 조건에 따라 분기합니다: if (p.IsMeasurementOffsetInitialized) |
| 1891 | else | 앞 조건이 거짓인 경로입니다: else |
| 1891 | if | 조건에 따라 분기합니다: if (!(p.IsDirectMeasurement && p.HasFiniteError) && p.ProxySource is null && p.OperatorResult is null) |
| 1892 | assignment | 값을 대상에 대입합니다: referenceReason = p.HasAppliedOffsetEvidence?"현재 측정편차가 없습니다. 새로 측정하거나 편차 X/Y를 입력하세요.":"현재 모델에서 새로 측정하거나 저장된 보정값이 필요합니다." |
| 1892 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.HasAppliedOffsetEvidence?"현재 측정편차가 없습니다. 새로 측정하거나 편차 X/Y를 입력하세요.":"현재 모델에서 새로 측정하거나 저장된 보정값이 필요합니다." |
| 1893 | else | 앞 조건이 거짓인 경로입니다: else |
| 1894 | assignment | 값을 대상에 대입합니다: reference = _engine.ResolveMeasurementReferenceValue(p.Key) |
| 1894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ResolveMeasurementReferenceValue(p.Key) |
| 1894 | try | 예외 처리 범위입니다: try |
| 1895 | assignment | 값을 대상에 대입합니다: referenceReason = error.Message |
| 1895 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 1896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiPoint { Key=p.Key,CellNo=p.CellNo,HeadNo=p.HeadNo,ShotNo=p.ShotNo,BeamNo=p.BeamNo,Row=p.Row,Column=p.Column,IsMasked=p.Masked, IsMeasurementOffsetInitialized=initialized, IsMeasurementStateCleared=… |
| 1896 | local-declaration | 지역 변수를 선언합니다: var projected=new CManualInspectionUiPoint { Key=p.Key,CellNo=p.CellNo,HeadNo=p.HeadNo,ShotNo=p.ShotNo,BeamNo=p.BeamNo,Row=p.Row,Column=p.Column,IsMasked=p.Masked, IsMeasurementOffsetInitialized=initialized, IsMeasurementStateClea |
| 1896 | variable-initializer | 변수의 초기값을 지정합니다: projected=new CManualInspectionUiPoint { Key=p.Key,CellNo=p.CellNo,HeadNo=p.HeadNo,ShotNo=p.ShotNo,BeamNo=p.BeamNo,Row=p.Row,Column=p.Column,IsMasked=p.Masked, IsMeasurementOffsetInitialized=initialized, IsMeasurementStateCleared= |
| 1898 | assignment | 값을 대상에 대입합니다: Key=p.Key |
| 1898 | assignment | 값을 대상에 대입합니다: CellNo=p.CellNo |
| 1898 | assignment | 값을 대상에 대입합니다: HeadNo=p.HeadNo |
| 1898 | assignment | 값을 대상에 대입합니다: ShotNo=p.ShotNo |
| 1898 | assignment | 값을 대상에 대입합니다: BeamNo=p.BeamNo |
| 1898 | assignment | 값을 대상에 대입합니다: Row=p.Row |
| 1898 | assignment | 값을 대상에 대입합니다: Column=p.Column |
| 1898 | assignment | 값을 대상에 대입합니다: IsMasked=p.Masked |
| 1899 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=initialized |
| 1900 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=p.IsMeasurementStateCleared |
| 1900 | assignment | 값을 대상에 대입합니다: CanCopyReferenceState=_engine.CanCopyMeasurementReferenceState(p.Key) |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CanCopyMeasurementReferenceState(p.Key) |
| 1901 | assignment | 값을 대상에 대입합니다: IsOperatorResult=p.OperatorResult is not null |
| 1901 | assignment | 값을 대상에 대입합니다: OperatorReason=p.OperatorResult?.Reason ?? "" |
| 1902 | assignment | 값을 대상에 대입합니다: DesignXmm=p.XMm |
| 1902 | assignment | 값을 대상에 대입합니다: DesignYmm=p.YMm |
| 1902 | assignment | 값을 대상에 대입합니다: WorkingJudge=p.Judge |
| 1902 | assignment | 값을 대상에 대입합니다: OriginalJudge=p.OriginalMeasurement?.Judge ?? (p.Source == "IMPORTED" ? "UNKNOWN" : "UNMEASURED") |
| 1902 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Source == "IMPORTED" ? "UNKNOWN" : "UNMEASURED" |
| 1903 | assignment | 값을 대상에 대입합니다: WorkingXUm=p.ErrorXUm |
| 1903 | assignment | 값을 대상에 대입합니다: WorkingYUm=p.ErrorYUm |
| 1903 | assignment | 값을 대상에 대입합니다: OriginalXUm=p.OriginalMeasurement?.ErrorXUm |
| 1903 | assignment | 값을 대상에 대입합니다: OriginalYUm=p.OriginalMeasurement?.ErrorYUm |
| 1904 | assignment | 값을 대상에 대입합니다: BaseXUm=b.XUm |
| 1904 | assignment | 값을 대상에 대입합니다: BaseYUm=b.YUm |
| 1904 | assignment | 값을 대상에 대입합니다: CandidateXUm=f?.XUm |
| 1904 | assignment | 값을 대상에 대입합니다: CandidateYUm=f?.YUm |
| 1905 | assignment | 값을 대상에 대입합니다: CandidateDeltaXUm=candidateRow?.Delta.XUm |
| 1905 | assignment | 값을 대상에 대입합니다: CandidateDeltaYUm=candidateRow?.Delta.YUm |
| 1905 | assignment | 값을 대상에 대입합니다: Source=p.Source |
| 1905 | assignment | 값을 대상에 대입합니다: IsProxy=p.ProxySource is not null |
| 1906 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=_source?.AppliedOffsetKeys.Contains(p.Key)==true |
| 1906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1907 | assignment | 값을 대상에 대입합니다: CanUseImportedForCorrection=p.AdoptedFileMeasurement is not null && p.IsDirectMeasurement |
| 1908 | assignment | 값을 대상에 대입합니다: AppliedLevel=!initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) : null |
| 1908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1908 | conditional-expression | 조건에 따라 결과식을 선택합니다: !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) : null |
| 1909 | assignment | 값을 대상에 대입합니다: AppliedMetricUm=!initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) : null |
| 1909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1909 | conditional-expression | 조건에 따라 결과식을 선택합니다: !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) : null |
| 1910 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin=p.OperatorResult is not null?"수동 OK 완료 · 원측정 보존":p.StateCopySource is not null ? "대표 빈 상태 복사 · " + p.StateCopySource.ReferenceKey : correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is |
| 1910 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.OperatorResult is not null?"수동 OK 완료 · 원측정 보존":p.StateCopySource is not null ? "대표 빈 상태 복사 · " + p.StateCopySource.ReferenceKey : correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is not null ? "대표 측정편차 복사 · " |
| 1910 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.StateCopySource is not null ? "대표 빈 상태 복사 · " + p.StateCopySource.ReferenceKey : correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is not null ? "대표 측정편차 복사 · " + p.ProxySource.ReferenceKey : p.Source=="MEASUR |
| 1910 | conditional-expression | 조건에 따라 결과식을 선택합니다: correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is not null ? "대표 측정편차 복사 · " + p.ProxySource.ReferenceKey : p.Source=="MEASURED" ? "직접 측정 · Manual Inspection" : _displayedImports.GetValueOrDefault(p.Key)?.Ori |
| 1910 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.ProxySource is not null ? "대표 측정편차 복사 · " + p.ProxySource.ReferenceKey : p.Source=="MEASURED" ? "직접 측정 · Manual Inspection" : _displayedImports.GetValueOrDefault(p.Key)?.Origin ?? "" |
| 1911 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.GetValueOrDefault(p.Key) |
| 1911 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Source=="MEASURED" ? "직접 측정 · Manual Inspection" : _displayedImports.GetValueOrDefault(p.Key)?.Origin ?? "" |
| 1912 | assignment | 값을 대상에 대입합니다: MeasurementSourcePath=correctionBased ? _source?.Context.RevisionId ?? "" : p.Source=="IMPORTED" ? _displayedImports.GetValueOrDefault(p.Key)?.Path ?? "" : "" |
| 1912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.GetValueOrDefault(p.Key) |
| 1912 | conditional-expression | 조건에 따라 결과식을 선택합니다: correctionBased ? _source?.Context.RevisionId ?? "" : p.Source=="IMPORTED" ? _displayedImports.GetValueOrDefault(p.Key)?.Path ?? "" : "" |
| 1912 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Source=="IMPORTED" ? _displayedImports.GetValueOrDefault(p.Key)?.Path ?? "" : "" |
| 1913 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=reference?.Final.XUm |
| 1913 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=reference?.Final.YUm |
| 1914 | assignment | 값을 대상에 대입합니다: ReferenceValueKind=reference?.Kind ?? "" |
| 1914 | assignment | 값을 대상에 대입합니다: ReferenceValueJudge=reference?.Judge ?? "" |
| 1914 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason=referenceReason |
| 1915 | assignment | 값을 대상에 대입합니다: ReferenceKey=p.ProxySource?.ReferenceKey ?? p.StateCopySource?.ReferenceKey ?? "" |
| 1915 | assignment | 값을 대상에 대입합니다: MeasurementToken=p.CorrectionMeasurement?.RawToken ?? "" |
| 1916 | assignment | 값을 대상에 대입합니다: Details=$"DESIGN µm · {p.Judge}\n원측정: {p.OriginalMeasurement?.RawData}\n파일 입력: {p.AdoptedFileMeasurement?.RawData}\n{p.ProxySource?.Reason}\n수동 완료: {p.OperatorResult?.Reason}\n이전 기준 수동값(정보만): {p.ArchivedOperatorResult?.FinalOffset |
| 1918 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing&&!preserveWorkingResult ? projected with { WorkingJudge=initialized?"UNMEASURED":"OK",WorkingXUm=initialized?null:b.XUm,WorkingYUm=initialized?null:b.YUm,IsProxy=false,ReferenceKey="", IsMeasurementStateCleared=false,CanCo |
| 1918 | local-declaration | 지역 변수를 선언합니다: var displayed=editing&&!preserveWorkingResult ? projected with { WorkingJudge=initialized?"UNMEASURED":"OK",WorkingXUm=initialized?null:b.XUm,WorkingYUm=initialized?null:b.YUm,IsProxy=false,ReferenceKey="", IsMeasurementStateClear |
| 1918 | variable-initializer | 변수의 초기값을 지정합니다: displayed=editing&&!preserveWorkingResult ? projected with { WorkingJudge=initialized?"UNMEASURED":"OK",WorkingXUm=initialized?null:b.XUm,WorkingYUm=initialized?null:b.YUm,IsProxy=false,ReferenceKey="", IsMeasurementStateCleared=f |
| 1920 | assignment | 값을 대상에 대입합니다: WorkingJudge=initialized?"UNMEASURED":"OK" |
| 1920 | assignment | 값을 대상에 대입합니다: WorkingXUm=initialized?null:b.XUm |
| 1920 | assignment | 값을 대상에 대입합니다: WorkingYUm=initialized?null:b.YUm |
| 1920 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 1920 | assignment | 값을 대상에 대입합니다: ReferenceKey="" |
| 1920 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?"UNMEASURED":"OK" |
| 1920 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?null:b.XUm |
| 1920 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?null:b.YUm |
| 1921 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=false |
| 1921 | assignment | 값을 대상에 대입합니다: CanCopyReferenceState=false |
| 1922 | assignment | 값을 대상에 대입합니다: IsOperatorResult=false |
| 1922 | assignment | 값을 대상에 대입합니다: OperatorReason="" |
| 1923 | assignment | 값을 대상에 대입합니다: Source=candidate!.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_FILE" |
| 1923 | assignment | 값을 대상에 대입합니다: CanUseImportedForCorrection=false |
| 1923 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidate!.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_FILE" |
| 1924 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=!p.Masked |
| 1924 | assignment | 값을 대상에 대입합니다: AppliedLevel=p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1924 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1925 | assignment | 값을 대상에 대입합니다: AppliedMetricUm=p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1925 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1926 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=null |
| 1926 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 1927 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="작업 Offset을 저장하거나 편집을 취소한 뒤 복사하세요." |
| 1928 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin=initialized?"현재 Cell 초기화 초안 · 값 없음 · 미저장":"가져온 파일 작업값 · 원측정 아님 · 현재 Cell만 미저장" |
| 1928 | assignment | 값을 대상에 대입합니다: MeasurementSourcePath="저장 전 작업값" |
| 1928 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?"현재 Cell 초기화 초안 · 값 없음 · 미저장":"가져온 파일 작업값 · 원측정 아님 · 현재 Cell만 미저장" |
| 1930 | assignment | 값을 대상에 대입합니다: _pointProjectionCache[p.Key]=(p,applied,displayed) |
| 1930 | return | 호출자에게 값 또는 제어를 반환합니다: return displayed; |
| 1934 | if | 조건에 따라 분기합니다: if (!reusePoints&&points.Count==Snapshot.Points.Count &&points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])).All(same=>same)) |
| 1935 | assignment | 값을 대상에 대입합니다: points=Snapshot.Points |
| 1935 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])).All(same=>same) |
| 1935 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])) |
| 1935 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(point,Snapshot.Points[index]) |
| 1936 | assignment | 값을 대상에 대입합니다: _pendingPointPublication = false |
| 1936 | if | 조건에 따라 분기합니다: if (!reusePoints) |
| 1937 | local-declaration | 지역 변수를 선언합니다: var op = _engine.Operation; |
| 1937 | local-declaration | 지역 변수를 선언합니다: var validation = candidate?.Validation; |
| 1937 | variable-initializer | 변수의 초기값을 지정합니다: op = _engine.Operation |
| 1937 | variable-initializer | 변수의 초기값을 지정합니다: validation = candidate?.Validation |
| 1938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameSavedFrame(c,_finalOffsets) |
| 1938 | conditional-expression | 조건에 따라 결과식을 선택합니다: _finalOffsets is not null && c is not null && SameSavedFrame(c,_finalOffsets)?_finalOffsets:null |
| 1938 | local-declaration | 지역 변수를 선언합니다: var final=_finalOffsets is not null && c is not null && SameSavedFrame(c,_finalOffsets)?_finalOffsets:null; |
| 1938 | variable-initializer | 변수의 초기값을 지정합니다: final=_finalOffsets is not null && c is not null && SameSavedFrame(c,_finalOffsets)?_finalOffsets:null |
| 1939 | assignment | 값을 대상에 대입합니다: Snapshot = new() { HasFinalOffsetSnapshot=final is not null, FinalOffsetPoints=final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints, FinalInitializedOffsetKeys=final?.InitializedOf |
| 1939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { HasFinalOffsetSnapshot=final is not null, FinalOffsetPoints=final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints, FinalInitializedOffsetKeys=final?.InitializedOff… |
| 1941 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot=final is not null |
| 1942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) |
| 1942 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints=final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints |
| 1942 | conditional-expression | 조건에 따라 결과식을 선택합니다: final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints |
| 1944 | assignment | 값을 대상에 대입합니다: FinalInitializedOffsetKeys=final?.InitializedOffsetKeys??FrozenSet<string>.Empty |
| 1944 | assignment | 값을 대상에 대입합니다: FinalInitializedPointKeys=final is null?FrozenSet<string>.Empty:_finalInitializedPointKeys |
| 1944 | conditional-expression | 조건에 따라 결과식을 선택합니다: final is null?FrozenSet<string>.Empty:_finalInitializedPointKeys |
| 1945 | assignment | 값을 대상에 대입합니다: FinalAppliedPointKeys=final?.AppliedPointKeys??FrozenSet<string>.Empty |
| 1946 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath=final?.FilePath??"" |
| 1946 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName=final?.FileName??"" |
| 1946 | assignment | 값을 대상에 대입합니다: FinalOffsetSavedAt=final?.SavedAt |
| 1947 | assignment | 값을 대상에 대입합니다: FinalOffsetContentSha256=final?.ContentSha256??"" |
| 1947 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId=final?.RevisionId??"" |
| 1948 | assignment | 값을 대상에 대입합니다: FinalOffsetRowCount=final?.RowCount??0 |
| 1948 | assignment | 값을 대상에 대입합니다: FinalOffsetInitializedRowCount=final?.InitializedRowCount??0 |
| 1948 | assignment | 값을 대상에 대입합니다: FinalOffsetStatusText=_finalOffsetStatus |
| 1949 | assignment | 값을 대상에 대입합니다: LastSavedRevisionId=HasCurrentSaveConfirmation?_lastSavedContext!.RevisionId:"" |
| 1949 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation?_lastSavedContext!.RevisionId:"" |
| 1950 | assignment | 값을 대상에 대입합니다: LastSaveVerificationCode=HasCurrentSaveConfirmation?_lastSaveVerificationCode:"NONE" |
| 1950 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation?_lastSaveVerificationCode:"NONE" |
| 1951 | assignment | 값을 대상에 대입합니다: LastSaveVerificationText=HasCurrentSaveConfirmation?_lastSaveVerificationText:"" |
| 1951 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation?_lastSaveVerificationText:"" |
| 1952 | assignment | 값을 대상에 대입합니다: CanReturnToPreviousWorkspace=_previousWorkspace is not null |
| 1953 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=offsetEdit |
| 1953 | assignment | 값을 대상에 대입합니다: OffsetInitPending=offsetEdit&&candidate!.IsMeasurementOffsetInitialization |
| 1954 | assignment | 값을 대상에 대입합니다: PendingOffsetCellNo=offsetEdit?candidate!.ReplacementCellNo:null |
| 1954 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetEdit?candidate!.ReplacementCellNo:null |
| 1955 | assignment | 값을 대상에 대입합니다: MeasurementSequence=_measurementSequence |
| 1955 | assignment | 값을 대상에 대입합니다: LastMeasuredPointKey=_lastMeasuredPointKey |
| 1955 | assignment | 값을 대상에 대입합니다: LastMeasurementText=_lastMeasurementText |
| 1956 | assignment | 값을 대상에 대입합니다: IsMeasurementInProgress=_isMeasurementInProgress |
| 1956 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKey=_activeMeasurementPointKey |
| 1957 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKeys=_activeMeasurementPointKeys |
| 1958 | assignment | 값을 대상에 대입합니다: OffsetSummaryText=offsetEdit?"현재 Cell 작업값 · 미저장 · 현재 Cell 일괄 보정으로 저장 · 다른 Cell/보호 Offset 유지" :"Manual 측정편차를 기존 Review Offset에 반영 · 현재 Cell 일괄 보정으로 저장 · 다른 Review/보호 Offset 유지" |
| 1958 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetEdit?"현재 Cell 작업값 · 미저장 · 현재 Cell 일괄 보정으로 저장 · 다른 Cell/보호 Offset 유지" :"Manual 측정편차를 기존 Review Offset에 반영 · 현재 Cell 일괄 보정으로 저장 · 다른 Review/보호 Offset 유지" |
| 1960 | assignment | 값을 대상에 대입합니다: CellLayouts=_source?.CellLayouts ?? [] |
| 1960 | assignment | 값을 대상에 대입합니다: GlassWidthMm=_source?.GlassWidthMm ?? 0 |
| 1960 | assignment | 값을 대상에 대입합니다: GlassHeightMm=_source?.GlassHeightMm ?? 0 |
| 1961 | assignment | 값을 대상에 대입합니다: Version=++_version |
| 1961 | assignment | 값을 대상에 대입합니다: RecipeId=c?.RecipeId ?? "—" |
| 1961 | assignment | 값을 대상에 대입합니다: RunId=c?.RunId ?? "—" |
| 1961 | assignment | 값을 대상에 대입합니다: CoordinateSignature=c?.CoordinateSignature ?? "" |
| 1961 | assignment | 값을 대상에 대입합니다: ActiveRevisionId=c?.RevisionId ?? "—" |
| 1962 | assignment | 값을 대상에 대입합니다: SourcePath=_source?.SourcePath ?? "" |
| 1962 | assignment | 값을 대상에 대입합니다: IsSimulation=_backend.IsSimulation |
| 1962 | assignment | 값을 대상에 대입합니다: IsBusy=IsBusy |
| 1963 | assignment | 값을 대상에 대입합니다: ProgressStage=_progressStage |
| 1963 | assignment | 값을 대상에 대입합니다: ProgressText=_progressText |
| 1963 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate=_isProgressIndeterminate |
| 1964 | assignment | 값을 대상에 대입합니다: SyncPending=_syncPending |
| 1964 | assignment | 값을 대상에 대입합니다: SynchronizationText=_synchronizationText |
| 1964 | assignment | 값을 대상에 대입합니다: ImportedResultCount=_source?.ImportedResults.Count ?? 0 |
| 1965 | assignment | 값을 대상에 대입합니다: RecentResults=_source?.RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType |
| 1965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType)).ToArray() |
| 1965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType)) |
| 1965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType) |
| 1966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.SavedAt.ToLocalTime() |
| 1967 | assignment | 값을 대상에 대입합니다: IsReadOnly=false |
| 1967 | assignment | 값을 대상에 대입합니다: HasIncomplete=_engine.HasIncompleteMeasurements |
| 1968 | assignment | 값을 대상에 대입합니다: RemainingCount=op?.RemainingKeys.Count ?? 0 |
| 1968 | assignment | 값을 대상에 대입합니다: CompletedCount=op?.CompletedKeys.Count ?? 0 |
| 1968 | assignment | 값을 대상에 대입합니다: TotalCount=op?.Keys.Count ?? 0 |
| 1969 | assignment | 값을 대상에 대입합니다: StageXmm=_stageX |
| 1969 | assignment | 값을 대상에 대입합니다: StageYmm=_stageY |
| 1969 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=_currentPositionPointKey |
| 1969 | assignment | 값을 대상에 대입합니다: StatusText=_status |
| 1969 | assignment | 값을 대상에 대입합니다: Message=_message |
| 1969 | assignment | 값을 대상에 대입합니다: PersistenceText=_persistence |
| 1969 | assignment | 값을 대상에 대입합니다: Points=points |
| 1970 | assignment | 값을 대상에 대입합니다: CandidateRows=_candidateUiRows |
| 1971 | assignment | 값을 대상에 대입합니다: Revisions=_engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }).ToArray() |
| 1971 | assignment | 값을 대상에 대입합니다: Id=r.Id |
| 1971 | assignment | 값을 대상에 대입합니다: CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss") |
| 1971 | assignment | 값을 대상에 대입합니다: Reason=r.Reason |
| 1971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }).ToArray() |
| 1971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }) |
| 1971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason } |
| 1971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss") |
| 1971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.CreatedAt.ToLocalTime() |
| 1972 | assignment | 값을 대상에 대입합니다: CandidateStatus=candidate?.State.ToString().ToUpperInvariant() ?? "후보 없음" |
| 1972 | assignment | 값을 대상에 대입합니다: ValidationPassed=validation?.Ok==true |
| 1972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .State.ToString().ToUpperInvariant() |
| 1972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .State.ToString() |
| 1973 | assignment | 값을 대상에 대입합니다: CanApply=candidate?.State==EN_MANUAL_CANDIDATE_STATE.Validated && validation?.Ok==true && !_engine.HasIncompleteMeasurements && c?.LineageValid==true && _source?.ReadOnly!=true |
| 1974 | assignment | 값을 대상에 대입합니다: CanRollback=!offsetEdit && _engine.CanUndoOffsets && !IsBusy && _source?.ReadOnly!=true |
| 1975 | assignment | 값을 대상에 대입합니다: CanUndoOffsets=!offsetEdit && _engine.CanUndoOffsets && !IsBusy && _source?.ReadOnly!=true |
| 1976 | assignment | 값을 대상에 대입합니다: CanRedoOffsets=!offsetEdit && _engine.CanRedoOffsets && !IsBusy && _source?.ReadOnly!=true |
| 1977 | assignment | 값을 대상에 대입합니다: UndoOffsetCount=_engine.UndoCount |
| 1977 | assignment | 값을 대상에 대입합니다: RedoOffsetCount=_engine.RedoCount |
| 1978 | assignment | 값을 대상에 대입합니다: CanBulkApply=!IsBusy && !_engine.HasIncompleteMeasurements && c?.LineageValid==true && _source?.ReadOnly!=true && (offsetEdit?candidate!.ReplacementCellNo.HasValue:bulk?.Keys.Count>0) |
| 1979 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetEdit?candidate!.ReplacementCellNo.HasValue:bulk?.Keys.Count>0 |
| 1980 | assignment | 값을 대상에 대입합니다: BulkEligibleCount=bulk?.Keys.Count ?? 0 |
| 1981 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=cellBulkCounts |
| 1981 | assignment | 값을 대상에 대입합니다: CellBulkEligiblePointKeys=cellBulkKeys |
| 1981 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=cellBulkTexts |
| 1982 | assignment | 값을 대상에 대입합니다: BulkSummaryText=bulk is null?"측정된 보정 대상 없음":$"모델 전체 {bulk.Keys.Count:N0}점 · NG {bulk.ExcludedNg:N0} / 미측정 {bulk.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {bulk.ExcludedInvalid:N0} / 수치한계 {bulk.ExcludedNumeric:N0} / 이미 누적됨 {bulk.Exclud |
| 1982 | conditional-expression | 조건에 따라 결과식을 선택합니다: bulk is null?"측정된 보정 대상 없음":$"모델 전체 {bulk.Keys.Count:N0}점 · NG {bulk.ExcludedNg:N0} / 미측정 {bulk.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {bulk.ExcludedInvalid:N0} / 수치한계 {bulk.ExcludedNumeric:N0} / 이미 누적됨 {bulk.ExcludedConsumed:N0} / |
| 1983 | assignment | 값을 대상에 대입합니다: OffsetHistoryText=$"되돌리기 {_engine.UndoCount}/10 · 다시 적용 {_engine.RedoCount}회" |
| 1984 | assignment | 값을 대상에 대입합니다: CanUndoCopy=_engine.CanUndoReferenceCopy |
| 1984 | assignment | 값을 대상에 대입합니다: AllowManual=_allowManual |
| 1985 | assignment | 값을 대상에 대입합니다: ValidationErrors=validation?.Errors ?? [] |
| 1985 | assignment | 값을 대상에 대입합니다: ValidationWarnings=validation?.Warnings ?? [] |
| 1985 | assignment | 값을 대상에 대입합니다: MaxCandidateDeltaUm=validation?.MaxDeltaUm ?? 0 |
| 1986 | assignment | 값을 대상에 대입합니다: MaxCandidateTotalUm=validation?.MaxTotalUm ?? 0 |
| 1986 | assignment | 값을 대상에 대입합니다: ToleranceXUm=_source?.ToleranceXUm ?? 5 |
| 1986 | assignment | 값을 대상에 대입합니다: ToleranceYUm=_source?.ToleranceYUm ?? 5 |
| 1987 | assignment | 값을 대상에 대입합니다: DeltaLimitUm=_engine.Limits?.MaxDeltaUm ?? 30 |
| 1987 | assignment | 값을 대상에 대입합니다: TotalLimitUm=_engine.Limits?.MaxTotalUm ?? 200 |
| 1987 | assignment | 값을 대상에 대입합니다: ScannerFieldMm=_engine.Limits?.FieldWidthMm ?? 5 |
| 1988 | assignment | 값을 대상에 대입합니다: LevelMetric=_levelMetric |
| 1988 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=_levelBounds.ToArray() |
| 1988 | assignment | 값을 대상에 대입합니다: LevelNames=_levelNames.ToArray() |
| 1988 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _levelBounds.ToArray() |
| 1988 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _levelNames.ToArray() |
| 1989 | assignment | 값을 대상에 대입합니다: CommonReviewLevelBoundsUm=[commonReviewLevels.Level1Maximum*1000.0,commonReviewLevels.Level2Maximum*1000.0,commonReviewLevels.Level3Maximum*1000.0] |
| 1990 | assignment | 값을 대상에 대입합니다: CommonReviewLevelColors=[commonReviewLevels.Level1Color,commonReviewLevels.Level2Color,commonReviewLevels.Level3Color,commonReviewLevels.Level4Color] |
| 1994 | if | 조건에 따라 분기합니다: if (Changed is { } changed) |
| 1995 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: changed.GetInvocationList() |
| 1995 | foreach | 컬렉션 요소를 순회합니다: foreach (EventHandler observer in changed.GetInvocationList()) |
| 1996 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observer(this, EventArgs.Empty) |
| 1996 | try | 예외 처리 범위입니다: try |
| 1997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("snapshot observer", error) |
| 1997 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Publish"]
 N0["L1835 if"]
 M -->|포함| N0
 N1["L1836 try"]
 N0 -->|포함| N1
 N2["L1839 foreach"]
 N1 -->|포함| N2
 N3["L1852 catch"]
 N1 -->|포함| N3
 N4["L1853 if"]
 M -->|포함| N4
 N5["L1861 if"]
 M -->|포함| N5
 N6["L1867 if"]
 M -->|포함| N6
 N7["L1879 if"]
 M -->|포함| N7
 N8["L1884 if"]
 M -->|포함| N8
 N9["L1889 if"]
 M -->|포함| N9
 N10["L1890 else"]
 N9 -->|포함| N10
 N11["L1890 if"]
 N9 -->|포함| N11
 N12["L1891 else"]
 N10 -->|포함| N12
 N13["L1891 if"]
 N10 -->|포함| N13
 N14["L1893 else"]
 N12 -->|포함| N14
 N15["L1894 try"]
 N14 -->|포함| N15
 N16["L1895 catch"]
 N15 -->|포함| N16
 N17["L1934 if"]
 M -->|포함| N17
 N18["L1936 if"]
 M -->|포함| N18
 N19["L1994 if"]
 M -->|포함| N19
 N20["L1995 foreach"]
 N19 -->|포함| N20
 N21["L1996 try"]
 N20 -->|포함| N21
 N22["L1997 catch"]
 N21 -->|포함| N22
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TraceObserverFailure` · L1999–2003

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1999–2003](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1999-L2003)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observer | string | None | False /  |
| error | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L128-L128) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L213-L213) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:659–659](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L659-L659) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1441–1441](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1441-L1441) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1443–1443](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1443-L1443) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1997–1997](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1997-L1997) | TraceObserverFailure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2001 | System.Diagnostics.Trace.TraceError | resolved | void System.Diagnostics.Trace.TraceError(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2001 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Trace.TraceError($"Manual Inspection {observer}: {error}") |
| 2001 | try | 예외 처리 범위입니다: try |
| 2002 | catch | 지정 예외를 처리합니다: catch  |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TraceObserverFailure"]
 N0["L2001 try"]
 M -->|포함| N0
 N1["L2002 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCommonReviewLevels` · L2004–2009

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:2004–2009](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L2004-L2009)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS Drilling.UI.Menu.Menus.CManualInspectionController.ReadCommonReviewLevels() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1825–1825](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1825-L1825) | ReadCommonReviewLevels | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2006 | _reviewLevelSettingsProvider | resolved · 동적 구현 선택 가능 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2006 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewLevelSettingsProvider() |
| 2006 | return | 호출자에게 값 또는 제어를 반환합니다: return _reviewLevelSettingsProvider(); |
| 2006 | try | 예외 처리 범위입니다: try |
| 2007 | catch | 지정 예외를 처리합니다: catch (InvalidDataException) |
| 2007 | return | 호출자에게 값 또는 제어를 반환합니다: return CReviewResultLevelSettings.Default; |
| 2008 | catch | 지정 예외를 처리합니다: catch (FormatException) |
| 2008 | return | 호출자에게 값 또는 제어를 반환합니다: return CReviewResultLevelSettings.Default; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadCommonReviewLevels"]
 N0["L2006 try"]
 M -->|포함| N0
 N1["L2007 catch"]
 N0 -->|포함| N1
 N2["L2008 catch"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnUi` · L2010–2014

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:2010–2014](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L2010-L2014)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | System.Action | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:221–224](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L221-L224) | OnUi | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1099–1114](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1099-L1114) | OnUi | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1115–1116](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1115-L1116) | OnUi | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1117–1126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1117-L1126) | OnUi | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2013 | dispatcher.CheckAccess | unresolved | None |
| 2013 | action | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 2013 | dispatcher.Invoke | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2012 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 2012 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 2013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 2013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 2013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.Invoke(action, DispatcherPriority.Normal) |
| 2013 | else | 앞 조건이 거짓인 경로입니다: else |
| 2013 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.CheckAccess()) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnUi"]
 N0["L2013 else"]
 M -->|포함| N0
 N1["L2013 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DefaultChooseFile` · L2015–2021

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:2015–2021](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L2015-L2021)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController.DefaultChooseFile(bool, string?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| save | bool | None | False /  |
| extension | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2019 | new SaveFileDialog | unresolved | None |
| 2019 | DateTime.Now.ToString | resolved | string System.DateTime.ToString(string?) |
| 2019 | d.ShowDialog | unresolved | None |
| 2020 | new OpenFileDialog | unresolved | None |
| 2020 | open.ShowDialog | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2017 | conditional-expression | 조건에 따라 결과식을 선택합니다: extension=="offset" ? "통합 Offset (*.csv;*.json)&#124;*.csv;*.json&#124;CSV (*.csv)&#124;*.csv&#124;Offset JSON (*.json)&#124;*.json" : extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json" |
| 2017 | local-declaration | 지역 변수를 선언합니다: var filter = extension=="offset" ? "통합 Offset (*.csv;*.json)&#124;*.csv;*.json&#124;CSV (*.csv)&#124;*.csv&#124;Offset JSON (*.json)&#124;*.json" : extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json"; |
| 2017 | variable-initializer | 변수의 초기값을 지정합니다: filter = extension=="offset" ? "통합 Offset (*.csv;*.json)&#124;*.csv;*.json&#124;CSV (*.csv)&#124;*.csv&#124;Offset JSON (*.json)&#124;*.json" : extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json" |
| 2018 | conditional-expression | 조건에 따라 결과식을 선택합니다: extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json" |
| 2019 | assignment | 값을 대상에 대입합니다: Filter=filter |
| 2019 | assignment | 값을 대상에 대입합니다: DefaultExt="."+extension |
| 2019 | assignment | 값을 대상에 대입합니다: FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") |
| 2019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SaveFileDialog { Filter=filter,DefaultExt="."+extension,FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") } |
| 2019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTime.Now.ToString("yyyyMMdd_HHmmss") |
| 2019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: d.ShowDialog() |
| 2019 | conditional-expression | 조건에 따라 결과식을 선택합니다: d.ShowDialog()==true?d.FileName:null |
| 2019 | if | 조건에 따라 분기합니다: if (save) |
| 2019 | local-declaration | 지역 변수를 선언합니다: var d=new SaveFileDialog { Filter=filter,DefaultExt="."+extension,FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") }; |
| 2019 | return | 호출자에게 값 또는 제어를 반환합니다: return d.ShowDialog()==true?d.FileName:null; |
| 2019 | variable-initializer | 변수의 초기값을 지정합니다: d=new SaveFileDialog { Filter=filter,DefaultExt="."+extension,FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") } |
| 2020 | assignment | 값을 대상에 대입합니다: Filter=filter |
| 2020 | assignment | 값을 대상에 대입합니다: CheckFileExists=true |
| 2020 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OpenFileDialog { Filter=filter,CheckFileExists=true } |
| 2020 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: open.ShowDialog() |
| 2020 | conditional-expression | 조건에 따라 결과식을 선택합니다: open.ShowDialog()==true?open.FileName:null |
| 2020 | local-declaration | 지역 변수를 선언합니다: var open=new OpenFileDialog { Filter=filter,CheckFileExists=true }; |
| 2020 | return | 호출자에게 값 또는 제어를 반환합니다: return open.ShowDialog()==true?open.FileName:null; |
| 2020 | variable-initializer | 변수의 초기값을 지정합니다: open=new OpenFileDialog { Filter=filter,CheckFileExists=true } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DefaultChooseFile"]
 N0["L2019 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CManualInspectionController.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
