# Drilling.UI/Menu/Menus/CManualInspectionController.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 78fc0fd4def30ee9694c33fd1c0f6aba989bd77424e2b7cab5b196c9e809b6d8 |
| 파일 분류 | code |
| 원본 크기/행 | 147,012 bytes / 2,067 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/b0c38bd64e12f3f62aad.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionController | ClassDeclaration | 22–2067 | CManualInspectionController: IManualInspectionController |
| RefreshScope | ClassDeclaration | 114–125 | RefreshScope: IDisposable |
| ControllerOperation | ClassDeclaration | 213–231 | ControllerOperation: IDisposable |
| WorkspaceBookmark | RecordDeclaration | 810–812 | WorkspaceBookmark |
| SessionBundle | RecordDeclaration | 1850–1851 | SessionBundle |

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
| _lifetime | FieldDeclaration | L69–69 | System.Threading.CancellationTokenSource Drilling.UI.Menu.Menus.CManualInspectionController._lifetime |
| _lifetimeReferences | FieldDeclaration | L70–70 | int Drilling.UI.Menu.Menus.CManualInspectionController._lifetimeReferences |
| _finalOffsets | FieldDeclaration | L71–71 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsets |
| _finalUiPoints | FieldDeclaration | L72–72 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> Drilling.UI.Menu.Menus.CManualInspectionController._finalUiPoints |
| _finalInitializedPointKeys | FieldDeclaration | L73–73 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionController._finalInitializedPointKeys |
| _finalOffsetReadGate | FieldDeclaration | L74–74 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadGate |
| _finalOffsetReadQueued | FieldDeclaration | L75–75 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadQueued |
| _finalOffsetFollowupScheduled | FieldDeclaration | L75–75 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetFollowupScheduled |
| _finalOffsetStatus | FieldDeclaration | L76–76 | string Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetStatus |
| _lastSavedContext | FieldDeclaration | L77–77 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._lastSavedContext |
| _lastSaveVerificationCode | FieldDeclaration | L78–78 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastSaveVerificationCode |
| _lastSaveVerificationText | FieldDeclaration | L78–78 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastSaveVerificationText |
| _displayedImports | FieldDeclaration | L79–79 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> Drilling.UI.Menu.Menus.CManualInspectionController._displayedImports |
| _pointProjectionCache | FieldDeclaration | L80–80 | System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)> Drilling.UI.Menu.Menus.CManualInspectionController._pointProjectionCache |
| _projectionSource | FieldDeclaration | L81–81 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._projectionSource |
| _projectionContext | FieldDeclaration | L82–82 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._projectionContext |
| _projectionBases | FieldDeclaration | L83–83 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBases |
| _projectionRows | FieldDeclaration | L84–84 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionRows |
| _projectionImports | FieldDeclaration | L85–85 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionImports |
| _projectionOffsetEdit | FieldDeclaration | L86–86 | bool Drilling.UI.Menu.Menus.CManualInspectionController._projectionOffsetEdit |
| _projectionMetric | FieldDeclaration | L87–87 | string? Drilling.UI.Menu.Menus.CManualInspectionController._projectionMetric |
| _projectionBounds | FieldDeclaration | L88–88 | double[]? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBounds |
| _candidateUiSource | FieldDeclaration | L89–89 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiSource |
| _candidateUiRows | FieldDeclaration | L90–90 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiRows |
| Snapshot | PropertyDeclaration | L91–91 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot |
| get_Snapshot | GetAccessorDeclaration | L91–91 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.get |
| set_Snapshot | SetAccessorDeclaration | L91–91 | void Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.set |
| Changed | EventFieldDeclaration | L92–92 | System.EventHandler? Drilling.UI.Menu.Menus.CManualInspectionController.Changed |
| IsBusy | PropertyDeclaration | L93–93 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsBusy |
| BlocksNavigation | PropertyDeclaration | L95–95 | bool Drilling.UI.Menu.Menus.CManualInspectionController.BlocksNavigation |
| _refreshDepth | FieldDeclaration | L96–96 | int Drilling.UI.Menu.Menus.CManualInspectionController._refreshDepth |
| _refreshCompletion | FieldDeclaration | L97–97 | System.Threading.Tasks.TaskCompletionSource<bool>? Drilling.UI.Menu.Menus.CManualInspectionController._refreshCompletion |
| IsRefreshingData | PropertyDeclaration | L98–98 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsRefreshingData |
| IsRefreshingDataChanged | EventFieldDeclaration | L99–99 | System.EventHandler? Drilling.UI.Menu.Menus.CManualInspectionController.IsRefreshingDataChanged |
| PendingDataRefresh | PropertyDeclaration | L100–100 | System.Threading.Tasks.Task<bool>? Drilling.UI.Menu.Menus.CManualInspectionController.PendingDataRefresh |
| BeginDataRefresh | MethodDeclaration | L104–112 | System.IDisposable Drilling.UI.Menu.Menus.CManualInspectionController.BeginDataRefresh(System.Threading.CancellationToken) |
| Dispose | MethodDeclaration | L116–124 | void Drilling.UI.Menu.Menus.CManualInspectionController.RefreshScope.Dispose() |
| NotifyRefreshChanged | MethodDeclaration | L127–131 | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyRefreshChanged() |
| ChooseFile | PropertyDeclaration | L132–132 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile |
| get_ChooseFile | GetAccessorDeclaration | L132–132 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.get |
| set_ChooseFile | SetAccessorDeclaration | L132–132 | void Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.set |
| ShowDetails | PropertyDeclaration | L133–134 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails |
| get_ShowDetails | GetAccessorDeclaration | L133–133 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.get |
| set_ShowDetails | SetAccessorDeclaration | L133–133 | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.set |
| .ctor | ConstructorDeclaration | L136–145 | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) |
| EnsureLoaded | MethodDeclaration | L147–194 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) |
| EnableAutomaticUpdates | MethodDeclaration | L197–207 | void Drilling.UI.Menu.Menus.CManualInspectionController.EnableAutomaticUpdates() |
| DisableAutomaticUpdates | MethodDeclaration | L209–209 | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() |
| _owner | FieldDeclaration | L215–215 | Drilling.UI.Menu.Menus.CManualInspectionController Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation._owner |
| Cancellation | PropertyDeclaration | L216–216 | System.Threading.CancellationTokenSource Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.Cancellation |
| get_Cancellation | GetAccessorDeclaration | L216–216 | System.Threading.CancellationTokenSource Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.Cancellation.get |
| Token | PropertyDeclaration | L217–217 | System.Threading.CancellationToken Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.Token |
| .ctor | ConstructorDeclaration | L219–224 | Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.ControllerOperation(Drilling.UI.Menu.Menus.CManualInspectionController, System.Threading.CancellationToken) |
| Dispose | MethodDeclaration | L226–230 | void Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.Dispose() |
| ReleaseLifetime | MethodDeclaration | L233–236 | void Drilling.UI.Menu.Menus.CManualInspectionController.ReleaseLifetime() |
| Retire | MethodDeclaration | L238–249 | void Drilling.UI.Menu.Menus.CManualInspectionController.Retire() |
| NotifyFilesChanged | MethodDeclaration | L256–259 | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() |
| NotifyExternalReviewChangedAsync | MethodDeclaration | L262–263 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) |
| SameSavedFrame | MethodDeclaration | L265–266 | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) |
| AcceptFinalOffsets | MethodDeclaration | L268–286 | void Drilling.UI.Menu.Menus.CManualInspectionController.AcceptFinalOffsets(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?) |
| RefreshFinalOffsets | MethodDeclaration | L288–336 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) |
| CurrentFrame | LocalFunctionStatement | L303–304 | bool CurrentFrame() |
| HasCurrentSaveConfirmation | PropertyDeclaration | L338–340 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasCurrentSaveConfirmation |
| BeginSaveConfirmation | MethodDeclaration | L341–345 | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() |
| VerifyLastSavedOffsets | MethodDeclaration | L346–366 | void Drilling.UI.Menu.Menus.CManualInspectionController.VerifyLastSavedOffsets() |
| SaveConfirmationSuffix | PropertyDeclaration | L367–367 | string Drilling.UI.Menu.Menus.CManualInspectionController.SaveConfirmationSuffix |
| ScheduleFinalOffsetFollowup | MethodDeclaration | L369–383 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() |
| SynchronizeExternalAsync | MethodDeclaration | L389–451 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) |
| ScheduleQueuedSynchronization | MethodDeclaration | L453–464 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleQueuedSynchronization() |
| ExecuteAsync | MethodDeclaration | L466–707 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| LoadSource | MethodDeclaration | L709–808 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) |
| CaptureBookmark | MethodDeclaration | L814–815 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark Drilling.UI.Menu.Menus.CManualInspectionController.CaptureBookmark() |
| OpenResultWorkspace | MethodDeclaration | L817–885 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.OpenResultWorkspace(string, System.Threading.CancellationToken, bool) |
| ReturnToPreviousWorkspace | MethodDeclaration | L887–982 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) |
| SameFrame | MethodDeclaration | L984–985 | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) |
| ReconcileDisplayedImports | MethodDeclaration | L987–1000 | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) |
| ExpandSession | MethodDeclaration | L1003–1020 | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) |
| Extend | LocalFunctionStatement | L1008–1014 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| Current | MethodDeclaration | L1022–1033 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) |
| ReconnectEditableSource | MethodDeclaration | L1035–1110 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) |
| Run | MethodDeclaration | L1112–1212 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Run(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| Received | LocalFunctionStatement | L1143–1158 | void Received(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| Progress | LocalFunctionStatement | L1159–1160 | void Progress(string) |
| ActiveTargets | LocalFunctionStatement | L1161–1170 | void ActiveTargets(System.Collections.Generic.IReadOnlyList<string>) |
| InitializeOffsets | MethodDeclaration | L1214–1227 | void Drilling.UI.Menu.Menus.CManualInspectionController.InitializeOffsets(Drilling.UI.Views.CManualInspectionUiRequest) |
| ApplyOffsetInitialization | MethodDeclaration | L1229–1235 | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) |
| RequireCurrentCell | MethodDeclaration | L1237–1241 | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) |
| IdleTransitionPreview | MethodDeclaration | L1243–1249 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() |
| CopyReference | MethodDeclaration | L1251–1276 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.CopyReference(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| StageOffsetValue | MethodDeclaration | L1278–1302 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StageOffsetValue(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| ForceMeasurement | MethodDeclaration | L1304–1317 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ForceMeasurement(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| BulkApply | MethodDeclaration | L1319–1352 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| RecalculateResultOffsets | MethodDeclaration | L1354–1399 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) |
| HasNewWorkingResult | MethodDeclaration | L1401–1403 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewWorkingResult(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| HasNewOutsideObservation | MethodDeclaration | L1405–1407 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewOutsideObservation(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| Apply | MethodDeclaration | L1409–1454 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) |
| Restore | MethodDeclaration | L1456–1477 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) |
| RequestStop | MethodDeclaration | L1479–1494 | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() |
| StopAsync | MethodDeclaration | L1495–1502 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() |
| UpdateLevels | MethodDeclaration | L1504–1514 | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) |
| ShowPoint | MethodDeclaration | L1516–1532 | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowPoint(string?) |
| ImportSession | MethodDeclaration | L1534–1557 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ImportSession(System.Threading.CancellationToken) |
| ExportSession | MethodDeclaration | L1559–1566 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportSession(System.Threading.CancellationToken) |
| ExportCsv | MethodDeclaration | L1568–1588 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCsv(System.Threading.CancellationToken) |
| Q | LocalFunctionStatement | L1572–1572 | string Q(object?) |
| ExportOffsetBundle | MethodDeclaration | L1590–1612 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportOffsetBundle(string?, System.Threading.CancellationToken) |
| ExportFinalOffsets | MethodDeclaration | L1614–1646 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportFinalOffsets(string?, System.Threading.CancellationToken) |
| ExportCurrentOffsetCsv | MethodDeclaration | L1648–1680 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCurrentOffsetCsv(string?, System.Threading.CancellationToken) |
| CreateCurrentOffsetCsvSaveDialog | MethodDeclaration | L1682–1685 | SaveFileDialog Drilling.UI.Menu.Menus.CManualInspectionController.CreateCurrentOffsetCsvSaveDialog(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) |
| ClearMeasurementReceipt | MethodDeclaration | L1687–1687 | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() |
| Bundle | MethodDeclaration | L1689–1689 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() |
| BundleWithSession | MethodDeclaration | L1690–1692 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.BundleWithSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) |
| ReadSessionFileAsync | MethodDeclaration | L1694–1703 | System.Threading.Tasks.Task<(byte[] Bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Bundle)> Drilling.UI.Menu.Menus.CManualInspectionController.ReadSessionFileAsync(string, System.Threading.CancellationToken) |
| ParseSession | MethodDeclaration | L1705–1718 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Drilling.UI.Menu.Menus.CManualInspectionController.ParseSession(byte[]) |
| SessionDigest | MethodDeclaration | L1720–1728 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionDigest(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) |
| WriteSessionFile | MethodDeclaration | L1730–1744 | void Drilling.UI.Menu.Menus.CManualInspectionController.WriteSessionFile(string, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions) |
| RestoreOptions | MethodDeclaration | L1746–1753 | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) |
| SessionPath | MethodDeclaration | L1754–1754 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() |
| SessionPathFor | MethodDeclaration | L1755–1757 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) |
| ArchiveCheckpoint | MethodDeclaration | L1758–1772 | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveCheckpoint(string) |
| ArchiveOffsetDraft | MethodDeclaration | L1773–1783 | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveOffsetDraft(byte[], string) |
| ArchiveMatches | MethodDeclaration | L1784–1797 | bool Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveMatches(string, System.ReadOnlySpan<byte>) |
| FlushDueCheckpointAsync | MethodDeclaration | L1799–1808 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) |
| SaveLocalSessionAsync | MethodDeclaration | L1809–1809 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() |
| SaveCapturedSessionAsync | MethodDeclaration | L1811–1831 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveCapturedSessionAsync(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) |
| SetProgress | MethodDeclaration | L1832–1837 | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) |
| YieldToPresentation | MethodDeclaration | L1838–1843 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() |
| IsOffsetDraftRecoveryBlocked | MethodDeclaration | L1844–1845 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) |
| JsonOptions | FieldDeclaration | L1846–1846 | System.Text.Json.JsonSerializerOptions Drilling.UI.Menu.Menus.CManualInspectionController.JsonOptions |
| CheckpointJsonOptions | FieldDeclaration | L1849–1849 | System.Text.Json.JsonSerializerOptions Drilling.UI.Menu.Menus.CManualInspectionController.CheckpointJsonOptions |
| PublishProgress | MethodDeclaration | L1853–1864 | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) |
| Publish | MethodDeclaration | L1866–2043 | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) |
| TraceObserverFailure | MethodDeclaration | L2044–2048 | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) |
| ReadCommonReviewLevels | MethodDeclaration | L2049–2054 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS Drilling.UI.Menu.Menus.CManualInspectionController.ReadCommonReviewLevels() |
| OnUi | MethodDeclaration | L2055–2059 | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) |
| DefaultChooseFile | MethodDeclaration | L2060–2066 | string? Drilling.UI.Menu.Menus.CManualInspectionController.DefaultChooseFile(bool, string?) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_production` · L24–24

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.IManualInspectionBackend Drilling.UI.Menu.Menus.CManualInspectionController._production |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.UI.Menu.Menus.IManualInspectionBackend |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_backend` · L25–25

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.IManualInspectionBackend Drilling.UI.Menu.Menus.CManualInspectionController._backend |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.IManualInspectionBackend |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_reviewLevelSettingsProvider` · L26–26

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS> Drilling.UI.Menu.Menus.CManualInspectionController._reviewLevelSettingsProvider |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_engine` · L27–27

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L27-L27)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark? Drilling.UI.Menu.Menus.CManualInspectionController._previousWorkspace |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_loadFailureRecovered` · L29–29

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._loadFailureRecovered |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetDraftRecoveryBlockedPath` · L30–30

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._offsetDraftRecoveryBlockedPath |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_command` · L31–31

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L31-L31)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string> Drilling.UI.Menu.Menus.CManualInspectionController._report |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Action<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_presentationTime` · L33–33

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeProvider Drilling.UI.Menu.Menus.CManualInspectionController._presentationTime |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.TimeProvider |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastProgressTimestamp` · L34–34

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._lastProgressTimestamp |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasProgressTimestamp` · L35–35

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._hasProgressTimestamp |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pendingPointPublication` · L35–35

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._pendingPointPublication |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_source` · L36–36

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._source |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cancellation` · L37–37

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CManualInspectionController._cancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_idle` · L38–38

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource? Drilling.UI.Menu.Menus.CManualInspectionController._idle |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_busy` · L39–39

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._busy |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_allowManual` · L39–39

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._allowManual |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_waitForControlStop` · L39–39

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._waitForControlStop |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sessionWriteGate` · L40–40

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L40-L40)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._sessionWriteInProgress |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_checkpointDue` · L42–42

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._checkpointDue |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_progressStage` · L43–43

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L43-L43)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L43-L43)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._isProgressIndeterminate |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_version` · L45–45

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._version |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementSequence` · L47–47

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._measurementSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastMeasuredPointKey` · L48–48

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._lastMeasuredPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastMeasurementText` · L49–49

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L49-L49)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._isMeasurementInProgress |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeMeasurementPointKey` · L51–51

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._activeMeasurementPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeMeasurementPointKeys` · L52–52

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L52-L52)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L53-L53)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L53-L53)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L53-L53)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L54-L54)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L54-L54)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._currentPositionPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelMetric` · L56–56

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L56-L56)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L57-L57)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L58-L58)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.UI.Menu.Menus.CManualInspectionController._lastCheckpoint |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_simulationScenario` · L60–60

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L60-L60)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L61-L61)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._syncPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncQueued` · L62–62

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._syncQueued |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_explicitResultView` · L62–62

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._explicitResultView |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fileChangeVersion` · L65–65

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._fileChangeVersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_loadedFileChangeVersion` · L65–65

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._loadedFileChangeVersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_synchronizationText` · L66–66

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L66-L66)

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

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor? Drilling.UI.Menu.Menus.CManualInspectionController._updateMonitor |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_retired` · L68–68

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._retired |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lifetime` · L69–69

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource Drilling.UI.Menu.Menus.CManualInspectionController._lifetime |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.CancellationTokenSource |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 69 | new | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: _lifetime = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lifetimeReferences` · L70–70

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionController._lifetimeReferences |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: _lifetimeReferences = 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsets` · L71–71

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsets |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalUiPoints` · L72–72

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L72-L72)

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
| 72 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: _finalUiPoints=new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalInitializedPointKeys` · L73–73

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L73-L73)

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
| 73 | variable-initializer | 변수의 초기값을 지정합니다: _finalInitializedPointKeys=FrozenSet<string>.Empty |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetReadGate` · L74–74

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L74-L74)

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
| 74 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,1) |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: _finalOffsetReadGate=new(1,1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetReadQueued` · L75–75

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadQueued |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetFollowupScheduled` · L75–75

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetFollowupScheduled |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetStatus` · L76–76

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L76-L76)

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
| 76 | variable-initializer | 변수의 초기값을 지정합니다: _finalOffsetStatus="최종 저장 보정 확인 전" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSavedContext` · L77–77

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._lastSavedContext |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSaveVerificationCode` · L78–78

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L78-L78)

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
| 78 | variable-initializer | 변수의 초기값을 지정합니다: _lastSaveVerificationCode="NONE" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSaveVerificationText` · L78–78

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L78-L78)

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
| 78 | variable-initializer | 변수의 초기값을 지정합니다: _lastSaveVerificationText="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_displayedImports` · L79–79

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L79-L79)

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
| 79 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: _displayedImports = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pointProjectionCache` · L80–80

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L80-L80)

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
| 80 | new | resolved | System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: _pointProjectionCache=new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionSource` · L81–81

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._projectionSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionContext` · L82–82

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._projectionContext |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionBases` · L83–83

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBases |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionRows` · L84–84

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionRows |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionImports` · L85–85

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionImports |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionOffsetEdit` · L86–86

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._projectionOffsetEdit |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionMetric` · L87–87

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._projectionMetric |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionBounds` · L88–88

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double[]? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBounds |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double[]? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_candidateUiSource` · L89–89

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_candidateUiRows` · L90–90

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L90-L90)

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
| 90 | variable-initializer | 변수의 초기값을 지정합니다: _candidateUiRows=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Snapshot` · L91–91

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L91-L91)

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
| 91 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:186 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Snapshot` · L91–91

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Snapshot` · L91–91

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L91-L91)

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

### EventFieldDeclaration `Changed` · L92–92

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Menu.Menus.CManualInspectionController.Changed |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsBusy` · L93–93

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsBusy |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BlocksNavigation` · L95–95

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L95-L95)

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

### FieldDeclaration `_refreshDepth` · L96–96

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionController._refreshDepth |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_refreshCompletion` · L97–97

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource<bool>? Drilling.UI.Menu.Menus.CManualInspectionController._refreshCompletion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource<bool>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsRefreshingData` · L98–98

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsRefreshingData |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `IsRefreshingDataChanged` · L99–99

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Menu.Menus.CManualInspectionController.IsRefreshingDataChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `PendingDataRefresh` · L100–100

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L100-L100)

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
| 100 | conditional-expression | 조건에 따라 결과식을 선택합니다: BlocksNavigation &#124;&#124; _engine.IsBusy ? null : _refreshCompletion?.Task |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginDataRefresh` · L104–112

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:104–112](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L104-L112)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L154-L154) | BeginDataRefresh | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:405–405](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L405-L405) | BeginDataRefresh | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:497–497](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L497-L497) | BeginDataRefresh | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 108 | new | resolved | System.Threading.Tasks.TaskCompletionSource<bool>.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 109 | NotifyRefreshChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyRefreshChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:127 |
| 111 | new RefreshScope | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.RefreshScope.RefreshScope(Drilling.UI.Menu.Menus.CManualInspectionController, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 106 | if | 조건에 따라 분기합니다: if (++_refreshDepth == 1) |
| 108 | assignment | 값을 대상에 대입합니다: _refreshCompletion = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifyRefreshChanged() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RefreshScope(this, token) |
| 111 | return | 호출자에게 값 또는 제어를 반환합니다: return new RefreshScope(this, token); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BeginDataRefresh"]
 N0["L106 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Dispose` · L116–124

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:116–124](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L116-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.RefreshScope.Dispose() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:6243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 121 | completed.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource<bool>.TrySetResult(bool) |
| 123 | owner.NotifyRefreshChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyRefreshChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:127 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 118 | if | 조건에 따라 분기합니다: if (--owner._refreshDepth != 0) |
| 118 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 119 | local-declaration | 지역 변수를 선언합니다: var completed = owner._refreshCompletion!; |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: completed = owner._refreshCompletion! |
| 120 | assignment | 값을 대상에 대입합니다: owner._refreshCompletion = null |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completed.TrySetResult(!token.IsCancellationRequested && !owner._retired && owner._source is { ReadOnly: false } && !owner.IsBusy) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.NotifyRefreshChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Dispose"]
 N0["L118 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifyRefreshChanged` · L127–131

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:127–131](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L127-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyRefreshChanged() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L109-L109) | NotifyRefreshChanged | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L123-L123) | owner.NotifyRefreshChanged | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 129 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 130 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2044 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 129 | try | 예외 처리 범위입니다: try |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("data refresh observer", error) |
| 130 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NotifyRefreshChanged"]
 N0["L129 try"]
 M -->|포함| N0
 N1["L130 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ChooseFile` · L132–132

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L132-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<bool, string?, string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ChooseFile` · L132–132

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L132-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Func<bool, string?, string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ChooseFile` · L132–132

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L132-L132)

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

### PropertyDeclaration `ShowDetails` · L133–134

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:133–134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L133-L134)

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
| 134 | Popup.CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Popup.CRecipeConfirmDialog.ShowWarning(title, text) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowDetails` · L133–133

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L133-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Action<string, string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowDetails` · L133–133

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L133-L133)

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

### ConstructorDeclaration `.ctor` · L136–145

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:136–145](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L136-L145)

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
| [Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:15–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L15-L18) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L30-L30) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L43-L43) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L57-L57) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L67-L67) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L77-L77) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L30-L30) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L64-L64) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L26-L26) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L82-L82) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L96-L96) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L108-L108) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L123-L123) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L143-L143) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L166-L166) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L179-L179) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L199-L199) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L212-L212) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L221-L221) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L29-L29) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L44-L44) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L60-L60) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L12-L12) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L18-L18) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L25-L25) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L31-L31) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L37-L37) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L43-L43) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L56-L56) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L47-L47) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L55-L55) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L71-L71) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs#L113-L113) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L183-L183) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L42-L42) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L52-L52) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L66-L66) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L76-L76) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L88-L88) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L88-L88) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L93-L93) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L102-L102) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L127-L127) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/PresentationCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L23-L23) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L56-L56) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L57-L57) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L58-L58) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L197-L197) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L210-L210) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L224-L224) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L236-L236) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L249-L249) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:352–352](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L352-L352) | new | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L13-L13) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L23-L23) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L35-L35) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L47-L47) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L59-L59) | new CManualInspectionController | False |
| [tests/ManualInspection/PerformanceHarness/Program.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L59-L59) | new CManualInspectionController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 144 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 140 | assignment | 값을 대상에 대입합니다: _production = _backend = backend |
| 140 | assignment | 값을 대상에 대입합니다: _backend = backend |
| 141 | assignment | 값을 대상에 대입합니다: _report = report ?? (_ => { }) |
| 142 | assignment | 값을 대상에 대입합니다: _presentationTime = presentationTime ?? TimeProvider.System |
| 143 | assignment | 값을 대상에 대입합니다: _reviewLevelSettingsProvider = reviewLevelSettingsProvider ?? (() => CReviewResultLevelSettings.Default) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureLoaded` · L147–194

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:147–194](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L147-L194)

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
| [Drilling.UI/CRootView.cs:1692–1692](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1692-L1692) | menu.ManualInspection.EnsureLoaded | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L151-L151) | EnsureLoaded | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:626–626](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L626-L626) | controller.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L30-L30) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L43-L43) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L57-L57) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L67-L67) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L71-L71) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L77-L77) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L30-L30) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L64-L64) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L26-L26) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L82-L82) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L96-L96) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L108-L108) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L123-L123) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L143-L143) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L166-L166) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L179-L179) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L199-L199) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L212-L212) | reopened.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L221-L221) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L29-L29) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L44-L44) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L52-L52) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L60-L60) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L12-L12) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L18-L18) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L21-L21) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L25-L25) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L31-L31) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L37-L37) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L43-L43) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L56-L56) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L15-L15) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L25-L25) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L31-L31) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L47-L47) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L55-L55) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L71-L71) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L195-L195) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L202-L202) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L66-L66) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L78-L78) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L81-L81) | d.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L86-L86) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L92-L92) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L100-L100) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L107-L107) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L13-L13) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L20-L20) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L28-L28) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L41-L41) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L42-L42) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L58-L58) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L109-L109) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L110-L110) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L111-L111) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L118-L118) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L119-L119) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs#L68-L68) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs#L21-L21) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L25-L25) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L36-L36) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L39-L39) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L50-L50) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L52-L52) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L60-L60) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L66-L66) | c.EnsureLoaded | False |
| [tests/ManualInspection/PerformanceHarness/Program.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L63-L63) | controller.EnsureLoaded | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 150 | dispatcher.CheckAccess | unresolved | None |
| 151 | dispatcher.InvokeAsync(()=>EnsureLoaded(token)).Task.Unwrap | unresolved | None |
| 151 | dispatcher.InvokeAsync | unresolved | None |
| 151 | EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 154 | BeginDataRefresh | resolved | System.IDisposable Drilling.UI.Menu.Menus.CManualInspectionController.BeginDataRefresh(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:104 |
| 161 | new ControllerOperation | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.ControllerOperation(Drilling.UI.Menu.Menus.CManualInspectionController, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:219 |
| 162 | _command.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 163 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 165 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 168 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |
| 171 | _finalOffsetStatus.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 174 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 175 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |
| 183 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 184 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 185 | _idle.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 185 | _command.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 189 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |
| 192 | ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:466 |
| 193 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 149 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 149 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 150 | if | 조건에 따라 분기합니다: if (dispatcher is not null&&!dispatcher.CheckAccess()) |
| 151 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(()=>EnsureLoaded(token)).Task.Unwrap() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>EnsureLoaded(token)).Task.Unwrap() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>EnsureLoaded(token)) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureLoaded(token) |
| 151 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 152 | if | 조건에 따라 분기합니다: if (_retired) |
| 152 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 153 | if | 조건에 따라 분기합니다: if (IsBusy &#124;&#124; (_source is not null && _backend != _production)) |
| 153 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginDataRefresh(token) |
| 154 | using-declaration | 정리할 자원을 선언합니다: using var refreshScope = BeginDataRefresh(token); |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: refreshScope = BeginDataRefresh(token) |
| 155 | if | 조건에 따라 분기합니다: if (_retired) |
| 155 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 156 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 158 | local-declaration | 지역 변수를 선언합니다: var refresh = _syncPending &#124;&#124; _source.ReadOnly &#124;&#124; _fileChangeVersion != _loadedFileChangeVersion; |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: refresh = _syncPending &#124;&#124; _source.ReadOnly &#124;&#124; _fileChangeVersion != _loadedFileChangeVersion |
| 159 | if | 조건에 따라 분기합니다: if (!refresh) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ControllerOperation(this, token) |
| 161 | using-declaration | 정리할 자원을 선언합니다: using var operation = new ControllerOperation(this, token); |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: operation = new ControllerOperation(this, token) |
| 162 | await | 비동기 완료를 기다립니다: await _command.WaitAsync(0,operation.Token) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.WaitAsync(0,operation.Token) |
| 162 | if | 조건에 따라 분기합니다: if (!await _command.WaitAsync(0,operation.Token)) |
| 162 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 163 | assignment | 값을 대상에 대입합니다: _busy=true |
| 163 | assignment | 값을 대상에 대입합니다: _idle=new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 164 | assignment | 값을 대상에 대입합니다: _cancellation=operation.Cancellation |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("PREPARING","현재 모델 기준을 확인하는 중") |
| 166 | try | 예외 처리 범위입니다: try |
| 168 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source,_cancellation.Token) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source,_cancellation.Token) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal) |
| 171 | if | 조건에 따라 분기합니다: if ((_finalOffsets is null&&!_finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal)) &#124;&#124; (HasCurrentSaveConfirmation&&_lastSaveVerificationCode is ("READ_FAILED" or "MISMATCH"))) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("VERIFYING_OFFSET","최종 보정값을 다시 확인하는 중") |
| 175 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(_cancellation.Token,true) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(_cancellation.Token,true) |
| 178 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (_retired && !token.IsCancellationRequested) |
| 178 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 179 | assignment | 값을 대상에 대입합니다: refresh=true |
| 179 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 180 | finally | 종료 정리 구간입니다: finally |
| 182 | assignment | 값을 대상에 대입합니다: _busy=false |
| 182 | assignment | 값을 대상에 대입합니다: _cancellation=null |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("IDLE","",publish:false) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 184 | try | 예외 처리 범위입니다: try |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _idle.TrySetResult() |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.Release() |
| 185 | finally | 종료 정리 구간입니다: finally |
| 187 | assignment | 값을 대상에 대입합니다: refresh &#124;= _syncPending &#124;&#124; _fileChangeVersion != _loadedFileChangeVersion |
| 189 | await | 비동기 완료를 기다립니다: await SynchronizeExternalAsync(token) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync(token) |
| 189 | if | 조건에 따라 분기합니다: if (refresh) |
| 190 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 192 | await | 비동기 완료를 기다립니다: await ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe, new() { ExpectedVersion = Snapshot.Version }, token) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe, new() { ExpectedVersion = Snapshot.Version }, token) |
| 193 | assignment | 값을 대상에 대입합니다: ExpectedVersion = Snapshot.Version |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ExpectedVersion = Snapshot.Version } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureLoaded"]
 N0["L150 if"]
 M -->|포함| N0
 N1["L152 if"]
 M -->|포함| N1
 N2["L153 if"]
 M -->|포함| N2
 N3["L155 if"]
 M -->|포함| N3
 N4["L156 if"]
 M -->|포함| N4
 N5["L159 if"]
 N4 -->|포함| N5
 N6["L162 if"]
 N5 -->|포함| N6
 N7["L166 try"]
 N5 -->|포함| N7
 N8["L171 if"]
 N7 -->|포함| N8
 N9["L178 catch"]
 N7 -->|포함| N9
 N10["L179 catch"]
 N7 -->|포함| N10
 N11["L180 finally"]
 N7 -->|포함| N11
 N12["L184 try"]
 N11 -->|포함| N12
 N13["L185 finally"]
 N12 -->|포함| N13
 N14["L189 if"]
 N4 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnableAutomaticUpdates` · L197–207

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:197–207](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L197-L207)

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
| [Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L19-L19) | controller.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L190-L190) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L190-L190) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L201-L201) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L34-L34) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L50-L50) | c.EnableAutomaticUpdates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 200 | new CManualInspectionUpdateMonitor | candidate | OverloadResolutionFailure |
| 204 | dispatcher.BeginInvoke | unresolved | None |
| 204 | new Action | unresolved | None |
| 206 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 199 | if | 조건에 따라 분기합니다: if (_retired &#124;&#124; _updateMonitor is not null &#124;&#124; _production.WatchRoots.Count == 0) |
| 199 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 200 | assignment | 값을 대상에 대입합니다: _updateMonitor = new CManualInspectionUpdateMonitor(_production.WatchRoots, () => { var dispatcher = Application.Current?.Dispatcher; if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) return; dispatcher.BeginInvoke(Dispatch |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUpdateMonitor(_production.WatchRoots, () => { var dispatcher = Application.Current?.Dispatcher; if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) return; dispatcher.BeginInvoke(DispatcherPrior… |
| 200 | try | 예외 처리 범위입니다: try |
| 202 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 202 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 203 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) |
| 203 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvoke(DispatcherPriority.Background,new Action(NotifyFilesChanged)) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(NotifyFilesChanged) |
| 206 | assignment | 값을 대상에 대입합니다: _synchronizationText = "자동 갱신 연결 확인 필요 · 새로고침 사용 가능 · " + e.Message |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 206 | catch | 지정 예외를 처리합니다: catch (Exception e) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnableAutomaticUpdates"]
 N0["L199 if"]
 M -->|포함| N0
 N1["L200 try"]
 M -->|포함| N1
 N2["L203 if"]
 N1 -->|포함| N2
 N3["L206 catch"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisableAutomaticUpdates` · L209–209

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L209-L209)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L248-L248) | DisableAutomaticUpdates | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L147-L147) | ManualInspection.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L197-L197) | c.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L206-L206) | c.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L44-L44) | c.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L60-L60) | c.DisableAutomaticUpdates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 209 | .Dispose | resolved | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Dispose() · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:63 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 209 | assignment | 값을 대상에 대입합니다: _updateMonitor = null |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_owner` · L215–215

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L215-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation._owner |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:11474:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Cancellation` · L216–216

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L216-L216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.Cancellation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.CancellationTokenSource |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:11474:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Cancellation` · L216–216

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L216-L216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.Cancellation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Threading.CancellationTokenSource |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:11474:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Token` · L217–217

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L217-L217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationToken Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.Token |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.CancellationToken |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:11474:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L219–224

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:219–224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L219-L224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.ControllerOperation(Drilling.UI.Menu.Menus.CManualInspectionController, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:11474:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| caller | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L161-L161) | new ControllerOperation | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:379–379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L379-L379) | new ControllerOperation | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:404–404](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L404-L404) | new ControllerOperation | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:477–477](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L477-L477) | new ControllerOperation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 222 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken, System.Threading.CancellationToken) |
| 223 | Interlocked.Increment | resolved | int System.Threading.Interlocked.Increment(ref int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 221 | assignment | 값을 대상에 대입합니다: _owner = owner |
| 222 | assignment | 값을 대상에 대입합니다: Cancellation = CancellationTokenSource.CreateLinkedTokenSource(caller, owner._lifetime.Token) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(caller, owner._lifetime.Token) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref owner._lifetimeReferences) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Dispose` · L226–230

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:226–230](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L226-L230)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.Dispose() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:11474:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 228 | Cancellation.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 229 | _owner.ReleaseLifetime | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ReleaseLifetime() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:233 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Cancellation.Dispose() |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _owner.ReleaseLifetime() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReleaseLifetime` · L233–236

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:233–236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L233-L236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ReleaseLifetime() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L229-L229) | _owner.ReleaseLifetime | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L247-L247) | ReleaseLifetime | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 235 | Interlocked.Decrement | resolved | int System.Threading.Interlocked.Decrement(ref int) |
| 235 | _lifetime.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Decrement(ref _lifetimeReferences) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lifetime.Dispose() |
| 235 | if | 조건에 따라 분기합니다: if (Interlocked.Decrement(ref _lifetimeReferences) == 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReleaseLifetime"]
 N0["L235 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Retire` · L238–249

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:238–249](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L238-L249)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.Retire() |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L31-L31) | ManualInspection.Retire | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 245 | _lifetime.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 246 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2044 |
| 247 | ReleaseLifetime | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ReleaseLifetime() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:233 |
| 248 | DisableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:209 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 240 | if | 조건에 따라 분기합니다: if (_retired) |
| 240 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 241 | assignment | 값을 대상에 대입합니다: _retired = true |
| 242 | assignment | 값을 대상에 대입합니다: _syncQueued = _finalOffsetReadQueued = false |
| 242 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued = false |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lifetime.Cancel() |
| 245 | try | 예외 처리 범위입니다: try |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("recipe change cancellation", error) |
| 246 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseLifetime() |
| 247 | finally | 종료 정리 구간입니다: finally |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisableAutomaticUpdates() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Retire"]
 N0["L240 if"]
 M -->|포함| N0
 N1["L245 try"]
 M -->|포함| N1
 N2["L246 catch"]
 N1 -->|포함| N2
 N3["L247 finally"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifyFilesChanged` · L256–259

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:256–259](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L256-L259)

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
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L65-L65) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L67-L67) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L89-L89) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L98-L98) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L100-L100) | c2.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L107-L107) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L108-L108) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L115-L115) | c.NotifyFilesChanged | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 256 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2055 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { if(!_retired && _backend==_production) _fileChangeVersion++; }) |
| 258 | if | 조건에 따라 분기합니다: if (!_retired && _backend==_production) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NotifyFilesChanged"]
 N0["L258 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifyExternalReviewChangedAsync` · L262–263

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:262–263](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L262-L263)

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
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:560–560](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L560-L560) | ManualInspection.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L14-L14) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L21-L21) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L28-L28) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L37-L37) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L45-L45) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L53-L53) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L56-L56) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L62-L62) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L69-L69) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L76-L76) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L82-L82) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L103-L103) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L109-L109) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L110-L110) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L117-L117) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L125-L125) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L134-L134) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L135-L135) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L143-L143) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L153-L153) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L154-L154) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L161-L161) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L162-L162) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L170-L170) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L170-L170) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L172-L172) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L80-L80) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L83-L83) | c.NotifyExternalReviewChangedAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 263 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync(cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SameSavedFrame` · L265–266

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:265–266](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L265-L266)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L271-L271) | SameSavedFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1983–1983](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1983-L1983) | SameSavedFrame | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AcceptFinalOffsets` · L268–286

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:268–286](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L268-L286)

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
| 271 | SameSavedFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:265 |
| 271 | saved.ValuesByPointKey.Any | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.Any<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 272 | _source.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 272 | saved.ValuesByPointKey.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.ContainsKey(string) |
| 273 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 276 | new ReadOnlyDictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 276 | saved.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 277 | saved.InitializedOffsetKeys.ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 277 | saved.AppliedPointKeys.ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 279 | new ReadOnlyDictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>) |
| 279 | saved.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.UI.Views.CManualInspectionUiOffset>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.UI.Views.CManualInspectionUiOffset>, System.Collections.Generic.IEqualityComparer<string>?) |
| 280 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:30 |
| 281 | _source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 282 | saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))))).ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 282 | saved.ValuesByPointKey.Keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 282 | saved.InitializedOffsetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 282 | pointOffsetKeys.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<string, string>.GetValueOrDefault<string, string>(string) |
| 283 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 283 | key.Split('/').Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 283 | key.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 283 | part.StartsWith | resolved | bool string.StartsWith(char) |
| 283 | part.StartsWith | resolved | bool string.StartsWith(char) |
| 284 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 285 | .ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 270 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 270 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="이 연결은 별도 최종 저장 보정 조회를 제공하지 않습니다." |
| 270 | if | 조건에 따라 분기합니다: if (saved is null) |
| 270 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameSavedFrame(_source.Context,saved) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.Any(pair=>!pair.Value.IsFinite) |
| 271 | if | 조건에 따라 분기합니다: if (_source is null &#124;&#124; !SameSavedFrame(_source.Context,saved) &#124;&#124; saved.ValuesByPointKey.Any(pair=>!pair.Value.IsFinite) &#124;&#124; _source.Points.Any(point=>!saved.ValuesByPointKey.ContainsKey(point.Key))) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Any(point=>!saved.ValuesByPointKey.ContainsKey(point.Key)) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.ContainsKey(point.Key) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("최종 저장 보정의 모델·회차·좌표·전체 위치가 현재 작업과 다릅니다.") |
| 273 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("최종 저장 보정의 모델·회차·좌표·전체 위치가 현재 작업과 다릅니다."); |
| 274 | assignment | 값을 대상에 대입합니다: _finalOffsets=saved with { ValuesByPointKey=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal)), InitializedOffsetKeys=saved.InitializedOffse |
| 276 | assignment | 값을 대상에 대입합니다: ValuesByPointKey=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal)) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal)) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal) |
| 277 | assignment | 값을 대상에 대입합니다: InitializedOffsetKeys=saved.InitializedOffsetKeys.ToFrozenSet(StringComparer.Ordinal) |
| 277 | assignment | 값을 대상에 대입합니다: AppliedPointKeys=saved.AppliedPointKeys.ToFrozenSet(StringComparer.Ordinal) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.InitializedOffsetKeys.ToFrozenSet(StringComparer.Ordinal) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.AppliedPointKeys.ToFrozenSet(StringComparer.Ordinal) |
| 279 | assignment | 값을 대상에 대입합니다: _finalUiPoints=new ReadOnlyDictionary<string,CManualInspectionUiOffset>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key, pair=>new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm),StringComparer.Ordinal)) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string,CManualInspectionUiOffset>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key, pair=>new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm),StringComparer.Ordinal)) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.ToDictionary(pair=>pair.Key, pair=>new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm),StringComparer.Ordinal) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.ToDictionary(point=>point.Key,point=>point.OffsetKey,StringComparer.Ordinal) |
| 281 | local-declaration | 지역 변수를 선언합니다: var pointOffsetKeys=_source.Points.ToDictionary(point=>point.Key,point=>point.OffsetKey,StringComparer.Ordinal); |
| 281 | variable-initializer | 변수의 초기값을 지정합니다: pointOffsetKeys=_source.Points.ToDictionary(point=>point.Key,point=>point.OffsetKey,StringComparer.Ordinal) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pointOffsetKeys.GetValueOrDefault(key) |
| 282 | assignment | 값을 대상에 대입합니다: _finalInitializedPointKeys=saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))))).ToFrozenSe… |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))))) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S')))) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S')) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Split('/') |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: part.StartsWith('C') |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: part.StartsWith('S') |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(saved.FilePath) |
| 284 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus=string.IsNullOrWhiteSpace(saved.FilePath)?"저장된 측정 보정 파일 없음 · 미적용 위치는 값 없음" : $"최종 저장 {saved.SavedAt?.ToLocalTime():MM-dd HH:mm:ss} · {saved.RowCount:N0}행 · Init {saved.InitializedRowCount:N0}행 · 미저장 작업 제외" |
| 284 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(saved.FilePath)?"저장된 측정 보정 파일 없음 · 미적용 위치는 값 없음" : $"최종 저장 {saved.SavedAt?.ToLocalTime():MM-dd HH:mm:ss} · {saved.RowCount:N0}행 · Init {saved.InitializedRowCount:N0}행 · 미저장 작업 제외" |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToLocalTime() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AcceptFinalOffsets"]
 N0["L270 if"]
 M -->|포함| N0
 N1["L271 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshFinalOffsets` · L288–336

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:288–336](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L288-L336)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L175-L175) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L380-L380) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L406-L406) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:712–712](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L712-L712) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:806–806](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L806-L806) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:981–981](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L981-L981) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1108–1108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1108-L1108) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1450–1450](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1450-L1450) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1473–1473](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1473-L1473) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1622–1622](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1622-L1622) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1657–1657](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1657-L1657) | RefreshFinalOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 291 | _finalOffsetReadGate.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 300 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 307 | backend.ReadSavedOffsetSnapshotAsync | candidate | OverloadResolutionFailure |
| 308 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 309 | CurrentFrame | resolved | bool CurrentFrame() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:303 |
| 310 | AcceptFinalOffsets | candidate | OverloadResolutionFailure |
| 315 | CurrentFrame | resolved | bool CurrentFrame() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:303 |
| 320 | CurrentFrame | resolved | bool CurrentFrame() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:303 |
| 328 | VerifyLastSavedOffsets | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.VerifyLastSavedOffsets() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:346 |
| 331 | _finalOffsetReadGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 332 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 333 | ScheduleFinalOffsetFollowup | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:369 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 290 | if | 조건에 따라 분기합니다: if (_retired &#124;&#124; _source is null) |
| 290 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 291 | await | 비동기 완료를 기다립니다: await _finalOffsetReadGate.WaitAsync(waitForFresh?Timeout.Infinite:0,token) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.WaitAsync(waitForFresh?Timeout.Infinite:0,token) |
| 291 | conditional-expression | 조건에 따라 결과식을 선택합니다: waitForFresh?Timeout.Infinite:0 |
| 291 | if | 조건에 따라 분기합니다: if (!await _finalOffsetReadGate.WaitAsync(waitForFresh?Timeout.Infinite:0,token)) |
| 292 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=true |
| 292 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 293 | local-declaration | 지역 변수를 선언합니다: var publishCancelledRead=false; |
| 293 | variable-initializer | 변수의 초기값을 지정합니다: publishCancelledRead=false |
| 294 | try | 예외 처리 범위입니다: try |
| 298 | variable-initializer | 변수의 초기값을 지정합니다: attempt=0 |
| 298 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt=0; attempt<2; attempt++) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 301 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 302 | local-declaration | 지역 변수를 선언합니다: var source=_source; |
| 302 | local-declaration | 지역 변수를 선언합니다: var backend=_backend; |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: source=_source |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: backend=_backend |
| 305 | try | 예외 처리 범위입니다: try |
| 307 | await | 비동기 완료를 기다립니다: await backend.ReadSavedOffsetSnapshotAsync(source,token) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.ReadSavedOffsetSnapshotAsync(source,token) |
| 307 | local-declaration | 지역 변수를 선언합니다: var saved=await backend.ReadSavedOffsetSnapshotAsync(source,token); |
| 307 | variable-initializer | 변수의 초기값을 지정합니다: saved=await backend.ReadSavedOffsetSnapshotAsync(source,token) |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 309 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentFrame() |
| 309 | if | 조건에 따라 분기합니다: if (!CurrentFrame()) |
| 309 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcceptFinalOffsets(saved) |
| 312 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 314 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 315 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 315 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="최종 저장 보정 확인 중지 · 다시 확인하세요." |
| 315 | assignment | 값을 대상에 대입합니다: publishCancelledRead=true |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentFrame() |
| 315 | if | 조건에 따라 분기합니다: if (CurrentFrame()) |
| 316 | throw | 예외를 발생/전달합니다: throw; |
| 318 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 320 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentFrame() |
| 320 | if | 조건에 따라 분기합니다: if (!CurrentFrame()) |
| 320 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 321 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 321 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="최종 저장 보정 확인 실패 · "+error.Message |
| 323 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 323 | if | 조건에 따라 분기합니다: if (!_finalOffsetReadQueued) |
| 326 | finally | 종료 정리 구간입니다: finally |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VerifyLastSavedOffsets() |
| 328 | if | 조건에 따라 분기합니다: if (!_retired) |
| 328 | try | 예외 처리 범위입니다: try |
| 329 | finally | 종료 정리 구간입니다: finally |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.Release() |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 332 | if | 조건에 따라 분기합니다: if (publishCancelledRead) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleFinalOffsetFollowup() |
| 333 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshFinalOffsets"]
 N0["L290 if"]
 M -->|포함| N0
 N1["L291 if"]
 M -->|포함| N1
 N2["L294 try"]
 M -->|포함| N2
 N3["L298 for"]
 N2 -->|포함| N3
 N4["L305 try"]
 N3 -->|포함| N4
 N5["L309 if"]
 N4 -->|포함| N5
 N6["L312 catch"]
 N4 -->|포함| N6
 N7["L315 if"]
 N6 -->|포함| N7
 N8["L318 catch"]
 N4 -->|포함| N8
 N9["L320 if"]
 N8 -->|포함| N9
 N10["L323 if"]
 N3 -->|포함| N10
 N11["L326 finally"]
 N2 -->|포함| N11
 N12["L328 if"]
 N13 -->|포함| N12
 N13["L328 try"]
 N11 -->|포함| N13
 N14["L329 finally"]
 N13 -->|포함| N14
 N15["L332 if"]
 N14 -->|포함| N15
 N16["L333 else"]
 N15 -->|포함| N16
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CurrentFrame` · L303–304

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:303–304](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L303-L304)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool CurrentFrame() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:309–309](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L309-L309) | CurrentFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:315–315](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L315-L315) | CurrentFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:320–320](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L320-L320) | CurrentFrame | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasCurrentSaveConfirmation` · L338–340

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:338–340](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L338-L340)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasCurrentSaveConfirmation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginSaveConfirmation` · L341–345

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:341–345](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L341-L345)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1449–1449](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1449-L1449) | BeginSaveConfirmation | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1472–1472](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1472-L1472) | BeginSaveConfirmation | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 343 | assignment | 값을 대상에 대입합니다: _lastSavedContext=_engine.Context |
| 344 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode="PENDING" |
| 344 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText="CSV 저장됨 · 재확인 중" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `VerifyLastSavedOffsets` · L346–366

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:346–366](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L346-L366)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.VerifyLastSavedOffsets() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L328-L328) | VerifyLastSavedOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 351 | _finalOffsetStatus.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 358 | _engine.Points.Select(p=>p.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 358 | _engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 359 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 361 | values.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.All<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 361 | final.ValuesByPointKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 362 | Math.Abs | resolved | double System.Math.Abs(double) |
| 362 | Math.Abs | resolved | double System.Math.Abs(double) |
| 363 | initialized.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 363 | final.InitializedOffsetKeys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 348 | if | 조건에 따라 분기합니다: if (!HasCurrentSaveConfirmation) |
| 348 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 349 | if | 조건에 따라 분기합니다: if (_finalOffsets is not { } final) |
| 351 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode=_finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal)?"UNSUPPORTED":"READ_FAILED" |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal) |
| 351 | conditional-expression | 조건에 따라 결과식을 선택합니다: _finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal)?"UNSUPPORTED":"READ_FAILED" |
| 352 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText=_lastSaveVerificationCode=="UNSUPPORTED"?"CSV 저장됨 · 조회 미지원":"CSV 저장됨 · 재확인 실패" |
| 352 | conditional-expression | 조건에 따라 결과식을 선택합니다: _lastSaveVerificationCode=="UNSUPPORTED"?"CSV 저장됨 · 조회 미지원":"CSV 저장됨 · 재확인 실패" |
| 353 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 355 | if | 조건에 따라 분기합니다: if (final.RevisionId!=_lastSavedContext!.RevisionId) |
| 356 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode="SUPERSEDED" |
| 356 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText="CSV 저장됨 · 최신값 변경" |
| 356 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 357 | local-declaration | 지역 변수를 선언합니다: var values=_engine.ActiveOffsets; |
| 357 | variable-initializer | 변수의 초기값을 지정합니다: values=_engine.ActiveOffsets |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.OffsetKey) |
| 358 | local-declaration | 지역 변수를 선언합니다: var offsets=_engine.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 358 | variable-initializer | 변수의 초기값을 지정합니다: offsets=_engine.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 359 | local-declaration | 지역 변수를 선언합니다: var initialized=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal); |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: initialized=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 360 | local-declaration | 지역 변수를 선언합니다: var same=_engine.Context?.RevisionId==_lastSavedContext.RevisionId && values.All(p=>final.ValuesByPointKey.TryGetValue(p.Key,out var actual) && Math.Abs(p.Value.XUm-actual.XUm)<=1e-7 && Math.Abs(p.Value.YUm-actual.YUm)<=1e-7) && i |
| 360 | variable-initializer | 변수의 초기값을 지정합니다: same=_engine.Context?.RevisionId==_lastSavedContext.RevisionId && values.All(p=>final.ValuesByPointKey.TryGetValue(p.Key,out var actual) && Math.Abs(p.Value.XUm-actual.XUm)<=1e-7 && Math.Abs(p.Value.YUm-actual.YUm)<=1e-7) && initi |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.ValuesByPointKey.TryGetValue(p.Key,out var actual) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.All(p=>final.ValuesByPointKey.TryGetValue(p.Key,out var actual) && Math.Abs(p.Value.XUm-actual.XUm)<=1e-7 && Math.Abs(p.Value.YUm-actual.YUm)<=1e-7) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.Value.XUm-actual.XUm) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.Value.YUm-actual.YUm) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.SetEquals(final.InitializedOffsetKeys.Where(offsets.Contains)) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.InitializedOffsetKeys.Where(offsets.Contains) |
| 364 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode=same?"VERIFIED":"MISMATCH" |
| 364 | conditional-expression | 조건에 따라 결과식을 선택합니다: same?"VERIFIED":"MISMATCH" |
| 365 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText=same?"저장·CSV 확인 완료":"CSV 저장됨 · 내용 불일치" |
| 365 | conditional-expression | 조건에 따라 결과식을 선택합니다: same?"저장·CSV 확인 완료":"CSV 저장됨 · 내용 불일치" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["VerifyLastSavedOffsets"]
 N0["L348 if"]
 M -->|포함| N0
 N1["L349 if"]
 M -->|포함| N1
 N2["L355 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SaveConfirmationSuffix` · L367–367

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L367-L367)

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
| 367 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation ? " · "+_lastSaveVerificationText : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScheduleFinalOffsetFollowup` · L369–383

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:369–383](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L369-L383)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L333-L333) | ScheduleFinalOffsetFollowup | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1645–1645](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1645-L1645) | ScheduleFinalOffsetFollowup | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1679–1679](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1679-L1679) | ScheduleFinalOffsetFollowup | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 375 | dispatcher.BeginInvoke | unresolved | None |
| 375 | new Action | unresolved | None |
| 379 | new ControllerOperation | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.ControllerOperation(Drilling.UI.Menu.Menus.CManualInspectionController, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:219 |
| 380 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |
| 380 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 371 | if | 조건에 따라 분기합니다: if (_retired &#124;&#124; !_finalOffsetReadQueued &#124;&#124; _finalOffsetFollowupScheduled) |
| 371 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 372 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 372 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 373 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 373 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) |
| 373 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 374 | assignment | 값을 대상에 대입합니다: _finalOffsetFollowupScheduled=true |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvoke(DispatcherPriority.Background,new Action(async()=> { _finalOffsetFollowupScheduled=false; if(_retired &#124;&#124; !_finalOffsetReadQueued) return; using var operation = new ControllerOperation(this); try { … |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(async()=> { _finalOffsetFollowupScheduled=false; if(_retired &#124;&#124; !_finalOffsetReadQueued) return; using var operation = new ControllerOperation(this); try { await RefreshFinalOffsets(operation.Token);Publish(re… |
| 377 | assignment | 값을 대상에 대입합니다: _finalOffsetFollowupScheduled=false |
| 378 | if | 조건에 따라 분기합니다: if (_retired &#124;&#124; !_finalOffsetReadQueued) |
| 378 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ControllerOperation(this) |
| 379 | using-declaration | 정리할 자원을 선언합니다: using var operation = new ControllerOperation(this); |
| 379 | variable-initializer | 변수의 초기값을 지정합니다: operation = new ControllerOperation(this) |
| 380 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(operation.Token) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(operation.Token) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 380 | try | 예외 처리 범위입니다: try |
| 381 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 381 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScheduleFinalOffsetFollowup"]
 N0["L371 if"]
 M -->|포함| N0
 N1["L373 if"]
 M -->|포함| N1
 N2["L378 if"]
 M -->|포함| N2
 N3["L380 try"]
 M -->|포함| N3
 N4["L381 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SynchronizeExternalAsync` · L389–451

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:389–451](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L389-L451)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L189-L189) | SynchronizeExternalAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L263-L263) | SynchronizeExternalAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L393-L393) | SynchronizeExternalAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L461-L461) | SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L15-L15) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L68-L68) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L97-L97) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L122-L122) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L126-L126) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L168-L168) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L180-L180) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L47-L47) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L63-L63) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L65-L65) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L77-L77) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L86-L86) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L90-L90) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L98-L98) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L108-L108) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L123-L123) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L134-L134) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L145-L145) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L156-L156) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L165-L165) | c.SynchronizeExternalAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 392 | dispatcher.CheckAccess | unresolved | None |
| 393 | dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)).Task.Unwrap | unresolved | None |
| 393 | dispatcher.InvokeAsync | unresolved | None |
| 393 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |
| 400 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 404 | new ControllerOperation | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.ControllerOperation(Drilling.UI.Menu.Menus.CManualInspectionController, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:219 |
| 405 | BeginDataRefresh | resolved | System.IDisposable Drilling.UI.Menu.Menus.CManualInspectionController.BeginDataRefresh(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:104 |
| 406 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |
| 410 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 418 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 420 | _command.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 420 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 421 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 423 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 427 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:709 |
| 429 | DateTimeOffset.Now.ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 445 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |
| 446 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 447 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 448 | .TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 448 | _command.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 449 | ScheduleQueuedSynchronization | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleQueuedSynchronization() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:453 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 391 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 391 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 392 | if | 조건에 따라 분기합니다: if (dispatcher is not null && !dispatcher.CheckAccess()) |
| 393 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)).Task.Unwrap() |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)).Task.Unwrap() |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)) |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync(cancellationToken) |
| 393 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 394 | if | 조건에 따라 분기합니다: if (_retired &#124;&#124; _source is null &#124;&#124; _backend != _production) |
| 394 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 396 | if | 조건에 따라 분기합니다: if (IsBusy &#124;&#124; _command.CurrentCount==0) |
| 398 | assignment | 값을 대상에 대입합니다: _syncPending=_syncQueued=true |
| 398 | assignment | 값을 대상에 대입합니다: _syncQueued=true |
| 399 | assignment | 값을 대상에 대입합니다: _synchronizationText="새 결과 확인 대기 · 화면 재진입 또는 새로고침에서 확인합니다." |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 400 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ControllerOperation(this, cancellationToken) |
| 404 | using-declaration | 정리할 자원을 선언합니다: using var operation = new ControllerOperation(this, cancellationToken); |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: operation = new ControllerOperation(this, cancellationToken) |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginDataRefresh(operation.Token) |
| 405 | using-declaration | 정리할 자원을 선언합니다: using var refreshScope = BeginDataRefresh(operation.Token); |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: refreshScope = BeginDataRefresh(operation.Token) |
| 406 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(operation.Token) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(operation.Token) |
| 406 | try | 예외 처리 범위입니다: try |
| 407 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (_retired && !cancellationToken.IsCancellationRequested) |
| 407 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 408 | if | 조건에 따라 분기합니다: if (_retired) |
| 408 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 409 | if | 조건에 따라 분기합니다: if (_explicitResultView) |
| 410 | assignment | 값을 대상에 대입합니다: _synchronizationText = "선택한 파일 작업 유지 · 자동으로 다른 자료로 전환하지 않습니다. 원래 작업은 파일 메뉴에서 돌아가세요." |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 410 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 411 | assignment | 값을 대상에 대입합니다: _syncQueued = true |
| 412 | if | 조건에 따라 분기합니다: if (IsBusy &#124;&#124; _engine.HasIncompleteMeasurements &#124;&#124; _engine.Candidate is { State: not EN_MANUAL_CANDIDATE_STATE.Applied }) |
| 414 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 415 | assignment | 값을 대상에 대입합니다: _synchronizationText = IsBusy ? "새 결과 확인 대기 · 현재 동작 정리 후 갱신합니다." : _engine.HasIncompleteMeasurements ? "새 결과 확인 대기 · 미완료 측정은 보존했습니다. 잔여 측정을 먼저 완료하세요." : "새 결과 확인 대기 · 미적용 후보를 보존했습니다. 결과 새로고침에서 확인 후 갱신하세요." |
| 415 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsBusy ? "새 결과 확인 대기 · 현재 동작 정리 후 갱신합니다." : _engine.HasIncompleteMeasurements ? "새 결과 확인 대기 · 미완료 측정은 보존했습니다. 잔여 측정을 먼저 완료하세요." : "새 결과 확인 대기 · 미적용 후보를 보존했습니다. 결과 새로고침에서 확인 후 갱신하세요." |
| 416 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.HasIncompleteMeasurements ? "새 결과 확인 대기 · 미완료 측정은 보존했습니다. 잔여 측정을 먼저 완료하세요." : "새 결과 확인 대기 · 미적용 후보를 보존했습니다. 결과 새로고침에서 확인 후 갱신하세요." |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 418 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 420 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 420 | await | 비동기 완료를 기다립니다: await _command.WaitAsync(0, operation.Token) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.WaitAsync(0, operation.Token) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 420 | if | 조건에 따라 분기합니다: if (!await _command.WaitAsync(0, operation.Token)) |
| 420 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 421 | assignment | 값을 대상에 대입합니다: _busy = true |
| 421 | assignment | 값을 대상에 대입합니다: _syncQueued = false |
| 421 | assignment | 값을 대상에 대입합니다: _idle = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 422 | assignment | 값을 대상에 대입합니다: _cancellation = operation.Cancellation |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("REFRESHING","최근 결과를 확인하는 중") |
| 424 | assignment | 값을 대상에 대입합니다: _stopRequestError = "" |
| 425 | try | 예외 처리 범위입니다: try |
| 427 | await | 비동기 완료를 기다립니다: await LoadSource(null, _cancellation.Token, automatic: true) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(null, _cancellation.Token, automatic: true) |
| 428 | assignment | 값을 대상에 대입합니다: _syncPending = false |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Now.ToString("HH:mm:ss") |
| 429 | assignment | 값을 대상에 대입합니다: _synchronizationText = "최근 측정·활성 보정 동기화 " + DateTimeOffset.Now.ToString("HH:mm:ss") + " · 측정 없는 위치도 실제 적용값으로 Level 표시" |
| 432 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 434 | assignment | 값을 대상에 대입합니다: _source = _source with { ReadOnly = true } |
| 434 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 434 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 435 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 435 | assignment | 값을 대상에 대입합니다: _synchronizationText = "동기화 중지 · 다음 동작 때 현재 모델 기준을 다시 연결합니다." |
| 436 | if | 조건에 따라 분기합니다: if (!_retired &#124;&#124; cancellationToken.IsCancellationRequested) |
| 436 | throw | 예외를 발생/전달합니다: throw; |
| 438 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 440 | assignment | 값을 대상에 대입합니다: _source = _source with { ReadOnly = true } |
| 440 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 440 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 441 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 441 | assignment | 값을 대상에 대입합니다: _synchronizationText = "동기화 확인 필요 · " + e.Message |
| 443 | finally | 종료 정리 구간입니다: finally |
| 445 | assignment | 값을 대상에 대입합니다: _persistence = "자동 보관 실패 · " + e.Message |
| 445 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 445 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 445 | try | 예외 처리 범위입니다: try |
| 446 | assignment | 값을 대상에 대입합니다: _busy = false |
| 446 | assignment | 값을 대상에 대입합니다: _cancellation = null |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("IDLE","",publish:false) |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 447 | try | 예외 처리 범위입니다: try |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .TrySetResult() |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.Release() |
| 448 | finally | 종료 정리 구간입니다: finally |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleQueuedSynchronization() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SynchronizeExternalAsync"]
 N0["L392 if"]
 M -->|포함| N0
 N1["L394 if"]
 M -->|포함| N1
 N2["L396 if"]
 M -->|포함| N2
 N3["L406 try"]
 M -->|포함| N3
 N4["L407 catch"]
 N3 -->|포함| N4
 N5["L408 if"]
 M -->|포함| N5
 N6["L409 if"]
 M -->|포함| N6
 N7["L412 if"]
 M -->|포함| N7
 N8["L420 if"]
 M -->|포함| N8
 N9["L425 try"]
 M -->|포함| N9
 N10["L432 catch"]
 N9 -->|포함| N10
 N11["L434 if"]
 N10 -->|포함| N11
 N12["L436 if"]
 N10 -->|포함| N12
 N13["L438 catch"]
 N9 -->|포함| N13
 N14["L440 if"]
 N13 -->|포함| N14
 N15["L443 finally"]
 N9 -->|포함| N15
 N16["L445 catch"]
 N15 -->|포함| N16
 N17["L445 try"]
 N15 -->|포함| N17
 N18["L447 try"]
 N15 -->|포함| N18
 N19["L448 finally"]
 N18 -->|포함| N19
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScheduleQueuedSynchronization` · L453–464

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:453–464](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L453-L464)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleQueuedSynchronization() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:449–449](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L449-L449) | ScheduleQueuedSynchronization | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 459 | dispatcher.BeginInvoke | unresolved | None |
| 459 | new Action | unresolved | None |
| 461 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 455 | if | 조건에 따라 분기합니다: if (_retired &#124;&#124; !_syncQueued &#124;&#124; _engine.HasIncompleteMeasurements &#124;&#124; _engine.Candidate is { State: not EN_MANUAL_CANDIDATE_STATE.Applied }) |
| 456 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 457 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 457 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 458 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) |
| 458 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvoke(DispatcherPriority.Background, new Action(async () => { try { await SynchronizeExternalAsync(); } catch (OperationCanceledException) { } })) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(async () => { try { await SynchronizeExternalAsync(); } catch (OperationCanceledException) { } }) |
| 461 | await | 비동기 완료를 기다립니다: await SynchronizeExternalAsync() |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync() |
| 461 | try | 예외 처리 범위입니다: try |
| 462 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScheduleQueuedSynchronization"]
 N0["L455 if"]
 M -->|포함| N0
 N1["L458 if"]
 M -->|포함| N1
 N2["L461 try"]
 M -->|포함| N2
 N3["L462 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAsync` · L466–707

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:466–707](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L466-L707)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:192–193](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L192-L193) | ExecuteAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:471–471](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L471-L471) | ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L16-L16) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L17-L17) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L34-L34) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L23-L23) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L20-L20) | controller.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs#L82-L82) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L16-L16) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L158-L158) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L28-L28) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L289-L289) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:350–350](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L350-L350) | c.ExecuteAsync | False |
| [tests/ManualInspection/PerformanceHarness/Program.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L69-L69) | controller.ExecuteAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 470 | dispatcher.CheckAccess | unresolved | None |
| 471 | dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)).Task.Unwrap | unresolved | None |
| 471 | dispatcher.InvokeAsync | unresolved | None |
| 471 | ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:466 |
| 472 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 473 | RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1479 |
| 475 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 476 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 477 | new ControllerOperation | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.ControllerOperation.ControllerOperation(Drilling.UI.Menu.Menus.CManualInspectionController, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:219 |
| 478 | _command.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 478 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 479 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 497 | BeginDataRefresh | resolved | System.IDisposable Drilling.UI.Menu.Menus.CManualInspectionController.BeginDataRefresh(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:104 |
| 499 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 502 | YieldToPresentation | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1838 |
| 503 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 514 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 517 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 521 | ReturnToPreviousWorkspace | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:887 |
| 522 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:709 |
| 525 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:709 |
| 527 | ReturnToPreviousWorkspace | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:887 |
| 529 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 530 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:709 |
| 532 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 534 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 536 | new CManualInspectionReplayBackend | candidate | OverloadResolutionFailure |
| 537 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:709 |
| 538 | ImportSession | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ImportSession(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1534 |
| 539 | ExportSession | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportSession(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1559 |
| 540 | ExportCsv | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCsv(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1568 |
| 542 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 543 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 546 | InitializeOffsets | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.InitializeOffsets(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1214 |
| 548 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 549 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 549 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 550 | Apply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1409 |
| 561 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 561 | beforeInit.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 561 | beforeInit.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 563 | actual.Values.All | unresolved | None |
| 563 | beforeInit.ActiveValuesByPointKey.TryGetValue | candidate | OverloadResolutionFailure |
| 564 | (actual.StoredInitializedOffsetKeys??new HashSet<string>()).SetEquals | unresolved | None |
| 564 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 567 | _engine.RestoreSession | candidate | OverloadResolutionFailure |
| 572 | _engine.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:675 |
| 573 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:709 |
| 578 | _engine.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:675 |
| 581 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |
| 588 | _engine.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:675 |
| 591 | ExportOffsetBundle | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportOffsetBundle(string?, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1590 |
| 593 | ExportFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportFinalOffsets(string?, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1614 |
| 595 | ExportCurrentOffsetCsv | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCurrentOffsetCsv(string?, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1648 |
| 597 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 598 | RequireCurrentCell | resolved | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1237 |
| 599 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 602 | _backend.ImportOffsetBundleAsync | candidate | OverloadResolutionFailure |
| 603 | _engine.BuildScopedOffsetReplacementCandidate | candidate | OverloadResolutionFailure |
| 604 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 605 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 607 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 608 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 612 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 612 | _engine.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:493 |
| 614 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 615 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 616 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 619 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 623 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 624 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1319 |
| 628 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 629 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1319 |
| 633 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1319 |
| 634 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1319 |
| 636 | RecalculateResultOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1354 |
| 638 | RecalculateResultOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1354 |
| 640 | Restore | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1456 |
| 641 | Restore | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1456 |
| 643 | CopyReference | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.CopyReference(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1251 |
| 645 | ForceMeasurement | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ForceMeasurement(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1304 |
| 647 | StageOffsetValue | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StageOffsetValue(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1278 |
| 649 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 649 | _engine.UndoReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UndoReferenceCopy() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:857 |
| 651 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 652 | _engine.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:220 |
| 652 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 652 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 653 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 654 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 658 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 660 | UpdateLevels | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1504 |
| 661 | ShowPoint | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowPoint(string?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1516 |
| 661 | request.Keys.FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 664 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 665 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 666 | _backend.ReadCurrentPositionAsync | candidate | OverloadResolutionFailure |
| 667 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 668 | _source!.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 669 | double.IsFinite | candidate | OverloadResolutionFailure |
| 669 | double.IsFinite | candidate | OverloadResolutionFailure |
| 670 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 678 | Run | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Run(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1112 |
| 679 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 695 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |
| 696 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 699 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 700 | _report | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 701 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2044 |
| 703 | .TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 703 | _command.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 469 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 469 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 470 | if | 조건에 따라 분기합니다: if (dispatcher is not null && !dispatcher.CheckAccess()) |
| 471 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)).Task.Unwrap() |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)).Task.Unwrap() |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAsync(action, request, cancellationToken) |
| 471 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe가 변경되었습니다. 검사 화면을 다시 열어 주세요.") |
| 472 | if | 조건에 따라 분기합니다: if (_retired) |
| 472 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe가 변경되었습니다. 검사 화면을 다시 열어 주세요."); |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequestStop() |
| 473 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 473 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 474 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect) |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이동 후 측정 및 보정은 제공하지 않습니다. 이동 후 측정한 뒤 일괄 보정을 사용하세요.") |
| 475 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이동 후 측정 및 보정은 제공하지 않습니다. 이동 후 측정한 뒤 일괄 보정을 사용하세요."); |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("선택/확인 뒤 작업 기준이 바뀌었습니다. 현재 화면에서 다시 요청하세요.") |
| 476 | if | 조건에 따라 분기합니다: if (request.ExpectedVersion != Snapshot.Version) |
| 476 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("선택/확인 뒤 작업 기준이 바뀌었습니다. 현재 화면에서 다시 요청하세요."); |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ControllerOperation(this, cancellationToken) |
| 477 | using-declaration | 정리할 자원을 선언합니다: using var operation = new ControllerOperation(this, cancellationToken); |
| 477 | variable-initializer | 변수의 초기값을 지정합니다: operation = new ControllerOperation(this, cancellationToken) |
| 478 | await | 비동기 완료를 기다립니다: await _command.WaitAsync(0, operation.Token) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.WaitAsync(0, operation.Token) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("다른 작업이 진행 중입니다.") |
| 478 | if | 조건에 따라 분기합니다: if (!await _command.WaitAsync(0, operation.Token)) |
| 478 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("다른 작업이 진행 중입니다."); |
| 479 | assignment | 값을 대상에 대입합니다: _busy = true |
| 479 | assignment | 값을 대상에 대입합니다: _idle = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 480 | assignment | 값을 대상에 대입합니다: _stopRequestError = "" |
| 483 | assignment | 값을 대상에 대입합니다: _waitForControlStop = action is EN_MANUAL_INSPECTION_UI_ACTION.Move or EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure or EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect or EN_MANUAL_INSPECTION_UI_ACTION.Measure or EN_MANUAL_INSPECTI |
| 491 | assignment | 값을 대상에 대입합니다: _waitForControlStop &#124;= action==EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition |
| 492 | assignment | 값을 대상에 대입합니다: _cancellation = operation.Cancellation |
| 493 | local-declaration | 지역 변수를 선언합니다: var token = _cancellation.Token; |
| 493 | variable-initializer | 변수의 초기값을 지정합니다: token = _cancellation.Token |
| 494 | conditional-expression | 조건에 따라 결과식을 선택합니다: action is EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe or EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile or EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace or EN_MANUAL_INSPECT |
| 494 | using-declaration | 정리할 자원을 선언합니다: using var refreshScope = action is EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe or EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile or EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorks |
| 494 | variable-initializer | 변수의 초기값을 지정합니다: refreshScope = action is EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe or EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile or EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace or EN |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginDataRefresh(token) |
| 498 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=false |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("PREPARING","작업 기준을 확인하는 중") |
| 500 | try | 예외 처리 범위입니다: try |
| 502 | await | 비동기 완료를 기다립니다: await YieldToPresentation() |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: YieldToPresentation() |
| 503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 504 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit && action is not (EN_MANUAL_INSPECTION_UI_ACTION.Validate or EN_MANUAL_INSPECTION_UI_ACTION.Apply or EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit or EN_MANUAL_INSPECTION_UI_ACTION.UpdateLi…) |
| 513 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell의 Offset은 아직 저장 전입니다. 현재 Cell 일괄 보정으로 저장하거나 편집 취소 후 이동·측정·파일 전환하세요.") |
| 514 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell의 Offset은 아직 저장 전입니다. 현재 Cell 일괄 보정으로 저장하거나 편집 취소 후 이동·측정·파일 전환하세요."); |
| 516 | if | 조건에 따라 분기합니다: if (action is not (EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint or EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv or EN_MANUAL_INSPECTION_UI_ACTION.ExportSession)) |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 518 | switch | 값에 따라 분기합니다: switch (action) |
| 520 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe: |
| 521 | await | 비동기 완료를 기다립니다: await ReturnToPreviousWorkspace(token) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReturnToPreviousWorkspace(token) |
| 521 | if | 조건에 따라 분기합니다: if (_previousWorkspace is not null) |
| 522 | await | 비동기 완료를 기다립니다: await LoadSource(null, token) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(null, token) |
| 522 | else | 앞 조건이 거짓인 경로입니다: else |
| 523 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 524 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Refresh: |
| 525 | await | 비동기 완료를 기다립니다: await LoadSource(_explicitResultView ? _source?.SourcePath : null, token, preserveFileWork:_explicitResultView) |
| 525 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(_explicitResultView ? _source?.SourcePath : null, token, preserveFileWork:_explicitResultView) |
| 525 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView ? _source?.SourcePath : null |
| 526 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace: |
| 527 | await | 비동기 완료를 기다립니다: await ReturnToPreviousWorkspace(token) |
| 527 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReturnToPreviousWorkspace(token) |
| 528 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile: |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(false, "csv") |
| 529 | local-declaration | 지역 변수를 선언합니다: var result = request.ResultPath ?? ChooseFile(false, "csv"); |
| 529 | variable-initializer | 변수의 초기값을 지정합니다: result = request.ResultPath ?? ChooseFile(false, "csv") |
| 530 | await | 비동기 완료를 기다립니다: await LoadSource(result, token) |
| 530 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(result, token) |
| 530 | if | 조건에 따라 분기합니다: if (result is not null) |
| 531 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation: |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("실제 설비 모드에서는 SIM 예제를 열 수 없습니다.") |
| 532 | if | 조건에 따라 분기합니다: if (!_production.IsSimulation) |
| 532 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("실제 설비 모드에서는 SIM 예제를 열 수 없습니다."); |
| 533 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements && _backend == _production) |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("실제 작업의 잔여 측정을 예제로 덮을 수 없습니다.") |
| 534 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("실제 작업의 잔여 측정을 예제로 덮을 수 없습니다."); |
| 535 | assignment | 값을 대상에 대입합니다: _simulationScenario = request.Scenario |
| 536 | assignment | 값을 대상에 대입합니다: _backend = new CManualInspectionReplayBackend(_simulationScenario, _production.StateDirectory) |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReplayBackend(_simulationScenario, _production.StateDirectory) |
| 537 | await | 비동기 완료를 기다립니다: await LoadSource(null, token, keepBackend: true) |
| 537 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(null, token, keepBackend: true) |
| 538 | await | 비동기 완료를 기다립니다: await ImportSession(token) |
| 538 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ImportSession(token) |
| 538 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ImportSession: |
| 539 | await | 비동기 완료를 기다립니다: await ExportSession(token) |
| 539 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportSession(token) |
| 539 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportSession: |
| 540 | await | 비동기 완료를 기다립니다: await ExportCsv(token) |
| 540 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCsv(token) |
| 540 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv: |
| 541 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets: |
| 542 | await | 비동기 완료를 기다립니다: await Current(token) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 543 | local-declaration | 지역 변수를 선언합니다: var beforeInit=_engine.CaptureSession(); |
| 543 | local-declaration | 지역 변수를 선언합니다: var beforeInitAllowManual=_allowManual; |
| 543 | local-declaration | 지역 변수를 선언합니다: var initPrepared=false; |
| 543 | variable-initializer | 변수의 초기값을 지정합니다: beforeInit=_engine.CaptureSession() |
| 543 | variable-initializer | 변수의 초기값을 지정합니다: beforeInitAllowManual=_allowManual |
| 543 | variable-initializer | 변수의 초기값을 지정합니다: initPrepared=false |
| 544 | try | 예외 처리 범위입니다: try |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeOffsets(request) |
| 547 | assignment | 값을 대상에 대입합니다: initPrepared=true |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 548 | local-declaration | 지역 변수를 선언합니다: var initialCheck=_engine.ValidateCandidate(false); |
| 548 | variable-initializer | 변수의 초기값을 지정합니다: initialCheck=_engine.ValidateCandidate(false) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset Init을 적용하지 않았습니다.\n"+string.Join("\n",initialCheck.Errors)) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",initialCheck.Errors) |
| 549 | if | 조건에 따라 분기합니다: if (!initialCheck.Ok) |
| 549 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset Init을 적용하지 않았습니다.\n"+string.Join("\n",initialCheck.Errors)); |
| 550 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 550 | await | 비동기 완료를 기다립니다: await Apply(token,sourceVerified:true) |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(token,sourceVerified:true) |
| 551 | assignment | 값을 대상에 대입합니다: _status=$"Cell #{request.CurrentCellNo} Offset Init 저장 완료 · 최신 Review Offset 값 없음 · 다른 Cell·보호 Offset 유지"+SaveConfirmationSuffix |
| 553 | catch | 지정 예외를 처리합니다: catch  |
| 557 | if | 조건에 따라 분기합니다: if (initPrepared&&_engine.Context?.RevisionId==beforeInit.Context.RevisionId) |
| 559 | try | 예외 처리 범위입니다: try |
| 561 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,_lifetime.Token,beforeInit.Points.Select(p=>p.Key).ToArray()) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,_lifetime.Token,beforeInit.Points.Select(p=>p.Key).ToArray()) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beforeInit.Points.Select(p=>p.Key).ToArray() |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beforeInit.Points.Select(p=>p.Key) |
| 561 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source!.SourcePath:null |
| 561 | local-declaration | 지역 변수를 선언합니다: var actual=await _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,_lifetime.Token,beforeInit.Points.Select(p=>p.Key).ToArray()); |
| 561 | variable-initializer | 변수의 초기값을 지정합니다: actual=await _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,_lifetime.Token,beforeInit.Points.Select(p=>p.Key).ToArray()) |
| 562 | local-declaration | 지역 변수를 선언합니다: var same=actual.Context==beforeInit.Context&&actual.Values.Count==beforeInit.ActiveValuesByPointKey.Count &&actual.Values.All(pair=>beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value)&&value==pair.Value) &&(actua |
| 562 | variable-initializer | 변수의 초기값을 지정합니다: same=actual.Context==beforeInit.Context&&actual.Values.Count==beforeInit.ActiveValuesByPointKey.Count &&actual.Values.All(pair=>beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value)&&value==pair.Value) &&(actual.St |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Values.All(pair=>beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value)&&value==pair.Value) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value) |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (actual.StoredInitializedOffsetKeys??new HashSet<string>()).SetEquals(_engine.ActiveInitializedOffsetKeys) |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 565 | if | 조건에 따라 분기합니다: if (same) |
| 567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RestoreSession(beforeInit,actual.Context,actual.Points,actual.Values,actual.FieldEvaluator,actual.StoredInitializedOffsetKeys) |
| 568 | assignment | 값을 대상에 대입합니다: _allowManual=beforeInitAllowManual |
| 570 | else | 앞 조건이 거짓인 경로입니다: else |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CancelOffsetReplacement() |
| 573 | await | 비동기 완료를 기다립니다: await LoadSource(_explicitResultView?_source!.SourcePath:null,_lifetime.Token,keepBackend:true) |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(_explicitResultView?_source!.SourcePath:null,_lifetime.Token,keepBackend:true) |
| 573 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source!.SourcePath:null |
| 576 | catch | 지정 예외를 처리합니다: catch (Exception recoveryError) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CancelOffsetReplacement() |
| 578 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 579 | assignment | 값을 대상에 대입합니다: _source=_source with{ReadOnly=true} |
| 579 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 579 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 580 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset Init 저장 상태를 확인할 수 없습니다. 기존값으로 복원하지 않았습니다. 최신 활성 CSV를 다시 확인하세요.",recoveryError) |
| 581 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset Init 저장 상태를 확인할 수 없습니다. 기존값으로 복원하지 않았습니다. 최신 활성 CSV를 다시 확인하세요.",recoveryError); |
| 584 | throw | 예외를 발생/전달합니다: throw; |
| 586 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 587 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit: |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CancelOffsetReplacement() |
| 589 | assignment | 값을 대상에 대입합니다: _status="통합 Offset 편집을 취소했습니다. 실제 활성 보정과 원측정은 그대로입니다." |
| 589 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 590 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle: |
| 591 | await | 비동기 완료를 기다립니다: await ExportOffsetBundle(request.ResultPath,token) |
| 591 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportOffsetBundle(request.ResultPath,token) |
| 592 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportFinalOffsets: |
| 593 | await | 비동기 완료를 기다립니다: await ExportFinalOffsets(request.ResultPath,token) |
| 593 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportFinalOffsets(request.ResultPath,token) |
| 594 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv: |
| 595 | await | 비동기 완료를 기다립니다: await ExportCurrentOffsetCsv(request.ResultPath,token) |
| 595 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCurrentOffsetCsv(request.ResultPath,token) |
| 596 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle: |
| 597 | await | 비동기 완료를 기다립니다: await Current(token) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireCurrentCell(request.CurrentCellNo) |
| 598 | local-declaration | 지역 변수를 선언합니다: var importCell=RequireCurrentCell(request.CurrentCellNo); |
| 598 | variable-initializer | 변수의 초기값을 지정합니다: importCell=RequireCurrentCell(request.CurrentCellNo) |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(false,"offset") |
| 599 | local-declaration | 지역 변수를 선언합니다: var importPath=request.ResultPath??ChooseFile(false,"offset"); |
| 599 | variable-initializer | 변수의 초기값을 지정합니다: importPath=request.ResultPath??ChooseFile(false,"offset") |
| 600 | if | 조건에 따라 분기합니다: if (importPath is not null) |
| 602 | await | 비동기 완료를 기다립니다: await _backend.ImportOffsetBundleAsync(_source!,importPath,token) |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ImportOffsetBundleAsync(_source!,importPath,token) |
| 602 | local-declaration | 지역 변수를 선언합니다: var absolute=await _backend.ImportOffsetBundleAsync(_source!,importPath,token); |
| 602 | variable-initializer | 변수의 초기값을 지정합니다: absolute=await _backend.ImportOffsetBundleAsync(_source!,importPath,token) |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildScopedOffsetReplacementCandidate(importCell,absolute,_backend.ImportedInitializedOffsetKeys, "현재 Cell 통합 Offset 파일 · 절대값 교체 · "+Path.GetFileName(importPath)) |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(importPath) |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 605 | local-declaration | 지역 변수를 선언합니다: var importedCheck=_engine.ValidateCandidate(false); |
| 605 | variable-initializer | 변수의 초기값을 지정합니다: importedCheck=_engine.ValidateCandidate(false) |
| 606 | assignment | 값을 대상에 대입합니다: _status=importedCheck.Ok ? $"Cell #{importCell}의 Offset을 작업값으로 열었습니다. 현재 Cell 일괄 보정으로 저장하세요. 다른 Cell은 유지합니다." : "통합 Offset 파일 작업값 · 저장 검증 확인 필요: "+string.Join("\n",importedCheck.Errors) |
| 606 | conditional-expression | 조건에 따라 결과식을 선택합니다: importedCheck.Ok ? $"Cell #{importCell}의 Offset을 작업값으로 열었습니다. 현재 Cell 일괄 보정으로 저장하세요. 다른 Cell은 유지합니다." : "통합 Offset 파일 작업값 · 저장 검증 확인 필요: "+string.Join("\n",importedCheck.Errors) |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",importedCheck.Errors) |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_backend.ImportedOffsetDescription) |
| 608 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _status+=" · "+_backend.ImportedOffsetDescription |
| 608 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(_backend.ImportedOffsetDescription)) |
| 610 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 611 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Calculate: |
| 612 | assignment | 값을 대상에 대입합니다: _status = "현재 측정편차의 교체 후보입니다. 현재 Cell 일괄 보정으로 저장하세요." |
| 612 | await | 비동기 완료를 기다립니다: await Current(token) |
| 612 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildMeasurementReplacementCandidate(request.Keys) |
| 613 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Validate: |
| 614 | assignment | 값을 대상에 대입합니다: _allowManual = request.AllowManual |
| 614 | await | 비동기 완료를 기다립니다: await Current(token) |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(_allowManual) |
| 615 | local-declaration | 지역 변수를 선언합니다: var check = _engine.ValidateCandidate(_allowManual); |
| 615 | variable-initializer | 변수의 초기값을 지정합니다: check = _engine.ValidateCandidate(_allowManual) |
| 616 | assignment | 값을 대상에 대입합니다: _status = check.Ok ? "현재 후보 검증 통과 · 아직 활성 보정에 저장하지 않았습니다." : string.Join("\n", check.Errors) |
| 616 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", check.Errors) |
| 616 | conditional-expression | 조건에 따라 결과식을 선택합니다: check.Ok ? "현재 후보 검증 통과 · 아직 활성 보정에 저장하지 않았습니다." : string.Join("\n", check.Errors) |
| 617 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Apply: |
| 618 | if | 조건에 따라 분기합니다: if (_engine.Candidate is {IsOffsetReplacement:false,IsMeasurementReplacement:false}) |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이전 누적 방식 후보는 이 화면에서 적용하지 않습니다. 현재 Cell 일괄 보정을 다시 요청하세요.") |
| 619 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이전 누적 방식 후보는 이 화면에서 적용하지 않습니다. 현재 Cell 일괄 보정을 다시 요청하세요."); |
| 620 | assignment | 값을 대상에 대입합니다: _allowManual = request.AllowManual |
| 621 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이전 모델 전체 초안입니다. 편집 취소 후 현재 Cell에서 다시 가져오거나 초기화하세요.") |
| 623 | if | 조건에 따라 분기합니다: if (_engine.Candidate!.ReplacementCellNo is null) |
| 623 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이전 모델 전체 초안입니다. 편집 취소 후 현재 Cell에서 다시 가져오거나 초기화하세요."); |
| 624 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 626 | else | 앞 조건이 거짓인 경로입니다: else |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell 일괄 보정을 사용하세요.") |
| 628 | if | 조건에 따라 분기합니다: if (_engine.Candidate is null) |
| 628 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell 일괄 보정을 사용하세요."); |
| 629 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 631 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 632 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets: |
| 633 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 633 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 634 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 634 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 634 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.BulkApply: |
| 635 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RecalculateOffsetsReplace: |
| 636 | await | 비동기 완료를 기다립니다: await RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Replace) |
| 636 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Replace) |
| 637 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RecalculateOffsetsAccumulate: |
| 638 | await | 비동기 완료를 기다립니다: await RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Accumulate) |
| 638 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Accumulate) |
| 639 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Rollback: |
| 640 | await | 비동기 완료를 기다립니다: await Restore(token,false) |
| 640 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Restore(token,false) |
| 640 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets: |
| 641 | await | 비동기 완료를 기다립니다: await Restore(token,true) |
| 641 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Restore(token,true) |
| 641 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets: |
| 642 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.CopyReference: |
| 643 | await | 비동기 완료를 기다립니다: await CopyReference(request,token) |
| 643 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CopyReference(request,token) |
| 644 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement: |
| 645 | await | 비동기 완료를 기다립니다: await ForceMeasurement(request,token) |
| 645 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ForceMeasurement(request,token) |
| 646 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.StageOffsetValue: |
| 647 | await | 비동기 완료를 기다립니다: await StageOffsetValue(request,token) |
| 647 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageOffsetValue(request,token) |
| 648 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UndoCopy: |
| 649 | assignment | 값을 대상에 대입합니다: _status = "직전 대표 복사만 취소했습니다." |
| 649 | await | 비동기 완료를 기다립니다: await Current(token) |
| 649 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.UndoReferenceCopy() |
| 650 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits: |
| 651 | await | 비동기 완료를 기다립니다: await Current(token) |
| 651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Δ 한계를 입력하세요.") |
| 652 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Δ 한계를 입력하세요.") |
| 652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.SetLimits(new(request.DeltaLimitUm ?? throw new InvalidOperationException("Δ 한계를 입력하세요."), request.TotalLimitUm ?? throw new InvalidOperationException("총량 한계를 입력하세요."), request.ScannerFieldMm ?? throw new Invalid… |
| 652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(request.DeltaLimitUm ?? throw new InvalidOperationException("Δ 한계를 입력하세요."), request.TotalLimitUm ?? throw new InvalidOperationException("총량 한계를 입력하세요."), request.ScannerFieldMm ?? throw new InvalidOperationException… |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("총량 한계를 입력하세요.") |
| 653 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("총량 한계를 입력하세요.") |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Field를 입력하세요.") |
| 654 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Field를 입력하세요.") |
| 655 | assignment | 값을 대상에 대입합니다: _status = "입력 편차·최종값 한계를 저장했습니다. 현재 Cell 일괄 보정에서 다시 검사합니다." |
| 655 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 656 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.SetAllowManual: |
| 657 | assignment | 값을 대상에 대입합니다: _allowManual = request.AllowManual |
| 658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(_allowManual) |
| 658 | if | 조건에 따라 분기합니다: if (_engine.Candidate is not null) |
| 659 | assignment | 값을 대상에 대입합니다: _status = _allowManual ? "사유가 기록된 MANUAL 후보도 검증합니다." : "MANUAL 후보의 활성 적용을 허용하지 않습니다." |
| 659 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 659 | conditional-expression | 조건에 따라 결과식을 선택합니다: _allowManual ? "사유가 기록된 MANUAL 후보도 검증합니다." : "MANUAL 후보의 활성 적용을 허용하지 않습니다." |
| 660 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 660 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateLevels(request) |
| 660 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels: |
| 661 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowPoint(request.FocusKey ?? request.Keys.FirstOrDefault()) |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.FirstOrDefault() |
| 661 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint: |
| 662 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition: |
| 663 | assignment | 값을 대상에 대입합니다: _stageX=_stageY=double.NaN |
| 663 | assignment | 값을 대상에 대입합니다: _stageY=double.NaN |
| 663 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 664 | await | 비동기 완료를 기다립니다: await Current(token) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("LOCATING","현재 위치를 확인하는 중") |
| 666 | await | 비동기 완료를 기다립니다: await _backend.ReadCurrentPositionAsync(_source!,token) |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ReadCurrentPositionAsync(_source!,token) |
| 666 | local-declaration | 지역 변수를 선언합니다: var position=await _backend.ReadCurrentPositionAsync(_source!,token); |
| 666 | variable-initializer | 변수의 초기값을 지정합니다: position=await _backend.ReadCurrentPositionAsync(_source!,token) |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source!.Points.Any(p=>p.Key==currentKey&&!p.Masked) |
| 668 | if | 조건에 따라 분기합니다: if (position.PointKey is {} currentKey && (!_source!.Points.Any(p=>p.Key==currentKey&&!p.Masked) &#124;&#124; !double.IsFinite(position.ReviewXmm)&#124;&#124;!double.IsFinite(position.StageYmm))) |
| 669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position.ReviewXmm) |
| 669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position.StageYmm) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 작업과 일치하지 않는 위치 응답입니다. 포인트를 표시하지 않았습니다.") |
| 670 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 작업과 일치하지 않는 위치 응답입니다. 포인트를 표시하지 않았습니다."); |
| 671 | assignment | 값을 대상에 대입합니다: _stageX=position.ReviewXmm |
| 671 | assignment | 값을 대상에 대입합니다: _stageY=position.StageYmm |
| 671 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=position.PointKey |
| 672 | assignment | 값을 대상에 대입합니다: _status=position.PointKey is null?"현재 위치와 일치하는 측정 포인트가 없습니다.":"현재 위치를 지도에 표시했습니다. 이동·측정·보정은 하지 않았습니다." |
| 672 | conditional-expression | 조건에 따라 결과식을 선택합니다: position.PointKey is null?"현재 위치와 일치하는 측정 포인트가 없습니다.":"현재 위치를 지도에 표시했습니다. 이동·측정·보정은 하지 않았습니다." |
| 673 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 674 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Move: |
| 675 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure: |
| 676 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Measure: |
| 677 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining: |
| 678 | await | 비동기 완료를 기다립니다: await Run(action, request, token) |
| 678 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(action, request, token) |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("지원하지 않는 Manual Inspection 동작입니다.") |
| 679 | case | 분기값/패턴의 구간입니다: default: |
| 679 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("지원하지 않는 Manual Inspection 동작입니다."); |
| 681 | assignment | 값을 대상에 대입합니다: _message = _status |
| 683 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 684 | assignment | 값을 대상에 대입합니다: _status = "중지했습니다. 미완료 위치는 잔여 재실행으로 측정하세요. 자동 보정은 재개하지 않습니다." + (_stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "") |
| 685 | assignment | 값을 대상에 대입합니다: _message = _status |
| 685 | conditional-expression | 조건에 따라 결과식을 선택합니다: _stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "" |
| 686 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 688 | if | 조건에 따라 분기합니다: if (action is EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe or EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile or EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 690 | assignment | 값을 대상에 대입합니다: _source = _source with { ReadOnly = true } |
| 690 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 690 | if | 조건에 따라 분기합니다: if (_source is not null && !_loadFailureRecovered) |
| 691 | assignment | 값을 대상에 대입합니다: _status = e.Message |
| 691 | assignment | 값을 대상에 대입합니다: _message = e.Message |
| 691 | throw | 예외를 발생/전달합니다: throw; |
| 693 | finally | 종료 정리 구간입니다: finally |
| 695 | assignment | 값을 대상에 대입합니다: _persistence = "자동 보관 실패 · " + e.Message |
| 695 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 695 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 695 | if | 조건에 따라 분기합니다: if (action!=EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 695 | try | 예외 처리 범위입니다: try |
| 696 | assignment | 값을 대상에 대입합니다: _busy = false |
| 696 | assignment | 값을 대상에 대입합니다: _waitForControlStop = false |
| 696 | assignment | 값을 대상에 대입합니다: _cancellation = null |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("IDLE","",publish:false) |
| 697 | try | 예외 처리 범위입니다: try |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _report(_status) |
| 700 | if | 조건에 따라 분기합니다: if (!_retired) |
| 700 | try | 예외 처리 범위입니다: try |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("status reporter", error) |
| 701 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .TrySetResult() |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.Release() |
| 703 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAsync"]
 N0["L470 if"]
 M -->|포함| N0
 N1["L472 if"]
 M -->|포함| N1
 N2["L473 if"]
 M -->|포함| N2
 N3["L474 if"]
 M -->|포함| N3
 N4["L476 if"]
 M -->|포함| N4
 N5["L478 if"]
 M -->|포함| N5
 N6["L500 try"]
 M -->|포함| N6
 N7["L504 if"]
 N6 -->|포함| N7
 N8["L516 if"]
 N6 -->|포함| N8
 N9["L518 switch"]
 N6 -->|포함| N9
 N10["L521 if"]
 N9 -->|포함| N10
 N11["L522 else"]
 N10 -->|포함| N11
 N12["L530 if"]
 N9 -->|포함| N12
 N13["L532 if"]
 N9 -->|포함| N13
 N14["L533 if"]
 N9 -->|포함| N14
 N15["L544 try"]
 N9 -->|포함| N15
 N16["L549 if"]
 N15 -->|포함| N16
 N17["L553 catch"]
 N15 -->|포함| N17
 N18["L557 if"]
 N17 -->|포함| N18
 N19["L559 try"]
 N18 -->|포함| N19
 N20["L565 if"]
 N19 -->|포함| N20
 N21["L570 else"]
 N20 -->|포함| N21
 N22["L576 catch"]
 N19 -->|포함| N22
 N23["L578 if"]
 N22 -->|포함| N23
 N24["L579 if"]
 N22 -->|포함| N24
 N25["L600 if"]
 N9 -->|포함| N25
 N26["L608 if"]
 N25 -->|포함| N26
 N27["L618 if"]
 N9 -->|포함| N27
 N28["L621 if"]
 N9 -->|포함| N28
 N29["L623 if"]
 N28 -->|포함| N29
 N30["L626 else"]
 N28 -->|포함| N30
 N31["L628 if"]
 N30 -->|포함| N31
 N32["L658 if"]
 N9 -->|포함| N32
 N33["L668 if"]
 N9 -->|포함| N33
 N34["L683 catch"]
 N6 -->|포함| N34
 N35["L686 catch"]
 N6 -->|포함| N35
 N36["L688 if"]
 N35 -->|포함| N36
 N37["L690 if"]
 N36 -->|포함| N37
 N38["L693 finally"]
 N6 -->|포함| N38
 N39["L695 catch"]
 N38 -->|포함| N39
 N40["L695 if"]
 N38 -->|포함| N40
 N41["L695 try"]
 N38 -->|포함| N41
 N42["L697 try"]
 N38 -->|포함| N42
 N43["L700 if"]
 N44 -->|포함| N43
 N44["L700 try"]
 N42 -->|포함| N44
 N45["L701 catch"]
 N44 -->|포함| N45
 N46["L703 finally"]
 N42 -->|포함| N46
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadSource` · L709–808

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:709–808](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L709-L808)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:427–427](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L427-L427) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:522–522](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L522-L522) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:525–525](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L525-L525) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:530–530](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L530-L530) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:537–537](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L537-L537) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:573–573](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L573-L573) | LoadSource | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 712 | OpenResultWorkspace | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.OpenResultWorkspace(string, System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:817 |
| 712 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |
| 714 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1844 |
| 714 | SessionPath | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1754 |
| 714 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 715 | SaveCapturedSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveCapturedSessionAsync(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1811 |
| 717 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 718 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 719 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 720 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 723 | SameFrame | candidate | OverloadResolutionFailure |
| 724 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 725 | SameFrame | candidate | OverloadResolutionFailure |
| 726 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1687 |
| 727 | _engine.Load | candidate | OverloadResolutionFailure |
| 729 | SameSavedFrame | candidate | OverloadResolutionFailure |
| 731 | SessionPath | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1754 |
| 732 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 740 | _engine.RestoreSession | candidate | OverloadResolutionFailure |
| 740 | ExpandSession | candidate | OverloadResolutionFailure |
| 743 | ReadSessionFileAsync | resolved | System.Threading.Tasks.Task<(byte[] Bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Bundle)> Drilling.UI.Menu.Menus.CManualInspectionController.ReadSessionFileAsync(string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1694 |
| 744 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 745 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 748 | verified.RestoreSession | candidate | OverloadResolutionFailure |
| 748 | ExpandSession | candidate | OverloadResolutionFailure |
| 755 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 755 | ArchiveOffsetDraft | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveOffsetDraft(byte[], string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1773 |
| 757 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1844 |
| 760 | verified.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 761 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 762 | verified.RestoreSession | candidate | OverloadResolutionFailure |
| 764 | verified.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:930 |
| 767 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1746 |
| 768 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1844 |
| 770 | _engine.MergeImportedObservations | candidate | OverloadResolutionFailure |
| 770 | next.ImportedResults.ToDictionary | unresolved | None |
| 780 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 787 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 791 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 792 | new IOException | resolved | System.IO.IOException.IOException(string?, System.Exception?) |
| 797 | _engine.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 798 | _displayedImports.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Clear() |
| 799 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 806 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 711 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered = false |
| 712 | await | 비동기 완료를 기다립니다: await OpenResultWorkspace(path, token,preserveFileWork) |
| 712 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenResultWorkspace(path, token,preserveFileWork) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 712 | if | 조건에 따라 분기합니다: if (path is not null) |
| 712 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 713 | local-declaration | 지역 변수를 선언합니다: var fileChangeAtStart=_fileChangeVersion; |
| 713 | variable-initializer | 변수의 초기값을 지정합니다: fileChangeAtStart=_fileChangeVersion |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(SessionPath()) |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPath() |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 714 | conditional-expression | 조건에 따라 결과식을 선택합니다: _source is not null && !IsOffsetDraftRecoveryBlocked(SessionPath()) ? _engine.CaptureSession() : null |
| 714 | local-declaration | 지역 변수를 선언합니다: var previous = _source is not null && !IsOffsetDraftRecoveryBlocked(SessionPath()) ? _engine.CaptureSession() : null; |
| 714 | variable-initializer | 변수의 초기값을 지정합니다: previous = _source is not null && !IsOffsetDraftRecoveryBlocked(SessionPath()) ? _engine.CaptureSession() : null |
| 715 | await | 비동기 완료를 기다립니다: await SaveCapturedSessionAsync(previous) |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveCapturedSessionAsync(previous) |
| 715 | if | 조건에 따라 분기합니다: if (previous is not null) |
| 716 | assignment | 값을 대상에 대입합니다: _backend = _production |
| 716 | if | 조건에 따라 분기합니다: if (!keepBackend) |
| 717 | assignment | 값을 대상에 대입합니다: _status = "실제 Recipe·Setting·보정·측정 위치를 확인하는 중…" |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 719 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(path, token) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(path, token) |
| 719 | local-declaration | 지역 변수를 선언합니다: var next = await _backend.LoadAsync(path, token); |
| 719 | variable-initializer | 변수의 초기값을 지정합니다: next = await _backend.LoadAsync(path, token) |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 721 | if | 조건에 따라 분기합니다: if (automatic && _source is not null && !_source.ReadOnly && next.ObservationFingerprint.Length > 0 && next.ObservationFingerprint == _source.ObservationFingerprint && SameFrame(_source.Context, next.Context)) |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(_source.Context, next.Context) |
| 724 | assignment | 값을 대상에 대입합니다: _source = next |
| 724 | assignment | 값을 대상에 대입합니다: _loadedFileChangeVersion=fileChangeAtStart |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 724 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(previous.Context, next.Context) |
| 725 | local-declaration | 지역 변수를 선언합니다: var sameFrame = previous is not null && SameFrame(previous.Context, next.Context); |
| 725 | variable-initializer | 변수의 초기값을 지정합니다: sameFrame = previous is not null && SameFrame(previous.Context, next.Context) |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 726 | if | 조건에 따라 분기합니다: if (!automatic &#124;&#124; !sameFrame) |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Load(next.Context, next.Points, next.Values, next.Limits, next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 728 | assignment | 값을 대상에 대입합니다: _source = next |
| 728 | assignment | 값을 대상에 대입합니다: _allowManual = false |
| 728 | assignment | 값을 대상에 대입합니다: _explicitResultView = path is not null |
| 729 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameSavedFrame(next.Context,_finalOffsets) |
| 729 | if | 조건에 따라 분기합니다: if (_finalOffsets is not null && !SameSavedFrame(next.Context,_finalOffsets)) |
| 730 | assignment | 값을 대상에 대입합니다: _stageX = _stageY = double.NaN |
| 730 | assignment | 값을 대상에 대입합니다: _stageY = double.NaN |
| 730 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPath() |
| 731 | local-declaration | 지역 변수를 선언합니다: var saved = SessionPath(); |
| 731 | variable-initializer | 변수의 초기값을 지정합니다: saved = SessionPath() |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(saved) |
| 732 | if | 조건에 따라 분기합니다: if (path is null && (sameFrame &#124;&#124; System.IO.File.Exists(saved))) |
| 734 | local-declaration | 지역 변수를 선언합니다: var backingUpOffsetDraft = false; |
| 734 | variable-initializer | 변수의 초기값을 지정합니다: backingUpOffsetDraft = false |
| 735 | local-declaration | 지역 변수를 선언합니다: var deferredOffsetDraft = false; |
| 735 | variable-initializer | 변수의 초기값을 지정합니다: deferredOffsetDraft = false |
| 736 | local-declaration | 지역 변수를 선언합니다: var deferredIncomplete = false; |
| 736 | variable-initializer | 변수의 초기값을 지정합니다: deferredIncomplete = false |
| 737 | try | 예외 처리 범위입니다: try |
| 739 | if | 조건에 따라 분기합니다: if (sameFrame) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RestoreSession(ExpandSession(previous!, next), next.Context, next.Points, next.Values, next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(previous!, next) |
| 741 | else | 앞 조건이 거짓인 경로입니다: else |
| 743 | assignment | 값을 대상에 대입합니다: var (bytes, loaded) = await ReadSessionFileAsync(saved, token) |
| 743 | await | 비동기 완료를 기다립니다: await ReadSessionFileAsync(saved, token) |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSessionFileAsync(saved, token) |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("빈 보관 자료") |
| 744 | local-declaration | 지역 변수를 선언합니다: var bundle = loaded ?? throw new InvalidDataException("빈 보관 자료"); |
| 744 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("빈 보관 자료") |
| 744 | variable-initializer | 변수의 초기값을 지정합니다: bundle = loaded ?? throw new InvalidDataException("빈 보관 자료") |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 745 | local-declaration | 지역 변수를 선언합니다: var verified=new CManualInspectionWorkspace(); |
| 745 | variable-initializer | 변수의 초기값을 지정합니다: verified=new CManualInspectionWorkspace() |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.RestoreSession(ExpandSession(bundle.Session,next),next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(bundle.Session,next) |
| 749 | assignment | 값을 대상에 대입합니다: deferredOffsetDraft=_backend is not CManualInspectionReplayBackend && verified.HasPendingOffsetEdit |
| 750 | assignment | 값을 대상에 대입합니다: deferredIncomplete=_backend is not CManualInspectionReplayBackend && verified.HasIncompleteMeasurements |
| 751 | if | 조건에 따라 분기합니다: if (deferredOffsetDraft &#124;&#124; deferredIncomplete) |
| 753 | assignment | 값을 대상에 대입합니다: backingUpOffsetDraft = true |
| 754 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredIncomplete ? deferredOffsetDraft ? "startup-workspace" : "incomplete-operation" : "offset-draft" |
| 754 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredOffsetDraft ? "startup-workspace" : "incomplete-operation" |
| 754 | local-declaration | 지역 변수를 선언합니다: var kind = deferredIncomplete ? deferredOffsetDraft ? "startup-workspace" : "incomplete-operation" : "offset-draft"; |
| 754 | variable-initializer | 변수의 초기값을 지정합니다: kind = deferredIncomplete ? deferredOffsetDraft ? "startup-workspace" : "incomplete-operation" : "offset-draft" |
| 755 | await | 비동기 완료를 기다립니다: await Task.Run(() => ArchiveOffsetDraft(bytes, kind)) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => ArchiveOffsetDraft(bytes, kind)) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArchiveOffsetDraft(bytes, kind) |
| 756 | assignment | 값을 대상에 대입합니다: backingUpOffsetDraft = false |
| 757 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = null |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(saved) |
| 757 | if | 조건에 따라 분기합니다: if (IsOffsetDraftRecoveryBlocked(saved)) |
| 758 | if | 조건에 따라 분기합니다: if (deferredOffsetDraft) |
| 760 | assignment | 값을 대상에 대입합니다: restored=restored with { Candidate=restored.OffsetEditPreviousCandidate,OffsetEditPreviousCandidate=null } |
| 760 | assignment | 값을 대상에 대입합니다: Candidate=restored.OffsetEditPreviousCandidate |
| 760 | assignment | 값을 대상에 대입합니다: OffsetEditPreviousCandidate=null |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.CaptureSession() |
| 760 | local-declaration | 지역 변수를 선언합니다: var restored=verified.CaptureSession(); |
| 760 | variable-initializer | 변수의 초기값을 지정합니다: restored=verified.CaptureSession() |
| 761 | assignment | 값을 대상에 대입합니다: verified=new CManualInspectionWorkspace() |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.RestoreSession(restored,next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.ReleaseIncompleteOperation("최초 자동 로딩 · 미완료 원문 복구 보존 후 저장 모델의 idle 작업으로 시작") |
| 764 | if | 조건에 따라 분기합니다: if (deferredIncomplete) |
| 766 | assignment | 값을 대상에 대입합니다: _engine=verified |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(bundle) |
| 768 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = null |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(saved) |
| 768 | if | 조건에 따라 분기합니다: if (IsOffsetDraftRecoveryBlocked(saved)) |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MergeImportedObservations(next.Points, next.ImportedResults.ToDictionary(p => p.Key, p => p.Value.SavedAt)) |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ImportedResults.ToDictionary(p => p.Key, p => p.Value.SavedAt) |
| 771 | assignment | 값을 대상에 대입합니다: _status = deferredIncomplete ? "이전 미완료 작업 원문은 Recovery에 보존했습니다. 현재 저장된 모델에서 새 수동 작업을 시작할 수 있습니다." : deferredOffsetDraft ? "이전 미저장 Offset 편집 원문은 Recovery에 보존했습니다. 현재 저장된 모델 기준으로 열어 새 측정할 수 있습니다." : "최근 외부 측정과 같은 기준의 작업 상태를 함께 표시했습니 |
| 771 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredIncomplete ? "이전 미완료 작업 원문은 Recovery에 보존했습니다. 현재 저장된 모델에서 새 수동 작업을 시작할 수 있습니다." : deferredOffsetDraft ? "이전 미저장 Offset 편집 원문은 Recovery에 보존했습니다. 현재 저장된 모델 기준으로 열어 새 측정할 수 있습니다." : "최근 외부 측정과 같은 기준의 작업 상태를 함께 표시했습니다. 자동 동작은  |
| 773 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredOffsetDraft ? "이전 미저장 Offset 편집 원문은 Recovery에 보존했습니다. 현재 저장된 모델 기준으로 열어 새 측정할 수 있습니다." : "최근 외부 측정과 같은 기준의 작업 상태를 함께 표시했습니다. 자동 동작은 시작하지 않습니다." |
| 777 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 779 | assignment | 값을 대상에 대입합니다: _source = next with { ReadOnly = true } |
| 779 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 780 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = Path.GetFullPath(saved) |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved) |
| 780 | if | 조건에 따라 분기합니다: if (!sameFrame) |
| 781 | throw | 예외를 발생/전달합니다: throw; |
| 783 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 786 | assignment | 값을 대상에 대입합니다: _source = next with { ReadOnly = true } |
| 786 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 787 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = Path.GetFullPath(saved) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved) |
| 787 | if | 조건에 따라 분기합니다: if (!sameFrame) |
| 788 | assignment | 값을 대상에 대입합니다: _status = "보관 자료는 유지합니다. 다음 동작 때 현재 모델 기준을 연결해 새 측정할 수 있습니다.\n" + e.Message |
| 789 | if | 조건에 따라 분기합니다: if (backingUpOffsetDraft) |
| 791 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = Path.GetFullPath(saved) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("이전 보관 작업의 복구 백업에 실패하여 모델 열기를 중단했습니다. 원본 작업 파일을 보존했으며 저장·측정은 실행하지 않았습니다.\n" + e.Message, e) |
| 792 | throw | 예외를 발생/전달합니다: throw new IOException("이전 보관 작업의 복구 백업에 실패하여 모델 열기를 중단했습니다. 원본 작업 파일을 보존했으며 저장·측정은 실행하지 않았습니다.\n" + e.Message, e); |
| 796 | assignment | 값을 대상에 대입합니다: _status = next.Description + " · 현재 모델에서 편집·새 측정 가능" |
| 796 | else | 앞 조건이 거짓인 경로입니다: else |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.SeedConsumedMeasurements(_backend.ConsumedMeasurements) |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.Clear() |
| 798 | if | 조건에 따라 분기합니다: if (!sameFrame) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 800 | assignment | 값을 대상에 대입합니다: _syncPending = _engine.HasIncompleteMeasurements && next.ImportedResults.Count > 0 |
| 801 | assignment | 값을 대상에 대입합니다: _syncQueued &#124;= _syncPending |
| 801 | if | 조건에 따라 분기합니다: if (automatic) |
| 802 | assignment | 값을 대상에 대입합니다: _syncQueued = _syncPending |
| 802 | else | 앞 조건이 거짓인 경로입니다: else |
| 803 | assignment | 값을 대상에 대입합니다: _synchronizationText = path is null ? "최근 측정·현재 활성 보정 표시 · " + next.Description : "선택 결과 조회 · " + next.SourcePath |
| 803 | conditional-expression | 조건에 따라 결과식을 선택합니다: path is null ? "최근 측정·현재 활성 보정 표시 · " + next.Description : "선택 결과 조회 · " + next.SourcePath |
| 805 | assignment | 값을 대상에 대입합니다: _synchronizationText = "외부 결과 확인 대기 · 미완료 측정을 보존했습니다. 잔여 측정 후 갱신합니다." |
| 805 | if | 조건에 따라 분기합니다: if (_syncPending) |
| 806 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 807 | assignment | 값을 대상에 대입합니다: _loadedFileChangeVersion=fileChangeAtStart |
| 807 | if | 조건에 따라 분기합니다: if (!_source.ReadOnly) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadSource"]
 N0["L712 if"]
 M -->|포함| N0
 N1["L715 if"]
 M -->|포함| N1
 N2["L716 if"]
 M -->|포함| N2
 N3["L721 if"]
 M -->|포함| N3
 N4["L726 if"]
 M -->|포함| N4
 N5["L729 if"]
 M -->|포함| N5
 N6["L732 if"]
 M -->|포함| N6
 N7["L737 try"]
 N6 -->|포함| N7
 N8["L739 if"]
 N7 -->|포함| N8
 N9["L741 else"]
 N8 -->|포함| N9
 N10["L751 if"]
 N9 -->|포함| N10
 N11["L757 if"]
 N10 -->|포함| N11
 N12["L758 if"]
 N10 -->|포함| N12
 N13["L764 if"]
 N10 -->|포함| N13
 N14["L768 if"]
 N9 -->|포함| N14
 N15["L777 catch"]
 N7 -->|포함| N15
 N16["L780 if"]
 N15 -->|포함| N16
 N17["L783 catch"]
 N7 -->|포함| N17
 N18["L787 if"]
 N17 -->|포함| N18
 N19["L789 if"]
 N17 -->|포함| N19
 N20["L796 else"]
 N6 -->|포함| N20
 N21["L798 if"]
 M -->|포함| N21
 N22["L801 if"]
 M -->|포함| N22
 N23["L802 else"]
 N22 -->|포함| N23
 N24["L805 if"]
 M -->|포함| N24
 N25["L807 if"]
 M -->|포함| N25
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CaptureBookmark` · L814–815

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:814–815](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L814-L815)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark Drilling.UI.Menu.Menus.CManualInspectionController.CaptureBookmark() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:824–824](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L824-L824) | CaptureBookmark | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 814 | new | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark.WorkspaceBookmark(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Menu.Menus.CManualInspectionSource, Drilling.UI.Menu.Menus.IManualInspectionBackend, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>, string, string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:810 |
| 814 | Bundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 815 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>, System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bundle() |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_engine,_source!,_backend,Bundle(), new(_displayedImports,StringComparer.Ordinal),_status,_message) |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_displayedImports,StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenResultWorkspace` · L817–885

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:817–885](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L817-L885)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:712–712](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L712-L712) | OpenResultWorkspace | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 822 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 824 | CaptureBookmark | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark Drilling.UI.Menu.Menus.CManualInspectionController.CaptureBookmark() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:814 |
| 825 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |
| 828 | _production.LoadAsync | candidate | OverloadResolutionFailure |
| 829 | SameFrame | candidate | OverloadResolutionFailure |
| 830 | _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal).SetEquals | candidate | OverloadResolutionFailure |
| 830 | _engine.Points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 830 | _engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 830 | next.Points.Select | unresolved | None |
| 832 | _engine.MergeImportedObservations | candidate | OverloadResolutionFailure |
| 832 | next.ImportedResults.ToDictionary | unresolved | None |
| 833 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 837 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 838 | separate.Load | candidate | OverloadResolutionFailure |
| 839 | separate.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 841 | SameFrame | candidate | OverloadResolutionFailure |
| 847 | ExpandSession | candidate | OverloadResolutionFailure |
| 847 | before.Engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 849 | separate.RestoreSession | candidate | OverloadResolutionFailure |
| 850 | separate.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 859 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1687 |
| 861 | _displayedImports.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Clear() |
| 861 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 874 | before.Backend.LoadAsync | candidate | OverloadResolutionFailure |
| 875 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 876 | before.Engine.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 876 | before.Engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 877 | SameFrame | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 819 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 821 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("중단·실패한 묶음 측정의 잔여 위치를 완료한 후 파일을 전환하세요. 파일 전환으로 미완료 범위를 지우지 않습니다.") |
| 822 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("중단·실패한 묶음 측정의 잔여 위치를 완료한 후 파일을 전환하세요. 파일 전환으로 미완료 범위를 지우지 않습니다."); |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CaptureBookmark() |
| 824 | conditional-expression | 조건에 따라 결과식을 선택합니다: _source is null ? null : CaptureBookmark() |
| 824 | local-declaration | 지역 변수를 선언합니다: var before = _source is null ? null : CaptureBookmark(); |
| 824 | variable-initializer | 변수의 초기값을 지정합니다: before = _source is null ? null : CaptureBookmark() |
| 825 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 825 | if | 조건에 따라 분기합니다: if (before is not null) |
| 826 | try | 예외 처리 범위입니다: try |
| 828 | await | 비동기 완료를 기다립니다: await _production.LoadAsync(path,token) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _production.LoadAsync(path,token) |
| 828 | local-declaration | 지역 변수를 선언합니다: var next = await _production.LoadAsync(path,token); |
| 828 | variable-initializer | 변수의 초기값을 지정합니다: next = await _production.LoadAsync(path,token) |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(_source.Context,next.Context) |
| 829 | if | 조건에 따라 분기합니다: if (preserveFileWork && _explicitResultView && _source is not null && SameFrame(_source.Context,next.Context) && _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal).SetEquals(next.Points.Select(p=>p.Key))) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal).SetEquals(next.Points.Select(p=>p.Key)) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p.Key) |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MergeImportedObservations(next.Points,next.ImportedResults.ToDictionary(p=>p.Key,p=>p.Value.SavedAt)) |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ImportedResults.ToDictionary(p=>p.Key,p=>p.Value.SavedAt) |
| 833 | assignment | 값을 대상에 대입합니다: _source=next |
| 833 | assignment | 값을 대상에 대입합니다: _syncPending=_syncQueued=false |
| 833 | assignment | 값을 대상에 대입합니다: _syncQueued=false |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 834 | assignment | 값을 대상에 대입합니다: _status="같은 파일을 다시 읽었습니다. 현재 측정·복사·후보·설정과 파일 이전 복귀 지점은 유지합니다." |
| 835 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 837 | local-declaration | 지역 변수를 선언합니다: var separate = new CManualInspectionWorkspace(); |
| 837 | variable-initializer | 변수의 초기값을 지정합니다: separate = new CManualInspectionWorkspace() |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.Load(next.Context,next.Points,next.Values,next.Limits,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 839 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.SeedConsumedMeasurements(_production.ConsumedMeasurements) |
| 840 | if | 조건에 따라 분기합니다: if (before is not null && before.Engine.Context is { LineageValid:true } existingContext && SameFrame(existingContext,next.Context)) |
| 841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(existingContext,next.Context) |
| 845 | try | 예외 처리 범위입니다: try |
| 847 | assignment | 값을 대상에 대입합니다: Points=next.Points |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(before.Engine.CaptureSession(),next) |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Engine.CaptureSession() |
| 847 | local-declaration | 지역 변수를 선언합니다: var history=ExpandSession(before.Engine.CaptureSession(),next) with { Points=next.Points, Limits=next.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null }; |
| 847 | variable-initializer | 변수의 초기값을 지정합니다: history=ExpandSession(before.Engine.CaptureSession(),next) with { Points=next.Points, Limits=next.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null } |
| 848 | assignment | 값을 대상에 대입합니다: Limits=next.Limits |
| 848 | assignment | 값을 대상에 대입합니다: Candidate=null |
| 848 | assignment | 값을 대상에 대입합니다: Operation=null |
| 848 | assignment | 값을 대상에 대입합니다: OffsetEditPreviousCandidate=null |
| 849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.RestoreSession(history,next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.SeedConsumedMeasurements(_production.ConsumedMeasurements) |
| 852 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 853 | assignment | 값을 대상에 대입합니다: _persistence="파일의 현재 좌표 기준으로 시작 · 이전 적용 이력은 원래 작업에 보존 · "+error.Message |
| 857 | assignment | 값을 대상에 대입합니다: _previousWorkspace ??= before |
| 857 | if | 조건에 따라 분기합니다: if (!_explicitResultView && before is not null) |
| 858 | assignment | 값을 대상에 대입합니다: _backend = _production |
| 858 | assignment | 값을 대상에 대입합니다: _engine = separate |
| 858 | assignment | 값을 대상에 대입합니다: _source = next |
| 858 | assignment | 값을 대상에 대입합니다: _explicitResultView = true |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 860 | assignment | 값을 대상에 대입합니다: _allowManual = false |
| 860 | assignment | 값을 대상에 대입합니다: _stageX = _stageY = double.NaN |
| 860 | assignment | 값을 대상에 대입합니다: _stageY = double.NaN |
| 860 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.Clear() |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 862 | assignment | 값을 대상에 대입합니다: _syncPending = _syncQueued = false |
| 862 | assignment | 값을 대상에 대입합니다: _syncQueued = false |
| 863 | assignment | 값을 대상에 대입합니다: _synchronizationText = "불러온 파일 작업 · 현재 Recipe 기준 이동·측정·검증 후 보정 · " + next.SourcePath |
| 864 | assignment | 값을 대상에 대입합니다: _status = next.Description |
| 866 | catch | 지정 예외를 처리합니다: catch  |
| 868 | if | 조건에 따라 분기합니다: if (before is not null) |
| 872 | try | 예외 처리 범위입니다: try |
| 874 | await | 비동기 완료를 기다립니다: await before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, _lifetime.Token,before.Engine.Points.Select(p=>p.Key).ToArray()) |
| 874 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, _lifetime.Token,before.Engine.Points.Select(p=>p.Key).ToArray()) |
| 874 | local-declaration | 지역 변수를 선언합니다: var reloaded = await before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, _lifetime.Token,before.Engine.Points.Select(p=>p.Key).ToArray()); |
| 874 | variable-initializer | 변수의 초기값을 지정합니다: reloaded = await before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, _lifetime.Token,before.Engine.Points.Select(p=>p.Key).ToArray()) |
| 875 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(before.Source.SourcePath) |
| 875 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath |
| 876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Engine.Points.Select(p=>p.Key).ToArray() |
| 876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Engine.Points.Select(p=>p.Key) |
| 877 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered = SameFrame(before.Source.Context,reloaded.Context) |
| 877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(before.Source.Context,reloaded.Context) |
| 878 | assignment | 값을 대상에 대입합니다: _backend=before.Backend |
| 878 | assignment | 값을 대상에 대입합니다: _engine=before.Engine |
| 879 | assignment | 값을 대상에 대입합니다: _source = _loadFailureRecovered ? reloaded : before.Source with { ReadOnly=true } |
| 879 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 879 | conditional-expression | 조건에 따라 결과식을 선택합니다: _loadFailureRecovered ? reloaded : before.Source with { ReadOnly=true } |
| 881 | assignment | 값을 대상에 대입합니다: _source=before.Source with { ReadOnly=true } |
| 881 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 881 | catch | 지정 예외를 처리합니다: catch  |
| 883 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenResultWorkspace"]
 N0["L819 if"]
 M -->|포함| N0
 N1["L825 if"]
 M -->|포함| N1
 N2["L826 try"]
 M -->|포함| N2
 N3["L829 if"]
 N2 -->|포함| N3
 N4["L840 if"]
 N2 -->|포함| N4
 N5["L845 try"]
 N4 -->|포함| N5
 N6["L852 catch"]
 N5 -->|포함| N6
 N7["L857 if"]
 N2 -->|포함| N7
 N8["L866 catch"]
 N2 -->|포함| N8
 N9["L868 if"]
 N8 -->|포함| N9
 N10["L872 try"]
 N9 -->|포함| N10
 N11["L881 catch"]
 N10 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReturnToPreviousWorkspace` · L887–982

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:887–982](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L887-L982)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:521–521](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L521-L521) | ReturnToPreviousWorkspace | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L527-L527) | ReturnToPreviousWorkspace | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 889 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 893 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 895 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |
| 896 | bookmark.Engine.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 896 | bookmark.Engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 900 | bookmark.Backend.LoadAsync | candidate | OverloadResolutionFailure |
| 901 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:984 |
| 901 | keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 901 | keys.Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 901 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 902 | bookmark.Backend.LoadAsync | candidate | OverloadResolutionFailure |
| 912 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 913 | _engine.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 913 | _engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 914 | SameFrame | candidate | OverloadResolutionFailure |
| 921 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:984 |
| 929 | new | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 933 | bookmark.Engine.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 934 | next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==p.Masked ? value with { Source=!p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared?"MANUAL_STATE":"IMPORTED",Prox… | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 934 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 934 | old.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 949 | restored.Load | candidate | OverloadResolutionFailure |
| 950 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:984 |
| 957 | ExpandSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1003 |
| 957 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 959 | restored.RestoreSession | candidate | OverloadResolutionFailure |
| 965 | restored.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 967 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1687 |
| 968 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1746 |
| 969 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>, System.Collections.Generic.IEqualityComparer<string>?) |
| 969 | ReconcileDisplayedImports | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:987 |
| 971 | restored.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 972 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 981 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다.") |
| 889 | local-declaration | 지역 변수를 선언합니다: var bookmark = _previousWorkspace ?? throw new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다."); |
| 889 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다.") |
| 889 | variable-initializer | 변수의 초기값을 지정합니다: bookmark = _previousWorkspace ?? throw new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다.") |
| 890 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 892 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 묶음 측정의 잔여 위치를 완료한 후 돌아가세요. 완료한 측정 결과는 자동 보관합니다.") |
| 893 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 묶음 측정의 잔여 위치를 완료한 후 돌아가세요. 완료한 측정 결과는 자동 보관합니다."); |
| 895 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Engine.Points.Select(p=>p.Key).ToArray() |
| 896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Engine.Points.Select(p=>p.Key) |
| 896 | local-declaration | 지역 변수를 선언합니다: var keys = bookmark.Engine.Points.Select(p=>p.Key).ToArray(); |
| 896 | variable-initializer | 변수의 초기값을 지정합니다: keys = bookmark.Engine.Points.Select(p=>p.Key).ToArray() |
| 897 | local-declaration | 지역 변수를 선언합니다: CManualInspectionSource next; |
| 898 | try | 예외 처리 범위입니다: try |
| 900 | assignment | 값을 대상에 대입합니다: next = await bookmark.Backend.LoadAsync(null,token) |
| 900 | await | 비동기 완료를 기다립니다: await bookmark.Backend.LoadAsync(null,token) |
| 900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Backend.LoadAsync(null,token) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(bookmark.Source.Context,next.Context) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any() |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p.Key) |
| 901 | if | 조건에 따라 분기합니다: if (SameFrame(bookmark.Source.Context,next.Context) && keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any()) |
| 902 | assignment | 값을 대상에 대입합니다: next=await bookmark.Backend.LoadAsync(null,token,keys) |
| 902 | await | 비동기 완료를 기다립니다: await bookmark.Backend.LoadAsync(null,token,keys) |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Backend.LoadAsync(null,token,keys) |
| 904 | catch | 지정 예외를 처리합니다: catch  |
| 908 | try | 예외 처리 범위입니다: try |
| 910 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 912 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source.SourcePath:null |
| 912 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, _lifetime.Token,_engine.Points.Select(p=>p.Key).ToArray()) |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, _lifetime.Token,_engine.Points.Select(p=>p.Key).ToArray()) |
| 912 | local-declaration | 지역 변수를 선언합니다: var active = await _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, _lifetime.Token,_engine.Points.Select(p=>p.Key).ToArray()); |
| 912 | variable-initializer | 변수의 초기값을 지정합니다: active = await _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, _lifetime.Token,_engine.Points.Select(p=>p.Key).ToArray()) |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key).ToArray() |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key) |
| 914 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=SameFrame(_source.Context,active.Context) |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(_source.Context,active.Context) |
| 915 | assignment | 값을 대상에 대입합니다: _source = _loadFailureRecovered ? active : _source with { ReadOnly=true } |
| 915 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 915 | conditional-expression | 조건에 따라 결과식을 선택합니다: _loadFailureRecovered ? active : _source with { ReadOnly=true } |
| 918 | assignment | 값을 대상에 대입합니다: _source=_source with { ReadOnly=true } |
| 918 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 918 | catch | 지정 예외를 처리합니다: catch  |
| 918 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 919 | throw | 예외를 발생/전달합니다: throw; |
| 921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(bookmark.Source.Context,next.Context) |
| 921 | local-declaration | 지역 변수를 선언합니다: var exact = SameFrame(bookmark.Source.Context,next.Context); |
| 921 | variable-initializer | 변수의 초기값을 지정합니다: exact = SameFrame(bookmark.Source.Context,next.Context) |
| 922 | local-declaration | 지역 변수를 선언합니다: var sameCoordinates = bookmark.Source.Context.RecipeId==next.Context.RecipeId && bookmark.Source.Context.RunId==next.Context.RunId && bookmark.Source.Context.CoordinateSignature==next.Context.CoordinateSignature; |
| 922 | variable-initializer | 변수의 초기값을 지정합니다: sameCoordinates = bookmark.Source.Context.RecipeId==next.Context.RecipeId && bookmark.Source.Context.RunId==next.Context.RunId && bookmark.Source.Context.CoordinateSignature==next.Context.CoordinateSignature |
| 925 | local-declaration | 지역 변수를 선언합니다: CManualInspectionWorkspace restored; |
| 926 | assignment | 값을 대상에 대입합니다: restored=bookmark.Engine |
| 926 | if | 조건에 따라 분기합니다: if (exact) |
| 927 | else | 앞 조건이 거짓인 경로입니다: else |
| 929 | assignment | 값을 대상에 대입합니다: restored=new() |
| 929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 930 | local-declaration | 지역 변수를 선언합니다: var display = next.Points; |
| 930 | variable-initializer | 변수의 초기값을 지정합니다: display = next.Points |
| 931 | if | 조건에 따라 분기합니다: if (sameCoordinates) |
| 933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Engine.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 933 | local-declaration | 지역 변수를 선언합니다: var old=bookmark.Engine.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal); |
| 933 | variable-initializer | 변수의 초기값을 지정합니다: old=bookmark.Engine.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 934 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.TryGetValue(p.Key,out var value) |
| 934 | assignment | 값을 대상에 대입합니다: display=next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==p. |
| 934 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==… |
| 934 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==… |
| 934 | conditional-expression | 조건에 따라 결과식을 선택합니다: old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==p.Masked ? value with { Source=! |
| 937 | assignment | 값을 대상에 대입합니다: Source=!p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared?"MANUAL_STATE":"IMPORTED" |
| 937 | assignment | 값을 대상에 대입합니다: ProxySource=null |
| 937 | conditional-expression | 조건에 따라 결과식을 선택합니다: !p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared?"MANUAL_STATE":"IMPORTED" |
| 938 | assignment | 값을 대상에 대입합니다: OperatorResult=null |
| 938 | assignment | 값을 대상에 대입합니다: ArchivedOperatorResult=value.OperatorResult??value.ArchivedOperatorResult |
| 938 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 939 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=p.IsMeasurementOffsetInitialized |
| 940 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=!p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared |
| 941 | assignment | 값을 대상에 대입합니다: StateCopySource=p.IsMeasurementOffsetInitialized?null:value.StateCopySource |
| 941 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?null:value.StateCopySource |
| 942 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=p.HasAppliedOffsetEvidence |
| 943 | assignment | 값을 대상에 대입합니다: Judge=p.IsMeasurementOffsetInitialized?"UNMEASURED":value.Judge |
| 943 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?"UNMEASURED":value.Judge |
| 944 | assignment | 값을 대상에 대입합니다: ErrorXUm=p.IsMeasurementOffsetInitialized?null:value.ErrorXUm |
| 944 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?null:value.ErrorXUm |
| 945 | assignment | 값을 대상에 대입합니다: ErrorYUm=p.IsMeasurementOffsetInitialized?null:value.ErrorYUm |
| 945 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?null:value.ErrorYUm |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Load(next.Context,display,next.Values,sameCoordinates?bookmark.Options.Session.Limits:next.Limits,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 949 | conditional-expression | 조건에 따라 결과식을 선택합니다: sameCoordinates?bookmark.Options.Session.Limits:next.Limits |
| 950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(fileContext,next.Context) |
| 950 | if | 조건에 따라 분기합니다: if (sameCoordinates && _engine.Context is { } fileContext && SameFrame(fileContext,next.Context)) |
| 955 | try | 예외 처리 범위입니다: try |
| 957 | assignment | 값을 대상에 대입합니다: Points=display |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(_engine.CaptureSession(),next) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 957 | local-declaration | 지역 변수를 선언합니다: var history=ExpandSession(_engine.CaptureSession(),next) with { Points=display, Limits=bookmark.Options.Session.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null }; |
| 957 | variable-initializer | 변수의 초기값을 지정합니다: history=ExpandSession(_engine.CaptureSession(),next) with { Points=display, Limits=bookmark.Options.Session.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null } |
| 958 | assignment | 값을 대상에 대입합니다: Limits=bookmark.Options.Session.Limits |
| 958 | assignment | 값을 대상에 대입합니다: Candidate=null |
| 958 | assignment | 값을 대상에 대입합니다: Operation=null |
| 958 | assignment | 값을 대상에 대입합니다: OffsetEditPreviousCandidate=null |
| 959 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(history,next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 961 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 962 | assignment | 값을 대상에 대입합니다: _persistence="현재 모델 기준으로 복귀 · 이전 적용 이력은 원래 작업 파일에 보존 · "+error.Message |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.SeedConsumedMeasurements(bookmark.Backend.ConsumedMeasurements) |
| 966 | assignment | 값을 대상에 대입합니다: _backend=bookmark.Backend |
| 966 | assignment | 값을 대상에 대입합니다: _source=next |
| 966 | assignment | 값을 대상에 대입합니다: _engine=restored |
| 966 | assignment | 값을 대상에 대입합니다: _explicitResultView=false |
| 967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(bookmark.Options) |
| 969 | assignment | 값을 대상에 대입합니다: _displayedImports=new(bookmark.DisplayedImports,StringComparer.Ordinal) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(bookmark.DisplayedImports,StringComparer.Ordinal) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 970 | if | 조건에 따라 분기합니다: if (!exact && sameCoordinates) |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Points.Where(p=>p.Source=="IMPORTED" && p.HasFiniteError) |
| 971 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in restored.Points.Where(p=>p.Source=="IMPORTED" && p.HasFiniteError)) |
| 972 | assignment | 값을 대상에 대입합니다: _displayedImports[point.Key]=new(bookmark.Source.SourcePath, point.ExternalObservedAt??point.OriginalMeasurement?.MeasuredAt??DateTimeOffset.MinValue, "이전 작업의 측정·복사값 · 활성 보정 변경으로 재측정 필요") |
| 972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(bookmark.Source.SourcePath, point.ExternalObservedAt??point.OriginalMeasurement?.MeasuredAt??DateTimeOffset.MinValue, "이전 작업의 측정·복사값 · 활성 보정 변경으로 재측정 필요") |
| 975 | assignment | 값을 대상에 대입합니다: _stageX=_stageY=double.NaN |
| 975 | assignment | 값을 대상에 대입합니다: _stageY=double.NaN |
| 975 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 976 | assignment | 값을 대상에 대입합니다: _syncPending=_syncQueued=false |
| 976 | assignment | 값을 대상에 대입합니다: _syncQueued=false |
| 976 | assignment | 값을 대상에 대입합니다: _previousWorkspace=null |
| 977 | assignment | 값을 대상에 대입합니다: _synchronizationText="파일 불러오기 전 작업으로 돌아왔습니다. 실제 장비 위치·활성 보정은 되돌리지 않습니다." |
| 978 | assignment | 값을 대상에 대입합니다: _status=exact ? "파일 이전의 선택 Recipe 작업·측정·후보·설정을 복구했습니다. 장비 이동은 하지 않았습니다." : sameCoordinates ? "원래 Recipe 화면으로 복귀 · 현재 활성 보정값을 반영했습니다. 이전 측정은 이력으로 보존하고 후보는 다시 측정·계산하세요." : "현재 Recipe·가공 회차로 복귀했습니다. 달라진 기준의 옛 측정·후보는 자동 재사용하지 않으며 이전 자 |
| 978 | conditional-expression | 조건에 따라 결과식을 선택합니다: exact ? "파일 이전의 선택 Recipe 작업·측정·후보·설정을 복구했습니다. 장비 이동은 하지 않았습니다." : sameCoordinates ? "원래 Recipe 화면으로 복귀 · 현재 활성 보정값을 반영했습니다. 이전 측정은 이력으로 보존하고 후보는 다시 측정·계산하세요." : "현재 Recipe·가공 회차로 복귀했습니다. 달라진 기준의 옛 측정·후보는 자동 재사용하지 않으며 이전 자동 보관 파일은 |
| 979 | conditional-expression | 조건에 따라 결과식을 선택합니다: sameCoordinates ? "원래 Recipe 화면으로 복귀 · 현재 활성 보정값을 반영했습니다. 이전 측정은 이력으로 보존하고 후보는 다시 측정·계산하세요." : "현재 Recipe·가공 회차로 복귀했습니다. 달라진 기준의 옛 측정·후보는 자동 재사용하지 않으며 이전 자동 보관 파일은 보존합니다." |
| 981 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReturnToPreviousWorkspace"]
 N0["L890 if"]
 M -->|포함| N0
 N1["L898 try"]
 M -->|포함| N1
 N2["L901 if"]
 N1 -->|포함| N2
 N3["L904 catch"]
 N1 -->|포함| N3
 N4["L908 try"]
 N3 -->|포함| N4
 N5["L910 if"]
 N4 -->|포함| N5
 N6["L918 catch"]
 N4 -->|포함| N6
 N7["L918 if"]
 N4 -->|포함| N7
 N8["L926 if"]
 M -->|포함| N8
 N9["L927 else"]
 N8 -->|포함| N9
 N10["L931 if"]
 N9 -->|포함| N10
 N11["L950 if"]
 N9 -->|포함| N11
 N12["L955 try"]
 N11 -->|포함| N12
 N13["L961 catch"]
 N12 -->|포함| N13
 N14["L970 if"]
 M -->|포함| N14
 N15["L971 foreach"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SameFrame` · L984–985

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:984–985](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L984-L985)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:901–901](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L901-L901) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:921–921](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L921-L921) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:950–950](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L950-L950) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1051–1051](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1051-L1051) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1055–1055](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1055-L1055) | SameFrame | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReconcileDisplayedImports` · L987–1000

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:987–1000](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L987-L1000)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:969–969](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L969-L969) | ReconcileDisplayedImports | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1104–1104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1104-L1104) | ReconcileDisplayedImports | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 989 | next.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 990 | new Dictionary<string, CManualInspectionImportedResult> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 991 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 993 | incoming.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 993 | next.ImportedResults.TryGetValue | unresolved | None |
| 997 | _displayedImports.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionImportedResult) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 989 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 989 | local-declaration | 지역 변수를 선언합니다: var incoming = next.Points.ToDictionary(p => p.Key, StringComparer.Ordinal); |
| 989 | variable-initializer | 변수의 초기값을 지정합니다: incoming = next.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 990 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |
| 990 | local-declaration | 지역 변수를 선언합니다: var reconciled = new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal); |
| 990 | variable-initializer | 변수의 초기값을 지정합니다: reconciled = new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => p.Source == "IMPORTED" && p.ProxySource is null) |
| 991 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in _engine.Points.Where(p => p.Source == "IMPORTED" && p.ProxySource is null)) |
| 993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: incoming.TryGetValue(point.Key, out var fresh) |
| 993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ImportedResults.TryGetValue(point.Key, out var metadata) |
| 993 | if | 조건에 따라 분기합니다: if (incoming.TryGetValue(point.Key, out var fresh) && next.ImportedResults.TryGetValue(point.Key, out var metadata) && point.Judge == fresh.Judge && point.ErrorXUm == fresh.ErrorXUm && point.ErrorYUm == fresh.ErrorYUm && poi…) |
| 996 | assignment | 값을 대상에 대입합니다: reconciled[point.Key] = metadata |
| 997 | assignment | 값을 대상에 대입합니다: reconciled[point.Key] = kept |
| 997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.TryGetValue(point.Key, out var kept) |
| 997 | else | 앞 조건이 거짓인 경로입니다: else |
| 997 | if | 조건에 따라 분기합니다: if (_displayedImports.TryGetValue(point.Key, out var kept)) |
| 999 | assignment | 값을 대상에 대입합니다: _displayedImports = reconciled |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReconcileDisplayedImports"]
 N0["L991 foreach"]
 M -->|포함| N0
 N1["L993 if"]
 N0 -->|포함| N1
 N2["L997 else"]
 N1 -->|포함| N2
 N3["L997 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExpandSession` · L1003–1020

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1003–1020](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1003-L1020)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:957–957](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L957-L957) | ExpandSession | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1088–1088](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1088-L1088) | ExpandSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1005 | session.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1006 | next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1006 | next.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1006 | existing.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ContainsKey(string) |
| 1017 | session.Points.Concat(added).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1017 | session.Points.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Concat<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1017 | Extend | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1008 |
| 1018 | session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>() |
| 1018 | session.Revisions.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>) |
| 1018 | Extend | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1008 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 1005 | local-declaration | 지역 변수를 선언합니다: var existing = session.Points.ToDictionary(p => p.Key, StringComparer.Ordinal); |
| 1005 | variable-initializer | 변수의 초기값을 지정합니다: existing = session.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 1006 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray() |
| 1006 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Where(p => !existing.ContainsKey(p.Key)) |
| 1006 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: existing.ContainsKey(p.Key) |
| 1006 | local-declaration | 지역 변수를 선언합니다: var added = next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray(); |
| 1006 | variable-initializer | 변수의 초기값을 지정합니다: added = next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray() |
| 1007 | if | 조건에 따라 분기합니다: if (added.Length == 0) |
| 1007 | return | 호출자에게 값 또는 제어를 반환합니다: return session; |
| 1015 | return | 호출자에게 값 또는 제어를 반환합니다: return session with { Points = session.Points.Concat(added).ToArray(), ActiveValuesByPointKey = Extend(session.ActiveValuesByPointKey), Revisions = session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKe |
| 1017 | assignment | 값을 대상에 대입합니다: Points = session.Points.Concat(added).ToArray() |
| 1017 | assignment | 값을 대상에 대입합니다: ActiveValuesByPointKey = Extend(session.ActiveValuesByPointKey) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Concat(added).ToArray() |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Concat(added) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Extend(session.ActiveValuesByPointKey) |
| 1018 | assignment | 값을 대상에 대입합니다: Revisions = session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }).ToArray() |
| 1018 | assignment | 값을 대상에 대입합니다: ValuesByPointKey = Extend(r.ValuesByPointKey) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }).ToArray() |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Extend(r.ValuesByPointKey) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExpandSession"]
 N0["L1007 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Extend` · L1008–1014

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1008–1014](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1008-L1014)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1017–1017](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1017-L1017) | Extend | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1018–1018](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1018-L1018) | Extend | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1010 | values.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1011 | session.Points.GroupBy(p => p.OffsetKey).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.ToDictionary<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, string>, System.Func<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1011 | session.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1011 | g.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1012 | byOffset.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.ToDictionary(p => p.Key, p => p.Value, StringComparer.Ordinal) |
| 1010 | local-declaration | 지역 변수를 선언합니다: var result = values.ToDictionary(p => p.Key, p => p.Value, StringComparer.Ordinal); |
| 1010 | variable-initializer | 변수의 초기값을 지정합니다: result = values.ToDictionary(p => p.Key, p => p.Value, StringComparer.Ordinal) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.GroupBy(p => p.OffsetKey).ToDictionary(g => g.Key, g => values[g.First().Key], StringComparer.Ordinal) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.GroupBy(p => p.OffsetKey) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |
| 1011 | local-declaration | 지역 변수를 선언합니다: var byOffset = session.Points.GroupBy(p => p.OffsetKey).ToDictionary(g => g.Key, g => values[g.First().Key], StringComparer.Ordinal); |
| 1011 | variable-initializer | 변수의 초기값을 지정합니다: byOffset = session.Points.GroupBy(p => p.OffsetKey).ToDictionary(g => g.Key, g => values[g.First().Key], StringComparer.Ordinal) |
| 1012 | assignment | 값을 대상에 대입합니다: result[point.Key] = byOffset.GetValueOrDefault(point.OffsetKey, next.Values[point.Key]) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byOffset.GetValueOrDefault(point.OffsetKey, next.Values[point.Key]) |
| 1012 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in added) |
| 1013 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Extend"]
 N0["L1012 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Current` · L1022–1033

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022–1033](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1022-L1033)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:542–542](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L542-L542) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:597–597](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L597-L597) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:612–612](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L612-L612) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:614–614](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L614-L614) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:649–649](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L649-L649) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:651–651](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L651-L651) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:664–664](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L664-L664) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1114–1114](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1114-L1114) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1253–1253](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1253-L1253) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1280–1280](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1280-L1280) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1306–1306](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1306-L1306) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1330–1330](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1330-L1330) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1360–1360](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1360-L1360) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1411–1411](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1411-L1411) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1458–1458](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1458-L1458) | Current | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1024 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1025 | _backend.GuardOperation | candidate | OverloadResolutionFailure |
| 1026 | ReconnectEditableSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1035 |
| 1027 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |
| 1030 | ReconnectEditableSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1035 |
| 1031 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1024 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 Recipe를 불러오세요.") |
| 1024 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1024 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 Recipe를 불러오세요."); |
| 1025 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.GuardOperation() |
| 1026 | await | 비동기 완료를 기다립니다: await ReconnectEditableSource(token) |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconnectEditableSource(token) |
| 1026 | if | 조건에 따라 분기합니다: if (_source.ReadOnly &#124;&#124; _engine.Context?.LineageValid==false) |
| 1027 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source!, token) |
| 1027 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source!, token) |
| 1027 | try | 예외 처리 범위입니다: try |
| 1028 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) when (!_engine.HasPendingOffsetEdit) |
| 1030 | await | 비동기 완료를 기다립니다: await ReconnectEditableSource(token) |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconnectEditableSource(token) |
| 1031 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source!,token) |
| 1031 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source!,token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Current"]
 N0["L1024 if"]
 M -->|포함| N0
 N1["L1026 if"]
 M -->|포함| N1
 N2["L1027 try"]
 M -->|포함| N2
 N3["L1028 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReconnectEditableSource` · L1035–1110

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1035–1110](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1035-L1110)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1026–1026](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1026-L1026) | ReconnectEditableSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1030–1030](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1030-L1030) | ReconnectEditableSource | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1037 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 1041 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 1042 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1047 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 1051 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:984 |
| 1052 | old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 1052 | old.Points.Select(p=>p.Key).Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1052 | old.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1052 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1053 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 1053 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1053 | old.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1053 | old.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1054 | next.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1055 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:984 |
| 1057 | old.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1057 | geometry.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 1060 | SessionPathFor | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1755 |
| 1061 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 1061 | ArchiveCheckpoint | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveCheckpoint(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1758 |
| 1065 | _engine.ConfirmEditableMeasurementContext | candidate | OverloadResolutionFailure |
| 1070 | Path.Combine | candidate | OverloadResolutionFailure |
| 1071 | BundleWithSession | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.BundleWithSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1690 |
| 1072 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 1074 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 1074 | SessionDigest | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionDigest(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1720 |
| 1075 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1075 | WriteSessionFile | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.WriteSessionFile(string, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1730 |
| 1078 | next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1078 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1079 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 1080 | replacement.Load | candidate | OverloadResolutionFailure |
| 1081 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1085 | ReadSessionFileAsync | resolved | System.Threading.Tasks.Task<(byte[] Bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Bundle)> Drilling.UI.Menu.Menus.CManualInspectionController.ReadSessionFileAsync(string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1694 |
| 1087 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1088 | replacement.RestoreSession | candidate | OverloadResolutionFailure |
| 1088 | ExpandSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1003 |
| 1089 | replacement.ConfirmEditableMeasurementContext | candidate | OverloadResolutionFailure |
| 1090 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1746 |
| 1096 | replacement.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1452 |
| 1096 | old.ConsumedMeasurementHistory.Select | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, System.Collections.Generic.KeyValuePair<string, string>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, System.Collections.Generic.KeyValuePair<string, string>>) |
| 1096 | new KeyValuePair<string,string> | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 1097 | replacement.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1452 |
| 1100 | connected.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 1102 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1687 |
| 1104 | ReconcileDisplayedImports | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:987 |
| 1108 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |
| 1109 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1037 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 1037 | local-declaration | 지역 변수를 선언합니다: var before=_source!; |
| 1037 | local-declaration | 지역 변수를 선언합니다: var old=_engine.CaptureSession(); |
| 1037 | variable-initializer | 변수의 초기값을 지정합니다: before=_source! |
| 1037 | variable-initializer | 변수의 초기값을 지정합니다: old=_engine.CaptureSession() |
| 1038 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?before.SourcePath:null |
| 1038 | local-declaration | 지역 변수를 선언합니다: var path=_explicitResultView?before.SourcePath:null; |
| 1038 | variable-initializer | 변수의 초기값을 지정합니다: path=_explicitResultView?before.SourcePath:null |
| 1039 | local-declaration | 지역 변수를 선언합니다: var nextExplicitResultView=_explicitResultView; |
| 1039 | variable-initializer | 변수의 초기값을 지정합니다: nextExplicitResultView=_explicitResultView |
| 1040 | local-declaration | 지역 변수를 선언합니다: CManualInspectionSource next; |
| 1041 | assignment | 값을 대상에 대입합니다: next=await _backend.LoadAsync(path,token) |
| 1041 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(path,token) |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(path,token) |
| 1041 | try | 예외 처리 범위입니다: try |
| 1042 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 1042 | catch | 지정 예외를 처리합니다: catch (Exception error) when (!string.IsNullOrWhiteSpace(path) && error is InvalidOperationException or IOException or UnauthorizedAccessException or JsonException or FormatException) |
| 1047 | assignment | 값을 대상에 대입합니다: next=await _backend.LoadAsync(null,token) |
| 1047 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(null,token) |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(null,token) |
| 1048 | assignment | 값을 대상에 대입합니다: next=next with { SourcePath=before.SourcePath } |
| 1048 | assignment | 값을 대상에 대입합니다: SourcePath=before.SourcePath |
| 1048 | if | 조건에 따라 분기합니다: if (next.Context.RecipeId==before.Context.RecipeId) |
| 1049 | assignment | 값을 대상에 대입합니다: nextExplicitResultView=false |
| 1049 | else | 앞 조건이 거짓인 경로입니다: else |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(before.Context,next.Context) |
| 1051 | local-declaration | 지역 변수를 선언합니다: var same=SameFrame(before.Context,next.Context); |
| 1051 | variable-initializer | 변수의 초기값을 지정합니다: same=SameFrame(before.Context,next.Context) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any() |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p.Key) |
| 1052 | if | 조건에 따라 분기합니다: if (same && old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any()) |
| 1053 | assignment | 값을 대상에 대입합니다: next=await _backend.LoadAsync(string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path,token,old.Points.Select(p=>p.Key).ToArray()) |
| 1053 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path,token,old.Points.Select(p=>p.Key).ToArray()) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path,token,old.Points.Select(p=>p.Key).ToArray()) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(next.Context.SourceResultPath) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key).ToArray() |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key) |
| 1053 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path |
| 1054 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 1054 | local-declaration | 지역 변수를 선언합니다: var geometry=next.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal); |
| 1054 | variable-initializer | 변수의 초기값을 지정합니다: geometry=next.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(before.Context,next.Context) |
| 1055 | assignment | 값을 대상에 대입합니다: same=SameFrame(before.Context,next.Context) && old.Points.Count==next.Points.Count && old.Points.All(p=>geometry.TryGetValue(p.Key,out var n) && n.CellNo==p.CellNo && n.HeadNo==p.HeadNo && n.ShotNo==p.ShotNo && n.BeamNo==p.BeamNo  |
| 1057 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.TryGetValue(p.Key,out var n) |
| 1057 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.All(p=>geometry.TryGetValue(p.Key,out var n) && n.CellNo==p.CellNo && n.HeadNo==p.HeadNo && n.ShotNo==p.ShotNo && n.BeamNo==p.BeamNo && n.Masked==p.Masked && n.XMm==p.XMm && n.YMm==p.YMm) |
| 1059 | assignment | 값을 대상에 대입합니다: LineageValid=true |
| 1059 | local-declaration | 지역 변수를 선언합니다: var context=next.Context with { LineageValid=true }; |
| 1059 | variable-initializer | 변수의 초기값을 지정합니다: context=next.Context with { LineageValid=true } |
| 1060 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPathFor(context,nextExplicitResultView?next.SourcePath:null) |
| 1060 | conditional-expression | 조건에 따라 결과식을 선택합니다: nextExplicitResultView?next.SourcePath:null |
| 1060 | local-declaration | 지역 변수를 선언합니다: var nextCheckpoint=SessionPathFor(context,nextExplicitResultView?next.SourcePath:null); |
| 1060 | variable-initializer | 변수의 초기값을 지정합니다: nextCheckpoint=SessionPathFor(context,nextExplicitResultView?next.SourcePath:null) |
| 1061 | await | 비동기 완료를 기다립니다: await Task.Run(() => ArchiveCheckpoint(nextCheckpoint)) |
| 1061 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => ArchiveCheckpoint(nextCheckpoint)) |
| 1061 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArchiveCheckpoint(nextCheckpoint) |
| 1062 | local-declaration | 지역 변수를 선언합니다: var connected=_engine; |
| 1062 | variable-initializer | 변수의 초기값을 지정합니다: connected=_engine |
| 1063 | if | 조건에 따라 분기합니다: if (same) |
| 1065 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ConfirmEditableMeasurementContext(context,next.StoredInitializedOffsetKeys) |
| 1067 | else | 앞 조건이 거짓인 경로입니다: else |
| 1070 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory, "Recovery") |
| 1070 | local-declaration | 지역 변수를 선언합니다: var recoveryDirectory = Path.Combine(_backend.StateDirectory, "Recovery"); |
| 1070 | variable-initializer | 변수의 초기값을 지정합니다: recoveryDirectory = Path.Combine(_backend.StateDirectory, "Recovery") |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BundleWithSession(old) |
| 1071 | local-declaration | 지역 변수를 선언합니다: var captured = BundleWithSession(old); |
| 1071 | variable-initializer | 변수의 초기값을 지정합니다: captured = BundleWithSession(old) |
| 1072 | await | 비동기 완료를 기다립니다: await Task.Run(() => { var recovery = Path.Combine(recoveryDirectory, SessionDigest(old) + ".json"); if (!System.IO.File.Exists(recovery)) WriteSessionFile(recovery, captured, JsonOptions); }) |
| 1072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { var recovery = Path.Combine(recoveryDirectory, SessionDigest(old) + ".json"); if (!System.IO.File.Exists(recovery)) WriteSessionFile(recovery, captured, JsonOptions); }) |
| 1074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(recoveryDirectory, SessionDigest(old) + ".json") |
| 1074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionDigest(old) |
| 1074 | local-declaration | 지역 변수를 선언합니다: var recovery = Path.Combine(recoveryDirectory, SessionDigest(old) + ".json"); |
| 1074 | variable-initializer | 변수의 초기값을 지정합니다: recovery = Path.Combine(recoveryDirectory, SessionDigest(old) + ".json") |
| 1075 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(recovery) |
| 1075 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteSessionFile(recovery, captured, JsonOptions) |
| 1075 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(recovery)) |
| 1077 | local-declaration | 지역 변수를 선언합니다: var trusted=next.Context.LineageValid && !next.ReadOnly; |
| 1077 | variable-initializer | 변수의 초기값을 지정합니다: trusted=next.Context.LineageValid && !next.ReadOnly |
| 1078 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 1078 | assignment | 값을 대상에 대입합니다: ProxySource=null |
| 1078 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 1078 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray() |
| 1078 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }) |
| 1078 | conditional-expression | 조건에 따라 결과식을 선택합니다: trusted?next.Points:next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray() |
| 1078 | local-declaration | 지역 변수를 선언합니다: var points=trusted?next.Points:next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray(); |
| 1078 | variable-initializer | 변수의 초기값을 지정합니다: points=trusted?next.Points:next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray() |
| 1079 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 1079 | local-declaration | 지역 변수를 선언합니다: var replacement=new CManualInspectionWorkspace(); |
| 1079 | variable-initializer | 변수의 초기값을 지정합니다: replacement=new CManualInspectionWorkspace() |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.Load(context,points,next.Values,next.Limits,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(nextCheckpoint) |
| 1081 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(nextCheckpoint)) |
| 1083 | try | 예외 처리 범위입니다: try |
| 1085 | await | 비동기 완료를 기다립니다: await ReadSessionFileAsync(nextCheckpoint, token) |
| 1085 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSessionFileAsync(nextCheckpoint, token) |
| 1085 | local-declaration | 지역 변수를 선언합니다: var saved = (await ReadSessionFileAsync(nextCheckpoint, token)).Bundle; |
| 1085 | variable-initializer | 변수의 초기값을 지정합니다: saved = (await ReadSessionFileAsync(nextCheckpoint, token)).Bundle |
| 1086 | if | 조건에 따라 분기합니다: if (saved is null &#124;&#124; saved.SchemaVersion!=1 &#124;&#124; saved.Simulation!=(_backend is CManualInspectionReplayBackend)) |
| 1087 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("이전 작업 형식 또는 실행 모드가 다릅니다.") |
| 1087 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("이전 작업 형식 또는 실행 모드가 다릅니다."); |
| 1088 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.RestoreSession(ExpandSession(saved.Session,next),context,points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 1088 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(saved.Session,next) |
| 1089 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.ConfirmEditableMeasurementContext(context,next.StoredInitializedOffsetKeys) |
| 1090 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(saved) |
| 1092 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 1092 | throw | 예외를 발생/전달합니다: throw; |
| 1093 | catch | 지정 예외를 처리합니다: catch (Exception error) when (error is JsonException or InvalidOperationException or InvalidDataException or IOException or ArgumentException) |
| 1094 | assignment | 값을 대상에 대입합니다: _persistence="이전 작업 원문은 Recovery에 보존 · 현재 기준으로 새 측정 가능 · "+error.Message |
| 1096 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.SeedConsumedMeasurements(old.ConsumedMeasurementHistory.Select(v=>new KeyValuePair<string,string>(v.Key,v.Token))) |
| 1096 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.ConsumedMeasurementHistory.Select(v=>new KeyValuePair<string,string>(v.Key,v.Token)) |
| 1096 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyValuePair<string,string>(v.Key,v.Token) |
| 1097 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.SeedConsumedMeasurements(old.AppliedMeasurements) |
| 1098 | assignment | 값을 대상에 대입합니다: connected=replacement |
| 1100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: connected.SeedConsumedMeasurements(_backend.ConsumedMeasurements) |
| 1101 | assignment | 값을 대상에 대입합니다: _engine=connected |
| 1101 | assignment | 값을 대상에 대입합니다: _source=next with { Context=context,ReadOnly=false } |
| 1101 | assignment | 값을 대상에 대입합니다: Context=context |
| 1101 | assignment | 값을 대상에 대입합니다: ReadOnly=false |
| 1102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 1102 | if | 조건에 따라 분기합니다: if (!same) |
| 1103 | assignment | 값을 대상에 대입합니다: _explicitResultView=nextExplicitResultView |
| 1104 | assignment | 값을 대상에 대입합니다: _stageX=_stageY=double.NaN |
| 1104 | assignment | 값을 대상에 대입합니다: _stageY=double.NaN |
| 1104 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(_source!) |
| 1105 | assignment | 값을 대상에 대입합니다: _synchronizationText="현재 모델 기준 재연결 · 이전 출처는 보존하며 새 측정 가능합니다." |
| 1106 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 1107 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 1107 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="새 작업 기준의 최종 저장 보정 확인 중" |
| 1107 | if | 조건에 따라 분기합니다: if (!same) |
| 1108 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 1108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 1109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("모델·가공 회차·좌표 또는 활성 Offset이 바뀌어 새 기준으로 연결했습니다. 대상을 다시 확인하고 측정하세요.") |
| 1109 | if | 조건에 따라 분기합니다: if (!same) |
| 1109 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("모델·가공 회차·좌표 또는 활성 Offset이 바뀌어 새 기준으로 연결했습니다. 대상을 다시 확인하고 측정하세요."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReconnectEditableSource"]
 N0["L1041 try"]
 M -->|포함| N0
 N1["L1042 catch"]
 N0 -->|포함| N1
 N2["L1048 if"]
 N1 -->|포함| N2
 N3["L1049 else"]
 N2 -->|포함| N3
 N4["L1052 if"]
 M -->|포함| N4
 N5["L1063 if"]
 M -->|포함| N5
 N6["L1067 else"]
 N5 -->|포함| N6
 N7["L1075 if"]
 N6 -->|포함| N7
 N8["L1081 if"]
 N6 -->|포함| N8
 N9["L1083 try"]
 N8 -->|포함| N9
 N10["L1086 if"]
 N9 -->|포함| N10
 N11["L1092 catch"]
 N9 -->|포함| N11
 N12["L1093 catch"]
 N9 -->|포함| N12
 N13["L1102 if"]
 M -->|포함| N13
 N14["L1107 if"]
 M -->|포함| N14
 N15["L1109 if"]
 M -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Run` · L1112–1212

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1112–1212](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1112-L1212)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:678–678](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L678-L678) | Run | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1114 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 1116 | .RemainingKeys.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1116 | request.Keys.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1117 | request.MeasurementMode.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1121 | keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row, int BeamNo)>.ToHashSet<(int CellNo, int HeadNo, int Row, int BeamNo)>() |
| 1121 | keys.Select(_engine.GetPoint).Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, (int CellNo, int HeadNo, int Row, int BeamNo)>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, (int CellNo, int HeadNo, int Row, int BeamNo)>) |
| 1121 | keys.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1122 | _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1122 | _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1122 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1122 | groups.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row, int BeamNo)>.Contains((int CellNo, int HeadNo, int Row, int BeamNo)) |
| 1125 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1132 | _engine.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1334 |
| 1132 | _engine.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1315 |
| 1139 | replay.Configure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Configure(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:30 |
| 1141 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 1142 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |
| 1142 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 1171 | _backend.ExecuteFlyingAsync | candidate | OverloadResolutionFailure |
| 1174 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1181 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 1183 | _backend.ExecutePointAsync | candidate | OverloadResolutionFailure |
| 1185 | _engine.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1353 |
| 1186 | PublishProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1853 |
| 1188 | Received | candidate | OverloadResolutionFailure |
| 1189 | FlushDueCheckpointAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1799 |
| 1191 | _engine.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1371 |
| 1193 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1198 | _engine.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1371 |
| 1203 | FlushDueCheckpointAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1799 |
| 1209 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1114 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1115 | local-declaration | 지역 변수를 선언합니다: var retry = action == EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining; |
| 1115 | variable-initializer | 변수의 초기값을 지정합니다: retry = action == EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .RemainingKeys.ToArray() |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.ToArray() |
| 1116 | conditional-expression | 조건에 따라 결과식을 선택합니다: retry ? _engine.Operation?.RemainingKeys.ToArray() ?? [] : request.Keys.ToArray() |
| 1116 | local-declaration | 지역 변수를 선언합니다: var keys = retry ? _engine.Operation?.RemainingKeys.ToArray() ?? [] : request.Keys.ToArray(); |
| 1116 | variable-initializer | 변수의 초기값을 지정합니다: keys = retry ? _engine.Operation?.RemainingKeys.ToArray() ?? [] : request.Keys.ToArray() |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.MeasurementMode.Equals("FLYING", StringComparison.OrdinalIgnoreCase) |
| 1117 | local-declaration | 지역 변수를 선언합니다: var flying = !retry && request.MeasurementMode.Equals("FLYING", StringComparison.OrdinalIgnoreCase) && action != EN_MANUAL_INSPECTION_UI_ACTION.Move && action != EN_MANUAL_INSPECTION_UI_ACTION.Measure; |
| 1117 | variable-initializer | 변수의 초기값을 지정합니다: flying = !retry && request.MeasurementMode.Equals("FLYING", StringComparison.OrdinalIgnoreCase) && action != EN_MANUAL_INSPECTION_UI_ACTION.Move && action != EN_MANUAL_INSPECTION_UI_ACTION.Measure |
| 1119 | if | 조건에 따라 분기합니다: if (flying) |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet() |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)) |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(_engine.GetPoint) |
| 1121 | local-declaration | 지역 변수를 선언합니다: var groups = keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet(); |
| 1121 | variable-initializer | 변수의 초기값을 지정합니다: groups = keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet() |
| 1122 | assignment | 값을 대상에 대입합니다: keys = _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray() |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray() |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key) |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))) |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo)) |
| 1124 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && keys.Length != 1) |
| 1125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 위치 측정은 확인된 한 위치에서만 실행합니다.") |
| 1125 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 위치 측정은 확인된 한 위치에서만 실행합니다."); |
| 1126 | conditional-expression | 조건에 따라 결과식을 선택합니다: retry ? EN_MANUAL_OPERATION_KIND.MoveMeasure : action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flying ? EN_MANU |
| 1126 | local-declaration | 지역 변수를 선언합니다: var kind = retry ? EN_MANUAL_OPERATION_KIND.MoveMeasure : action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flyin |
| 1126 | switch-expression | 값별 결과식을 선택합니다: action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flying ? EN_MANUAL_OPERATION_KIND.Flying : EN_MANUAL_OPERATION_ |
| 1126 | variable-initializer | 변수의 초기값을 지정합니다: kind = retry ? EN_MANUAL_OPERATION_KIND.MoveMeasure : action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flying ?  |
| 1130 | conditional-expression | 조건에 따라 결과식을 선택합니다: flying ? EN_MANUAL_OPERATION_KIND.Flying : EN_MANUAL_OPERATION_KIND.MoveMeasure |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BeginOperation(_engine.PreviewOperation(kind, keys, retry)) |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewOperation(kind, keys, retry) |
| 1132 | local-declaration | 지역 변수를 선언합니다: var operation = _engine.BeginOperation(_engine.PreviewOperation(kind, keys, retry)); |
| 1132 | variable-initializer | 변수의 초기값을 지정합니다: operation = _engine.BeginOperation(_engine.PreviewOperation(kind, keys, retry)) |
| 1133 | assignment | 값을 대상에 대입합니다: _hasProgressTimestamp = false |
| 1133 | assignment | 값을 대상에 대입합니다: _pendingPointPublication = false |
| 1134 | assignment | 값을 대상에 대입합니다: _isMeasurementInProgress = kind != EN_MANUAL_OPERATION_KIND.Move |
| 1135 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = null |
| 1136 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = [] |
| 1137 | try | 예외 처리 범위입니다: try |
| 1139 | assignment | 값을 대상에 대입합니다: Keys = keys |
| 1139 | assignment | 값을 대상에 대입합니다: Fault = retry ? "NONE" : request.Fault |
| 1139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replay.Configure(request with { Keys = keys, Fault = retry ? "NONE" : request.Fault }) |
| 1139 | conditional-expression | 조건에 따라 결과식을 선택합니다: retry ? "NONE" : request.Fault |
| 1139 | if | 조건에 따라 분기합니다: if (_backend is CManualInspectionReplayBackend replay) |
| 1140 | assignment | 값을 대상에 대입합니다: _status = $"{kind} · {operation.Keys.Count:N0}점 · 완료 후 정리 확인까지 탭을 잠급니다." |
| 1141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING",kind==EN_MANUAL_OPERATION_KIND.Move?"이동 준비 중":"측정 준비 중",publish:false) |
| 1141 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING" |
| 1141 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind==EN_MANUAL_OPERATION_KIND.Move?"이동 준비 중":"측정 준비 중" |
| 1142 | assignment | 값을 대상에 대입합니다: _checkpointDue=false |
| 1142 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 1171 | await | 비동기 완료를 기다립니다: await _backend.ExecuteFlyingAsync(_source!, keys, Received, Progress, ActiveTargets,FlushDueCheckpointAsync, token) |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExecuteFlyingAsync(_source!, keys, Received, Progress, ActiveTargets,FlushDueCheckpointAsync, token) |
| 1171 | if | 조건에 따라 분기합니다: if (flying) |
| 1172 | else | 앞 조건이 거짓인 경로입니다: else |
| 1172 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in operation.Keys) |
| 1174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1175 | if | 조건에 따라 분기합니다: if (_isMeasurementInProgress) |
| 1177 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = key |
| 1178 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = [key] |
| 1181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 1183 | await | 비동기 완료를 기다립니다: await _backend.ExecutePointAsync(_source!, key, kind, Progress, token) |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExecutePointAsync(_source!, key, kind, Progress, token) |
| 1183 | local-declaration | 지역 변수를 선언합니다: var value = await _backend.ExecutePointAsync(_source!, key, kind, Progress, token); |
| 1183 | variable-initializer | 변수의 초기값을 지정합니다: value = await _backend.ExecutePointAsync(_source!, key, kind, Progress, token) |
| 1184 | if | 조건에 따라 분기합니다: if (kind == EN_MANUAL_OPERATION_KIND.Move) |
| 1185 | assignment | 값을 대상에 대입합니다: _stageX = value.ReviewXmm |
| 1185 | assignment | 값을 대상에 대입합니다: _stageY = value.StageYmm |
| 1185 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=key |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MarkOperationPointCompleted(operation.Id, key) |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishProgress(pointsChanged: false, force: _engine.Operation!.CompletedKeys.Count == 1 &#124;&#124; _engine.Operation.CompletedKeys.Count == operation.Keys.Count) |
| 1188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Received(value) |
| 1188 | else | 앞 조건이 거짓인 경로입니다: else |
| 1189 | await | 비동기 완료를 기다립니다: await FlushDueCheckpointAsync(CancellationToken.None) |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushDueCheckpointAsync(CancellationToken.None) |
| 1191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CompleteOperation(operation.Id) |
| 1191 | local-declaration | 지역 변수를 선언합니다: var completed = _engine.CompleteOperation(operation.Id); |
| 1191 | variable-initializer | 변수의 초기값을 지정합니다: completed = _engine.CompleteOperation(operation.Id) |
| 1192 | assignment | 값을 대상에 대입합니다: _status = "측정/이동 완료 · 보정 저장 없음 · 필요할 때 일괄 보정을 사용하세요." + (completed.Errors.Count > 0 ? "\n" + string.Join("\n", completed.Errors) : "") |
| 1193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", completed.Errors) |
| 1193 | conditional-expression | 조건에 따라 결과식을 선택합니다: completed.Errors.Count > 0 ? "\n" + string.Join("\n", completed.Errors) : "" |
| 1195 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 1197 | if | 조건에 따라 분기합니다: if (_engine.Operation?.State == EN_MANUAL_OPERATION_STATE.Running) |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CompleteOperation(operation.Id, e is OperationCanceledException ? EN_MANUAL_OPERATION_STATE.Stopped : EN_MANUAL_OPERATION_STATE.Error, e.Message) |
| 1198 | conditional-expression | 조건에 따라 결과식을 선택합니다: e is OperationCanceledException ? EN_MANUAL_OPERATION_STATE.Stopped : EN_MANUAL_OPERATION_STATE.Error |
| 1199 | throw | 예외를 발생/전달합니다: throw; |
| 1201 | finally | 종료 정리 구간입니다: finally |
| 1203 | await | 비동기 완료를 기다립니다: await FlushDueCheckpointAsync(CancellationToken.None) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushDueCheckpointAsync(CancellationToken.None) |
| 1203 | try | 예외 처리 범위입니다: try |
| 1204 | finally | 종료 정리 구간입니다: finally |
| 1206 | assignment | 값을 대상에 대입합니다: _isMeasurementInProgress = false |
| 1207 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = null |
| 1208 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = [] |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Run"]
 N0["L1119 if"]
 M -->|포함| N0
 N1["L1124 if"]
 M -->|포함| N1
 N2["L1126 switch-expression"]
 M -->|포함| N2
 N3["L1137 try"]
 M -->|포함| N3
 N4["L1139 if"]
 N3 -->|포함| N4
 N5["L1171 if"]
 N3 -->|포함| N5
 N6["L1172 else"]
 N5 -->|포함| N6
 N7["L1172 foreach"]
 N5 -->|포함| N7
 N8["L1175 if"]
 N6 -->|포함| N8
 N9["L1184 if"]
 N6 -->|포함| N9
 N10["L1188 else"]
 N9 -->|포함| N10
 N11["L1195 catch"]
 N3 -->|포함| N11
 N12["L1197 if"]
 N11 -->|포함| N12
 N13["L1201 finally"]
 N3 -->|포함| N13
 N14["L1203 try"]
 N13 -->|포함| N14
 N15["L1204 finally"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Received` · L1143–1158

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1143–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1143-L1158)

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
| 1143 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2055 |
| 1145 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1146 | _engine.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:249 |
| 1148 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1148 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1148 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1148 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1148 | CManualInspectionUiPoint.Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:128 |
| 1150 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1151 | _engine.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1353 |
| 1154 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 1155 | PublishProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1853 |
| 1157 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { token.ThrowIfCancellationRequested(); _engine.RecordMeasurement(value.Key, value.Measurement, operation.Id); _lastMeasuredPointKey=value.Key; _measurementSequence++; _lastMeasurementText=$"{_engine.GetPoint(… |
| 1145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RecordMeasurement(value.Key, value.Measurement, operation.Id) |
| 1147 | assignment | 값을 대상에 대입합니다: _lastMeasuredPointKey=value.Key |
| 1148 | assignment | 값을 대상에 대입합니다: _lastMeasurementText=$"{_engine.GetPoint(value.Key).CellNo} Cell · H{_engine.GetPoint(value.Key).HeadNo:00} · S{_engine.GetPoint(value.Key).ShotNo} · B{_engine.GetPoint(value.Key).BeamNo} · {value.Measurement.Judge} · ΔX/Y {CManua |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(value.Measurement.ErrorXUm,value.Measurement.ErrorYUm) |
| 1149 | if | 조건에 따라 분기합니다: if (value.Measurement.Judge is not ("OK" or "NG")) |
| 1150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{value.Key}: 유효한 측정 응답이 없습니다.") |
| 1150 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{value.Key}: 유효한 측정 응답이 없습니다."); |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MarkOperationPointCompleted(operation.Id, value.Key) |
| 1152 | assignment | 값을 대상에 대입합니다: _stageX = value.ReviewXmm |
| 1152 | assignment | 값을 대상에 대입합니다: _stageY = value.StageYmm |
| 1152 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=value.Key |
| 1153 | assignment | 값을 대상에 대입합니다: _status = $"{_engine.Operation!.CompletedKeys.Count:N0} / {operation.Keys.Count:N0}점 · {value.Key} · {value.Measurement.Judge}" |
| 1154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("MEASURING",_engine.Operation.CompletedKeys.Count==operation.Keys.Count?"측정 결과 수신 · 정리 중":_status,indeterminate:false,publish:false) |
| 1154 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.Operation.CompletedKeys.Count==operation.Keys.Count?"측정 결과 수신 · 정리 중":_status |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishProgress(pointsChanged: true, force: _engine.Operation.CompletedKeys.Count == 1 &#124;&#124; _engine.Operation.CompletedKeys.Count == operation.Keys.Count) |
| 1157 | assignment | 값을 대상에 대입합니다: _checkpointDue=true |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 1157 | if | 조건에 따라 분기합니다: if (DateTimeOffset.UtcNow - _lastCheckpoint > TimeSpan.FromSeconds(2)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Received"]
 N0["L1149 if"]
 M -->|포함| N0
 N1["L1157 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Progress` · L1159–1160

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1159–1160](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1159-L1160)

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
| 1159 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2055 |
| 1159 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 1160 | PublishProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1853 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1159 | assignment | 값을 대상에 대입합니다: _status = text |
| 1159 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING" |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { _status = text;SetProgress(kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING",text, indeterminate:operation.Keys.Count==1,publish:false);PublishProgress(pointsChanged: false); }) |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING",text, indeterminate:operation.Keys.Count==1,publish:false) |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishProgress(pointsChanged: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ActiveTargets` · L1161–1170

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1161–1170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1161-L1170)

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
| 1161 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2055 |
| 1164 | active.Distinct(StringComparer.Ordinal).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1164 | active.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1165 | current.Except(operation.Keys,StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 1165 | current.Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1166 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1169 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { if (_engine.Operation?.Id != operation.Id &#124;&#124; !_isMeasurementInProgress) return; var current = active.Distinct(StringComparer.Ordinal).ToArray(); if (current.Except(operation.Keys,StringComparer.Ordinal).Any(… |
| 1163 | if | 조건에 따라 분기합니다: if (_engine.Operation?.Id != operation.Id &#124;&#124; !_isMeasurementInProgress) |
| 1163 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Distinct(StringComparer.Ordinal).ToArray() |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Distinct(StringComparer.Ordinal) |
| 1164 | local-declaration | 지역 변수를 선언합니다: var current = active.Distinct(StringComparer.Ordinal).ToArray(); |
| 1164 | variable-initializer | 변수의 초기값을 지정합니다: current = active.Distinct(StringComparer.Ordinal).ToArray() |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Except(operation.Keys,StringComparer.Ordinal).Any() |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Except(operation.Keys,StringComparer.Ordinal) |
| 1165 | if | 조건에 따라 분기합니다: if (current.Except(operation.Keys,StringComparer.Ordinal).Any()) |
| 1166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 Flying 작업에 없는 측정 대상 표시를 받았습니다.") |
| 1166 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 Flying 작업에 없는 측정 대상 표시를 받았습니다."); |
| 1167 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = null |
| 1168 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = current |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ActiveTargets"]
 N0["L1163 if"]
 M -->|포함| N0
 N1["L1165 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InitializeOffsets` · L1214–1227

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1214–1227](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1214-L1227)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:546–546](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L546-L546) | InitializeOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1218 | IdleTransitionPreview | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1243 |
| 1219 | ApplyOffsetInitialization | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1229 |
| 1220 | sandbox.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 1221 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1221 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1224 | _engine.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:930 |
| 1226 | ApplyOffsetInitialization | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1229 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IdleTransitionPreview() |
| 1218 | local-declaration | 지역 변수를 선언합니다: var sandbox=IdleTransitionPreview(); |
| 1218 | variable-initializer | 변수의 초기값을 지정합니다: sandbox=IdleTransitionPreview() |
| 1219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyOffsetInitialization(sandbox,request) |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.ValidateCandidate(false) |
| 1220 | local-declaration | 지역 변수를 선언합니다: var check=sandbox.ValidateCandidate(false); |
| 1220 | variable-initializer | 변수의 초기값을 지정합니다: check=sandbox.ValidateCandidate(false) |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset Init을 적용하지 않았습니다. 기존 작업과 파일을 유지합니다.\n"+string.Join("\n",check.Errors)) |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",check.Errors) |
| 1221 | if | 조건에 따라 분기합니다: if (!check.Ok) |
| 1221 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset Init을 적용하지 않았습니다. 기존 작업과 파일을 유지합니다.\n"+string.Join("\n",check.Errors)); |
| 1222 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 1224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ReleaseIncompleteOperation("명시 Offset Init 요청으로 미완료 작업 전환") |
| 1226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyOffsetInitialization(_engine,request) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InitializeOffsets"]
 N0["L1221 if"]
 M -->|포함| N0
 N1["L1222 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyOffsetInitialization` · L1229–1235

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1229–1235](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1229-L1235)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1219–1219](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1219-L1219) | ApplyOffsetInitialization | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1226–1226](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1226-L1226) | ApplyOffsetInitialization | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1232 | engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1232 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1233 | engine.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:632 |
| 1233 | engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1231 | local-declaration | 지역 변수를 선언합니다: var cell=request.CurrentCellNo; |
| 1231 | variable-initializer | 변수의 초기값을 지정합니다: cell=request.CurrentCellNo |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Points.Any(p=>p.CellNo==cell.Value) |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("초기화할 현재 Cell 하나를 먼저 선택하세요.") |
| 1232 | if | 조건에 따라 분기합니다: if (cell is not >0&#124;&#124;!engine.Points.Any(p=>p.CellNo==cell.Value)) |
| 1232 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("초기화할 현재 Cell 하나를 먼저 선택하세요."); |
| 1233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildScopedOffsetReplacementCandidate(cell.Value,engine.ActiveOffsets,engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal), "현재 Cell 측정 보정 초기화 · 보호 설정/다른 Cell 유지",true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyOffsetInitialization"]
 N0["L1232 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireCurrentCell` · L1237–1241

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1237–1241](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1237-L1241)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:598–598](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L598-L598) | RequireCurrentCell | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1281–1281](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1281-L1281) | RequireCurrentCell | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1359–1359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1359-L1359) | RequireCurrentCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1239 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1239 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(p=>p.CellNo==cell.Value) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("작업할 현재 Cell 하나를 먼저 선택하세요. 전체 Cell 보기에서는 저장하지 않습니다.") |
| 1239 | if | 조건에 따라 분기합니다: if (cell is not >0&#124;&#124;!_engine.Points.Any(p=>p.CellNo==cell.Value)) |
| 1239 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("작업할 현재 Cell 하나를 먼저 선택하세요. 전체 Cell 보기에서는 저장하지 않습니다."); |
| 1240 | return | 호출자에게 값 또는 제어를 반환합니다: return cell.Value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireCurrentCell"]
 N0["L1239 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IdleTransitionPreview` · L1243–1249

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1243–1249](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1243-L1249)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1218–1218](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1218-L1218) | IdleTransitionPreview | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1258–1258](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1258-L1258) | IdleTransitionPreview | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1311–1311](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1311-L1311) | IdleTransitionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1245 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 1246 | preview.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1485 |
| 1246 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 1247 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1248 | preview.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:930 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 1245 | local-declaration | 지역 변수를 선언합니다: var preview=new CManualInspectionWorkspace(); |
| 1245 | variable-initializer | 변수의 초기값을 지정합니다: preview=new CManualInspectionWorkspace() |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.RestoreSession(_engine.CaptureSession(),_engine.Context!,_engine.Points,_engine.ActiveOffsets,_source!.FieldEvaluator, _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal)) |
| 1247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.ReleaseIncompleteOperation("명시 수동 작업 전환 사전검증") |
| 1248 | return | 호출자에게 값 또는 제어를 반환합니다: return preview; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CopyReference` · L1251–1276

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1251–1276](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1251-L1276)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:643–643](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L643-L643) | CopyReference | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1253 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 1254 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1254 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1258 | IdleTransitionPreview | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1243 |
| 1259 | sandbox.CanCopyMeasurementReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyMeasurementReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:880 |
| 1259 | sandbox.PreviewMeasurementReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:889 |
| 1260 | sandbox.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:774 |
| 1261 | _engine.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:930 |
| 1263 | _engine.CanCopyMeasurementReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyMeasurementReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:880 |
| 1265 | _engine.PreviewMeasurementReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:889 |
| 1266 | _engine.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:905 |
| 1272 | _engine.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:774 |
| 1273 | _engine.ConfirmMeasurementReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmMeasurementReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:849 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1253 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(request.Reason) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("대표 복사 사유를 입력하세요.") |
| 1254 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(request.Reason)) |
| 1254 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("대표 복사 사유를 입력하세요."); |
| 1255 | local-declaration | 지역 변수를 선언합니다: var reference=request.ReferenceKey ?? ""; |
| 1255 | variable-initializer | 변수의 초기값을 지정합니다: reference=request.ReferenceKey ?? "" |
| 1256 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IdleTransitionPreview() |
| 1258 | local-declaration | 지역 변수를 선언합니다: var sandbox=IdleTransitionPreview(); |
| 1258 | variable-initializer | 변수의 초기값을 지정합니다: sandbox=IdleTransitionPreview() |
| 1259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.CanCopyMeasurementReferenceState(reference) |
| 1259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.PreviewMeasurementReferenceStateCopy(reference,request.Keys) |
| 1259 | if | 조건에 따라 분기합니다: if (sandbox.CanCopyMeasurementReferenceState(reference)) |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.PreviewMeasurementReferenceCopy(reference,request.Keys) |
| 1260 | else | 앞 조건이 거짓인 경로입니다: else |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ReleaseIncompleteOperation("명시 대표 복사 요청으로 미완료 작업 전환") |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CanCopyMeasurementReferenceState(reference) |
| 1263 | if | 조건에 따라 분기합니다: if (_engine.CanCopyMeasurementReferenceState(reference)) |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReferenceStateCopy(reference,request.Keys) |
| 1265 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewMeasurementReferenceStateCopy(reference,request.Keys); |
| 1265 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewMeasurementReferenceStateCopy(reference,request.Keys) |
| 1266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ConfirmReferenceStateCopy(preview,request.Keys,request.Reason) |
| 1267 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 1268 | assignment | 값을 대상에 대입합니다: _status=$"{preview.Targets.Count:N0}점에 대표의 {preview.Judge} 빈 상태를 반영했습니다. 실제 모델 Offset·원측정·파일은 유지합니다." |
| 1270 | else | 앞 조건이 거짓인 경로입니다: else |
| 1272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReferenceCopy(reference,request.Keys) |
| 1272 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewMeasurementReferenceCopy(reference,request.Keys); |
| 1272 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewMeasurementReferenceCopy(reference,request.Keys) |
| 1273 | assignment | 값을 대상에 대입합니다: _allowManual=true |
| 1273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ConfirmMeasurementReferenceCopy(preview,request.Keys,request.Reason) |
| 1274 | assignment | 값을 대상에 대입합니다: _status=$"대표 측정편차·판정 {preview.Targets.Count:N0}점 복사 · 아직 CSV에 저장하지 않았습니다. 현재 Cell 일괄 보정으로 반영하세요. 원측정은 보존합니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CopyReference"]
 N0["L1254 if"]
 M -->|포함| N0
 N1["L1256 if"]
 M -->|포함| N1
 N2["L1259 if"]
 N1 -->|포함| N2
 N3["L1260 else"]
 N2 -->|포함| N3
 N4["L1263 if"]
 M -->|포함| N4
 N5["L1270 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StageOffsetValue` · L1278–1302

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1278–1302](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1278-L1302)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:647–647](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L647-L647) | StageOffsetValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1280 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 1281 | RequireCurrentCell | resolved | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1237 |
| 1282 | request.Keys.Distinct(StringComparer.Ordinal).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1282 | request.Keys.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1283 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1284 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1285 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1286 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1286 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1287 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1289 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 1290 | _engine.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1294 | _engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1294 | _engine.ActiveInitializedOffsetKeys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1295 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1295 | request.Reason.Trim | resolved | string string.Trim() |
| 1296 | _engine.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:632 |
| 1297 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1298 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 1301 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1280 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireCurrentCell(request.CurrentCellNo) |
| 1281 | local-declaration | 지역 변수를 선언합니다: var cell=RequireCurrentCell(request.CurrentCellNo); |
| 1281 | variable-initializer | 변수의 초기값을 지정합니다: cell=RequireCurrentCell(request.CurrentCellNo) |
| 1282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal).ToArray() |
| 1282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal) |
| 1282 | local-declaration | 지역 변수를 선언합니다: var keys=request.Keys.Distinct(StringComparer.Ordinal).ToArray(); |
| 1282 | variable-initializer | 변수의 초기값을 지정합니다: keys=request.Keys.Distinct(StringComparer.Ordinal).ToArray() |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset을 수정할 Shot 한 점을 선택하세요.") |
| 1283 | if | 조건에 따라 분기합니다: if (keys.Length!=1) |
| 1283 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset을 수정할 Shot 한 점을 선택하세요."); |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(keys[0]) |
| 1284 | local-declaration | 지역 변수를 선언합니다: var point=_engine.GetPoint(keys[0]); |
| 1284 | variable-initializer | 변수의 초기값을 지정합니다: point=_engine.GetPoint(keys[0]) |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell의 유효한 Shot을 선택하세요.") |
| 1285 | if | 조건에 따라 분기합니다: if (point.CellNo!=cell&#124;&#124;point.Masked) |
| 1285 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell의 유효한 Shot을 선택하세요."); |
| 1286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 1286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 1286 | if | 조건에 따라 분기합니다: if (request.OffsetXUm is not double x&#124;&#124;request.OffsetYUm is not double y&#124;&#124;!double.IsFinite(x)&#124;&#124;!double.IsFinite(y)) |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("최종 Offset X/Y를 유효한 숫자로 입력하세요.") |
| 1287 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("최종 Offset X/Y를 유효한 숫자로 입력하세요."); |
| 1289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(x,y) |
| 1289 | local-declaration | 지역 변수를 선언합니다: var final=new ST_MANUAL_OFFSET(x,y); |
| 1289 | variable-initializer | 변수의 초기값을 지정합니다: final=new ST_MANUAL_OFFSET(x,y) |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.ToDictionary( p=>p.Key, p=>p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key], StringComparer.Ordinal) |
| 1290 | local-declaration | 지역 변수를 선언합니다: var values=_engine.Points.ToDictionary( p=>p.Key, p=>p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key], StringComparer.Ordinal); |
| 1290 | variable-initializer | 변수의 초기값을 지정합니다: values=_engine.Points.ToDictionary( p=>p.Key, p=>p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key], StringComparer.Ordinal) |
| 1292 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key] |
| 1294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey) |
| 1294 | local-declaration | 지역 변수를 선언합니다: var initialized=_engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 1294 | variable-initializer | 변수의 초기값을 지정합니다: initialized=_engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(request.Reason) |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Reason.Trim() |
| 1295 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(request.Reason)?"사용자 선택 Shot 절대 Offset 편집":request.Reason.Trim() |
| 1295 | local-declaration | 지역 변수를 선언합니다: var reason=string.IsNullOrWhiteSpace(request.Reason)?"사용자 선택 Shot 절대 Offset 편집":request.Reason.Trim(); |
| 1295 | variable-initializer | 변수의 초기값을 지정합니다: reason=string.IsNullOrWhiteSpace(request.Reason)?"사용자 선택 Shot 절대 Offset 편집":request.Reason.Trim() |
| 1296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildScopedOffsetReplacementCandidate(cell,values,initialized,reason,false,"OFFSET_EDIT", new HashSet<string>([point.OffsetKey],StringComparer.Ordinal)) |
| 1297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>([point.OffsetKey],StringComparer.Ordinal) |
| 1298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 1298 | local-declaration | 지역 변수를 선언합니다: var check=_engine.ValidateCandidate(false); |
| 1298 | variable-initializer | 변수의 초기값을 지정합니다: check=_engine.ValidateCandidate(false) |
| 1299 | assignment | 값을 대상에 대입합니다: _status=check.Ok ? $"{point.Key}의 최종 Offset을 Cell #{cell} Draft로 열었습니다. SAVE OFFSET으로 저장하세요." : "Offset Draft 검증 확인 필요: "+string.Join("\n",check.Errors) |
| 1299 | conditional-expression | 조건에 따라 결과식을 선택합니다: check.Ok ? $"{point.Key}의 최종 Offset을 Cell #{cell} Draft로 열었습니다. SAVE OFFSET으로 저장하세요." : "Offset Draft 검증 확인 필요: "+string.Join("\n",check.Errors) |
| 1301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",check.Errors) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StageOffsetValue"]
 N0["L1283 if"]
 M -->|포함| N0
 N1["L1285 if"]
 M -->|포함| N1
 N2["L1286 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ForceMeasurement` · L1304–1317

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1304–1317](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1304-L1317)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:645–645](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L645-L645) | ForceMeasurement | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1306 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 1307 | request.Keys.Select(_engine.GetPoint).Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1307 | request.Keys.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1308 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1311 | IdleTransitionPreview | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1243 |
| 1311 | preview.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:333 |
| 1312 | _engine.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:930 |
| 1314 | _engine.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:333 |
| 1316 | request.Keys.Distinct(StringComparer.Ordinal).Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 1316 | request.Keys.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1306 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Select(_engine.GetPoint).Any(p=>!p.HasFiniteError&#124;&#124;p.IsMeasurementOffsetInitialized&#124;&#124;p.IsMeasurementStateCleared) |
| 1307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Select(_engine.GetPoint) |
| 1307 | if | 조건에 따라 분기합니다: if (request.ForcedXUm is null&&request.ForcedYUm is null&&request.Keys.Select(_engine.GetPoint).Any(p=>!p.HasFiniteError&#124;&#124;p.IsMeasurementOffsetInitialized&#124;&#124;p.IsMeasurementStateCleared)) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 측정편차가 없습니다. 편차 X/Y를 직접 입력하세요. 기존 저장 Offset을 편차로 승인하지 않습니다.") |
| 1308 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 측정편차가 없습니다. 편차 X/Y를 직접 입력하세요. 기존 저장 Offset을 편차로 승인하지 않습니다."); |
| 1309 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 1311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IdleTransitionPreview() |
| 1311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.RecordMeasurementOperatorResults(request.Keys,request.ForcedXUm,request.ForcedYUm,request.Reason) |
| 1311 | local-declaration | 지역 변수를 선언합니다: var preview=IdleTransitionPreview(); |
| 1311 | variable-initializer | 변수의 초기값을 지정합니다: preview=IdleTransitionPreview() |
| 1312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ReleaseIncompleteOperation("명시 수동 측정 완료 요청으로 미완료 작업 전환") |
| 1314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RecordMeasurementOperatorResults(request.Keys,request.ForcedXUm,request.ForcedYUm,request.Reason) |
| 1315 | assignment | 값을 대상에 대입합니다: _allowManual=true |
| 1316 | assignment | 값을 대상에 대입합니다: _status=$"{request.Keys.Distinct(StringComparer.Ordinal).Count():N0}점 수동 OK 완료 · 원측정 보존 · 현재 Cell 일괄 보정에서 검사 후 저장" |
| 1316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal).Count() |
| 1316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ForceMeasurement"]
 N0["L1307 if"]
 M -->|포함| N0
 N1["L1309 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkApply` · L1319–1352

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1319–1352](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1319-L1352)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L624-L624) | BulkApply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:629–629](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L629-L629) | BulkApply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:633–633](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L633-L633) | BulkApply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:634–634](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L634-L634) | BulkApply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1323 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1325 | requestedCells.Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 1325 | requestedCells.Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 1325 | requestedCells.Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1326 | cells.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1326 | cells.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1326 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1327 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1328 | request.CellNos.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1329 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1330 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 1331 | cells.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1331 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1332 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1333 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1333 | cells.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 1336 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1337 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 1338 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1338 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1339 | Apply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1409 |
| 1342 | cells.ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1343 | _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1343 | _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1343 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1343 | scopeCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1344 | _engine.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:370 |
| 1345 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1346 | _engine.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:493 |
| 1347 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 1348 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1348 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1350 | Apply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1409 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell 범위가 유효하지 않습니다.") |
| 1323 | if | 조건에 따라 분기합니다: if (request.CurrentCellNo is <0) |
| 1323 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell 범위가 유효하지 않습니다."); |
| 1324 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.CurrentCellNo is >0?new[]{request.CurrentCellNo.Value}:request.CellNos |
| 1324 | local-declaration | 지역 변수를 선언합니다: IEnumerable<int> requestedCells=request.CurrentCellNo is >0?new[]{request.CurrentCellNo.Value}:request.CellNos; |
| 1324 | variable-initializer | 변수의 초기값을 지정합니다: requestedCells=request.CurrentCellNo is >0?new[]{request.CurrentCellNo.Value}:request.CellNos |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedCells.Distinct().Order().ToArray() |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedCells.Distinct().Order() |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedCells.Distinct() |
| 1325 | local-declaration | 지역 변수를 선언합니다: var cells=requestedCells.Distinct().Order().ToArray(); |
| 1325 | variable-initializer | 변수의 초기값을 지정합니다: cells=requestedCells.Distinct().Order().ToArray() |
| 1326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Any(cell=>cell<=0) |
| 1326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell)) |
| 1326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(point=>point.CellNo==cell) |
| 1326 | if | 조건에 따라 분기합니다: if (cells.Length==0&#124;&#124;cells.Any(cell=>cell<=0)&#124;&#124;cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell))) |
| 1327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("일괄 보정할 Cell을 선택하세요. 전체 Cell 보기에서는 선택한 Cell들만 저장합니다.") |
| 1327 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("일괄 보정할 Cell을 선택하세요. 전체 Cell 보기에서는 선택한 Cell들만 저장합니다."); |
| 1328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.CellNos.Any(cell=>cell!=request.CurrentCellNo.Value) |
| 1328 | if | 조건에 따라 분기합니다: if (request.CurrentCellNo is >0&&request.CellNos.Any(cell=>cell!=request.CurrentCellNo.Value)) |
| 1329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("열린 Cell과 선택 Cell 범위가 다릅니다. 대상을 다시 확인하세요.") |
| 1329 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("열린 Cell과 선택 Cell 범위가 다릅니다. 대상을 다시 확인하세요."); |
| 1330 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell)) |
| 1331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(point=>point.CellNo==cell) |
| 1331 | if | 조건에 따라 분기합니다: if (cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell))) |
| 1332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 모델의 Cell 범위가 바뀌었습니다. 다시 선택하세요.") |
| 1332 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 모델의 Cell 범위가 바뀌었습니다. 다시 선택하세요."); |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ",cells.Select(cell=>$"#{cell}")) |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Select(cell=>$"#{cell}") |
| 1333 | local-declaration | 지역 변수를 선언합니다: var scope=string.Join(", ",cells.Select(cell=>$"#{cell}")); |
| 1333 | variable-initializer | 변수의 초기값을 지정합니다: scope=string.Join(", ",cells.Select(cell=>$"#{cell}")) |
| 1334 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("미저장 Offset 파일은 해당 Cell 하나만 저장하세요. 편집 중인 범위를 다른 Cell로 확대하지 않습니다.") |
| 1336 | if | 조건에 따라 분기합니다: if (cells.Length!=1&#124;&#124;_engine.Candidate!.ReplacementCellNo!=cells[0]) |
| 1336 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("미저장 Offset 파일은 해당 Cell 하나만 저장하세요. 편집 중인 범위를 다른 Cell로 확대하지 않습니다."); |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 1337 | local-declaration | 지역 변수를 선언합니다: var editCheck=_engine.ValidateCandidate(false); |
| 1337 | variable-initializer | 변수의 초기값을 지정합니다: editCheck=_engine.ValidateCandidate(false) |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell의 Offset을 저장하지 않았습니다.\n"+string.Join("\n",editCheck.Errors)) |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",editCheck.Errors) |
| 1338 | if | 조건에 따라 분기합니다: if (!editCheck.Ok) |
| 1338 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell의 Offset을 저장하지 않았습니다.\n"+string.Join("\n",editCheck.Errors)); |
| 1339 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 1339 | await | 비동기 완료를 기다립니다: await Apply(token,sourceVerified:true) |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(token,sourceVerified:true) |
| 1340 | assignment | 값을 대상에 대입합니다: _status=$"Cell {scope} 작업 Offset 저장 · 다른 Cell·보호 Offset 보존"+SaveConfirmationSuffix |
| 1340 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.ToHashSet() |
| 1342 | local-declaration | 지역 변수를 선언합니다: var scopeCells=cells.ToHashSet(); |
| 1342 | variable-initializer | 변수의 초기값을 지정합니다: scopeCells=cells.ToHashSet() |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray() |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key) |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)) |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scopeCells.Contains(p.CellNo) |
| 1343 | local-declaration | 지역 변수를 선언합니다: var cellKeys=_engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray(); |
| 1343 | variable-initializer | 변수의 초기값을 지정합니다: cellKeys=_engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray() |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReplacement(cellKeys) |
| 1344 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewMeasurementReplacement(cellKeys); |
| 1344 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewMeasurementReplacement(cellKeys) |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Cell {scope}에 일괄 보정할 결과가 없습니다. NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 수치한계 {preview.ExcludedNumeric:N0} / 이미 누적됨 {pr… |
| 1345 | if | 조건에 따라 분기합니다: if (preview.Keys.Count==0) |
| 1345 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Cell {scope}에 일괄 보정할 결과가 없습니다. NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 수치한계 {preview.ExcludedNumeric:N0} / 이미 누적됨 {previe |
| 1346 | assignment | 값을 대상에 대입합니다: _allowManual=preview.ManualCount>0 |
| 1346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildMeasurementReplacementCandidate(preview.Keys) |
| 1347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(_allowManual) |
| 1347 | local-declaration | 지역 변수를 선언합니다: var validation=_engine.ValidateCandidate(_allowManual); |
| 1347 | variable-initializer | 변수의 초기값을 지정합니다: validation=_engine.ValidateCandidate(_allowManual) |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("일괄 보정을 저장하지 않았습니다.\n"+string.Join("\n",validation.Errors)) |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",validation.Errors) |
| 1348 | if | 조건에 따라 분기합니다: if (!validation.Ok) |
| 1348 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("일괄 보정을 저장하지 않았습니다.\n"+string.Join("\n",validation.Errors)); |
| 1350 | await | 비동기 완료를 기다립니다: await Apply(token, sourceVerified: true) |
| 1350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(token, sourceVerified: true) |
| 1351 | assignment | 값을 대상에 대입합니다: _status=$"Cell {scope} 일괄 보정 {preview.Keys.Count:N0}점 저장 · NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 수치한계 {preview.ExcludedNumeric:N0} / 이미 누적됨 {preview.Excluded |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BulkApply"]
 N0["L1323 if"]
 M -->|포함| N0
 N1["L1326 if"]
 M -->|포함| N1
 N2["L1328 if"]
 M -->|포함| N2
 N3["L1331 if"]
 M -->|포함| N3
 N4["L1334 if"]
 M -->|포함| N4
 N5["L1336 if"]
 N4 -->|포함| N5
 N6["L1338 if"]
 N4 -->|포함| N6
 N7["L1345 if"]
 M -->|포함| N7
 N8["L1348 if"]
 M -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RecalculateResultOffsets` · L1354–1399

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1354–1399](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1354-L1399)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:636–636](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L636-L636) | RecalculateResultOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L638-L638) | RecalculateResultOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1357 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1358 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1359 | RequireCurrentCell | resolved | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1237 |
| 1360 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 1361 | _engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1361 | _engine.Points.Where(point=>point.CellNo==cell).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1361 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1362 | _source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet | unresolved | None |
| 1362 | _source.ImportedResults.Keys .Where | unresolved | None |
| 1363 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1365 | _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1365 | _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1365 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1366 | originalResultKeys.Contains | unresolved | None |
| 1366 | HasNewOutsideObservation | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewOutsideObservation(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1405 |
| 1370 | _engine.BuildFineResultRecalculationCandidate | candidate | OverloadResolutionFailure |
| 1371 | candidate.Rows.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Count<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1379 | _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1379 | _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1379 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1379 | HasNewWorkingResult | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewWorkingResult(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1401 |
| 1381 | _engine.PreviewResultRecalculation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewResultRecalculation(System.Collections.Generic.IEnumerable<string>?, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:376 |
| 1385 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1388 | _engine.BuildResultRecalculationCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildResultRecalculationCandidate(int, System.Collections.Generic.IEnumerable<string>, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:515 |
| 1395 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 1396 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1396 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_source?.SourcePath) |
| 1357 | if | 조건에 따라 분기합니다: if (!_explicitResultView&#124;&#124;string.IsNullOrWhiteSpace(_source?.SourcePath)) |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 검사 결과 파일을 여세요. 현재 Offset만 연 상태에서는 결과 재계산을 실행하지 않습니다.") |
| 1358 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 검사 결과 파일을 여세요. 현재 Offset만 연 상태에서는 결과 재계산을 실행하지 않습니다."); |
| 1359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireCurrentCell(request.CurrentCellNo) |
| 1359 | local-declaration | 지역 변수를 선언합니다: var cell=RequireCurrentCell(request.CurrentCellNo); |
| 1359 | variable-initializer | 변수의 초기값을 지정합니다: cell=RequireCurrentCell(request.CurrentCellNo) |
| 1360 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray() |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key) |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell) |
| 1361 | local-declaration | 지역 변수를 선언합니다: var cellKeys=_engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray(); |
| 1361 | variable-initializer | 변수의 초기값을 지정합니다: cellKeys=_engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray() |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet(StringComparer.Ordinal) |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)) |
| 1362 | local-declaration | 지역 변수를 선언합니다: var originalResultKeys=_source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet(StringComparer.Ordinal); |
| 1362 | variable-initializer | 변수의 초기값을 지정합니다: originalResultKeys=_source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet(StringComparer.Ordinal) |
| 1363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(point=>point.Key==key&&point.CellNo==cell) |
| 1364 | local-declaration | 지역 변수를 선언합니다: var fineResult=_source.ResultType is "FINE" or "AUTO"; |
| 1364 | variable-initializer | 변수의 초기값을 지정합니다: fineResult=_source.ResultType is "FINE" or "AUTO" |
| 1365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray() |
| 1365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key) |
| 1365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)) |
| 1365 | conditional-expression | 조건에 따라 결과식을 선택합니다: fineResult?_engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray():[] |
| 1365 | local-declaration | 지역 변수를 선언합니다: var extraMeasuredKeys=fineResult?_engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray():[]; |
| 1365 | variable-initializer | 변수의 초기값을 지정합니다: extraMeasuredKeys=fineResult?_engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray():[] |
| 1366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalResultKeys.Contains(point.Key) |
| 1366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasNewOutsideObservation(point) |
| 1367 | local-declaration | 지역 변수를 선언합니다: string calculationText; |
| 1367 | local-declaration | 지역 변수를 선언합니다: int appliedCount; |
| 1368 | if | 조건에 따라 분기합니다: if (fineResult&&extraMeasuredKeys.Length==0) |
| 1370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildFineResultRecalculationCandidate(cell,originalResultKeys,mode) |
| 1370 | local-declaration | 지역 변수를 선언합니다: var candidate=_engine.BuildFineResultRecalculationCandidate(cell,originalResultKeys,mode); |
| 1370 | variable-initializer | 변수의 초기값을 지정합니다: candidate=_engine.BuildFineResultRecalculationCandidate(cell,originalResultKeys,mode) |
| 1371 | assignment | 값을 대상에 대입합니다: appliedCount=candidate.Rows.Count(row=>row.Source is "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Count(row=>row.Source is "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1372 | assignment | 값을 대상에 대입합니다: calculationText=$"원래 Fine {_source.ResultLineCount:N0}줄 결과를 같은 X열 전체에 Y방향 보간 · {appliedCount:N0} Shot" |
| 1374 | else | 앞 조건이 거짓인 경로입니다: else |
| 1378 | conditional-expression | 조건에 따라 결과식을 선택합니다: fineResult ?_engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() :cellKeys |
| 1378 | local-declaration | 지역 변수를 선언합니다: var population=fineResult ?_engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() :cellKeys; |
| 1378 | variable-initializer | 변수의 초기값을 지정합니다: population=fineResult ?_engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() :cellKeys |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key) |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)) |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasNewWorkingResult(point) |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewResultRecalculation(population,mode) |
| 1381 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewResultRecalculation(population,mode); |
| 1381 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewResultRecalculation(population,mode) |
| 1382 | if | 조건에 따라 분기합니다: if (preview.Keys.Count==0) |
| 1384 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1384 | local-declaration | 지역 변수를 선언합니다: var action=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신"; |
| 1384 | variable-initializer | 변수의 초기값을 지정합니다: action=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Cell #{cell}에 보정값을 {action}할 OK 검사 결과가 없습니다.\n" +$"NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 이미 누적됨 {preview.ExcludedCo… |
| 1385 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Cell #{cell}에 보정값을 {action}할 OK 검사 결과가 없습니다.\n" +$"NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 이미 누적됨 {preview.ExcludedConsum |
| 1388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildResultRecalculationCandidate(cell,preview.Keys,mode) |
| 1389 | assignment | 값을 대상에 대입합니다: appliedCount=preview.Keys.Count |
| 1390 | assignment | 값을 대상에 대입합니다: calculationText=fineResult ?$"Fine 원래 Line 밖 추가 검사 감지 · 전체 보간 없이 새로 검사·수정한 {appliedCount:N0} Shot만 1:1 반영" :$"OK 검사 결과 {appliedCount:N0} Shot을 1:1 반영" |
| 1390 | conditional-expression | 조건에 따라 결과식을 선택합니다: fineResult ?$"Fine 원래 Line 밖 추가 검사 감지 · 전체 보간 없이 새로 검사·수정한 {appliedCount:N0} Shot만 1:1 반영" :$"OK 검사 결과 {appliedCount:N0} Shot을 1:1 반영" |
| 1394 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 1395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 1395 | local-declaration | 지역 변수를 선언합니다: var validation=_engine.ValidateCandidate(false); |
| 1395 | variable-initializer | 변수의 초기값을 지정합니다: validation=_engine.ValidateCandidate(false) |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("검사 결과 보정값 미리보기를 만들지 못했습니다.\n"+string.Join("\n",validation.Errors)) |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",validation.Errors) |
| 1396 | if | 조건에 따라 분기합니다: if (!validation.Ok) |
| 1396 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("검사 결과 보정값 미리보기를 만들지 못했습니다.\n"+string.Join("\n",validation.Errors)); |
| 1397 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1397 | local-declaration | 지역 변수를 선언합니다: var modeText=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신"; |
| 1397 | variable-initializer | 변수의 초기값을 지정합니다: modeText=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1398 | assignment | 값을 대상에 대입합니다: _status=$"Cell #{cell} 보정값 재계산 및 {modeText} 미리보기 완료 · {calculationText} · 아직 저장되지 않음" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RecalculateResultOffsets"]
 N0["L1357 if"]
 M -->|포함| N0
 N1["L1368 if"]
 M -->|포함| N1
 N2["L1374 else"]
 N1 -->|포함| N2
 N3["L1382 if"]
 N2 -->|포함| N3
 N4["L1396 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasNewWorkingResult` · L1401–1403

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1401–1403](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1401-L1403)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1379–1379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1379-L1379) | HasNewWorkingResult | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasNewOutsideObservation` · L1405–1407

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1405–1407](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1405-L1407)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1366–1366](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1366-L1366) | HasNewOutsideObservation | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L1409–1454

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1409–1454](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1409-L1454)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:550–550](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L550-L550) | Apply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1339–1339](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1339-L1339) | Apply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1350–1350](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1350-L1350) | Apply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1411 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 1412 | _engine.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1095 |
| 1416 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 1416 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |
| 1416 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 1417 | snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1417 | snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 1417 | snapshot.Rows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1419 | _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1419 | _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1419 | _engine.Revisions.Last | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Last<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, bool>) |
| 1419 | changedShots.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1420 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string Kind, string RecipeId, string RunId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys, System.Collections.Generic.IReadOnlyList<int> InitializationCellNos, string? InputResultPath, string? OffsetEditBaseRevision, bool IsMeasurementReplacement, int? ReplacementCellNo, System.Collections.Generic.IEnumerable<<anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>> FileObservations, System.Linq.IOrderedEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> Tokens>>(<anonymous type: string Kind, string RecipeId, string RunId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys, System.Collections.Generic.IReadOnlyList<int> InitializationCellNos, string? InputResultPath, string? OffsetEditBaseRevision, bool IsMeasurementReplacement, int? ReplacementCellNo, System.Collections.Generic.IEnumerable<<anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>> FileObservations, System.Linq.IOrderedEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> Tokens>, System.Text.Json.JsonSerializerOptions?) |
| 1425 | snapshot.Rows.Where(r=>_engine.GetPoint(r.Key).AdoptedFileMeasurement is not null) .Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>>) |
| 1425 | snapshot.Rows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1425 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1426 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1427 | snapshot.Rows.Select(r => new { r.Key, r.MeasurementToken, r.Source, r.ReferenceKey, r.Reason, r.Final, OperatorResult=_engine.GetPoint(r.Key).OperatorResult, // A representative can be remeasured after the copy. Audit the raw captured by // that copy, not a newer raw currently displayed at the same reference key. ReferenceRaw = r.Source == "MANUAL… | resolved | System.Linq.IOrderedEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> System.Collections.Generic.IEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>>.OrderBy<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>, string>(System.Func<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>, string>) |
| 1427 | snapshot.Rows.Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>>) |
| 1428 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1431 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1434 | _backend.SaveCumulativeAsync | candidate | OverloadResolutionFailure |
| 1436 | _backend.SaveAsync | candidate | OverloadResolutionFailure |
| 1437 | _engine.CommitApplied | candidate | OverloadResolutionFailure |
| 1441 | snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1441 | snapshot.Rows.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 1445 | _engine.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1445 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1446 | _source.Points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1446 | _source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1447 | _source.AppliedOffsetKeys.Concat(_source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key)).ToHashSet | unresolved | None |
| 1447 | _source.AppliedOffsetKeys.Concat | unresolved | None |
| 1447 | _source.Points.Where(p => written.Contains(p.OffsetKey)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1447 | _source.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1447 | written.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1449 | BeginSaveConfirmation | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:341 |
| 1450 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |
| 1453 | _engine.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1219 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1411 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1411 | if | 조건에 따라 분기합니다: if (!sourceVerified) |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CreateApplySnapshot(_allowManual) |
| 1412 | local-declaration | 지역 변수를 선언합니다: var snapshot = _engine.CreateApplySnapshot(_allowManual); |
| 1412 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = _engine.CreateApplySnapshot(_allowManual) |
| 1413 | local-declaration | 지역 변수를 선언합니다: var committed=false; |
| 1413 | variable-initializer | 변수의 초기값을 지정합니다: committed=false |
| 1414 | try | 예외 처리 범위입니다: try |
| 1416 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("SAVING","보정값을 저장하는 중",publish:false) |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 1417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey) |
| 1417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP") |
| 1417 | local-declaration | 지역 변수를 선언합니다: var changedShots=snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 1417 | variable-initializer | 변수의 초기값을 지정합니다: changedShots=snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1418 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? snapshot.InitializedOffsetKeys : _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray() |
| 1418 | local-declaration | 지역 변수를 선언합니다: var initialized=snapshot.IsOffsetReplacement ? snapshot.InitializedOffsetKeys : _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray(); |
| 1418 | variable-initializer | 변수의 초기값을 지정합니다: initialized=snapshot.IsOffsetReplacement ? snapshot.InitializedOffsetKeys : _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray() |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray() |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)) |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId) |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: changedShots.Contains(k) |
| 1420 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION" |
| 1420 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE" |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { Kind = snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION", snapshot.RecipeId, snapshot.RunId, InitializedOff… |
| 1420 | local-declaration | 지역 변수를 선언합니다: var identity = JsonSerializer.Serialize(new { Kind = snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION", snapshot.RecipeId, snapshot.RunId, Initializ |
| 1420 | variable-initializer | 변수의 초기값을 지정합니다: identity = JsonSerializer.Serialize(new { Kind = snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION", snapshot.RecipeId, snapshot.RunId, InitializedOf |
| 1423 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? snapshot.BaseRevisionId : null |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(r=>_engine.GetPoint(r.Key).AdoptedFileMeasurement is not null) |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(r=>_engine.GetPoint(r.Key).AdoptedFileMeasurement is not null) .Select(r=>new { r.Key,Receipt=_engine.GetPoint(r.Key).AdoptedFileMeasurement }) |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r => new { r.Key, r.MeasurementToken, r.Source, r.ReferenceKey, r.Reason, r.Final, OperatorResult=_engine.GetPoint(r.Key).OperatorResult, // A representative can be remeasured after the copy. Audit t… |
| 1427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r => new { r.Key, r.MeasurementToken, r.Source, r.ReferenceKey, r.Reason, r.Final, OperatorResult=_engine.GetPoint(r.Key).OperatorResult, // A representative can be remeasured after the copy. Audit t… |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1431 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Source == "MANUAL" ? _engine.GetPoint(r.Key).ProxySource?.ReferenceMeasurementToken : r.MeasurementToken |
| 1433 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot.Replacement |
| 1433 | local-declaration | 지역 변수를 선언합니다: var revision = snapshot.IsOffsetReplacement ? await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snaps |
| 1433 | variable-initializer | 변수의 초기값을 지정합니다: revision = snapshot.IsOffsetReplacement ? await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot. |
| 1434 | await | 비동기 완료를 기다립니다: await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue,token,snapshot. |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue,token,snaps… |
| 1436 | await | 비동기 완료를 기다립니다: await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, token, snapshot.ConsumedMeasurements) |
| 1436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, token, snapshot.ConsumedMeasurements) |
| 1437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CommitApplied(snapshot, revision, "Manual Inspection 검증된 보정 적용", _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null) |
| 1438 | conditional-expression | 조건에 따라 결과식을 선택합니다: _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null |
| 1439 | assignment | 값을 대상에 대입합니다: committed=true |
| 1440 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? changedShots : snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1440 | local-declaration | 지역 변수를 선언합니다: var written = snapshot.IsOffsetReplacement ? changedShots : snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 1440 | variable-initializer | 변수의 초기값을 지정합니다: written = snapshot.IsOffsetReplacement ? changedShots : snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r=>r.OffsetKey) |
| 1442 | assignment | 값을 대상에 대입합니다: _source = _source! with { Context = _engine.Context!, Values = _engine.ActiveOffsets, Points=_engine.Points.ToArray(),StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal), AppliedOffset |
| 1444 | assignment | 값을 대상에 대입합니다: Context = _engine.Context! |
| 1444 | assignment | 값을 대상에 대입합니다: Values = _engine.ActiveOffsets |
| 1445 | assignment | 값을 대상에 대입합니다: Points=_engine.Points.ToArray() |
| 1445 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.ToArray() |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p.Key) |
| 1446 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys = snapshot.IsOffsetReplacement && !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue &#124;&#124; snapshot.InitializeAllReviewRows ? _source.Points.Select(p=>p.Key).ToHashSet(StringComparer.O |
| 1446 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement && !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue &#124;&#124; snapshot.InitializeAllReviewRows ? _source.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) : _source.Ap |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.AppliedOffsetKeys.Concat(_source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key)).ToHashSet(StringComparer.Ordinal) |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.AppliedOffsetKeys.Concat(_source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key)) |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key) |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Where(p => written.Contains(p.OffsetKey)) |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: written.Contains(p.OffsetKey) |
| 1449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginSaveConfirmation() |
| 1450 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(_lifetime.Token,true) |
| 1450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(_lifetime.Token,true) |
| 1451 | assignment | 값을 대상에 대입합니다: _status = "모델 통합 Offset 저장 완료 · 보호 Offset·기존 파일/원측정 이력 보존"+SaveConfirmationSuffix |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.AbortApply(snapshot) |
| 1453 | catch | 지정 예외를 처리합니다: catch  |
| 1453 | if | 조건에 따라 분기합니다: if (!committed) |
| 1453 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Apply"]
 N0["L1411 if"]
 M -->|포함| N0
 N1["L1414 try"]
 M -->|포함| N1
 N2["L1453 catch"]
 N1 -->|포함| N2
 N3["L1453 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Restore` · L1456–1477

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1456–1477](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1456-L1477)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:640–640](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L640-L640) | Restore | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:641–641](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L641-L641) | Restore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1458 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1022 |
| 1458 | _engine.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1229 |
| 1458 | _engine.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1226 |
| 1462 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 1462 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |
| 1462 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 1463 | _backend.SaveAsync | candidate | OverloadResolutionFailure |
| 1464 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string Kind, string RecipeId, string RunId, string BaseRevisionId, string RestoreTargetRevisionId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys>>(<anonymous type: string Kind, string RecipeId, string RunId, string BaseRevisionId, string RestoreTargetRevisionId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys>, System.Text.Json.JsonSerializerOptions?) |
| 1466 | _engine.CommitRestored | candidate | OverloadResolutionFailure |
| 1469 | _engine.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1470 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1471 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1687 |
| 1472 | BeginSaveConfirmation | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:341 |
| 1473 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |
| 1476 | _engine.AbortRestore | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortRestore(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1300 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1458 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CreateRestoreNextSnapshot() |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CreateRestorePreviousSnapshot() |
| 1458 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?_engine.CreateRestoreNextSnapshot():_engine.CreateRestorePreviousSnapshot() |
| 1458 | local-declaration | 지역 변수를 선언합니다: var snapshot = redo?_engine.CreateRestoreNextSnapshot():_engine.CreateRestorePreviousSnapshot(); |
| 1458 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = redo?_engine.CreateRestoreNextSnapshot():_engine.CreateRestorePreviousSnapshot() |
| 1459 | local-declaration | 지역 변수를 선언합니다: var committed=false; |
| 1459 | variable-initializer | 변수의 초기값을 지정합니다: committed=false |
| 1460 | try | 예외 처리 범위입니다: try |
| 1462 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("SAVING","저장 보정값을 복원하는 중",publish:false) |
| 1462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 1463 | await | 비동기 완료를 기다립니다: await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snapshot.Initial |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snapshot.Ini… |
| 1463 | local-declaration | 지역 변수를 선언합니다: var revision = await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, s |
| 1463 | variable-initializer | 변수의 초기값을 지정합니다: revision = await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snaps |
| 1464 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?"REDO":"UNDO" |
| 1464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snapshot.InitializedOffsetKeys,snapshot.InitializationOffsetKeys }) |
| 1466 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?"사용자 요청 · 보정 다시 적용":"사용자 요청 · 보정 되돌리기" |
| 1466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CommitRestored(snapshot, revision, redo?"사용자 요청 · 보정 다시 적용":"사용자 요청 · 보정 되돌리기", _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null) |
| 1467 | conditional-expression | 조건에 따라 결과식을 선택합니다: _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null |
| 1468 | assignment | 값을 대상에 대입합니다: committed=true |
| 1469 | assignment | 값을 대상에 대입합니다: Context = _engine.Context! |
| 1469 | assignment | 값을 대상에 대입합니다: Values = _engine.ActiveOffsets |
| 1469 | assignment | 값을 대상에 대입합니다: Points=_engine.Points.ToArray() |
| 1469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.ToArray() |
| 1469 | assignment | 값을 대상에 대입합니다: _source = _source! with { Context = _engine.Context!, Values = _engine.ActiveOffsets,Points=_engine.Points.ToArray(), StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) } |
| 1470 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 1472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginSaveConfirmation() |
| 1473 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(_lifetime.Token,true) |
| 1473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(_lifetime.Token,true) |
| 1474 | assignment | 값을 대상에 대입합니다: _status=(redo?"보정을 다시 적용했습니다.":"이전 보정으로 되돌렸습니다.")+$" 되돌리기 {_engine.UndoCount}/10 · 다시 적용 {_engine.RedoCount}회 · 원측정 이력 보존"+SaveConfirmationSuffix |
| 1474 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?"보정을 다시 적용했습니다.":"이전 보정으로 되돌렸습니다." |
| 1476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.AbortRestore(snapshot) |
| 1476 | catch | 지정 예외를 처리합니다: catch  |
| 1476 | if | 조건에 따라 분기합니다: if (!committed) |
| 1476 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Restore"]
 N0["L1460 try"]
 M -->|포함| N0
 N1["L1476 catch"]
 N0 -->|포함| N1
 N2["L1476 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequestStop` · L1479–1494

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1479–1494](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1479-L1494)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:473–473](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L473-L473) | RequestStop | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1500–1500](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1500-L1500) | RequestStop | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L54-L54) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs#L12-L12) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs#L16-L16) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/PresentationCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L62-L62) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L44-L44) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L61-L61) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L92-L92) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/SyncCases.cs#L147-L147) | c.RequestStop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1483 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 1484 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 1485 | errors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1485 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2044 |
| 1486 | _backend.Stop | candidate | OverloadResolutionFailure |
| 1487 | errors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1487 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2044 |
| 1488 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1493 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 1493 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 1483 | local-declaration | 지역 변수를 선언합니다: var errors = new List<string>(); |
| 1483 | variable-initializer | 변수의 초기값을 지정합니다: errors = new List<string>() |
| 1484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 1484 | try | 예외 처리 범위입니다: try |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errors.Add("취소 전달: " + error.Message) |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("cancellation callback", error) |
| 1485 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.Stop() |
| 1486 | if | 조건에 따라 분기합니다: if (_engine.Operation?.State == EN_MANUAL_OPERATION_STATE.Running) |
| 1486 | try | 예외 처리 범위입니다: try |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errors.Add("장비 STOP: " + error.Message) |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("device STOP request", error) |
| 1487 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1488 | assignment | 값을 대상에 대입합니다: _stopRequestError = string.Join(" / ", errors) |
| 1488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" / ", errors) |
| 1488 | if | 조건에 따라 분기합니다: if (errors.Count > 0) |
| 1489 | assignment | 값을 대상에 대입합니다: _status = "STOP 요청 · 이동/측정 정리 완료를 기다립니다." + (_stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "") |
| 1490 | conditional-expression | 조건에 따라 결과식을 선택합니다: _stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "" |
| 1493 | assignment | 값을 대상에 대입합니다: _message = _status |
| 1493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(IsBusy?"STOPPING":"IDLE",IsBusy?"중지 요청 · 정리 완료를 기다리는 중":"",publish:false) |
| 1493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 1493 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsBusy?"STOPPING":"IDLE" |
| 1493 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsBusy?"중지 요청 · 정리 완료를 기다리는 중":"" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequestStop"]
 N0["L1484 try"]
 M -->|포함| N0
 N1["L1485 catch"]
 N0 -->|포함| N1
 N2["L1486 if"]
 N3 -->|포함| N2
 N3["L1486 try"]
 M -->|포함| N3
 N4["L1487 catch"]
 N3 -->|포함| N4
 N5["L1488 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopAsync` · L1495–1502

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1495–1502](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1495-L1502)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:2778–2778](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2778-L2778) | ManualInspection.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L110-L110) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L133-L133) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L146-L146) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L53-L53) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs#L52-L52) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/PresentationCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L66-L66) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L61-L61) | c.StopAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1500 | RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1479 |
| 1501 | cleanup.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 1501 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1497 | if | 조건에 따라 분기합니다: if (!IsBusy) |
| 1497 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1498 | local-declaration | 지역 변수를 선언합니다: var waitForCleanup = _waitForControlStop &#124;&#124; _engine.IsBusy &#124;&#124; _sessionWriteInProgress; |
| 1498 | variable-initializer | 변수의 초기값을 지정합니다: waitForCleanup = _waitForControlStop &#124;&#124; _engine.IsBusy &#124;&#124; _sessionWriteInProgress |
| 1499 | local-declaration | 지역 변수를 선언합니다: var cleanup = _idle; |
| 1499 | variable-initializer | 변수의 초기값을 지정합니다: cleanup = _idle |
| 1500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequestStop() |
| 1501 | await | 비동기 완료를 기다립니다: await cleanup.Task.WaitAsync(TimeSpan.FromSeconds(15)) |
| 1501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cleanup.Task.WaitAsync(TimeSpan.FromSeconds(15)) |
| 1501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(15) |
| 1501 | if | 조건에 따라 분기합니다: if (waitForCleanup && cleanup is not null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopAsync"]
 N0["L1497 if"]
 M -->|포함| N0
 N1["L1501 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateLevels` · L1504–1514

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1504–1514](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1504-L1514)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:660–660](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L660-L660) | UpdateLevels | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1748–1748](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1748-L1748) | UpdateLevels | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1507 | request.LevelNames.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 1507 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1507 | n.Trim | resolved | string string.Trim() |
| 1508 | request.LevelNames.Select(n => n.Trim()).Distinct(StringComparer.OrdinalIgnoreCase).Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 1508 | request.LevelNames.Select(n => n.Trim()).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1508 | request.LevelNames.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 1508 | n.Trim | resolved | string string.Trim() |
| 1509 | request.LevelBoundsUm.Any | resolved | bool System.Collections.Generic.IEnumerable<double>.Any<double>(System.Func<double, bool>) |
| 1509 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1511 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1512 | request.LevelBoundsUm.ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 1512 | request.LevelNames.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1506 | if | 조건에 따라 분기합니다: if (request.LevelMetric is not ("MAX_AXIS" or "RADIAL") &#124;&#124; request.LevelBoundsUm is not { Count: 3 } &#124;&#124; request.LevelNames is not { Count: 4 } &#124;&#124; request.LevelNames.Any(n => string.IsNullOrWhiteSpace(n) &#124;&#124; n.Trim().Length > …) |
| 1507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Any(n => string.IsNullOrWhiteSpace(n) &#124;&#124; n.Trim().Length > 20) |
| 1507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(n) |
| 1507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: n.Trim() |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Select(n => n.Trim()).Distinct(StringComparer.OrdinalIgnoreCase).Count() |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Select(n => n.Trim()).Distinct(StringComparer.OrdinalIgnoreCase) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Select(n => n.Trim()) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: n.Trim() |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelBoundsUm.Any(x => !double.IsFinite(x) &#124;&#124; x <= 0) |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 1511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("표시 레벨은 유효한 지표·증가하는 경계3개·이름4개가 필요합니다.") |
| 1511 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("표시 레벨은 유효한 지표·증가하는 경계3개·이름4개가 필요합니다."); |
| 1512 | assignment | 값을 대상에 대입합니다: _levelMetric = request.LevelMetric |
| 1512 | assignment | 값을 대상에 대입합니다: _levelBounds = request.LevelBoundsUm.ToArray() |
| 1512 | assignment | 값을 대상에 대입합니다: _levelNames = request.LevelNames.ToArray() |
| 1512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelBoundsUm.ToArray() |
| 1512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.ToArray() |
| 1513 | assignment | 값을 대상에 대입합니다: _status = "표시 레벨만 변경했습니다. 원측정/판정/활성 보정은 바꾸지 않았습니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateLevels"]
 N0["L1506 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowPoint` · L1516–1532

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1516–1532](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1516-L1532)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:661–661](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L661-L661) | ShowPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1518 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 1519 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 1519 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 1520 | Snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1523 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |
| 1524 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 1525 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1526 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1526 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1527 | _displayedImports.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionImportedResult) |
| 1527 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1529 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1529 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, System.Text.Json.JsonSerializerOptions?) |
| 1529 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 1530 | _engine.History.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY, bool>) |
| 1530 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1530 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>(Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY, System.Text.Json.JsonSerializerOptions?) |
| 1531 | ShowDetails | resolved · 동적 구현 선택 가능 | void System.Action<string, string>.Invoke(string, string) |
| 1531 | text.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(key) |
| 1518 | if | 조건에 따라 분기합니다: if (key is null) |
| 1518 | local-declaration | 지역 변수를 선언합니다: var p = _engine.GetPoint(key); |
| 1518 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1518 | variable-initializer | 변수의 초기값을 지정합니다: p = _engine.GetPoint(key) |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine($"{p.Key}\nDESIGN {p.XMm:R}/{p.YMm:R} mm\n원시 기록의 작업 판정 {p.Judge} · {p.Source}") |
| 1519 | local-declaration | 지역 변수를 선언합니다: var text = new StringBuilder(); |
| 1519 | variable-initializer | 변수의 초기값을 지정합니다: text = new StringBuilder() |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot.Points.FirstOrDefault(point => point.Key == key) |
| 1520 | local-declaration | 지역 변수를 선언합니다: var display = Snapshot.Points.FirstOrDefault(point => point.Key == key); |
| 1520 | variable-initializer | 변수의 초기값을 지정합니다: display = Snapshot.Points.FirstOrDefault(point => point.Key == key) |
| 1521 | if | 조건에 따라 분기합니다: if (display is not null) |
| 1523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) |
| 1523 | local-declaration | 지역 변수를 선언합니다: var level = CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds); |
| 1523 | variable-initializer | 변수의 초기값을 지정합니다: level = CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) |
| 1524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine($"표시 상태: {display.MeasurementStatusText}\n표시 편차: {display.MeasurementErrorText} µm · {(level.HasValue && !display.IsMasked ? $"L{level.Value + 1}" : "Level 없음")}\n근거: {display.MeasurementBasisText}") |
| 1524 | conditional-expression | 조건에 따라 결과식을 선택합니다: level.HasValue && !display.IsMasked ? $"L{level.Value + 1}" : "Level 없음" |
| 1525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine("보정에 사용된 측정 이력을 표시합니다. 아래 원측정/raw는 그대로 보존하며 표시 편차를 추가 보정으로 재누적하지 않습니다.") |
| 1525 | if | 조건에 따라 분기합니다: if (display.UsesAppliedMeasurement) |
| 1526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(display.MeasurementSourcePath) |
| 1526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine("표시 근거 파일: " + display.MeasurementSourcePath) |
| 1526 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(display.MeasurementSourcePath)) |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.TryGetValue(key, out var imported) |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine("최근 결과 파일: " + imported.Path) |
| 1527 | if | 조건에 따라 분기합니다: if (_displayedImports.TryGetValue(key, out var imported)) |
| 1529 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 1529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine(JsonSerializer.Serialize(p, new JsonSerializerOptions { WriteIndented = true })) |
| 1529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(p, new JsonSerializerOptions { WriteIndented = true }) |
| 1529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.History.Where(h => h.Key == key) |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine(JsonSerializer.Serialize(item)) |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(item) |
| 1530 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in _engine.History.Where(h => h.Key == key)) |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowDetails("원측정·변경 이력 · DESIGN µm / 원시 단위 명시", text.ToString()) |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.ToString() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowPoint"]
 N0["L1518 if"]
 M -->|포함| N0
 N1["L1521 if"]
 M -->|포함| N1
 N2["L1525 if"]
 N1 -->|포함| N2
 N3["L1526 if"]
 N1 -->|포함| N3
 N4["L1527 if"]
 N1 -->|포함| N4
 N5["L1530 foreach"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportSession` · L1534–1557

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1534–1557](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1534-L1557)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:538–538](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L538-L538) | ImportSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1536 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1537 | ReadSessionFileAsync | resolved | System.Threading.Tasks.Task<(byte[] Bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Bundle)> Drilling.UI.Menu.Menus.CManualInspectionController.ReadSessionFileAsync(string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1694 |
| 1538 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1539 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1542 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1543 | new CManualInspectionReplayBackend | candidate | OverloadResolutionFailure |
| 1547 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 1547 | bundle.Session.Points.Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1547 | bundle.Session.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1548 | _engine.RestoreSession | candidate | OverloadResolutionFailure |
| 1549 | _engine.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 1550 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1687 |
| 1550 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1746 |
| 1556 | _displayedImports.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Clear() |
| 1556 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(false, "json") |
| 1536 | if | 조건에 따라 분기합니다: if (file is null) |
| 1536 | local-declaration | 지역 변수를 선언합니다: var file = ChooseFile(false, "json"); |
| 1536 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1536 | variable-initializer | 변수의 초기값을 지정합니다: file = ChooseFile(false, "json") |
| 1537 | await | 비동기 완료를 기다립니다: await ReadSessionFileAsync(file, token) |
| 1537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSessionFileAsync(file, token) |
| 1537 | local-declaration | 지역 변수를 선언합니다: var bundle = (await ReadSessionFileAsync(file, token)).Bundle ?? throw new InvalidDataException("세션 파일이 비어 있습니다."); |
| 1537 | variable-initializer | 변수의 초기값을 지정합니다: bundle = (await ReadSessionFileAsync(file, token)).Bundle ?? throw new InvalidDataException("세션 파일이 비어 있습니다.") |
| 1538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("세션 파일이 비어 있습니다.") |
| 1538 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("세션 파일이 비어 있습니다.") |
| 1539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("지원하지 않는 네이티브 세션 버전입니다.") |
| 1539 | if | 조건에 따라 분기합니다: if (bundle.SchemaVersion != 1) |
| 1539 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("지원하지 않는 네이티브 세션 버전입니다."); |
| 1540 | if | 조건에 따라 분기합니다: if (bundle.Simulation) |
| 1542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("실제 설비 모드에 SIM 세션을 적용할 수 없습니다.") |
| 1542 | if | 조건에 따라 분기합니다: if (!_production.IsSimulation) |
| 1542 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("실제 설비 모드에 SIM 세션을 적용할 수 없습니다."); |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReplayBackend(bundle.Scenario, _production.StateDirectory, bundle.Session) |
| 1543 | local-declaration | 지역 변수를 선언합니다: var simulation = new CManualInspectionReplayBackend(bundle.Scenario, _production.StateDirectory, bundle.Session); |
| 1543 | variable-initializer | 변수의 초기값을 지정합니다: simulation = new CManualInspectionReplayBackend(bundle.Scenario, _production.StateDirectory, bundle.Session) |
| 1544 | assignment | 값을 대상에 대입합니다: _backend = simulation |
| 1546 | assignment | 값을 대상에 대입합니다: _backend = _production |
| 1546 | else | 앞 조건이 거짓인 경로입니다: else |
| 1547 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()) |
| 1547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()) |
| 1547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Session.Points.Select(p => p.Key).ToArray() |
| 1547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Session.Points.Select(p => p.Key) |
| 1547 | local-declaration | 지역 변수를 선언합니다: var next = await _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()); |
| 1547 | variable-initializer | 변수의 초기값을 지정합니다: next = await _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()) |
| 1548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RestoreSession(bundle.Session, next.Context, next.Points, next.Values, next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 1549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.SeedConsumedMeasurements(_backend.ConsumedMeasurements) |
| 1550 | assignment | 값을 대상에 대입합니다: _source = next |
| 1550 | assignment | 값을 대상에 대입합니다: _status = "실제 Recipe/Run/보정과 대조해 세션을 불러왔습니다. 자동 동작은 재개하지 않습니다." |
| 1550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 1550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(bundle) |
| 1551 | assignment | 값을 대상에 대입합니다: _explicitResultView = false |
| 1552 | assignment | 값을 대상에 대입합니다: _stageX = _stageY = double.NaN |
| 1552 | assignment | 값을 대상에 대입합니다: _stageY = double.NaN |
| 1552 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 1553 | assignment | 값을 대상에 대입합니다: _syncPending = _engine.HasIncompleteMeasurements && next.ImportedResults.Count > 0 |
| 1554 | assignment | 값을 대상에 대입합니다: _syncQueued = _syncPending |
| 1555 | assignment | 값을 대상에 대입합니다: _synchronizationText = "현재 세션 연결 · 최근 측정·활성 보정 자동 확인" |
| 1556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.Clear() |
| 1556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ImportSession"]
 N0["L1536 if"]
 M -->|포함| N0
 N1["L1539 if"]
 M -->|포함| N1
 N2["L1540 if"]
 M -->|포함| N2
 N3["L1542 if"]
 N2 -->|포함| N3
 N4["L1546 else"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportSession` · L1559–1566

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1559–1566](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1559-L1566)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:539–539](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L539-L539) | ExportSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1561 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1562 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1563 | Bundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 1564 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 1564 | WriteSessionFile | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.WriteSessionFile(string, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1730 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("내보낼 작업 상태가 없습니다.") |
| 1561 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1561 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("내보낼 작업 상태가 없습니다."); |
| 1562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true, "json") |
| 1562 | if | 조건에 따라 분기합니다: if (file is null) |
| 1562 | local-declaration | 지역 변수를 선언합니다: var file = ChooseFile(true, "json"); |
| 1562 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1562 | variable-initializer | 변수의 초기값을 지정합니다: file = ChooseFile(true, "json") |
| 1563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bundle() |
| 1563 | local-declaration | 지역 변수를 선언합니다: var captured=Bundle(); |
| 1563 | variable-initializer | 변수의 초기값을 지정합니다: captured=Bundle() |
| 1564 | await | 비동기 완료를 기다립니다: await Task.Run(() => WriteSessionFile(file, captured, JsonOptions), token) |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => WriteSessionFile(file, captured, JsonOptions), token) |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteSessionFile(file, captured, JsonOptions) |
| 1565 | assignment | 값을 대상에 대입합니다: _status = "현재 세션을 JSON으로 내보냈습니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportSession"]
 N0["L1561 if"]
 M -->|포함| N0
 N1["L1562 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportCsv` · L1568–1588

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1568–1588](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1568-L1588)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:540–540](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L540-L540) | ExportCsv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1570 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1571 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1573 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder(string?) |
| 1574 | .Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 1575 | Snapshot.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1578 | candidates.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(string) |
| 1580 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |
| 1585 | sb.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1585 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1585 | row.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<object?>.Select<object?, string>(System.Func<object?, string>) |
| 1587 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Text.Encoding, System.Threading.CancellationToken) |
| 1587 | sb.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 1587 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("내보낼 결과가 없습니다.") |
| 1570 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1570 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("내보낼 결과가 없습니다."); |
| 1571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true, "csv") |
| 1571 | if | 조건에 따라 분기합니다: if (file is null) |
| 1571 | local-declaration | 지역 변수를 선언합니다: var file = ChooseFile(true, "csv"); |
| 1571 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1571 | variable-initializer | 변수의 초기값을 지정합니다: file = ChooseFile(true, "csv") |
| 1573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder("KEY,CELL,HEAD,SHOT,BEAM,ROW,COLUMN,DESIGN_X_MM,DESIGN_Y_MM,WORK_JUDGE,WORK_DX_DESIGN_UM,WORK_DY_DESIGN_UM,ORIGINAL_JUDGE,ORIGINAL_DX_DESIGN_UM,ORIGINAL_DY_DESIGN_UM,STATE_SOURCE,REFERENCE_KEY,BASE_X_DE… |
| 1573 | local-declaration | 지역 변수를 선언합니다: var sb = new StringBuilder("KEY,CELL,HEAD,SHOT,BEAM,ROW,COLUMN,DESIGN_X_MM,DESIGN_Y_MM,WORK_JUDGE,WORK_DX_DESIGN_UM,WORK_DY_DESIGN_UM,ORIGINAL_JUDGE,ORIGINAL_DX_DESIGN_UM,ORIGINAL_DY_DESIGN_UM,STATE_SOURCE,REFERENCE_KEY,BASE_X_DES |
| 1573 | variable-initializer | 변수의 초기값을 지정합니다: sb = new StringBuilder("KEY,CELL,HEAD,SHOT,BEAM,ROW,COLUMN,DESIGN_X_MM,DESIGN_Y_MM,WORK_JUDGE,WORK_DX_DESIGN_UM,WORK_DY_DESIGN_UM,ORIGINAL_JUDGE,ORIGINAL_DX_DESIGN_UM,ORIGINAL_DY_DESIGN_UM,STATE_SOURCE,REFERENCE_KEY,BASE_X_DESIGN_ |
| 1574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Rows.ToDictionary(r => r.Key) |
| 1574 | local-declaration | 지역 변수를 선언합니다: var bases = _engine.ActiveOffsets; |
| 1574 | local-declaration | 지역 변수를 선언합니다: var candidates = _engine.Candidate?.Rows.ToDictionary(r => r.Key) ?? []; |
| 1574 | variable-initializer | 변수의 초기값을 지정합니다: bases = _engine.ActiveOffsets |
| 1574 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _engine.Candidate?.Rows.ToDictionary(r => r.Key) ?? [] |
| 1575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot.Points.ToDictionary(point => point.Key, StringComparer.Ordinal) |
| 1575 | local-declaration | 지역 변수를 선언합니다: var displayPoints = Snapshot.Points.ToDictionary(point => point.Key, StringComparer.Ordinal); |
| 1575 | variable-initializer | 변수의 초기값을 지정합니다: displayPoints = Snapshot.Points.ToDictionary(point => point.Key, StringComparer.Ordinal) |
| 1576 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in _engine.Points) |
| 1578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.GetValueOrDefault(p.Key) |
| 1578 | local-declaration | 지역 변수를 선언합니다: var b = bases[p.Key]; |
| 1578 | local-declaration | 지역 변수를 선언합니다: var f = candidates.GetValueOrDefault(p.Key)?.Final; |
| 1578 | variable-initializer | 변수의 초기값을 지정합니다: b = bases[p.Key] |
| 1578 | variable-initializer | 변수의 초기값을 지정합니다: f = candidates.GetValueOrDefault(p.Key)?.Final |
| 1579 | local-declaration | 지역 변수를 선언합니다: var display = displayPoints[p.Key]; |
| 1579 | variable-initializer | 변수의 초기값을 지정합니다: display = displayPoints[p.Key] |
| 1580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) |
| 1580 | conditional-expression | 조건에 따라 결과식을 선택합니다: display.HasMeasurementHistory ? CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) : null |
| 1580 | local-declaration | 지역 변수를 선언합니다: var level = display.HasMeasurementHistory ? CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) : null; |
| 1580 | variable-initializer | 변수의 초기값을 지정합니다: level = display.HasMeasurementHistory ? CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) : null |
| 1581 | local-declaration | 지역 변수를 선언합니다: object?[] row = [p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.Row+1,p.Column+1,p.XMm,p.YMm,p.Judge,p.ErrorXUm,p.ErrorYUm, p.OriginalMeasurement?.Judge,p.OriginalMeasurement?.ErrorXUm,p.OriginalMeasurement?.ErrorYUm,p.Source,p.Proxy |
| 1581 | variable-initializer | 변수의 초기값을 지정합니다: row = [p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.Row+1,p.Column+1,p.XMm,p.YMm,p.Judge,p.ErrorXUm,p.ErrorYUm, p.OriginalMeasurement?.Judge,p.OriginalMeasurement?.ErrorXUm,p.OriginalMeasurement?.ErrorYUm,p.Source,p.ProxySource?.Re |
| 1584 | conditional-expression | 조건에 따라 결과식을 선택합니다: level.HasValue ? $"L{level.Value+1}" : "" |
| 1585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sb.AppendLine(string.Join(",", row.Select(Q))) |
| 1585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", row.Select(Q)) |
| 1585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Select(Q) |
| 1587 | assignment | 값을 대상에 대입합니다: _status = "작업·원측정·보정 기준을 구분한 CSV를 내보냈습니다." |
| 1587 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(file, sb.ToString(), new UTF8Encoding(true), token) |
| 1587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(file, sb.ToString(), new UTF8Encoding(true), token) |
| 1587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sb.ToString() |
| 1587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportCsv"]
 N0["L1570 if"]
 M -->|포함| N0
 N1["L1571 if"]
 M -->|포함| N1
 N2["L1576 foreach"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Q` · L1572–1572

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1572–1572](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1572-L1572)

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
| 1572 | (value is double d ? d.ToString("R", CultureInfo.InvariantCulture) : value?.ToString() ?? "").Replace | resolved | string string.Replace(string, string?) |
| 1572 | d.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1572 | .ToString | resolved · 동적 구현 선택 가능 | string? object.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (value is double d ? d.ToString("R", CultureInfo.InvariantCulture) : value?.ToString() ?? "").Replace("\"", "\"\"") |
| 1572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: d.ToString("R", CultureInfo.InvariantCulture) |
| 1572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 1572 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is double d ? d.ToString("R", CultureInfo.InvariantCulture) : value?.ToString() ?? "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportOffsetBundle` · L1590–1612

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1590–1612](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1590-L1612)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:591–591](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L591-L591) | ExportOffsetBundle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1592 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1593 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1595 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |
| 1597 | _engine.Candidate!.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1603 | edit.InitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1604 | _source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1604 | _source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1604 | initialized.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1605 | edit.InitializationOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1607 | _backend.ExportOffsetBundleAsync | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 모델을 불러오세요.") |
| 1592 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1592 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 모델을 불러오세요."); |
| 1593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true,"json") |
| 1593 | local-declaration | 지역 변수를 선언합니다: var path=requestedPath??ChooseFile(true,"json"); |
| 1593 | variable-initializer | 변수의 초기값을 지정합니다: path=requestedPath??ChooseFile(true,"json") |
| 1594 | if | 조건에 따라 분기합니다: if (path is null) |
| 1594 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1595 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source,token) |
| 1595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source,token) |
| 1596 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.HasPendingOffsetEdit ? _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) : _engine.ActiveOffsets |
| 1596 | local-declaration | 지역 변수를 선언합니다: var values=_engine.HasPendingOffsetEdit ? _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) : _engine.ActiveOffsets; |
| 1596 | variable-initializer | 변수의 초기값을 지정합니다: values=_engine.HasPendingOffsetEdit ? _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) : _engine.ActiveOffsets |
| 1597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) |
| 1599 | local-declaration | 지역 변수를 선언합니다: var exportSource=_source; |
| 1599 | variable-initializer | 변수의 초기값을 지정합니다: exportSource=_source |
| 1600 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 1602 | local-declaration | 지역 변수를 선언합니다: var edit=_engine.Candidate!; |
| 1602 | variable-initializer | 변수의 초기값을 지정합니다: edit=_engine.Candidate! |
| 1603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1603 | local-declaration | 지역 변수를 선언합니다: var initialized=edit.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal); |
| 1603 | variable-initializer | 변수의 초기값을 지정합니다: initialized=edit.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1604 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=true |
| 1604 | assignment | 값을 대상에 대입합니다: Points=_source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray() |
| 1604 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) |
| 1604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray() |
| 1604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }) |
| 1604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Contains(p.OffsetKey) |
| 1604 | assignment | 값을 대상에 대입합니다: exportSource=_source with { HasExplicitMeasurementState=true,Points=_source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray(), InitializationCellNos=edit.InitializationCellNos, |
| 1605 | assignment | 값을 대상에 대입합니다: InitializationCellNos=edit.InitializationCellNos |
| 1605 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=edit.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1607 | await | 비동기 완료를 기다립니다: await _backend.ExportOffsetBundleAsync(exportSource,values,path, _engine.HasPendingOffsetEdit, _engine.HasPendingOffsetEdit && (_engine.Candidate!.InitializeAllReviewRows &#124;&#124; !_engine.Candidate.IsMeasurementOffsetInitialization),to |
| 1607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExportOffsetBundleAsync(exportSource,values,path, _engine.HasPendingOffsetEdit, _engine.HasPendingOffsetEdit && (_engine.Candidate!.InitializeAllReviewRows &#124;&#124; !_engine.Candidate.IsMeasurementOffsetInitialization… |
| 1610 | assignment | 값을 대상에 대입합니다: _status=_engine.HasPendingOffsetEdit?"통합 Offset 작업파일을 내보냈습니다 · 미저장 표시 · 실제 활성 보정 변경 없음" :"현재 적용된 모델 통합 Offset과 보호 설정 참고값·최종 좌표를 파일 하나로 내보냈습니다. 미적용 측정 후보는 제외했습니다." |
| 1610 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.HasPendingOffsetEdit?"통합 Offset 작업파일을 내보냈습니다 · 미저장 표시 · 실제 활성 보정 변경 없음" :"현재 적용된 모델 통합 Offset과 보호 설정 참고값·최종 좌표를 파일 하나로 내보냈습니다. 미적용 측정 후보는 제외했습니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportOffsetBundle"]
 N0["L1592 if"]
 M -->|포함| N0
 N1["L1594 if"]
 M -->|포함| N1
 N2["L1600 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportFinalOffsets` · L1614–1646

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1614–1646](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1614-L1646)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:593–593](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L593-L593) | ExportFinalOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1616 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1622 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |
| 1623 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1624 | string.Concat | resolved | string string.Concat<char>(System.Collections.Generic.IEnumerable<char>) |
| 1624 | _source.Context.RecipeId.Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 1624 | Path.GetInvalidFileNameChars().Contains | resolved | bool System.ReadOnlySpan<char>.Contains<char>(char) |
| 1624 | Path.GetInvalidFileNameChars | resolved | char[] System.IO.Path.GetInvalidFileNameChars() |
| 1625 | .ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 1626 | new SaveFileDialog | unresolved | None |
| 1627 | dialog.ShowDialog | unresolved | None |
| 1629 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1632 | _finalOffsetReadGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 1635 | _backend.ExportFinalOffsetBundleAsync | candidate | OverloadResolutionFailure |
| 1636 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1637 | AcceptFinalOffsets | candidate | OverloadResolutionFailure |
| 1645 | _finalOffsetReadGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 1645 | ScheduleFinalOffsetFollowup | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:369 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 모델을 불러오세요.") |
| 1616 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1616 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 모델을 불러오세요."); |
| 1617 | local-declaration | 지역 변수를 선언합니다: var path=requestedPath; |
| 1617 | variable-initializer | 변수의 초기값을 지정합니다: path=requestedPath |
| 1618 | if | 조건에 따라 분기합니다: if (path is null) |
| 1620 | if | 조건에 따라 분기합니다: if (ChooseFile==DefaultChooseFile) |
| 1622 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 1622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 1623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(_finalOffsetStatus) |
| 1623 | if | 조건에 따라 분기합니다: if (_finalOffsets is null) |
| 1623 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(_finalOffsetStatus); |
| 1624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Concat(_source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch)) |
| 1624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch) |
| 1624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars().Contains(ch) |
| 1624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars() |
| 1624 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.GetInvalidFileNameChars().Contains(ch)?'_':ch |
| 1624 | local-declaration | 지역 변수를 선언합니다: var name=string.Concat(_source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch)); |
| 1624 | variable-initializer | 변수의 초기값을 지정합니다: name=string.Concat(_source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch)) |
| 1625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("yyyyMMddHHmmssfff",CultureInfo.InvariantCulture) |
| 1625 | local-declaration | 지역 변수를 선언합니다: var revision=_finalOffsets.SavedAt?.ToString("yyyyMMddHHmmssfff",CultureInfo.InvariantCulture)??"initial"; |
| 1625 | variable-initializer | 변수의 초기값을 지정합니다: revision=_finalOffsets.SavedAt?.ToString("yyyyMMddHHmmssfff",CultureInfo.InvariantCulture)??"initial" |
| 1626 | assignment | 값을 대상에 대입합니다: Filter="최종 저장 Offset (*.json)&#124;*.json" |
| 1626 | assignment | 값을 대상에 대입합니다: DefaultExt=".json" |
| 1626 | assignment | 값을 대상에 대입합니다: FileName=$"{name}_final_r{revision}.json" |
| 1626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SaveFileDialog { Filter="최종 저장 Offset (*.json)&#124;*.json",DefaultExt=".json",FileName=$"{name}_final_r{revision}.json" } |
| 1626 | local-declaration | 지역 변수를 선언합니다: var dialog=new SaveFileDialog { Filter="최종 저장 Offset (*.json)&#124;*.json",DefaultExt=".json",FileName=$"{name}_final_r{revision}.json" }; |
| 1626 | variable-initializer | 변수의 초기값을 지정합니다: dialog=new SaveFileDialog { Filter="최종 저장 Offset (*.json)&#124;*.json",DefaultExt=".json",FileName=$"{name}_final_r{revision}.json" } |
| 1627 | assignment | 값을 대상에 대입합니다: path=dialog.ShowDialog()==true?dialog.FileName:null |
| 1627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 1627 | conditional-expression | 조건에 따라 결과식을 선택합니다: dialog.ShowDialog()==true?dialog.FileName:null |
| 1629 | assignment | 값을 대상에 대입합니다: path=ChooseFile(true,"json") |
| 1629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true,"json") |
| 1629 | else | 앞 조건이 거짓인 경로입니다: else |
| 1631 | if | 조건에 따라 분기합니다: if (path is null) |
| 1631 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1632 | await | 비동기 완료를 기다립니다: await _finalOffsetReadGate.WaitAsync(token) |
| 1632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.WaitAsync(token) |
| 1633 | try | 예외 처리 범위입니다: try |
| 1635 | await | 비동기 완료를 기다립니다: await _backend.ExportFinalOffsetBundleAsync(_source,path,token) |
| 1635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExportFinalOffsetBundleAsync(_source,path,token) |
| 1635 | local-declaration | 지역 변수를 선언합니다: var saved=await _backend.ExportFinalOffsetBundleAsync(_source,path,token); |
| 1635 | variable-initializer | 변수의 초기값을 지정합니다: saved=await _backend.ExportFinalOffsetBundleAsync(_source,path,token) |
| 1636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("최종 저장 보정 내보내기 결과를 확인할 수 없습니다.") |
| 1636 | if | 조건에 따라 분기합니다: if (saved is null) |
| 1636 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("최종 저장 보정 내보내기 결과를 확인할 수 없습니다."); |
| 1637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcceptFinalOffsets(saved) |
| 1638 | assignment | 값을 대상에 대입합니다: _status="현재 모델의 최종 저장 누적 Offset·보호 설정 참고값·최종 좌표를 내보냈습니다. 작업 중인 미저장 후보와 원측정은 유지했습니다." |
| 1640 | catch | 지정 예외를 처리합니다: catch  |
| 1642 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 1642 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="최종 저장 보정 내보내기 실패 · 최신 기준을 다시 확인하세요." |
| 1643 | throw | 예외를 발생/전달합니다: throw; |
| 1645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.Release() |
| 1645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleFinalOffsetFollowup() |
| 1645 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportFinalOffsets"]
 N0["L1616 if"]
 M -->|포함| N0
 N1["L1618 if"]
 M -->|포함| N1
 N2["L1620 if"]
 N1 -->|포함| N2
 N3["L1623 if"]
 N2 -->|포함| N3
 N4["L1629 else"]
 N2 -->|포함| N4
 N5["L1631 if"]
 M -->|포함| N5
 N6["L1633 try"]
 M -->|포함| N6
 N7["L1636 if"]
 N6 -->|포함| N7
 N8["L1640 catch"]
 N6 -->|포함| N8
 N9["L1645 finally"]
 N6 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportCurrentOffsetCsv` · L1648–1680

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1648–1680](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1648-L1680)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:595–595](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L595-L595) | ExportCurrentOffsetCsv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1650 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1657 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:288 |
| 1658 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1659 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1660 | CreateCurrentOffsetCsvSaveDialog | resolved | SaveFileDialog Drilling.UI.Menu.Menus.CManualInspectionController.CreateCurrentOffsetCsvSaveDialog(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1682 |
| 1661 | dialog.ShowDialog | unresolved | None |
| 1664 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1667 | _finalOffsetReadGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 1672 | _backend.ExportCurrentOffsetCsvAsync | candidate | OverloadResolutionFailure |
| 1673 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1674 | AcceptFinalOffsets | candidate | OverloadResolutionFailure |
| 1675 | StringComparer.OrdinalIgnoreCase.Equals | resolved | bool System.StringComparer.Equals(string?, string?) |
| 1675 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 1675 | Path.GetFullPath | candidate | OverloadResolutionFailure |
| 1679 | _finalOffsetReadGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 1679 | ScheduleFinalOffsetFollowup | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:369 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 모델을 불러오세요.") |
| 1650 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1650 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 모델을 불러오세요."); |
| 1651 | local-declaration | 지역 변수를 선언합니다: var path=requestedPath; |
| 1651 | variable-initializer | 변수의 초기값을 지정합니다: path=requestedPath |
| 1652 | local-declaration | 지역 변수를 선언합니다: var overwriteConfirmed=false; |
| 1652 | variable-initializer | 변수의 초기값을 지정합니다: overwriteConfirmed=false |
| 1653 | if | 조건에 따라 분기합니다: if (path is null) |
| 1655 | if | 조건에 따라 분기합니다: if (ChooseFile==DefaultChooseFile) |
| 1657 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 1657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 1658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_finalOffsets.FilePath) |
| 1658 | if | 조건에 따라 분기합니다: if (_finalOffsets is null &#124;&#124; string.IsNullOrWhiteSpace(_finalOffsets.FilePath)) |
| 1659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 모델에 내보낼 최종 Review Offset CSV가 없습니다.") |
| 1659 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 모델에 내보낼 최종 Review Offset CSV가 없습니다."); |
| 1660 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateCurrentOffsetCsvSaveDialog(_finalOffsets) |
| 1660 | local-declaration | 지역 변수를 선언합니다: var dialog=CreateCurrentOffsetCsvSaveDialog(_finalOffsets); |
| 1660 | variable-initializer | 변수의 초기값을 지정합니다: dialog=CreateCurrentOffsetCsvSaveDialog(_finalOffsets) |
| 1661 | assignment | 값을 대상에 대입합니다: path=dialog.ShowDialog()==true?dialog.FileName:null |
| 1661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 1661 | conditional-expression | 조건에 따라 결과식을 선택합니다: dialog.ShowDialog()==true?dialog.FileName:null |
| 1662 | assignment | 값을 대상에 대입합니다: overwriteConfirmed=path is not null |
| 1664 | assignment | 값을 대상에 대입합니다: path=ChooseFile(true,"csv") |
| 1664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true,"csv") |
| 1664 | else | 앞 조건이 거짓인 경로입니다: else |
| 1666 | if | 조건에 따라 분기합니다: if (path is null) |
| 1666 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1667 | await | 비동기 완료를 기다립니다: await _finalOffsetReadGate.WaitAsync(token) |
| 1667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.WaitAsync(token) |
| 1668 | try | 예외 처리 범위입니다: try |
| 1672 | await | 비동기 완료를 기다립니다: await _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed) |
| 1672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed) |
| 1672 | local-declaration | 지역 변수를 선언합니다: var saved=await _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed); |
| 1672 | variable-initializer | 변수의 초기값을 지정합니다: saved=await _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed) |
| 1673 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Offset CSV 내보내기 결과를 확인할 수 없습니다.") |
| 1673 | if | 조건에 따라 분기합니다: if (saved is null) |
| 1673 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Offset CSV 내보내기 결과를 확인할 수 없습니다."); |
| 1674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcceptFinalOffsets(saved) |
| 1675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StringComparer.OrdinalIgnoreCase.Equals(Path.GetFullPath(path),Path.GetFullPath(saved.FilePath)) |
| 1675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 1675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved.FilePath) |
| 1675 | local-declaration | 지역 변수를 선언합니다: var same=StringComparer.OrdinalIgnoreCase.Equals(Path.GetFullPath(path),Path.GetFullPath(saved.FilePath)); |
| 1675 | variable-initializer | 변수의 초기값을 지정합니다: same=StringComparer.OrdinalIgnoreCase.Equals(Path.GetFullPath(path),Path.GetFullPath(saved.FilePath)) |
| 1676 | assignment | 값을 대상에 대입합니다: _status=same?"기존 최종 Offset CSV를 확인했습니다. 원본 파일·작업값은 유지합니다." :"현재 모델의 최종 Offset CSV 전체를 내보냈습니다. 미저장 작업값·원측정은 포함하지 않습니다." |
| 1676 | conditional-expression | 조건에 따라 결과식을 선택합니다: same?"기존 최종 Offset CSV를 확인했습니다. 원본 파일·작업값은 유지합니다." :"현재 모델의 최종 Offset CSV 전체를 내보냈습니다. 미저장 작업값·원측정은 포함하지 않습니다." |
| 1679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.Release() |
| 1679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleFinalOffsetFollowup() |
| 1679 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportCurrentOffsetCsv"]
 N0["L1650 if"]
 M -->|포함| N0
 N1["L1653 if"]
 M -->|포함| N1
 N2["L1655 if"]
 N1 -->|포함| N2
 N3["L1658 if"]
 N2 -->|포함| N3
 N4["L1664 else"]
 N2 -->|포함| N4
 N5["L1666 if"]
 M -->|포함| N5
 N6["L1668 try"]
 M -->|포함| N6
 N7["L1673 if"]
 N6 -->|포함| N7
 N8["L1679 finally"]
 N6 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateCurrentOffsetCsvSaveDialog` · L1682–1685

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1682–1685](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1682-L1685)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1660–1660](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1660-L1660) | CreateCurrentOffsetCsvSaveDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1683 | new | unresolved | None |
| 1684 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1685 | Path.GetFileNameWithoutExtension | resolved | string? System.IO.Path.GetFileNameWithoutExtension(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1683 | assignment | 값을 대상에 대입합니다: Filter="현재 Offset CSV (*.csv)&#124;*.csv" |
| 1683 | assignment | 값을 대상에 대입합니다: DefaultExt=".csv" |
| 1683 | assignment | 값을 대상에 대입합니다: AddExtension=true |
| 1683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { Filter="현재 Offset CSV (*.csv)&#124;*.csv",DefaultExt=".csv",AddExtension=true, InitialDirectory=Path.GetDirectoryName(saved.FilePath), FileName=Path.GetFileNameWithoutExtension(saved.FileName)+"_export.csv",OverwriteP… |
| 1684 | assignment | 값을 대상에 대입합니다: InitialDirectory=Path.GetDirectoryName(saved.FilePath) |
| 1684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(saved.FilePath) |
| 1685 | assignment | 값을 대상에 대입합니다: FileName=Path.GetFileNameWithoutExtension(saved.FileName)+"_export.csv" |
| 1685 | assignment | 값을 대상에 대입합니다: OverwritePrompt=true |
| 1685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(saved.FileName) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearMeasurementReceipt` · L1687–1687

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1687–1687](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1687-L1687)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:726–726](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L726-L726) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:859–859](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L859-L859) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:967–967](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L967-L967) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1102–1102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1102-L1102) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1471–1471](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1471-L1471) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1550–1550](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1550-L1550) | ClearMeasurementReceipt | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1687 | assignment | 값을 대상에 대입합니다: _lastMeasuredPointKey=null |
| 1687 | assignment | 값을 대상에 대입합니다: _lastMeasurementText="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Bundle` · L1689–1689

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689–1689](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1689-L1689)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:814–814](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L814-L814) | Bundle | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1563–1563](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1563-L1563) | Bundle | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1817–1817](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1817-L1817) | Bundle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1689 | BundleWithSession | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.BundleWithSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1690 |
| 1689 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BundleWithSession(_engine.CaptureSession()) |
| 1689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BundleWithSession` · L1690–1692

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1690–1692](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1690-L1692)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1071–1071](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1071-L1071) | BundleWithSession | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689–1689](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1689-L1689) | BundleWithSession | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1817–1817](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1817-L1817) | BundleWithSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1691 | new | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle.SessionBundle(int, bool, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, bool, string, double[], string[]) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1850 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, _backend is CManualInspectionReplayBackend, _simulationScenario, session, _allowManual, _levelMetric, _levelBounds, _levelNames) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSessionFileAsync` · L1694–1703

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1694–1703](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1694-L1703)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:743–743](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L743-L743) | ReadSessionFileAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1085–1085](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1085-L1085) | ReadSessionFileAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1537–1537](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1537-L1537) | ReadSessionFileAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1695 | Task.Run | resolved | System.Threading.Tasks.Task<(byte[] bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? bundle)> System.Threading.Tasks.Task.Run<(byte[] bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? bundle)>(System.Func<System.Threading.Tasks.Task<(byte[] bytes, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? bundle)>?>, System.Threading.CancellationToken) |
| 1698 | System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<byte[]> System.Threading.Tasks.Task<byte[]>.ConfigureAwait(bool) |
| 1698 | System.IO.File.ReadAllBytesAsync | resolved | System.Threading.Tasks.Task<byte[]> System.IO.File.ReadAllBytesAsync(string, System.Threading.CancellationToken) |
| 1699 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1700 | ParseSession | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? Drilling.UI.Menu.Menus.CManualInspectionController.ParseSession(byte[]) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1705 |
| 1701 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { // Preserve the exact disk image until draft recovery has been decided. var bytes = await System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait(false); token.ThrowIfCancellationRequested(); … |
| 1698 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait(false) |
| 1698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait(false) |
| 1698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytesAsync(path, token) |
| 1698 | local-declaration | 지역 변수를 선언합니다: var bytes = await System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait(false); |
| 1698 | variable-initializer | 변수의 초기값을 지정합니다: bytes = await System.IO.File.ReadAllBytesAsync(path, token).ConfigureAwait(false) |
| 1699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseSession(bytes) |
| 1700 | local-declaration | 지역 변수를 선언합니다: var bundle = ParseSession(bytes); |
| 1700 | variable-initializer | 변수의 초기값을 지정합니다: bundle = ParseSession(bytes) |
| 1701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1702 | return | 호출자에게 값 또는 제어를 반환합니다: return (bytes, bundle); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseSession` · L1705–1718

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1705–1718](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1705-L1718)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1700–1700](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1700-L1700) | ParseSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1708 | json.StartsWith | resolved | bool System.ReadOnlySpan<byte>.StartsWith<byte>(System.ReadOnlySpan<byte>) |
| 1710 | json.StartsWith | resolved | bool System.ReadOnlySpan<byte>.StartsWith<byte>(System.ReadOnlySpan<byte>) |
| 1710 | json.StartsWith | resolved | bool System.ReadOnlySpan<byte>.StartsWith<byte>(System.ReadOnlySpan<byte>) |
| 1711 | json.StartsWith | resolved | bool System.ReadOnlySpan<byte>.StartsWith<byte>(System.ReadOnlySpan<byte>) |
| 1711 | json.StartsWith | resolved | bool System.ReadOnlySpan<byte>.StartsWith<byte>(System.ReadOnlySpan<byte>) |
| 1714 | new StreamReader | resolved | System.IO.StreamReader.StreamReader(System.IO.Stream, System.Text.Encoding?, bool) |
| 1714 | new MemoryStream | resolved | System.IO.MemoryStream.MemoryStream(byte[], bool) |
| 1715 | JsonSerializer.Deserialize<SessionBundle> | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(string, System.Text.Json.JsonSerializerOptions?) |
| 1715 | reader.ReadToEnd | resolved · 동적 구현 선택 가능 | string System.IO.StreamReader.ReadToEnd() |
| 1717 | JsonSerializer.Deserialize<SessionBundle> | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(System.ReadOnlySpan<byte>, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1707 | local-declaration | 지역 변수를 선언합니다: ReadOnlySpan<byte> json = bytes; |
| 1707 | variable-initializer | 변수의 초기값을 지정합니다: json = bytes |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.StartsWith(Encoding.UTF8.Preamble) |
| 1708 | if | 조건에 따라 분기합니다: if (json.StartsWith(Encoding.UTF8.Preamble)) |
| 1709 | assignment | 값을 대상에 대입합니다: json = json[Encoding.UTF8.Preamble.Length..] |
| 1710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.StartsWith(Encoding.Unicode.Preamble) |
| 1710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.StartsWith(Encoding.BigEndianUnicode.Preamble) |
| 1710 | else | 앞 조건이 거짓인 경로입니다: else |
| 1710 | if | 조건에 따라 분기합니다: if (json.StartsWith(Encoding.Unicode.Preamble) &#124;&#124; json.StartsWith(Encoding.BigEndianUnicode.Preamble) &#124;&#124; json.StartsWith(Encoding.UTF32.Preamble) &#124;&#124; json.StartsWith(new byte[] { 0, 0, 0xfe, 0xff })) |
| 1711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.StartsWith(Encoding.UTF32.Preamble) |
| 1711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.StartsWith(new byte[] { 0, 0, 0xfe, 0xff }) |
| 1714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamReader(new MemoryStream(bytes, writable: false), Encoding.UTF8, detectEncodingFromByteOrderMarks: true) |
| 1714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MemoryStream(bytes, writable: false) |
| 1714 | using-declaration | 정리할 자원을 선언합니다: using var reader = new StreamReader(new MemoryStream(bytes, writable: false), Encoding.UTF8, detectEncodingFromByteOrderMarks: true); |
| 1714 | variable-initializer | 변수의 초기값을 지정합니다: reader = new StreamReader(new MemoryStream(bytes, writable: false), Encoding.UTF8, detectEncodingFromByteOrderMarks: true) |
| 1715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<SessionBundle>(reader.ReadToEnd()) |
| 1715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.ReadToEnd() |
| 1715 | return | 호출자에게 값 또는 제어를 반환합니다: return JsonSerializer.Deserialize<SessionBundle>(reader.ReadToEnd()); |
| 1717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<SessionBundle>(json) |
| 1717 | return | 호출자에게 값 또는 제어를 반환합니다: return JsonSerializer.Deserialize<SessionBundle>(json); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ParseSession"]
 N0["L1708 if"]
 M -->|포함| N0
 N1["L1710 else"]
 N0 -->|포함| N1
 N2["L1710 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SessionDigest` · L1720–1728

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1720–1728](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1720-L1728)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1074–1074](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1074-L1074) | SessionDigest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1723 | SHA256.Create | resolved | System.Security.Cryptography.SHA256 System.Security.Cryptography.SHA256.Create() |
| 1724 | new CryptoStream | resolved | System.Security.Cryptography.CryptoStream.CryptoStream(System.IO.Stream, System.Security.Cryptography.ICryptoTransform, System.Security.Cryptography.CryptoStreamMode) |
| 1725 | JsonSerializer.Serialize | resolved | void System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(System.IO.Stream, Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, System.Text.Json.JsonSerializerOptions?) |
| 1726 | sink.FlushFinalBlock | resolved | void System.Security.Cryptography.CryptoStream.FlushFinalBlock() |
| 1727 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.Create() |
| 1723 | using-declaration | 정리할 자원을 선언합니다: using var hash = SHA256.Create(); |
| 1723 | variable-initializer | 변수의 초기값을 지정합니다: hash = SHA256.Create() |
| 1724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CryptoStream(Stream.Null, hash, CryptoStreamMode.Write) |
| 1724 | using-declaration | 정리할 자원을 선언합니다: using var sink = new CryptoStream(Stream.Null, hash, CryptoStreamMode.Write); |
| 1724 | variable-initializer | 변수의 초기값을 지정합니다: sink = new CryptoStream(Stream.Null, hash, CryptoStreamMode.Write) |
| 1725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(sink, session) |
| 1726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sink.FlushFinalBlock() |
| 1727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(hash.Hash!) |
| 1727 | return | 호출자에게 값 또는 제어를 반환합니다: return Convert.ToHexString(hash.Hash!); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WriteSessionFile` · L1730–1744

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1730–1744](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1730-L1744)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1075–1075](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1075-L1075) | WriteSessionFile | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1564–1564](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1564-L1564) | WriteSessionFile | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1823–1823](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1823-L1823) | WriteSessionFile | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1732 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1732 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1733 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 1733 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 1736 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 1737 | JsonSerializer.Serialize | resolved | void System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(System.IO.Stream, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions?) |
| 1738 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 1742 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1742 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(path)!) |
| 1732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 1733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 1733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 1733 | local-declaration | 지역 변수를 선언합니다: var temporary = path + "." + Guid.NewGuid().ToString("N") + ".tmp"; |
| 1733 | variable-initializer | 변수의 초기값을 지정합니다: temporary = path + "." + Guid.NewGuid().ToString("N") + ".tmp" |
| 1734 | try | 예외 처리 범위입니다: try |
| 1736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(temporary, FileMode.CreateNew, FileAccess.Write, FileShare.None) |
| 1736 | variable-initializer | 변수의 초기값을 지정합니다: stream = new FileStream(temporary, FileMode.CreateNew, FileAccess.Write, FileShare.None) |
| 1736 | using | 자원 사용과 정리 범위를 지정합니다: using (var stream = new FileStream(temporary, FileMode.CreateNew, FileAccess.Write, FileShare.None)) |
| 1737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(stream, captured, options) |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporary, path, overwrite: true) |
| 1740 | finally | 종료 정리 구간입니다: finally |
| 1742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporary) |
| 1742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporary) |
| 1742 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporary)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WriteSessionFile"]
 N0["L1734 try"]
 M -->|포함| N0
 N1["L1736 using"]
 N0 -->|포함| N1
 N2["L1740 finally"]
 N0 -->|포함| N2
 N3["L1742 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreOptions` · L1746–1753

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1746–1753](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1746-L1753)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:767–767](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L767-L767) | RestoreOptions | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:968–968](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L968-L968) | RestoreOptions | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1090–1090](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1090-L1090) | RestoreOptions | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1550–1550](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1550-L1550) | RestoreOptions | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1748 | UpdateLevels | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1504 |
| 1748 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1748 | assignment | 값을 대상에 대입합니다: LevelMetric = bundle.LevelMetric |
| 1748 | assignment | 값을 대상에 대입합니다: LevelBoundsUm = bundle.LevelBounds |
| 1748 | assignment | 값을 대상에 대입합니다: LevelNames = bundle.LevelNames |
| 1748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateLevels(new() { LevelMetric = bundle.LevelMetric, LevelBoundsUm = bundle.LevelBounds, LevelNames = bundle.LevelNames }) |
| 1748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { LevelMetric = bundle.LevelMetric, LevelBoundsUm = bundle.LevelBounds, LevelNames = bundle.LevelNames } |
| 1749 | assignment | 값을 대상에 대입합니다: _allowManual = bundle.AllowManual |
| 1749 | assignment | 값을 대상에 대입합니다: _levelMetric = bundle.LevelMetric |
| 1750 | assignment | 값을 대상에 대입합니다: _levelBounds = bundle.LevelBounds |
| 1750 | if | 조건에 따라 분기합니다: if (bundle.LevelBounds?.Length == 3) |
| 1751 | assignment | 값을 대상에 대입합니다: _levelNames = bundle.LevelNames |
| 1751 | if | 조건에 따라 분기합니다: if (bundle.LevelNames?.Length == 4) |
| 1752 | assignment | 값을 대상에 대입합니다: _simulationScenario = bundle.Scenario |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreOptions"]
 N0["L1750 if"]
 M -->|포함| N0
 N1["L1751 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SessionPath` · L1754–1754

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1754–1754](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1754-L1754)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:714–714](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L714-L714) | SessionPath | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:731–731](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L731-L731) | SessionPath | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1814–1814](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1814-L1814) | SessionPath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1754 | SessionPathFor | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1755 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPathFor(_engine.Context!,_explicitResultView?_source?.SourcePath:null) |
| 1754 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source?.SourcePath:null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SessionPathFor` · L1755–1757

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1755–1757](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1755-L1757)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1060–1060](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1060-L1060) | SessionPathFor | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1754–1754](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1754-L1754) | SessionPathFor | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1755 | Path.Combine | candidate | OverloadResolutionFailure |
| 1756 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory,"Sessions", CManualInspectionBackend.Digest(context.RecipeId+"&#124;"+context.RunId+"&#124;"+context.CoordinateSignature+"&#124;"+context.RevisionId +(path is not null?"&#124;FILE:"+path:""))+".json") |
| 1756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(context.RecipeId+"&#124;"+context.RunId+"&#124;"+context.CoordinateSignature+"&#124;"+context.RevisionId +(path is not null?"&#124;FILE:"+path:"")) |
| 1757 | conditional-expression | 조건에 따라 결과식을 선택합니다: path is not null?"&#124;FILE:"+path:"" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ArchiveCheckpoint` · L1758–1772

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1758–1772](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1758-L1772)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1061–1061](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1061-L1061) | ArchiveCheckpoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1760 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1761 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 1762 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 1762 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(byte[]) |
| 1763 | Path.Combine | candidate | OverloadResolutionFailure |
| 1763 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1764 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 1765 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1767 | ArchiveMatches | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveMatches(string, System.ReadOnlySpan<byte>) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1784 |
| 1767 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 1770 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 1771 | file.Write | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Write(System.ReadOnlySpan<byte>) |
| 1771 | file.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 1760 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 1760 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(path) |
| 1761 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(path); |
| 1761 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(path) |
| 1762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(bytes)) |
| 1762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(bytes) |
| 1762 | local-declaration | 지역 변수를 선언합니다: var hash=Convert.ToHexString(SHA256.HashData(bytes)); |
| 1762 | variable-initializer | 변수의 초기값을 지정합니다: hash=Convert.ToHexString(SHA256.HashData(bytes)) |
| 1763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory,"Recovery") |
| 1763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 1763 | local-declaration | 지역 변수를 선언합니다: var directory=Path.Combine(_backend.StateDirectory,"Recovery"); |
| 1763 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.Combine(_backend.StateDirectory,"Recovery") |
| 1764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,"checkpoint-"+hash+".json") |
| 1764 | local-declaration | 지역 변수를 선언합니다: var destination=Path.Combine(directory,"checkpoint-"+hash+".json"); |
| 1764 | variable-initializer | 변수의 초기값을 지정합니다: destination=Path.Combine(directory,"checkpoint-"+hash+".json") |
| 1765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(destination) |
| 1765 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(destination)) |
| 1767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArchiveMatches(destination, bytes) |
| 1767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("복구 보관 파일의 내용이 일치하지 않습니다.") |
| 1767 | if | 조건에 따라 분기합니다: if (!ArchiveMatches(destination, bytes)) |
| 1767 | throw | 예외를 발생/전달합니다: throw new IOException("복구 보관 파일의 내용이 일치하지 않습니다."); |
| 1768 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(destination,FileMode.CreateNew,FileAccess.Write,FileShare.Read) |
| 1770 | using-declaration | 정리할 자원을 선언합니다: using var file=new FileStream(destination,FileMode.CreateNew,FileAccess.Write,FileShare.Read); |
| 1770 | variable-initializer | 변수의 초기값을 지정합니다: file=new FileStream(destination,FileMode.CreateNew,FileAccess.Write,FileShare.Read) |
| 1771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Write(bytes) |
| 1771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Flush(true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ArchiveCheckpoint"]
 N0["L1760 if"]
 M -->|포함| N0
 N1["L1765 if"]
 M -->|포함| N1
 N2["L1767 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ArchiveOffsetDraft` · L1773–1783

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1773–1783](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1773-L1783)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:755–755](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L755-L755) | ArchiveOffsetDraft | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1775 | Path.Combine | candidate | OverloadResolutionFailure |
| 1776 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1777 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 1777 | DateTimeOffset.Now.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 1778 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 1778 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 1779 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 1780 | file.Write | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Write(System.ReadOnlySpan<byte>) |
| 1780 | file.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |
| 1781 | ArchiveMatches | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveMatches(string, System.ReadOnlySpan<byte>) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1784 |
| 1782 | new IOException | resolved | System.IO.IOException.IOException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory, "Recovery") |
| 1775 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(_backend.StateDirectory, "Recovery"); |
| 1775 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(_backend.StateDirectory, "Recovery") |
| 1776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 1777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) |
| 1777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, kind + "-" + DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) + "-" + Guid.NewGuid().ToString("N") + ".json") |
| 1777 | local-declaration | 지역 변수를 선언합니다: var destination = Path.Combine(directory, kind + "-" + DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) + "-" + Guid.NewGuid().ToString("N") + ".json"); |
| 1777 | variable-initializer | 변수의 초기값을 지정합니다: destination = Path.Combine(directory, kind + "-" + DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) + "-" + Guid.NewGuid().ToString("N") + ".json") |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 1779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(destination, FileMode.CreateNew, FileAccess.Write, FileShare.Read) |
| 1779 | variable-initializer | 변수의 초기값을 지정합니다: file = new FileStream(destination, FileMode.CreateNew, FileAccess.Write, FileShare.Read) |
| 1779 | using | 자원 사용과 정리 범위를 지정합니다: using (var file = new FileStream(destination, FileMode.CreateNew, FileAccess.Write, FileShare.Read)) |
| 1780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Write(bytes) |
| 1780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Flush(true) |
| 1781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArchiveMatches(destination, bytes) |
| 1781 | if | 조건에 따라 분기합니다: if (!ArchiveMatches(destination, bytes)) |
| 1782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("미저장 Offset 복구 백업의 원문 검증에 실패했습니다.") |
| 1782 | throw | 예외를 발생/전달합니다: throw new IOException("미저장 Offset 복구 백업의 원문 검증에 실패했습니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ArchiveOffsetDraft"]
 N0["L1779 using"]
 M -->|포함| N0
 N1["L1781 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ArchiveMatches` · L1784–1797

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1784–1797](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1784-L1797)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1767–1767](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1767-L1767) | ArchiveMatches | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1781–1781](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1781-L1781) | ArchiveMatches | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1786 | System.IO.File.OpenRead | resolved | System.IO.FileStream System.IO.File.OpenRead(string) |
| 1791 | Math.Min | resolved | int System.Math.Min(int, int) |
| 1792 | file.ReadExactly | resolved | void System.IO.Stream.ReadExactly(System.Span<byte>) |
| 1793 | block.SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.OpenRead(path) |
| 1786 | using-declaration | 정리할 자원을 선언합니다: using var file = System.IO.File.OpenRead(path); |
| 1786 | variable-initializer | 변수의 초기값을 지정합니다: file = System.IO.File.OpenRead(path) |
| 1787 | if | 조건에 따라 분기합니다: if (file.Length != original.Length) |
| 1787 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1788 | local-declaration | 지역 변수를 선언합니다: Span<byte> buffer = stackalloc byte[8192]; |
| 1788 | variable-initializer | 변수의 초기값을 지정합니다: buffer = stackalloc byte[8192] |
| 1789 | while | 조건을 먼저 확인하며 반복합니다: while (!original.IsEmpty) |
| 1791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(buffer.Length, original.Length) |
| 1791 | local-declaration | 지역 변수를 선언합니다: var block = buffer[..Math.Min(buffer.Length, original.Length)]; |
| 1791 | variable-initializer | 변수의 초기값을 지정합니다: block = buffer[..Math.Min(buffer.Length, original.Length)] |
| 1792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.ReadExactly(block) |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: block.SequenceEqual(original[..block.Length]) |
| 1793 | if | 조건에 따라 분기합니다: if (!block.SequenceEqual(original[..block.Length])) |
| 1793 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1794 | assignment | 값을 대상에 대입합니다: original = original[block.Length..] |
| 1796 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ArchiveMatches"]
 N0["L1787 if"]
 M -->|포함| N0
 N1["L1789 while"]
 M -->|포함| N1
 N2["L1793 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FlushDueCheckpointAsync` · L1799–1808

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1799–1808](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1799-L1808)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1189–1189](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1189-L1189) | FlushDueCheckpointAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1203–1203](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1203-L1203) | FlushDueCheckpointAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1803–1803](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1803-L1803) | FlushDueCheckpointAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1802 | dispatcher.CheckAccess | unresolved | None |
| 1803 | dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)).Task.Unwrap | unresolved | None |
| 1803 | dispatcher.InvokeAsync | unresolved | None |
| 1803 | FlushDueCheckpointAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1799 |
| 1806 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1801 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 1801 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 1802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 1802 | if | 조건에 따라 분기합니다: if (dispatcher is not null&&!dispatcher.CheckAccess()) |
| 1803 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)).Task.Unwrap() |
| 1803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)).Task.Unwrap() |
| 1803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)) |
| 1803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushDueCheckpointAsync(token) |
| 1803 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1804 | if | 조건에 따라 분기합니다: if (!_checkpointDue) |
| 1804 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1805 | assignment | 값을 대상에 대입합니다: _checkpointDue=false |
| 1806 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1806 | try | 예외 처리 범위입니다: try |
| 1807 | assignment | 값을 대상에 대입합니다: _checkpointDue=true |
| 1807 | catch | 지정 예외를 처리합니다: catch  |
| 1807 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FlushDueCheckpointAsync"]
 N0["L1802 if"]
 M -->|포함| N0
 N1["L1804 if"]
 M -->|포함| N1
 N2["L1806 try"]
 M -->|포함| N2
 N3["L1807 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveLocalSessionAsync` · L1809–1809

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809–1809](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1809-L1809)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:445–445](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L445-L445) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:695–695](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L695-L695) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:825–825](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L825-L825) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:895–895](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L895-L895) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1142–1142](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1142-L1142) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1416–1416](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1416-L1416) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1462–1462](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1462-L1462) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1806–1806](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1806-L1806) | SaveLocalSessionAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1809 | SaveCapturedSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveCapturedSessionAsync(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1811 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveCapturedSessionAsync(null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveCapturedSessionAsync` · L1811–1831

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1811–1831](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1811-L1831)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:715–715](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L715-L715) | SaveCapturedSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1809–1809](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1809-L1809) | SaveCapturedSessionAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1814 | SessionPath | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1754 |
| 1814 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1844 |
| 1817 | Bundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 1817 | BundleWithSession | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.BundleWithSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1690 |
| 1819 | _sessionWriteGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync() |
| 1822 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |
| 1822 | YieldToPresentation | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1838 |
| 1823 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 1823 | WriteSessionFile | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.WriteSessionFile(string, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1730 |
| 1824 | DateTimeOffset.Now.ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 1828 | _sessionWriteGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 1829 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1813 | if | 조건에 따라 분기합니다: if (_source is null&#124;&#124;_source.ReadOnly) |
| 1813 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPath() |
| 1814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(path) |
| 1814 | if | 조건에 따라 분기합니다: if (IsOffsetDraftRecoveryBlocked(path)) |
| 1814 | local-declaration | 지역 변수를 선언합니다: var path=SessionPath(); |
| 1814 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1814 | variable-initializer | 변수의 초기값을 지정합니다: path=SessionPath() |
| 1817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bundle() |
| 1817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BundleWithSession(session) |
| 1817 | conditional-expression | 조건에 따라 결과식을 선택합니다: session is null ? Bundle() : BundleWithSession(session) |
| 1817 | local-declaration | 지역 변수를 선언합니다: var captured = session is null ? Bundle() : BundleWithSession(session); |
| 1817 | variable-initializer | 변수의 초기값을 지정합니다: captured = session is null ? Bundle() : BundleWithSession(session) |
| 1818 | local-declaration | 지역 변수를 선언합니다: var previous = (_progressStage, _progressText, _isProgressIndeterminate); |
| 1818 | variable-initializer | 변수의 초기값을 지정합니다: previous = (_progressStage, _progressText, _isProgressIndeterminate) |
| 1819 | assignment | 값을 대상에 대입합니다: _sessionWriteInProgress=true |
| 1819 | await | 비동기 완료를 기다립니다: await _sessionWriteGate.WaitAsync() |
| 1819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessionWriteGate.WaitAsync() |
| 1820 | try | 예외 처리 범위입니다: try |
| 1822 | await | 비동기 완료를 기다립니다: await YieldToPresentation() |
| 1822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("SAVING","작업 결과를 자동 보관하는 중") |
| 1822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: YieldToPresentation() |
| 1823 | await | 비동기 완료를 기다립니다: await Task.Run(() => WriteSessionFile(path, captured, CheckpointJsonOptions)) |
| 1823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => WriteSessionFile(path, captured, CheckpointJsonOptions)) |
| 1823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteSessionFile(path, captured, CheckpointJsonOptions) |
| 1824 | assignment | 값을 대상에 대입합니다: _lastCheckpoint=DateTimeOffset.UtcNow |
| 1824 | assignment | 값을 대상에 대입합니다: _persistence="자동 보관 "+DateTimeOffset.Now.ToString("HH:mm:ss") |
| 1824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Now.ToString("HH:mm:ss") |
| 1826 | finally | 종료 정리 구간입니다: finally |
| 1828 | assignment | 값을 대상에 대입합니다: _sessionWriteInProgress=false |
| 1828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessionWriteGate.Release() |
| 1829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(previous._progressStage,previous._progressText,previous._isProgressIndeterminate,publish:false) |
| 1829 | if | 조건에 따라 분기합니다: if (_progressStage=="SAVING") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveCapturedSessionAsync"]
 N0["L1813 if"]
 M -->|포함| N0
 N1["L1814 if"]
 M -->|포함| N1
 N2["L1820 try"]
 M -->|포함| N2
 N3["L1826 finally"]
 N2 -->|포함| N3
 N4["L1829 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetProgress` · L1832–1837

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1832–1837](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1832-L1837)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L165-L165) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L174-L174) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L183-L183) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:423–423](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L423-L423) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:446–446](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L446-L446) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:499–499](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L499-L499) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:665–665](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L665-L665) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:696–696](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L696-L696) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1141–1141](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1141-L1141) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1154–1154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1154-L1154) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1159–1160](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1159-L1160) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1416–1416](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1416-L1416) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1462–1462](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1462-L1462) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1493–1493](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1493-L1493) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822–1822](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1822-L1822) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1829–1829](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1829-L1829) | SetProgress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1836 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1834 | if | 조건에 따라 분기합니다: if (_progressStage=="STOPPING"&&stage!="IDLE") |
| 1834 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1835 | assignment | 값을 대상에 대입합니다: _progressStage=stage |
| 1835 | assignment | 값을 대상에 대입합니다: _progressText=text |
| 1835 | assignment | 값을 대상에 대입합니다: _isProgressIndeterminate=stage!="IDLE"&&indeterminate |
| 1836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 1836 | if | 조건에 따라 분기합니다: if (publish) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetProgress"]
 N0["L1834 if"]
 M -->|포함| N0
 N1["L1836 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `YieldToPresentation` · L1838–1843

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1838–1843](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1838-L1843)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:502–502](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L502-L502) | YieldToPresentation | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1822–1822](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1822-L1822) | YieldToPresentation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1841 | dispatcher.CheckAccess | unresolved | None |
| 1842 | dispatcher.InvokeAsync | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1840 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 1840 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 1841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 1841 | if | 조건에 따라 분기합니다: if (dispatcher is not null&&!dispatcher.HasShutdownStarted&&dispatcher.CheckAccess()) |
| 1842 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(()=>{},DispatcherPriority.Background) |
| 1842 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>{},DispatcherPriority.Background) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["YieldToPresentation"]
 N0["L1841 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsOffsetDraftRecoveryBlocked` · L1844–1845

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1844–1845](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1844-L1845)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:714–714](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L714-L714) | IsOffsetDraftRecoveryBlocked | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:757–757](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L757-L757) | IsOffsetDraftRecoveryBlocked | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:768–768](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L768-L768) | IsOffsetDraftRecoveryBlocked | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1814–1814](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1814-L1814) | IsOffsetDraftRecoveryBlocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1845 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 1845 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(Path.GetFullPath(path), _offsetDraftRecoveryBlockedPath, StringComparison.OrdinalIgnoreCase) |
| 1845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `JsonOptions` · L1846–1846

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1846–1846](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1846-L1846)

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
| 1846 | new | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1846 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 1846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { WriteIndented = true } |
| 1846 | variable-initializer | 변수의 초기값을 지정합니다: JsonOptions = new() { WriteIndented = true } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CheckpointJsonOptions` · L1849–1849

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1849–1849](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1849-L1849)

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
| 1849 | new | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1849 | assignment | 값을 대상에 대입합니다: WriteIndented = false |
| 1849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { WriteIndented = false } |
| 1849 | variable-initializer | 변수의 초기값을 지정합니다: CheckpointJsonOptions = new() { WriteIndented = false } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PublishProgress` · L1853–1864

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1853–1864](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1853-L1864)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1155–1156](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1155-L1156) | PublishProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1160–1160](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1160-L1160) | PublishProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1186–1187](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1186-L1187) | PublishProgress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1859 | _presentationTime.GetTimestamp | resolved · 동적 구현 선택 가능 | long System.TimeProvider.GetTimestamp() |
| 1861 | _presentationTime.GetElapsedTime | resolved | System.TimeSpan System.TimeProvider.GetElapsedTime(long, long) |
| 1861 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 1863 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1858 | assignment | 값을 대상에 대입합니다: _pendingPointPublication &#124;= pointsChanged |
| 1859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _presentationTime.GetTimestamp() |
| 1859 | local-declaration | 지역 변수를 선언합니다: var now = _presentationTime.GetTimestamp(); |
| 1859 | variable-initializer | 변수의 초기값을 지정합니다: now = _presentationTime.GetTimestamp() |
| 1860 | if | 조건에 따라 분기합니다: if (!force && _hasProgressTimestamp && _presentationTime.GetElapsedTime(_lastProgressTimestamp, now) < TimeSpan.FromMilliseconds(80)) |
| 1861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _presentationTime.GetElapsedTime(_lastProgressTimestamp, now) |
| 1861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(80) |
| 1861 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1862 | assignment | 값을 대상에 대입합니다: _lastProgressTimestamp = now |
| 1862 | assignment | 값을 대상에 대입합니다: _hasProgressTimestamp = true |
| 1863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: !_pendingPointPublication) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PublishProgress"]
 N0["L1860 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Publish` · L1866–2043

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866–2043](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1866-L2043)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L144-L144) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L184-L184) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L206-L206) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L332-L332) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L380-L380) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:400–400](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L400-L400) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:410–410](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L410-L410) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:418–418](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L418-L418) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:420–420](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L420-L420) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:447–447](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L447-L447) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:517–517](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L517-L517) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:699–699](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L699-L699) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:717–717](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L717-L717) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1142–1142](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1142-L1142) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1169–1169](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1169-L1169) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1181–1181](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1181-L1181) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1209–1209](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1209-L1209) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1416–1416](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1416-L1416) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1462–1462](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1462-L1462) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1493–1493](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1493-L1493) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1836–1836](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1836-L1836) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1863–1863](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1863-L1863) | Publish | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1870 | ReadCommonReviewLevels | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS Drilling.UI.Menu.Menus.CManualInspectionController.ReadCommonReviewLevels() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2049 |
| 1872 | candidate!.Rows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1873 | candidate!.Rows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1877 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 1878 | new Dictionary<int,IReadOnlyList<string>> | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.IReadOnlyList<string>>.Dictionary() |
| 1879 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 1883 | _engine.PreviewMeasurementReplacementByCell | resolved | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW> Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacementByCell() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:384 |
| 1892 | cells.Values.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>() |
| 1893 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW.ST_MANUAL_BULK_PREVIEW(System.Collections.Generic.IReadOnlyList<string>, int, int, int, int, int, int, int, int) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:228 |
| 1893 | all.SelectMany(p=>p.Keys).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1893 | all.SelectMany | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.SelectMany<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, System.Collections.Generic.IEnumerable<string>>) |
| 1893 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1893 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1893 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1894 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1894 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1894 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1894 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1894 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1895 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1900 | candidate.Rows.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Count<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1903 | .Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1904 | .InitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1905 | .InitializationOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1906 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1909 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.UI.Views.CManualInspectionUiCandidateRow> System.Array.AsReadOnly<Drilling.UI.Views.CManualInspectionUiCandidateRow>(Drilling.UI.Views.CManualInspectionUiCandidateRow[]) |
| 1909 | candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.Reason}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 1909 | candidate.Rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 1909 | new CManualInspectionUiCandidateRow | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow.CManualInspectionUiCandidateRow() · Drilling.UI/Views/CManualInspectionUiContract.cs:131 |
| 1912 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1912 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1913 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1913 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1914 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1915 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1917 | _pointProjectionCache.Clear | resolved | void System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)>.Clear() |
| 1921 | Array.AsReadOnly | candidate | OverloadResolutionFailure |
| 1921 | _engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied)return cached.View; var b = bases.GetValueOrDefault(p.Key); var candidateRow = candidates.GetValueOrDefault(p.Key); var f = candidateRow?.Fin… | unresolved | None |
| 1921 | _engine.Points.Select | candidate | OverloadResolutionFailure |
| 1923 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1924 | _pointProjectionCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)>.TryGetValue(string, out (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)) |
| 1924 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1925 | bases.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(string) |
| 1925 | candidates.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(string) |
| 1927 | resetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1928 | initializedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1930 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1939 | _engine.ResolveMeasurementReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveMeasurementReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:763 |
| 1941 | new CManualInspectionUiPoint | resolved | Drilling.UI.Views.CManualInspectionUiPoint.CManualInspectionUiPoint() · Drilling.UI/Views/CManualInspectionUiContract.cs:43 |
| 1945 | _engine.CanCopyMeasurementReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyMeasurementReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:880 |
| 1951 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1953 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1953 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |
| 1954 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1954 | CManualInspectionLevels.Metric | resolved | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:161 |
| 1956 | _displayedImports.GetValueOrDefault | resolved | Drilling.UI.Menu.Menus.CManualInspectionImportedResult? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.GetValueOrDefault<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>(string) |
| 1957 | _displayedImports.GetValueOrDefault | resolved | Drilling.UI.Menu.Menus.CManualInspectionImportedResult? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.GetValueOrDefault<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>(string) |
| 1969 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |
| 1970 | CManualInspectionLevels.Metric | resolved | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:161 |
| 1980 | points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])).All | resolved | bool System.Collections.Generic.IEnumerable<bool>.All<bool>(System.Func<bool, bool>) |
| 1980 | points.Select | resolved | System.Collections.Generic.IEnumerable<bool> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, bool>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, bool>) |
| 1980 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1983 | SameSavedFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:265 |
| 1984 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:186 |
| 1987 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 2010 | .RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType)).ToArray | unresolved | None |
| 2010 | .RecentResults.Select | unresolved | None |
| 2010 | new CManualInspectionUiResultFile | candidate | OverloadResolutionFailure |
| 2011 | r.SavedAt.ToLocalTime | unresolved | None |
| 2016 | _engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiRevision[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision>.ToArray<Drilling.UI.Views.CManualInspectionUiRevision>() |
| 2016 | _engine.Revisions.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.UI.Views.CManualInspectionUiRevision>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.UI.Views.CManualInspectionUiRevision>) |
| 2016 | new CManualInspectionUiRevision | resolved | Drilling.UI.Views.CManualInspectionUiRevision.CManualInspectionUiRevision() · Drilling.UI/Views/CManualInspectionUiContract.cs:147 |
| 2016 | r.CreatedAt.ToLocalTime().ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 2016 | r.CreatedAt.ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |
| 2017 | .State.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 2017 | .State.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |
| 2033 | _levelBounds.ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 2033 | _levelNames.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 2040 | changed.GetInvocationList | resolved · 동적 구현 선택 가능 | System.Delegate[] System.MulticastDelegate.GetInvocationList() |
| 2041 | observer | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 2042 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:2044 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1868 | if | 조건에 따라 분기합니다: if (_retired) |
| 1868 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1869 | local-declaration | 지역 변수를 선언합니다: var c = _engine.Context; |
| 1869 | local-declaration | 지역 변수를 선언합니다: var candidate = _engine.Candidate; |
| 1869 | local-declaration | 지역 변수를 선언합니다: var bases = _engine.ActiveOffsets; |
| 1869 | variable-initializer | 변수의 초기값을 지정합니다: c = _engine.Context |
| 1869 | variable-initializer | 변수의 초기값을 지정합니다: candidate = _engine.Candidate |
| 1869 | variable-initializer | 변수의 초기값을 지정합니다: bases = _engine.ActiveOffsets |
| 1870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadCommonReviewLevels() |
| 1870 | local-declaration | 지역 변수를 선언합니다: var commonReviewLevels = ReadCommonReviewLevels(); |
| 1870 | variable-initializer | 변수의 초기값을 지정합니다: commonReviewLevels = ReadCommonReviewLevels() |
| 1871 | local-declaration | 지역 변수를 선언합니다: var offsetEdit=_engine.HasPendingOffsetEdit; |
| 1871 | variable-initializer | 변수의 초기값을 지정합니다: offsetEdit=_engine.HasPendingOffsetEdit |
| 1872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate!.Rows.Any(row=>row.Source=="OFFSET_EDIT") |
| 1872 | local-declaration | 지역 변수를 선언합니다: var directOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source=="OFFSET_EDIT"); |
| 1872 | variable-initializer | 변수의 초기값을 지정합니다: directOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source=="OFFSET_EDIT") |
| 1873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate!.Rows.Any(row=>row.Source is "RESULT_REPLACE" or "RESULT_ACCUMULATE" or "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1873 | local-declaration | 지역 변수를 선언합니다: var resultOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source is "RESULT_REPLACE" or "RESULT_ACCUMULATE" or "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE"); |
| 1873 | variable-initializer | 변수의 초기값을 지정합니다: resultOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source is "RESULT_REPLACE" or "RESULT_ACCUMULATE" or "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1875 | local-declaration | 지역 변수를 선언합니다: var preserveWorkingResult=directOffsetEdit&#124;&#124;resultOffsetEdit; |
| 1875 | variable-initializer | 변수의 초기값을 지정합니다: preserveWorkingResult=directOffsetEdit&#124;&#124;resultOffsetEdit |
| 1876 | local-declaration | 지역 변수를 선언합니다: ST_MANUAL_BULK_PREVIEW? bulk=null; |
| 1876 | variable-initializer | 변수의 초기값을 지정합니다: bulk=null |
| 1877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>() |
| 1877 | local-declaration | 지역 변수를 선언합니다: var cellBulkCounts=new Dictionary<int,int>(); |
| 1877 | variable-initializer | 변수의 초기값을 지정합니다: cellBulkCounts=new Dictionary<int,int>() |
| 1878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,IReadOnlyList<string>>() |
| 1878 | local-declaration | 지역 변수를 선언합니다: var cellBulkKeys=new Dictionary<int,IReadOnlyList<string>>(); |
| 1878 | variable-initializer | 변수의 초기값을 지정합니다: cellBulkKeys=new Dictionary<int,IReadOnlyList<string>>() |
| 1879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>() |
| 1879 | local-declaration | 지역 변수를 선언합니다: var cellBulkTexts=new Dictionary<int,string>(); |
| 1879 | variable-initializer | 변수의 초기값을 지정합니다: cellBulkTexts=new Dictionary<int,string>() |
| 1880 | if | 조건에 따라 분기합니다: if (_source is not null && !offsetEdit && !IsBusy) |
| 1881 | try | 예외 처리 범위입니다: try |
| 1883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReplacementByCell() |
| 1883 | local-declaration | 지역 변수를 선언합니다: var cells=_engine.PreviewMeasurementReplacementByCell(); |
| 1883 | variable-initializer | 변수의 초기값을 지정합니다: cells=_engine.PreviewMeasurementReplacementByCell() |
| 1884 | foreach | 컬렉션 요소를 순회합니다: foreach(var (cellNo,cell) in cells) { cellBulkCounts[cellNo]=cell.Keys.Count; cellBulkKeys[cellNo]=cell.Keys; cellBulkTexts[cellNo]=$"Cell #{cellNo} {cell.Keys.Count:N0}점 · NG {cell.ExcludedNg:N0} / 미측정 {cell.ExcludedUnmeasured:N0 |
| 1886 | assignment | 값을 대상에 대입합니다: cellBulkCounts[cellNo]=cell.Keys.Count |
| 1887 | assignment | 값을 대상에 대입합니다: cellBulkKeys[cellNo]=cell.Keys |
| 1888 | assignment | 값을 대상에 대입합니다: cellBulkTexts[cellNo]=$"Cell #{cellNo} {cell.Keys.Count:N0}점 · NG {cell.ExcludedNg:N0} / 미측정 {cell.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {cell.ExcludedInvalid:N0} / 수치한계 {cell.ExcludedNumeric:N0} / 이미 누적됨 {cell.ExcludedConsumed:N0 |
| 1892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.ToArray() |
| 1892 | local-declaration | 지역 변수를 선언합니다: var all=cells.Values.ToArray(); |
| 1892 | variable-initializer | 변수의 초기값을 지정합니다: all=cells.Values.ToArray() |
| 1893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.SelectMany(p=>p.Keys).ToArray() |
| 1893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.SelectMany(p=>p.Keys) |
| 1893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.Total) |
| 1893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedMasked) |
| 1893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedNg) |
| 1893 | assignment | 값을 대상에 대입합니다: bulk=new(all.SelectMany(p=>p.Keys).ToArray(),all.Sum(p=>p.Total),all.Sum(p=>p.ExcludedMasked),all.Sum(p=>p.ExcludedNg), all.Sum(p=>p.ExcludedUnmeasured),all.Sum(p=>p.ExcludedConsumed),all.Sum(p=>p.ExcludedUnchanged),all.Sum(p=>p.E |
| 1893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(all.SelectMany(p=>p.Keys).ToArray(),all.Sum(p=>p.Total),all.Sum(p=>p.ExcludedMasked),all.Sum(p=>p.ExcludedNg), all.Sum(p=>p.ExcludedUnmeasured),all.Sum(p=>p.ExcludedConsumed),all.Sum(p=>p.ExcludedUnchanged),all.Sum(p… |
| 1894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedUnmeasured) |
| 1894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedConsumed) |
| 1894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedUnchanged) |
| 1894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedInvalid) |
| 1894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ManualCount) |
| 1895 | assignment | 값을 대상에 대입합니다: ExcludedNumeric=all.Sum(p=>p.ExcludedNumeric) |
| 1895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedNumeric) |
| 1897 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 1898 | if | 조건에 따라 분기합니다: if (offsetEdit&&candidate!.ReplacementCellNo is int pendingCell&&!IsBusy) |
| 1900 | assignment | 값을 대상에 대입합니다: cellBulkCounts[pendingCell]=candidate.Rows.Count(row=>row.CellNo==pendingCell&&row.Source!="OFFSET_KEEP") |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Count(row=>row.CellNo==pendingCell&&row.Source!="OFFSET_KEEP") |
| 1901 | assignment | 값을 대상에 대입합니다: cellBulkTexts[pendingCell]=$"Cell #{pendingCell} {(candidate.IsMeasurementOffsetInitialization?"초기화":directOffsetEdit?"선택 Offset 편집":resultOffsetEdit?"검사 결과 재계산":"가져온 Offset")} · 현재 Cell 일괄 보정으로 저장" |
| 1901 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidate.IsMeasurementOffsetInitialization?"초기화":directOffsetEdit?"선택 Offset 편집":resultOffsetEdit?"검사 결과 재계산":"가져온 Offset" |
| 1901 | conditional-expression | 조건에 따라 결과식을 선택합니다: directOffsetEdit?"선택 Offset 편집":resultOffsetEdit?"검사 결과 재계산":"가져온 Offset" |
| 1901 | conditional-expression | 조건에 따라 결과식을 선택합니다: resultOffsetEdit?"검사 결과 재계산":"가져온 Offset" |
| 1903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) |
| 1903 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints?[]:candidate?.Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) ?? [] |
| 1903 | local-declaration | 지역 변수를 선언합니다: var candidates = reusePoints?[]:candidate?.Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) ?? []; |
| 1903 | variable-initializer | 변수의 초기값을 지정합니다: candidates = reusePoints?[]:candidate?.Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) ?? [] |
| 1904 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1904 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints?[]:candidate?.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1904 | local-declaration | 지역 변수를 선언합니다: var initializedKeys=reusePoints?[]:candidate?.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? []; |
| 1904 | variable-initializer | 변수의 초기값을 지정합니다: initializedKeys=reusePoints?[]:candidate?.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1905 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints?[]:candidate?.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1905 | local-declaration | 지역 변수를 선언합니다: var resetKeys=reusePoints?[]:candidate?.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? []; |
| 1905 | variable-initializer | 변수의 초기값을 지정합니다: resetKeys=reusePoints?[]:candidate?.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_candidateUiSource,candidate?.Rows) |
| 1906 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_candidateUiSource,candidate?.Rows)) |
| 1908 | assignment | 값을 대상에 대입합니다: _candidateUiSource=candidate?.Rows |
| 1909 | assignment | 값을 대상에 대입합니다: _candidateUiRows=candidate is null?[]:Array.AsReadOnly(candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXU |
| 1909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Fin… |
| 1909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.R… |
| 1909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.R… |
| 1909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.Reason} |
| 1909 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidate is null?[]:Array.AsReadOnly(candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,Fin |
| 1910 | assignment | 값을 대상에 대입합니다: Key=r.Key |
| 1910 | assignment | 값을 대상에 대입합니다: Source=r.Source |
| 1910 | assignment | 값을 대상에 대입합니다: BaseXUm=r.Base.XUm |
| 1910 | assignment | 값을 대상에 대입합니다: BaseYUm=r.Base.YUm |
| 1910 | assignment | 값을 대상에 대입합니다: DeltaXUm=r.Delta.XUm |
| 1910 | assignment | 값을 대상에 대입합니다: DeltaYUm=r.Delta.YUm |
| 1910 | assignment | 값을 대상에 대입합니다: FinalXUm=r.Final.XUm |
| 1910 | assignment | 값을 대상에 대입합니다: FinalYUm=r.Final.YUm |
| 1910 | assignment | 값을 대상에 대입합니다: Reason=r.Reason |
| 1912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionSource,_source) |
| 1912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionContext,c) |
| 1912 | if | 조건에 따라 분기합니다: if (!reusePoints&&(!ReferenceEquals(_projectionSource,_source)&#124;&#124;!ReferenceEquals(_projectionContext,c) &#124;&#124;!ReferenceEquals(_projectionBases,bases)&#124;&#124;!ReferenceEquals(_projectionRows,candidate?.Rows) &#124;&#124;!ReferenceEquals(_project…) |
| 1913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionBases,bases) |
| 1913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionRows,candidate?.Rows) |
| 1914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionImports,_displayedImports) |
| 1915 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionBounds,_levelBounds) |
| 1917 | assignment | 값을 대상에 대입합니다: _projectionSource=_source |
| 1917 | assignment | 값을 대상에 대입합니다: _projectionContext=c |
| 1917 | assignment | 값을 대상에 대입합니다: _projectionBases=bases |
| 1917 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointProjectionCache.Clear() |
| 1918 | assignment | 값을 대상에 대입합니다: _projectionRows=candidate?.Rows |
| 1918 | assignment | 값을 대상에 대입합니다: _projectionImports=_displayedImports |
| 1918 | assignment | 값을 대상에 대입합니다: _projectionOffsetEdit=offsetEdit |
| 1919 | assignment | 값을 대상에 대입합니다: _projectionMetric=_levelMetric |
| 1919 | assignment | 값을 대상에 대입합니다: _projectionBounds=_levelBounds |
| 1921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==ap… |
| 1921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied)return cach… |
| 1921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied)return cach… |
| 1921 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints ? Snapshot.Points : Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source, |
| 1921 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<CManualInspectionUiPoint> points = reusePoints ? Snapshot.Points : Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Ke |
| 1921 | variable-initializer | 변수의 초기값을 지정합니다: points = reusePoints ? Snapshot.Points : Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cache |
| 1923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1923 | local-declaration | 지역 변수를 선언합니다: var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; |
| 1923 | variable-initializer | 변수의 초기값을 지정합니다: applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true |
| 1924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointProjectionCache.TryGetValue(p.Key,out var cached) |
| 1924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(cached.Source,p) |
| 1924 | if | 조건에 따라 분기합니다: if (_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied) |
| 1924 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.View; |
| 1925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bases.GetValueOrDefault(p.Key) |
| 1925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.GetValueOrDefault(p.Key) |
| 1925 | local-declaration | 지역 변수를 선언합니다: var b = bases.GetValueOrDefault(p.Key); |
| 1925 | local-declaration | 지역 변수를 선언합니다: var candidateRow = candidates.GetValueOrDefault(p.Key); |
| 1925 | local-declaration | 지역 변수를 선언합니다: var f = candidateRow?.Final; |
| 1925 | variable-initializer | 변수의 초기값을 지정합니다: b = bases.GetValueOrDefault(p.Key) |
| 1925 | variable-initializer | 변수의 초기값을 지정합니다: candidateRow = candidates.GetValueOrDefault(p.Key) |
| 1925 | variable-initializer | 변수의 초기값을 지정합니다: f = candidateRow?.Final |
| 1926 | local-declaration | 지역 변수를 선언합니다: var editing=offsetEdit && (candidate!.ReplacementCellNo is not int scope&#124;&#124;p.CellNo==scope) && (!candidate.IsMeasurementOffsetInitialization &#124;&#124; candidate.InitializeAllReviewRows &#124;&#124; resetKeys.Contains(p.OffsetKey)); |
| 1926 | variable-initializer | 변수의 초기값을 지정합니다: editing=offsetEdit && (candidate!.ReplacementCellNo is not int scope&#124;&#124;p.CellNo==scope) && (!candidate.IsMeasurementOffsetInitialization &#124;&#124; candidate.InitializeAllReviewRows &#124;&#124; resetKeys.Contains(p.OffsetKey)) |
| 1927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: resetKeys.Contains(p.OffsetKey) |
| 1928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initializedKeys.Contains(p.OffsetKey) |
| 1928 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing&&!preserveWorkingResult ? initializedKeys.Contains(p.OffsetKey) : p.IsMeasurementOffsetInitialized |
| 1928 | local-declaration | 지역 변수를 선언합니다: var initialized=editing&&!preserveWorkingResult ? initializedKeys.Contains(p.OffsetKey) : p.IsMeasurementOffsetInitialized; |
| 1928 | variable-initializer | 변수의 초기값을 지정합니다: initialized=editing&&!preserveWorkingResult ? initializedKeys.Contains(p.OffsetKey) : p.IsMeasurementOffsetInitialized |
| 1929 | assignment | 값을 대상에 대입합니다: b=workingOffset |
| 1929 | if | 조건에 따라 분기합니다: if (offsetEdit&&!preserveWorkingResult && f is { } workingOffset) |
| 1930 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1930 | local-declaration | 지역 변수를 선언합니다: var correctionBased = !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true && !(p.Judge is "OK" or "NG" && p.HasFiniteError); |
| 1930 | variable-initializer | 변수의 초기값을 지정합니다: correctionBased = !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true && !(p.Judge is "OK" or "NG" && p.HasFiniteError) |
| 1932 | local-declaration | 지역 변수를 선언합니다: ST_MANUAL_REFERENCE_VALUE? reference = null; |
| 1932 | variable-initializer | 변수의 초기값을 지정합니다: reference = null |
| 1933 | local-declaration | 지역 변수를 선언합니다: var referenceReason = ""; |
| 1933 | variable-initializer | 변수의 초기값을 지정합니다: referenceReason = "" |
| 1934 | assignment | 값을 대상에 대입합니다: referenceReason = "빈 상태는 복사할 수 있으며 실제 모델 Offset은 유지합니다." |
| 1934 | if | 조건에 따라 분기합니다: if (p.IsMeasurementStateCleared) |
| 1935 | assignment | 값을 대상에 대입합니다: referenceReason = "초기화·미측정 상태에는 복사할 값이 없습니다." |
| 1935 | else | 앞 조건이 거짓인 경로입니다: else |
| 1935 | if | 조건에 따라 분기합니다: if (p.IsMeasurementOffsetInitialized) |
| 1936 | else | 앞 조건이 거짓인 경로입니다: else |
| 1936 | if | 조건에 따라 분기합니다: if (!(p.IsDirectMeasurement && p.HasFiniteError) && p.ProxySource is null && p.OperatorResult is null) |
| 1937 | assignment | 값을 대상에 대입합니다: referenceReason = p.HasAppliedOffsetEvidence?"현재 측정편차가 없습니다. 새로 측정하거나 편차 X/Y를 입력하세요.":"현재 모델에서 새로 측정하거나 저장된 보정값이 필요합니다." |
| 1937 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.HasAppliedOffsetEvidence?"현재 측정편차가 없습니다. 새로 측정하거나 편차 X/Y를 입력하세요.":"현재 모델에서 새로 측정하거나 저장된 보정값이 필요합니다." |
| 1938 | else | 앞 조건이 거짓인 경로입니다: else |
| 1939 | assignment | 값을 대상에 대입합니다: reference = _engine.ResolveMeasurementReferenceValue(p.Key) |
| 1939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ResolveMeasurementReferenceValue(p.Key) |
| 1939 | try | 예외 처리 범위입니다: try |
| 1940 | assignment | 값을 대상에 대입합니다: referenceReason = error.Message |
| 1940 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 1941 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiPoint { Key=p.Key,CellNo=p.CellNo,HeadNo=p.HeadNo,ShotNo=p.ShotNo,BeamNo=p.BeamNo,Row=p.Row,Column=p.Column,IsMasked=p.Masked, IsMeasurementOffsetInitialized=initialized, IsMeasurementStateCleared=… |
| 1941 | local-declaration | 지역 변수를 선언합니다: var projected=new CManualInspectionUiPoint { Key=p.Key,CellNo=p.CellNo,HeadNo=p.HeadNo,ShotNo=p.ShotNo,BeamNo=p.BeamNo,Row=p.Row,Column=p.Column,IsMasked=p.Masked, IsMeasurementOffsetInitialized=initialized, IsMeasurementStateClea |
| 1941 | variable-initializer | 변수의 초기값을 지정합니다: projected=new CManualInspectionUiPoint { Key=p.Key,CellNo=p.CellNo,HeadNo=p.HeadNo,ShotNo=p.ShotNo,BeamNo=p.BeamNo,Row=p.Row,Column=p.Column,IsMasked=p.Masked, IsMeasurementOffsetInitialized=initialized, IsMeasurementStateCleared= |
| 1943 | assignment | 값을 대상에 대입합니다: Key=p.Key |
| 1943 | assignment | 값을 대상에 대입합니다: CellNo=p.CellNo |
| 1943 | assignment | 값을 대상에 대입합니다: HeadNo=p.HeadNo |
| 1943 | assignment | 값을 대상에 대입합니다: ShotNo=p.ShotNo |
| 1943 | assignment | 값을 대상에 대입합니다: BeamNo=p.BeamNo |
| 1943 | assignment | 값을 대상에 대입합니다: Row=p.Row |
| 1943 | assignment | 값을 대상에 대입합니다: Column=p.Column |
| 1943 | assignment | 값을 대상에 대입합니다: IsMasked=p.Masked |
| 1944 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=initialized |
| 1945 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=p.IsMeasurementStateCleared |
| 1945 | assignment | 값을 대상에 대입합니다: CanCopyReferenceState=_engine.CanCopyMeasurementReferenceState(p.Key) |
| 1945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CanCopyMeasurementReferenceState(p.Key) |
| 1946 | assignment | 값을 대상에 대입합니다: IsOperatorResult=p.OperatorResult is not null |
| 1946 | assignment | 값을 대상에 대입합니다: OperatorReason=p.OperatorResult?.Reason ?? "" |
| 1947 | assignment | 값을 대상에 대입합니다: DesignXmm=p.XMm |
| 1947 | assignment | 값을 대상에 대입합니다: DesignYmm=p.YMm |
| 1947 | assignment | 값을 대상에 대입합니다: WorkingJudge=p.Judge |
| 1947 | assignment | 값을 대상에 대입합니다: OriginalJudge=p.OriginalMeasurement?.Judge ?? (p.Source == "IMPORTED" ? "UNKNOWN" : "UNMEASURED") |
| 1947 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Source == "IMPORTED" ? "UNKNOWN" : "UNMEASURED" |
| 1948 | assignment | 값을 대상에 대입합니다: WorkingXUm=p.ErrorXUm |
| 1948 | assignment | 값을 대상에 대입합니다: WorkingYUm=p.ErrorYUm |
| 1948 | assignment | 값을 대상에 대입합니다: OriginalXUm=p.OriginalMeasurement?.ErrorXUm |
| 1948 | assignment | 값을 대상에 대입합니다: OriginalYUm=p.OriginalMeasurement?.ErrorYUm |
| 1949 | assignment | 값을 대상에 대입합니다: BaseXUm=b.XUm |
| 1949 | assignment | 값을 대상에 대입합니다: BaseYUm=b.YUm |
| 1949 | assignment | 값을 대상에 대입합니다: CandidateXUm=f?.XUm |
| 1949 | assignment | 값을 대상에 대입합니다: CandidateYUm=f?.YUm |
| 1950 | assignment | 값을 대상에 대입합니다: CandidateDeltaXUm=candidateRow?.Delta.XUm |
| 1950 | assignment | 값을 대상에 대입합니다: CandidateDeltaYUm=candidateRow?.Delta.YUm |
| 1950 | assignment | 값을 대상에 대입합니다: Source=p.Source |
| 1950 | assignment | 값을 대상에 대입합니다: IsProxy=p.ProxySource is not null |
| 1951 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=_source?.AppliedOffsetKeys.Contains(p.Key)==true |
| 1951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1952 | assignment | 값을 대상에 대입합니다: CanUseImportedForCorrection=p.AdoptedFileMeasurement is not null && p.IsDirectMeasurement |
| 1953 | assignment | 값을 대상에 대입합니다: AppliedLevel=!initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) : null |
| 1953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1953 | conditional-expression | 조건에 따라 결과식을 선택합니다: !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) : null |
| 1954 | assignment | 값을 대상에 대입합니다: AppliedMetricUm=!initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) : null |
| 1954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1954 | conditional-expression | 조건에 따라 결과식을 선택합니다: !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) : null |
| 1955 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin=p.OperatorResult is not null?"수동 OK 완료 · 원측정 보존":p.StateCopySource is not null ? "대표 빈 상태 복사 · " + p.StateCopySource.ReferenceKey : correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is |
| 1955 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.OperatorResult is not null?"수동 OK 완료 · 원측정 보존":p.StateCopySource is not null ? "대표 빈 상태 복사 · " + p.StateCopySource.ReferenceKey : correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is not null ? "대표 측정편차 복사 · " |
| 1955 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.StateCopySource is not null ? "대표 빈 상태 복사 · " + p.StateCopySource.ReferenceKey : correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is not null ? "대표 측정편차 복사 · " + p.ProxySource.ReferenceKey : p.Source=="MEASUR |
| 1955 | conditional-expression | 조건에 따라 결과식을 선택합니다: correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is not null ? "대표 측정편차 복사 · " + p.ProxySource.ReferenceKey : p.Source=="MEASURED" ? "직접 측정 · Manual Inspection" : _displayedImports.GetValueOrDefault(p.Key)?.Ori |
| 1955 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.ProxySource is not null ? "대표 측정편차 복사 · " + p.ProxySource.ReferenceKey : p.Source=="MEASURED" ? "직접 측정 · Manual Inspection" : _displayedImports.GetValueOrDefault(p.Key)?.Origin ?? "" |
| 1956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.GetValueOrDefault(p.Key) |
| 1956 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Source=="MEASURED" ? "직접 측정 · Manual Inspection" : _displayedImports.GetValueOrDefault(p.Key)?.Origin ?? "" |
| 1957 | assignment | 값을 대상에 대입합니다: MeasurementSourcePath=correctionBased ? _source?.Context.RevisionId ?? "" : p.Source=="IMPORTED" ? _displayedImports.GetValueOrDefault(p.Key)?.Path ?? "" : "" |
| 1957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.GetValueOrDefault(p.Key) |
| 1957 | conditional-expression | 조건에 따라 결과식을 선택합니다: correctionBased ? _source?.Context.RevisionId ?? "" : p.Source=="IMPORTED" ? _displayedImports.GetValueOrDefault(p.Key)?.Path ?? "" : "" |
| 1957 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Source=="IMPORTED" ? _displayedImports.GetValueOrDefault(p.Key)?.Path ?? "" : "" |
| 1958 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=reference?.Final.XUm |
| 1958 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=reference?.Final.YUm |
| 1959 | assignment | 값을 대상에 대입합니다: ReferenceValueKind=reference?.Kind ?? "" |
| 1959 | assignment | 값을 대상에 대입합니다: ReferenceValueJudge=reference?.Judge ?? "" |
| 1959 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason=referenceReason |
| 1960 | assignment | 값을 대상에 대입합니다: ReferenceKey=p.ProxySource?.ReferenceKey ?? p.StateCopySource?.ReferenceKey ?? "" |
| 1960 | assignment | 값을 대상에 대입합니다: MeasurementToken=p.CorrectionMeasurement?.RawToken ?? "" |
| 1961 | assignment | 값을 대상에 대입합니다: Details=$"DESIGN µm · {p.Judge}\n원측정: {p.OriginalMeasurement?.RawData}\n파일 입력: {p.AdoptedFileMeasurement?.RawData}\n{p.ProxySource?.Reason}\n수동 완료: {p.OperatorResult?.Reason}\n이전 기준 수동값(정보만): {p.ArchivedOperatorResult?.FinalOffset |
| 1963 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing&&!preserveWorkingResult ? projected with { WorkingJudge=initialized?"UNMEASURED":"OK",WorkingXUm=initialized?null:b.XUm,WorkingYUm=initialized?null:b.YUm,IsProxy=false,ReferenceKey="", IsMeasurementStateCleared=false,CanCo |
| 1963 | local-declaration | 지역 변수를 선언합니다: var displayed=editing&&!preserveWorkingResult ? projected with { WorkingJudge=initialized?"UNMEASURED":"OK",WorkingXUm=initialized?null:b.XUm,WorkingYUm=initialized?null:b.YUm,IsProxy=false,ReferenceKey="", IsMeasurementStateClear |
| 1963 | variable-initializer | 변수의 초기값을 지정합니다: displayed=editing&&!preserveWorkingResult ? projected with { WorkingJudge=initialized?"UNMEASURED":"OK",WorkingXUm=initialized?null:b.XUm,WorkingYUm=initialized?null:b.YUm,IsProxy=false,ReferenceKey="", IsMeasurementStateCleared=f |
| 1965 | assignment | 값을 대상에 대입합니다: WorkingJudge=initialized?"UNMEASURED":"OK" |
| 1965 | assignment | 값을 대상에 대입합니다: WorkingXUm=initialized?null:b.XUm |
| 1965 | assignment | 값을 대상에 대입합니다: WorkingYUm=initialized?null:b.YUm |
| 1965 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 1965 | assignment | 값을 대상에 대입합니다: ReferenceKey="" |
| 1965 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?"UNMEASURED":"OK" |
| 1965 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?null:b.XUm |
| 1965 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?null:b.YUm |
| 1966 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=false |
| 1966 | assignment | 값을 대상에 대입합니다: CanCopyReferenceState=false |
| 1967 | assignment | 값을 대상에 대입합니다: IsOperatorResult=false |
| 1967 | assignment | 값을 대상에 대입합니다: OperatorReason="" |
| 1968 | assignment | 값을 대상에 대입합니다: Source=candidate!.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_FILE" |
| 1968 | assignment | 값을 대상에 대입합니다: CanUseImportedForCorrection=false |
| 1968 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidate!.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_FILE" |
| 1969 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=!p.Masked |
| 1969 | assignment | 값을 대상에 대입합니다: AppliedLevel=p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1969 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1970 | assignment | 값을 대상에 대입합니다: AppliedMetricUm=p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1970 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1970 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1971 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=null |
| 1971 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 1972 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="작업 Offset을 저장하거나 편집을 취소한 뒤 복사하세요." |
| 1973 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin=initialized?"현재 Cell 초기화 초안 · 값 없음 · 미저장":"가져온 파일 작업값 · 원측정 아님 · 현재 Cell만 미저장" |
| 1973 | assignment | 값을 대상에 대입합니다: MeasurementSourcePath="저장 전 작업값" |
| 1973 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?"현재 Cell 초기화 초안 · 값 없음 · 미저장":"가져온 파일 작업값 · 원측정 아님 · 현재 Cell만 미저장" |
| 1975 | assignment | 값을 대상에 대입합니다: _pointProjectionCache[p.Key]=(p,applied,displayed) |
| 1975 | return | 호출자에게 값 또는 제어를 반환합니다: return displayed; |
| 1979 | if | 조건에 따라 분기합니다: if (!reusePoints&&points.Count==Snapshot.Points.Count &&points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])).All(same=>same)) |
| 1980 | assignment | 값을 대상에 대입합니다: points=Snapshot.Points |
| 1980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])).All(same=>same) |
| 1980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])) |
| 1980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(point,Snapshot.Points[index]) |
| 1981 | assignment | 값을 대상에 대입합니다: _pendingPointPublication = false |
| 1981 | if | 조건에 따라 분기합니다: if (!reusePoints) |
| 1982 | local-declaration | 지역 변수를 선언합니다: var op = _engine.Operation; |
| 1982 | local-declaration | 지역 변수를 선언합니다: var validation = candidate?.Validation; |
| 1982 | variable-initializer | 변수의 초기값을 지정합니다: op = _engine.Operation |
| 1982 | variable-initializer | 변수의 초기값을 지정합니다: validation = candidate?.Validation |
| 1983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameSavedFrame(c,_finalOffsets) |
| 1983 | conditional-expression | 조건에 따라 결과식을 선택합니다: _finalOffsets is not null && c is not null && SameSavedFrame(c,_finalOffsets)?_finalOffsets:null |
| 1983 | local-declaration | 지역 변수를 선언합니다: var final=_finalOffsets is not null && c is not null && SameSavedFrame(c,_finalOffsets)?_finalOffsets:null; |
| 1983 | variable-initializer | 변수의 초기값을 지정합니다: final=_finalOffsets is not null && c is not null && SameSavedFrame(c,_finalOffsets)?_finalOffsets:null |
| 1984 | assignment | 값을 대상에 대입합니다: Snapshot = new() { HasFinalOffsetSnapshot=final is not null, FinalOffsetPoints=final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints, FinalInitializedOffsetKeys=final?.InitializedOf |
| 1984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { HasFinalOffsetSnapshot=final is not null, FinalOffsetPoints=final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints, FinalInitializedOffsetKeys=final?.InitializedOff… |
| 1986 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot=final is not null |
| 1987 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) |
| 1987 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints=final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints |
| 1987 | conditional-expression | 조건에 따라 결과식을 선택합니다: final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints |
| 1989 | assignment | 값을 대상에 대입합니다: FinalInitializedOffsetKeys=final?.InitializedOffsetKeys??FrozenSet<string>.Empty |
| 1989 | assignment | 값을 대상에 대입합니다: FinalInitializedPointKeys=final is null?FrozenSet<string>.Empty:_finalInitializedPointKeys |
| 1989 | conditional-expression | 조건에 따라 결과식을 선택합니다: final is null?FrozenSet<string>.Empty:_finalInitializedPointKeys |
| 1990 | assignment | 값을 대상에 대입합니다: FinalAppliedPointKeys=final?.AppliedPointKeys??FrozenSet<string>.Empty |
| 1991 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath=final?.FilePath??"" |
| 1991 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName=final?.FileName??"" |
| 1991 | assignment | 값을 대상에 대입합니다: FinalOffsetSavedAt=final?.SavedAt |
| 1992 | assignment | 값을 대상에 대입합니다: FinalOffsetContentSha256=final?.ContentSha256??"" |
| 1992 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId=final?.RevisionId??"" |
| 1993 | assignment | 값을 대상에 대입합니다: FinalOffsetRowCount=final?.RowCount??0 |
| 1993 | assignment | 값을 대상에 대입합니다: FinalOffsetInitializedRowCount=final?.InitializedRowCount??0 |
| 1993 | assignment | 값을 대상에 대입합니다: FinalOffsetStatusText=_finalOffsetStatus |
| 1994 | assignment | 값을 대상에 대입합니다: LastSavedRevisionId=HasCurrentSaveConfirmation?_lastSavedContext!.RevisionId:"" |
| 1994 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation?_lastSavedContext!.RevisionId:"" |
| 1995 | assignment | 값을 대상에 대입합니다: LastSaveVerificationCode=HasCurrentSaveConfirmation?_lastSaveVerificationCode:"NONE" |
| 1995 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation?_lastSaveVerificationCode:"NONE" |
| 1996 | assignment | 값을 대상에 대입합니다: LastSaveVerificationText=HasCurrentSaveConfirmation?_lastSaveVerificationText:"" |
| 1996 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation?_lastSaveVerificationText:"" |
| 1997 | assignment | 값을 대상에 대입합니다: CanReturnToPreviousWorkspace=_previousWorkspace is not null |
| 1998 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=offsetEdit |
| 1998 | assignment | 값을 대상에 대입합니다: OffsetInitPending=offsetEdit&&candidate!.IsMeasurementOffsetInitialization |
| 1999 | assignment | 값을 대상에 대입합니다: PendingOffsetCellNo=offsetEdit?candidate!.ReplacementCellNo:null |
| 1999 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetEdit?candidate!.ReplacementCellNo:null |
| 2000 | assignment | 값을 대상에 대입합니다: MeasurementSequence=_measurementSequence |
| 2000 | assignment | 값을 대상에 대입합니다: LastMeasuredPointKey=_lastMeasuredPointKey |
| 2000 | assignment | 값을 대상에 대입합니다: LastMeasurementText=_lastMeasurementText |
| 2001 | assignment | 값을 대상에 대입합니다: IsMeasurementInProgress=_isMeasurementInProgress |
| 2001 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKey=_activeMeasurementPointKey |
| 2002 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKeys=_activeMeasurementPointKeys |
| 2003 | assignment | 값을 대상에 대입합니다: OffsetSummaryText=offsetEdit?"현재 Cell 작업값 · 미저장 · 현재 Cell 일괄 보정으로 저장 · 다른 Cell/보호 Offset 유지" :"Manual 측정편차를 기존 Review Offset에 반영 · 현재 Cell 일괄 보정으로 저장 · 다른 Review/보호 Offset 유지" |
| 2003 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetEdit?"현재 Cell 작업값 · 미저장 · 현재 Cell 일괄 보정으로 저장 · 다른 Cell/보호 Offset 유지" :"Manual 측정편차를 기존 Review Offset에 반영 · 현재 Cell 일괄 보정으로 저장 · 다른 Review/보호 Offset 유지" |
| 2005 | assignment | 값을 대상에 대입합니다: CellLayouts=_source?.CellLayouts ?? [] |
| 2005 | assignment | 값을 대상에 대입합니다: GlassWidthMm=_source?.GlassWidthMm ?? 0 |
| 2005 | assignment | 값을 대상에 대입합니다: GlassHeightMm=_source?.GlassHeightMm ?? 0 |
| 2006 | assignment | 값을 대상에 대입합니다: Version=++_version |
| 2006 | assignment | 값을 대상에 대입합니다: RecipeId=c?.RecipeId ?? "—" |
| 2006 | assignment | 값을 대상에 대입합니다: RunId=c?.RunId ?? "—" |
| 2006 | assignment | 값을 대상에 대입합니다: CoordinateSignature=c?.CoordinateSignature ?? "" |
| 2006 | assignment | 값을 대상에 대입합니다: ActiveRevisionId=c?.RevisionId ?? "—" |
| 2007 | assignment | 값을 대상에 대입합니다: SourcePath=_source?.SourcePath ?? "" |
| 2007 | assignment | 값을 대상에 대입합니다: IsSimulation=_backend.IsSimulation |
| 2007 | assignment | 값을 대상에 대입합니다: IsBusy=IsBusy |
| 2008 | assignment | 값을 대상에 대입합니다: ProgressStage=_progressStage |
| 2008 | assignment | 값을 대상에 대입합니다: ProgressText=_progressText |
| 2008 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate=_isProgressIndeterminate |
| 2009 | assignment | 값을 대상에 대입합니다: SyncPending=_syncPending |
| 2009 | assignment | 값을 대상에 대입합니다: SynchronizationText=_synchronizationText |
| 2009 | assignment | 값을 대상에 대입합니다: ImportedResultCount=_source?.ImportedResults.Count ?? 0 |
| 2010 | assignment | 값을 대상에 대입합니다: RecentResults=_source?.RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType |
| 2010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType)).ToArray() |
| 2010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType)) |
| 2010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType) |
| 2011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.SavedAt.ToLocalTime() |
| 2012 | assignment | 값을 대상에 대입합니다: IsReadOnly=false |
| 2012 | assignment | 값을 대상에 대입합니다: HasIncomplete=_engine.HasIncompleteMeasurements |
| 2013 | assignment | 값을 대상에 대입합니다: RemainingCount=op?.RemainingKeys.Count ?? 0 |
| 2013 | assignment | 값을 대상에 대입합니다: CompletedCount=op?.CompletedKeys.Count ?? 0 |
| 2013 | assignment | 값을 대상에 대입합니다: TotalCount=op?.Keys.Count ?? 0 |
| 2014 | assignment | 값을 대상에 대입합니다: StageXmm=_stageX |
| 2014 | assignment | 값을 대상에 대입합니다: StageYmm=_stageY |
| 2014 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=_currentPositionPointKey |
| 2014 | assignment | 값을 대상에 대입합니다: StatusText=_status |
| 2014 | assignment | 값을 대상에 대입합니다: Message=_message |
| 2014 | assignment | 값을 대상에 대입합니다: PersistenceText=_persistence |
| 2014 | assignment | 값을 대상에 대입합니다: Points=points |
| 2015 | assignment | 값을 대상에 대입합니다: CandidateRows=_candidateUiRows |
| 2016 | assignment | 값을 대상에 대입합니다: Revisions=_engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }).ToArray() |
| 2016 | assignment | 값을 대상에 대입합니다: Id=r.Id |
| 2016 | assignment | 값을 대상에 대입합니다: CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss") |
| 2016 | assignment | 값을 대상에 대입합니다: Reason=r.Reason |
| 2016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }).ToArray() |
| 2016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }) |
| 2016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason } |
| 2016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss") |
| 2016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.CreatedAt.ToLocalTime() |
| 2017 | assignment | 값을 대상에 대입합니다: CandidateStatus=candidate?.State.ToString().ToUpperInvariant() ?? "후보 없음" |
| 2017 | assignment | 값을 대상에 대입합니다: ValidationPassed=validation?.Ok==true |
| 2017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .State.ToString().ToUpperInvariant() |
| 2017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .State.ToString() |
| 2018 | assignment | 값을 대상에 대입합니다: CanApply=candidate?.State==EN_MANUAL_CANDIDATE_STATE.Validated && validation?.Ok==true && !_engine.HasIncompleteMeasurements && c?.LineageValid==true && _source?.ReadOnly!=true |
| 2019 | assignment | 값을 대상에 대입합니다: CanRollback=!offsetEdit && _engine.CanUndoOffsets && !IsBusy && _source?.ReadOnly!=true |
| 2020 | assignment | 값을 대상에 대입합니다: CanUndoOffsets=!offsetEdit && _engine.CanUndoOffsets && !IsBusy && _source?.ReadOnly!=true |
| 2021 | assignment | 값을 대상에 대입합니다: CanRedoOffsets=!offsetEdit && _engine.CanRedoOffsets && !IsBusy && _source?.ReadOnly!=true |
| 2022 | assignment | 값을 대상에 대입합니다: UndoOffsetCount=_engine.UndoCount |
| 2022 | assignment | 값을 대상에 대입합니다: RedoOffsetCount=_engine.RedoCount |
| 2023 | assignment | 값을 대상에 대입합니다: CanBulkApply=!IsBusy && !_engine.HasIncompleteMeasurements && c?.LineageValid==true && _source?.ReadOnly!=true && (offsetEdit?candidate!.ReplacementCellNo.HasValue:bulk?.Keys.Count>0) |
| 2024 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetEdit?candidate!.ReplacementCellNo.HasValue:bulk?.Keys.Count>0 |
| 2025 | assignment | 값을 대상에 대입합니다: BulkEligibleCount=bulk?.Keys.Count ?? 0 |
| 2026 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=cellBulkCounts |
| 2026 | assignment | 값을 대상에 대입합니다: CellBulkEligiblePointKeys=cellBulkKeys |
| 2026 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=cellBulkTexts |
| 2027 | assignment | 값을 대상에 대입합니다: BulkSummaryText=bulk is null?"측정된 보정 대상 없음":$"모델 전체 {bulk.Keys.Count:N0}점 · NG {bulk.ExcludedNg:N0} / 미측정 {bulk.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {bulk.ExcludedInvalid:N0} / 수치한계 {bulk.ExcludedNumeric:N0} / 이미 누적됨 {bulk.Exclud |
| 2027 | conditional-expression | 조건에 따라 결과식을 선택합니다: bulk is null?"측정된 보정 대상 없음":$"모델 전체 {bulk.Keys.Count:N0}점 · NG {bulk.ExcludedNg:N0} / 미측정 {bulk.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {bulk.ExcludedInvalid:N0} / 수치한계 {bulk.ExcludedNumeric:N0} / 이미 누적됨 {bulk.ExcludedConsumed:N0} / |
| 2028 | assignment | 값을 대상에 대입합니다: OffsetHistoryText=$"되돌리기 {_engine.UndoCount}/10 · 다시 적용 {_engine.RedoCount}회" |
| 2029 | assignment | 값을 대상에 대입합니다: CanUndoCopy=_engine.CanUndoReferenceCopy |
| 2029 | assignment | 값을 대상에 대입합니다: AllowManual=_allowManual |
| 2030 | assignment | 값을 대상에 대입합니다: ValidationErrors=validation?.Errors ?? [] |
| 2030 | assignment | 값을 대상에 대입합니다: ValidationWarnings=validation?.Warnings ?? [] |
| 2030 | assignment | 값을 대상에 대입합니다: MaxCandidateDeltaUm=validation?.MaxDeltaUm ?? 0 |
| 2031 | assignment | 값을 대상에 대입합니다: MaxCandidateTotalUm=validation?.MaxTotalUm ?? 0 |
| 2031 | assignment | 값을 대상에 대입합니다: ToleranceXUm=_source?.ToleranceXUm ?? 5 |
| 2031 | assignment | 값을 대상에 대입합니다: ToleranceYUm=_source?.ToleranceYUm ?? 5 |
| 2032 | assignment | 값을 대상에 대입합니다: DeltaLimitUm=_engine.Limits?.MaxDeltaUm ?? 30 |
| 2032 | assignment | 값을 대상에 대입합니다: TotalLimitUm=_engine.Limits?.MaxTotalUm ?? 200 |
| 2032 | assignment | 값을 대상에 대입합니다: ScannerFieldMm=_engine.Limits?.FieldWidthMm ?? 5 |
| 2033 | assignment | 값을 대상에 대입합니다: LevelMetric=_levelMetric |
| 2033 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=_levelBounds.ToArray() |
| 2033 | assignment | 값을 대상에 대입합니다: LevelNames=_levelNames.ToArray() |
| 2033 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _levelBounds.ToArray() |
| 2033 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _levelNames.ToArray() |
| 2034 | assignment | 값을 대상에 대입합니다: CommonReviewLevelBoundsUm=[commonReviewLevels.Level1Maximum*1000.0,commonReviewLevels.Level2Maximum*1000.0,commonReviewLevels.Level3Maximum*1000.0] |
| 2035 | assignment | 값을 대상에 대입합니다: CommonReviewLevelColors=[commonReviewLevels.Level1Color,commonReviewLevels.Level2Color,commonReviewLevels.Level3Color,commonReviewLevels.Level4Color] |
| 2039 | if | 조건에 따라 분기합니다: if (Changed is { } changed) |
| 2040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: changed.GetInvocationList() |
| 2040 | foreach | 컬렉션 요소를 순회합니다: foreach (EventHandler observer in changed.GetInvocationList()) |
| 2041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observer(this, EventArgs.Empty) |
| 2041 | try | 예외 처리 범위입니다: try |
| 2042 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("snapshot observer", error) |
| 2042 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Publish"]
 N0["L1868 if"]
 M -->|포함| N0
 N1["L1880 if"]
 M -->|포함| N1
 N2["L1881 try"]
 N1 -->|포함| N2
 N3["L1884 foreach"]
 N2 -->|포함| N3
 N4["L1897 catch"]
 N2 -->|포함| N4
 N5["L1898 if"]
 M -->|포함| N5
 N6["L1906 if"]
 M -->|포함| N6
 N7["L1912 if"]
 M -->|포함| N7
 N8["L1924 if"]
 M -->|포함| N8
 N9["L1929 if"]
 M -->|포함| N9
 N10["L1934 if"]
 M -->|포함| N10
 N11["L1935 else"]
 N10 -->|포함| N11
 N12["L1935 if"]
 N10 -->|포함| N12
 N13["L1936 else"]
 N11 -->|포함| N13
 N14["L1936 if"]
 N11 -->|포함| N14
 N15["L1938 else"]
 N13 -->|포함| N15
 N16["L1939 try"]
 N15 -->|포함| N16
 N17["L1940 catch"]
 N16 -->|포함| N17
 N18["L1979 if"]
 M -->|포함| N18
 N19["L1981 if"]
 M -->|포함| N19
 N20["L2039 if"]
 M -->|포함| N20
 N21["L2040 foreach"]
 N20 -->|포함| N21
 N22["L2041 try"]
 N21 -->|포함| N22
 N23["L2042 catch"]
 N22 -->|포함| N23
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TraceObserverFailure` · L2044–2048

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:2044–2048](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L2044-L2048)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L130-L130) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L246-L246) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:701–701](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L701-L701) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1485–1485](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1485-L1485) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1487–1487](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1487-L1487) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:2042–2042](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L2042-L2042) | TraceObserverFailure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2046 | System.Diagnostics.Trace.TraceError | resolved | void System.Diagnostics.Trace.TraceError(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2046 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Trace.TraceError($"Manual Inspection {observer}: {error}") |
| 2046 | try | 예외 처리 범위입니다: try |
| 2047 | catch | 지정 예외를 처리합니다: catch  |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TraceObserverFailure"]
 N0["L2046 try"]
 M -->|포함| N0
 N1["L2047 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCommonReviewLevels` · L2049–2054

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:2049–2054](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L2049-L2054)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS Drilling.UI.Menu.Menus.CManualInspectionController.ReadCommonReviewLevels() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:755:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1870–1870](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1870-L1870) | ReadCommonReviewLevels | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2051 | _reviewLevelSettingsProvider | resolved · 동적 구현 선택 가능 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewLevelSettingsProvider() |
| 2051 | return | 호출자에게 값 또는 제어를 반환합니다: return _reviewLevelSettingsProvider(); |
| 2051 | try | 예외 처리 범위입니다: try |
| 2052 | catch | 지정 예외를 처리합니다: catch (InvalidDataException) |
| 2052 | return | 호출자에게 값 또는 제어를 반환합니다: return CReviewResultLevelSettings.Default; |
| 2053 | catch | 지정 예외를 처리합니다: catch (FormatException) |
| 2053 | return | 호출자에게 값 또는 제어를 반환합니다: return CReviewResultLevelSettings.Default; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadCommonReviewLevels"]
 N0["L2051 try"]
 M -->|포함| N0
 N1["L2052 catch"]
 N0 -->|포함| N1
 N2["L2053 catch"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnUi` · L2055–2059

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:2055–2059](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L2055-L2059)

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:256–259](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L256-L259) | OnUi | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1143–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1143-L1158) | OnUi | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1159–1160](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1159-L1160) | OnUi | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1161–1170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1161-L1170) | OnUi | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2058 | dispatcher.CheckAccess | unresolved | None |
| 2058 | action | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 2058 | dispatcher.Invoke | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2057 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 2057 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 2058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 2058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 2058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.Invoke(action, DispatcherPriority.Normal) |
| 2058 | else | 앞 조건이 거짓인 경로입니다: else |
| 2058 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.CheckAccess()) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnUi"]
 N0["L2058 else"]
 M -->|포함| N0
 N1["L2058 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DefaultChooseFile` · L2060–2066

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:2060–2066](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L2060-L2066)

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
| 2064 | new SaveFileDialog | unresolved | None |
| 2064 | DateTime.Now.ToString | resolved | string System.DateTime.ToString(string?) |
| 2064 | d.ShowDialog | unresolved | None |
| 2065 | new OpenFileDialog | unresolved | None |
| 2065 | open.ShowDialog | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2062 | conditional-expression | 조건에 따라 결과식을 선택합니다: extension=="offset" ? "통합 Offset (*.csv;*.json)&#124;*.csv;*.json&#124;CSV (*.csv)&#124;*.csv&#124;Offset JSON (*.json)&#124;*.json" : extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json" |
| 2062 | local-declaration | 지역 변수를 선언합니다: var filter = extension=="offset" ? "통합 Offset (*.csv;*.json)&#124;*.csv;*.json&#124;CSV (*.csv)&#124;*.csv&#124;Offset JSON (*.json)&#124;*.json" : extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json"; |
| 2062 | variable-initializer | 변수의 초기값을 지정합니다: filter = extension=="offset" ? "통합 Offset (*.csv;*.json)&#124;*.csv;*.json&#124;CSV (*.csv)&#124;*.csv&#124;Offset JSON (*.json)&#124;*.json" : extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json" |
| 2063 | conditional-expression | 조건에 따라 결과식을 선택합니다: extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json" |
| 2064 | assignment | 값을 대상에 대입합니다: Filter=filter |
| 2064 | assignment | 값을 대상에 대입합니다: DefaultExt="."+extension |
| 2064 | assignment | 값을 대상에 대입합니다: FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") |
| 2064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SaveFileDialog { Filter=filter,DefaultExt="."+extension,FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") } |
| 2064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTime.Now.ToString("yyyyMMdd_HHmmss") |
| 2064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: d.ShowDialog() |
| 2064 | conditional-expression | 조건에 따라 결과식을 선택합니다: d.ShowDialog()==true?d.FileName:null |
| 2064 | if | 조건에 따라 분기합니다: if (save) |
| 2064 | local-declaration | 지역 변수를 선언합니다: var d=new SaveFileDialog { Filter=filter,DefaultExt="."+extension,FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") }; |
| 2064 | return | 호출자에게 값 또는 제어를 반환합니다: return d.ShowDialog()==true?d.FileName:null; |
| 2064 | variable-initializer | 변수의 초기값을 지정합니다: d=new SaveFileDialog { Filter=filter,DefaultExt="."+extension,FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") } |
| 2065 | assignment | 값을 대상에 대입합니다: Filter=filter |
| 2065 | assignment | 값을 대상에 대입합니다: CheckFileExists=true |
| 2065 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OpenFileDialog { Filter=filter,CheckFileExists=true } |
| 2065 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: open.ShowDialog() |
| 2065 | conditional-expression | 조건에 따라 결과식을 선택합니다: open.ShowDialog()==true?open.FileName:null |
| 2065 | local-declaration | 지역 변수를 선언합니다: var open=new OpenFileDialog { Filter=filter,CheckFileExists=true }; |
| 2065 | return | 호출자에게 값 또는 제어를 반환합니다: return open.ShowDialog()==true?open.FileName:null; |
| 2065 | variable-initializer | 변수의 초기값을 지정합니다: open=new OpenFileDialog { Filter=filter,CheckFileExists=true } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DefaultChooseFile"]
 N0["L2064 if"]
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
