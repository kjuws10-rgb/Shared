# Drilling.UI/Menu/Menus/CManualInspectionController.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 88ed7cc137b5a82067211fa10479f5ec33aea74b6f8717f84e47901d8944b5da |
| 파일 분류 | code |
| 원본 크기/행 | 138,998 bytes / 1,889 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/b0c38bd64e12f3f62aad.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionController | ClassDeclaration | 21–1889 | CManualInspectionController: IManualInspectionController |
| WorkspaceBookmark | RecordDeclaration | 711–713 | WorkspaceBookmark |
| SessionBundle | RecordDeclaration | 1673–1674 | SessionBundle |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _production | FieldDeclaration | L23–23 | Drilling.UI.Menu.Menus.IManualInspectionBackend Drilling.UI.Menu.Menus.CManualInspectionController._production |
| _backend | FieldDeclaration | L24–24 | Drilling.UI.Menu.Menus.IManualInspectionBackend Drilling.UI.Menu.Menus.CManualInspectionController._backend |
| _reviewLevelSettingsProvider | FieldDeclaration | L25–25 | System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS> Drilling.UI.Menu.Menus.CManualInspectionController._reviewLevelSettingsProvider |
| _engine | FieldDeclaration | L26–26 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController._engine |
| _previousWorkspace | FieldDeclaration | L27–27 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark? Drilling.UI.Menu.Menus.CManualInspectionController._previousWorkspace |
| _loadFailureRecovered | FieldDeclaration | L28–28 | bool Drilling.UI.Menu.Menus.CManualInspectionController._loadFailureRecovered |
| _offsetDraftRecoveryBlockedPath | FieldDeclaration | L29–29 | string? Drilling.UI.Menu.Menus.CManualInspectionController._offsetDraftRecoveryBlockedPath |
| _command | FieldDeclaration | L30–30 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._command |
| _report | FieldDeclaration | L31–31 | System.Action<string> Drilling.UI.Menu.Menus.CManualInspectionController._report |
| _presentationTime | FieldDeclaration | L32–32 | System.TimeProvider Drilling.UI.Menu.Menus.CManualInspectionController._presentationTime |
| _lastProgressTimestamp | FieldDeclaration | L33–33 | long Drilling.UI.Menu.Menus.CManualInspectionController._lastProgressTimestamp |
| _hasProgressTimestamp | FieldDeclaration | L34–34 | bool Drilling.UI.Menu.Menus.CManualInspectionController._hasProgressTimestamp |
| _pendingPointPublication | FieldDeclaration | L34–34 | bool Drilling.UI.Menu.Menus.CManualInspectionController._pendingPointPublication |
| _source | FieldDeclaration | L35–35 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._source |
| _cancellation | FieldDeclaration | L36–36 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CManualInspectionController._cancellation |
| _idle | FieldDeclaration | L37–37 | System.Threading.Tasks.TaskCompletionSource? Drilling.UI.Menu.Menus.CManualInspectionController._idle |
| _busy | FieldDeclaration | L38–38 | bool Drilling.UI.Menu.Menus.CManualInspectionController._busy |
| _allowManual | FieldDeclaration | L38–38 | bool Drilling.UI.Menu.Menus.CManualInspectionController._allowManual |
| _waitForControlStop | FieldDeclaration | L38–38 | bool Drilling.UI.Menu.Menus.CManualInspectionController._waitForControlStop |
| _sessionWriteGate | FieldDeclaration | L39–39 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._sessionWriteGate |
| _sessionWriteInProgress | FieldDeclaration | L40–40 | bool Drilling.UI.Menu.Menus.CManualInspectionController._sessionWriteInProgress |
| _checkpointDue | FieldDeclaration | L41–41 | bool Drilling.UI.Menu.Menus.CManualInspectionController._checkpointDue |
| _progressStage | FieldDeclaration | L42–42 | string Drilling.UI.Menu.Menus.CManualInspectionController._progressStage |
| _progressText | FieldDeclaration | L42–42 | string Drilling.UI.Menu.Menus.CManualInspectionController._progressText |
| _isProgressIndeterminate | FieldDeclaration | L43–43 | bool Drilling.UI.Menu.Menus.CManualInspectionController._isProgressIndeterminate |
| _version | FieldDeclaration | L44–44 | long Drilling.UI.Menu.Menus.CManualInspectionController._version |
| _measurementSequence | FieldDeclaration | L46–46 | long Drilling.UI.Menu.Menus.CManualInspectionController._measurementSequence |
| _lastMeasuredPointKey | FieldDeclaration | L47–47 | string? Drilling.UI.Menu.Menus.CManualInspectionController._lastMeasuredPointKey |
| _lastMeasurementText | FieldDeclaration | L48–48 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastMeasurementText |
| _isMeasurementInProgress | FieldDeclaration | L49–49 | bool Drilling.UI.Menu.Menus.CManualInspectionController._isMeasurementInProgress |
| _activeMeasurementPointKey | FieldDeclaration | L50–50 | string? Drilling.UI.Menu.Menus.CManualInspectionController._activeMeasurementPointKey |
| _activeMeasurementPointKeys | FieldDeclaration | L51–51 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.CManualInspectionController._activeMeasurementPointKeys |
| _status | FieldDeclaration | L52–52 | string Drilling.UI.Menu.Menus.CManualInspectionController._status |
| _message | FieldDeclaration | L52–52 | string Drilling.UI.Menu.Menus.CManualInspectionController._message |
| _persistence | FieldDeclaration | L52–52 | string Drilling.UI.Menu.Menus.CManualInspectionController._persistence |
| _stageX | FieldDeclaration | L53–53 | double Drilling.UI.Menu.Menus.CManualInspectionController._stageX |
| _stageY | FieldDeclaration | L53–53 | double Drilling.UI.Menu.Menus.CManualInspectionController._stageY |
| _currentPositionPointKey | FieldDeclaration | L54–54 | string? Drilling.UI.Menu.Menus.CManualInspectionController._currentPositionPointKey |
| _levelMetric | FieldDeclaration | L55–55 | string Drilling.UI.Menu.Menus.CManualInspectionController._levelMetric |
| _levelBounds | FieldDeclaration | L56–56 | double[] Drilling.UI.Menu.Menus.CManualInspectionController._levelBounds |
| _levelNames | FieldDeclaration | L57–57 | string[] Drilling.UI.Menu.Menus.CManualInspectionController._levelNames |
| _lastCheckpoint | FieldDeclaration | L58–58 | System.DateTimeOffset Drilling.UI.Menu.Menus.CManualInspectionController._lastCheckpoint |
| _simulationScenario | FieldDeclaration | L59–59 | string Drilling.UI.Menu.Menus.CManualInspectionController._simulationScenario |
| _stopRequestError | FieldDeclaration | L60–60 | string Drilling.UI.Menu.Menus.CManualInspectionController._stopRequestError |
| _syncPending | FieldDeclaration | L61–61 | bool Drilling.UI.Menu.Menus.CManualInspectionController._syncPending |
| _syncQueued | FieldDeclaration | L61–61 | bool Drilling.UI.Menu.Menus.CManualInspectionController._syncQueued |
| _explicitResultView | FieldDeclaration | L61–61 | bool Drilling.UI.Menu.Menus.CManualInspectionController._explicitResultView |
| _fileChangeVersion | FieldDeclaration | L64–64 | long Drilling.UI.Menu.Menus.CManualInspectionController._fileChangeVersion |
| _loadedFileChangeVersion | FieldDeclaration | L64–64 | long Drilling.UI.Menu.Menus.CManualInspectionController._loadedFileChangeVersion |
| _synchronizationText | FieldDeclaration | L65–65 | string Drilling.UI.Menu.Menus.CManualInspectionController._synchronizationText |
| _updateMonitor | FieldDeclaration | L66–66 | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor? Drilling.UI.Menu.Menus.CManualInspectionController._updateMonitor |
| _finalOffsets | FieldDeclaration | L67–67 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsets |
| _finalUiPoints | FieldDeclaration | L68–68 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> Drilling.UI.Menu.Menus.CManualInspectionController._finalUiPoints |
| _finalInitializedPointKeys | FieldDeclaration | L69–69 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionController._finalInitializedPointKeys |
| _finalOffsetReadGate | FieldDeclaration | L70–70 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadGate |
| _finalOffsetReadQueued | FieldDeclaration | L71–71 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadQueued |
| _finalOffsetFollowupScheduled | FieldDeclaration | L71–71 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetFollowupScheduled |
| _finalOffsetStatus | FieldDeclaration | L72–72 | string Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetStatus |
| _lastSavedContext | FieldDeclaration | L73–73 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._lastSavedContext |
| _lastSaveVerificationCode | FieldDeclaration | L74–74 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastSaveVerificationCode |
| _lastSaveVerificationText | FieldDeclaration | L74–74 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastSaveVerificationText |
| _displayedImports | FieldDeclaration | L75–75 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> Drilling.UI.Menu.Menus.CManualInspectionController._displayedImports |
| _pointProjectionCache | FieldDeclaration | L76–76 | System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)> Drilling.UI.Menu.Menus.CManualInspectionController._pointProjectionCache |
| _projectionSource | FieldDeclaration | L77–77 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._projectionSource |
| _projectionContext | FieldDeclaration | L78–78 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._projectionContext |
| _projectionBases | FieldDeclaration | L79–79 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBases |
| _projectionRows | FieldDeclaration | L80–80 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionRows |
| _projectionImports | FieldDeclaration | L81–81 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionImports |
| _projectionOffsetEdit | FieldDeclaration | L82–82 | bool Drilling.UI.Menu.Menus.CManualInspectionController._projectionOffsetEdit |
| _projectionMetric | FieldDeclaration | L83–83 | string? Drilling.UI.Menu.Menus.CManualInspectionController._projectionMetric |
| _projectionBounds | FieldDeclaration | L84–84 | double[]? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBounds |
| _candidateUiSource | FieldDeclaration | L85–85 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiSource |
| _candidateUiRows | FieldDeclaration | L86–86 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiRows |
| Snapshot | PropertyDeclaration | L87–87 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot |
| get_Snapshot | GetAccessorDeclaration | L87–87 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.get |
| set_Snapshot | SetAccessorDeclaration | L87–87 | void Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.set |
| Changed | EventFieldDeclaration | L88–88 | System.EventHandler? Drilling.UI.Menu.Menus.CManualInspectionController.Changed |
| IsBusy | PropertyDeclaration | L89–89 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsBusy |
| BlocksNavigation | PropertyDeclaration | L91–91 | bool Drilling.UI.Menu.Menus.CManualInspectionController.BlocksNavigation |
| ChooseFile | PropertyDeclaration | L92–92 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile |
| get_ChooseFile | GetAccessorDeclaration | L92–92 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.get |
| set_ChooseFile | SetAccessorDeclaration | L92–92 | void Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.set |
| ShowDetails | PropertyDeclaration | L93–94 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails |
| get_ShowDetails | GetAccessorDeclaration | L93–93 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.get |
| set_ShowDetails | SetAccessorDeclaration | L93–93 | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.set |
| .ctor | ConstructorDeclaration | L96–105 | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) |
| EnsureLoaded | MethodDeclaration | L107–150 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) |
| EnableAutomaticUpdates | MethodDeclaration | L153–163 | void Drilling.UI.Menu.Menus.CManualInspectionController.EnableAutomaticUpdates() |
| DisableAutomaticUpdates | MethodDeclaration | L165–165 | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() |
| NotifyFilesChanged | MethodDeclaration | L172–175 | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() |
| NotifyExternalReviewChangedAsync | MethodDeclaration | L178–179 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) |
| SameSavedFrame | MethodDeclaration | L181–182 | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) |
| AcceptFinalOffsets | MethodDeclaration | L184–202 | void Drilling.UI.Menu.Menus.CManualInspectionController.AcceptFinalOffsets(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?) |
| RefreshFinalOffsets | MethodDeclaration | L204–250 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) |
| CurrentFrame | LocalFunctionStatement | L218–219 | bool CurrentFrame() |
| HasCurrentSaveConfirmation | PropertyDeclaration | L252–254 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasCurrentSaveConfirmation |
| BeginSaveConfirmation | MethodDeclaration | L255–259 | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() |
| VerifyLastSavedOffsets | MethodDeclaration | L260–280 | void Drilling.UI.Menu.Menus.CManualInspectionController.VerifyLastSavedOffsets() |
| SaveConfirmationSuffix | PropertyDeclaration | L281–281 | string Drilling.UI.Menu.Menus.CManualInspectionController.SaveConfirmationSuffix |
| ScheduleFinalOffsetFollowup | MethodDeclaration | L283–296 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() |
| SynchronizeExternalAsync | MethodDeclaration | L302–360 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) |
| ScheduleQueuedSynchronization | MethodDeclaration | L362–373 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleQueuedSynchronization() |
| ExecuteAsync | MethodDeclaration | L375–609 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| LoadSource | MethodDeclaration | L611–709 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) |
| CaptureBookmark | MethodDeclaration | L715–716 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark Drilling.UI.Menu.Menus.CManualInspectionController.CaptureBookmark() |
| OpenResultWorkspace | MethodDeclaration | L718–786 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.OpenResultWorkspace(string, System.Threading.CancellationToken, bool) |
| ReturnToPreviousWorkspace | MethodDeclaration | L788–883 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) |
| SameFrame | MethodDeclaration | L885–886 | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) |
| ReconcileDisplayedImports | MethodDeclaration | L888–901 | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) |
| ExpandSession | MethodDeclaration | L904–921 | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) |
| Extend | LocalFunctionStatement | L909–915 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| Current | MethodDeclaration | L923–934 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) |
| ReconnectEditableSource | MethodDeclaration | L936–1006 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) |
| Run | MethodDeclaration | L1008–1108 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Run(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| Received | LocalFunctionStatement | L1039–1054 | void Received(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| Progress | LocalFunctionStatement | L1055–1056 | void Progress(string) |
| ActiveTargets | LocalFunctionStatement | L1057–1066 | void ActiveTargets(System.Collections.Generic.IReadOnlyList<string>) |
| InitializeOffsets | MethodDeclaration | L1110–1123 | void Drilling.UI.Menu.Menus.CManualInspectionController.InitializeOffsets(Drilling.UI.Views.CManualInspectionUiRequest) |
| ApplyOffsetInitialization | MethodDeclaration | L1125–1131 | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) |
| RequireCurrentCell | MethodDeclaration | L1133–1137 | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) |
| IdleTransitionPreview | MethodDeclaration | L1139–1145 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() |
| CopyReference | MethodDeclaration | L1147–1172 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.CopyReference(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| StageOffsetValue | MethodDeclaration | L1174–1198 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StageOffsetValue(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| ForceMeasurement | MethodDeclaration | L1200–1213 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ForceMeasurement(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| BulkApply | MethodDeclaration | L1215–1248 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| RecalculateResultOffsets | MethodDeclaration | L1250–1295 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) |
| HasNewWorkingResult | MethodDeclaration | L1297–1299 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewWorkingResult(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| HasNewOutsideObservation | MethodDeclaration | L1301–1303 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewOutsideObservation(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| Apply | MethodDeclaration | L1305–1350 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) |
| Restore | MethodDeclaration | L1352–1373 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) |
| RequestStop | MethodDeclaration | L1375–1390 | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() |
| StopAsync | MethodDeclaration | L1391–1398 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() |
| UpdateLevels | MethodDeclaration | L1400–1410 | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) |
| ShowPoint | MethodDeclaration | L1412–1428 | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowPoint(string?) |
| ImportSession | MethodDeclaration | L1430–1453 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ImportSession(System.Threading.CancellationToken) |
| ExportSession | MethodDeclaration | L1455–1462 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportSession(System.Threading.CancellationToken) |
| ExportCsv | MethodDeclaration | L1464–1484 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCsv(System.Threading.CancellationToken) |
| Q | LocalFunctionStatement | L1468–1468 | string Q(object?) |
| ExportOffsetBundle | MethodDeclaration | L1486–1508 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportOffsetBundle(string?, System.Threading.CancellationToken) |
| ExportFinalOffsets | MethodDeclaration | L1510–1542 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportFinalOffsets(string?, System.Threading.CancellationToken) |
| ExportCurrentOffsetCsv | MethodDeclaration | L1544–1576 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCurrentOffsetCsv(string?, System.Threading.CancellationToken) |
| CreateCurrentOffsetCsvSaveDialog | MethodDeclaration | L1578–1581 | SaveFileDialog Drilling.UI.Menu.Menus.CManualInspectionController.CreateCurrentOffsetCsvSaveDialog(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) |
| ClearMeasurementReceipt | MethodDeclaration | L1583–1583 | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() |
| Bundle | MethodDeclaration | L1585–1586 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() |
| RestoreOptions | MethodDeclaration | L1587–1594 | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) |
| SessionPath | MethodDeclaration | L1595–1595 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() |
| SessionPathFor | MethodDeclaration | L1596–1598 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) |
| ArchiveCheckpoint | MethodDeclaration | L1599–1613 | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveCheckpoint(string) |
| ArchiveOffsetDraft | MethodDeclaration | L1614–1624 | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveOffsetDraft(byte[], string) |
| FlushDueCheckpointAsync | MethodDeclaration | L1625–1634 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) |
| SaveLocalSessionAsync | MethodDeclaration | L1635–1654 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() |
| SetProgress | MethodDeclaration | L1655–1660 | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) |
| YieldToPresentation | MethodDeclaration | L1661–1666 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() |
| IsOffsetDraftRecoveryBlocked | MethodDeclaration | L1667–1668 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) |
| JsonOptions | FieldDeclaration | L1669–1669 | System.Text.Json.JsonSerializerOptions Drilling.UI.Menu.Menus.CManualInspectionController.JsonOptions |
| CheckpointJsonOptions | FieldDeclaration | L1672–1672 | System.Text.Json.JsonSerializerOptions Drilling.UI.Menu.Menus.CManualInspectionController.CheckpointJsonOptions |
| PublishProgress | MethodDeclaration | L1676–1687 | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) |
| Publish | MethodDeclaration | L1689–1865 | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) |
| TraceObserverFailure | MethodDeclaration | L1866–1870 | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) |
| ReadCommonReviewLevels | MethodDeclaration | L1871–1876 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS Drilling.UI.Menu.Menus.CManualInspectionController.ReadCommonReviewLevels() |
| OnUi | MethodDeclaration | L1877–1881 | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) |
| DefaultChooseFile | MethodDeclaration | L1882–1888 | string? Drilling.UI.Menu.Menus.CManualInspectionController.DefaultChooseFile(bool, string?) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_production` · L23–23

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.IManualInspectionBackend Drilling.UI.Menu.Menus.CManualInspectionController._production |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.UI.Menu.Menus.IManualInspectionBackend |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_backend` · L24–24

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.IManualInspectionBackend Drilling.UI.Menu.Menus.CManualInspectionController._backend |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.IManualInspectionBackend |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_reviewLevelSettingsProvider` · L25–25

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS> Drilling.UI.Menu.Menus.CManualInspectionController._reviewLevelSettingsProvider |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_engine` · L26–26

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController._engine |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | new | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: _engine = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_previousWorkspace` · L27–27

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark? Drilling.UI.Menu.Menus.CManualInspectionController._previousWorkspace |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_loadFailureRecovered` · L28–28

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._loadFailureRecovered |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetDraftRecoveryBlockedPath` · L29–29

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._offsetDraftRecoveryBlockedPath |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_command` · L30–30

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._command |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: _command = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_report` · L31–31

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string> Drilling.UI.Menu.Menus.CManualInspectionController._report |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Action<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_presentationTime` · L32–32

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeProvider Drilling.UI.Menu.Menus.CManualInspectionController._presentationTime |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.TimeProvider |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastProgressTimestamp` · L33–33

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._lastProgressTimestamp |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasProgressTimestamp` · L34–34

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._hasProgressTimestamp |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pendingPointPublication` · L34–34

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._pendingPointPublication |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_source` · L35–35

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._source |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cancellation` · L36–36

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CManualInspectionController._cancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_idle` · L37–37

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource? Drilling.UI.Menu.Menus.CManualInspectionController._idle |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_busy` · L38–38

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._busy |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_allowManual` · L38–38

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._allowManual |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_waitForControlStop` · L38–38

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._waitForControlStop |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sessionWriteGate` · L39–39

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._sessionWriteGate |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 39 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,1) |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: _sessionWriteGate=new(1,1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sessionWriteInProgress` · L40–40

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._sessionWriteInProgress |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_checkpointDue` · L41–41

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._checkpointDue |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_progressStage` · L42–42

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._progressStage |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: _progressStage="IDLE" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_progressText` · L42–42

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._progressText |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: _progressText="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_isProgressIndeterminate` · L43–43

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._isProgressIndeterminate |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_version` · L44–44

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._version |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementSequence` · L46–46

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._measurementSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastMeasuredPointKey` · L47–47

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._lastMeasuredPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastMeasurementText` · L48–48

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastMeasurementText |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: _lastMeasurementText="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_isMeasurementInProgress` · L49–49

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._isMeasurementInProgress |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeMeasurementPointKey` · L50–50

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._activeMeasurementPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeMeasurementPointKeys` · L51–51

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.CManualInspectionController._activeMeasurementPointKeys |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: _activeMeasurementPointKeys = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_status` · L52–52

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._status |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: _status = "현재 Recipe 또는 측정 결과를 불러오세요." |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_message` · L52–52

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._message |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: _message = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_persistence` · L52–52

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._persistence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: _persistence = "아직 저장된 작업 없음" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stageX` · L53–53

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionController._stageX |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: _stageX = double.NaN |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stageY` · L53–53

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionController._stageY |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: _stageY = double.NaN |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_currentPositionPointKey` · L54–54

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._currentPositionPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelMetric` · L55–55

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._levelMetric |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: _levelMetric = "MAX_AXIS" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelBounds` · L56–56

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double[] Drilling.UI.Menu.Menus.CManualInspectionController._levelBounds |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double[] |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: _levelBounds = [5, 10, 20] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelNames` · L57–57

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Menu.Menus.CManualInspectionController._levelNames |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: _levelNames = ["정상", "관찰", "주의", "점검"] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastCheckpoint` · L58–58

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.UI.Menu.Menus.CManualInspectionController._lastCheckpoint |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_simulationScenario` · L59–59

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._simulationScenario |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: _simulationScenario = "normal" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stopRequestError` · L60–60

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._stopRequestError |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: _stopRequestError = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncPending` · L61–61

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._syncPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncQueued` · L61–61

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._syncQueued |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_explicitResultView` · L61–61

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._explicitResultView |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fileChangeVersion` · L64–64

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._fileChangeVersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_loadedFileChangeVersion` · L64–64

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CManualInspectionController._loadedFileChangeVersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_synchronizationText` · L65–65

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._synchronizationText |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: _synchronizationText = "같은 Recipe·기판의 최근 측정과 활성 보정을 자동 확인합니다." |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_updateMonitor` · L66–66

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor? Drilling.UI.Menu.Menus.CManualInspectionController._updateMonitor |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsets` · L67–67

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsets |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalUiPoints` · L68–68

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> Drilling.UI.Menu.Menus.CManualInspectionController._finalUiPoints |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 68 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: _finalUiPoints=new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalInitializedPointKeys` · L69–69

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionController._finalInitializedPointKeys |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: _finalInitializedPointKeys=FrozenSet<string>.Empty |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetReadGate` · L70–70

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadGate |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 70 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,1) |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: _finalOffsetReadGate=new(1,1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetReadQueued` · L71–71

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetReadQueued |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetFollowupScheduled` · L71–71

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetFollowupScheduled |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finalOffsetStatus` · L72–72

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._finalOffsetStatus |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: _finalOffsetStatus="최종 저장 보정 확인 전" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSavedContext` · L73–73

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._lastSavedContext |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSaveVerificationCode` · L74–74

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastSaveVerificationCode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: _lastSaveVerificationCode="NONE" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSaveVerificationText` · L74–74

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController._lastSaveVerificationText |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: _lastSaveVerificationText="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_displayedImports` · L75–75

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> Drilling.UI.Menu.Menus.CManualInspectionController._displayedImports |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 75 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: _displayedImports = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pointProjectionCache` · L76–76

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)> Drilling.UI.Menu.Menus.CManualInspectionController._pointProjectionCache |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 76 | new | resolved | System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: _pointProjectionCache=new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionSource` · L77–77

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionController._projectionSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionContext` · L78–78

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? Drilling.UI.Menu.Menus.CManualInspectionController._projectionContext |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionBases` · L79–79

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBases |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionRows` · L80–80

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionRows |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionImports` · L81–81

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>? Drilling.UI.Menu.Menus.CManualInspectionController._projectionImports |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionOffsetEdit` · L82–82

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController._projectionOffsetEdit |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionMetric` · L83–83

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController._projectionMetric |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectionBounds` · L84–84

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double[]? Drilling.UI.Menu.Menus.CManualInspectionController._projectionBounds |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double[]? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_candidateUiSource` · L85–85

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_candidateUiRows` · L86–86

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> Drilling.UI.Menu.Menus.CManualInspectionController._candidateUiRows |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCandidateRow> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: _candidateUiRows=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Snapshot` · L87–87

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 87 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Snapshot` · L87–87

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Snapshot` · L87–87

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.Snapshot.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `Changed` · L88–88

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Menu.Menus.CManualInspectionController.Changed |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsBusy` · L89–89

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsBusy |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BlocksNavigation` · L91–91

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.BlocksNavigation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>결과 로드·동기화가 아니라 장비 제어 또는 Offset 저장 정리가 진행 중일 때만 화면 이동을 막습니다.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ChooseFile` · L92–92

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<bool, string?, string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ChooseFile` · L92–92

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool, string?, string?> Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Func<bool, string?, string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ChooseFile` · L92–92

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ChooseFile.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<bool, string?, string?> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowDetails` · L93–94

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:93–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L93-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Action<string, string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 94 | Popup.CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Popup.CRecipeConfirmDialog.ShowWarning(title, text) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowDetails` · L93–93

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string> Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Action<string, string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowDetails` · L93–93

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowDetails.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Action<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L96–105

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:96–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L96-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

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
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:144–147](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L144-L147) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L30-L30) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L43-L43) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L57-L57) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L67-L67) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L77-L77) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L30-L30) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L64-L64) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L26-L26) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L82-L82) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L96-L96) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L108-L108) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L123-L123) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L143-L143) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L166-L166) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L179-L179) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L199-L199) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L212-L212) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L221-L221) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L29-L29) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L44-L44) | new CManualInspectionController | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L60-L60) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L12-L12) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L18-L18) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L25-L25) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L31-L31) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L37-L37) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L43-L43) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L56-L56) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L47-L47) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L55-L55) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L71-L71) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs#L113-L113) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L183-L183) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L42-L42) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L52-L52) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L66-L66) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L76-L76) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L88-L88) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L88-L88) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L93-L93) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L102-L102) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L127-L127) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/PresentationCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L23-L23) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L56-L56) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L57-L57) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L58-L58) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L197-L197) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L210-L210) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L224-L224) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L236-L236) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L249-L249) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:352–352](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L352-L352) | new | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L13-L13) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L23-L23) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L35-L35) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L47-L47) | new CManualInspectionController | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L59-L59) | new CManualInspectionController | False |
| [tests/ManualInspection/PerformanceHarness/Program.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/PerformanceHarness/Program.cs#L59-L59) | new CManualInspectionController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 104 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 100 | assignment | 값을 대상에 대입합니다: _production = _backend = backend |
| 100 | assignment | 값을 대상에 대입합니다: _backend = backend |
| 101 | assignment | 값을 대상에 대입합니다: _report = report ?? (_ => { }) |
| 102 | assignment | 값을 대상에 대입합니다: _presentationTime = presentationTime ?? TimeProvider.System |
| 103 | assignment | 값을 대상에 대입합니다: _reviewLevelSettingsProvider = reviewLevelSettingsProvider ?? (() => CReviewResultLevelSettings.Default) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureLoaded` · L107–150

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:107–150](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L107-L150)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CRootView.cs:1634–1634](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/CRootView.cs#L1634-L1634) | menu.ManualInspection.EnsureLoaded | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L111-L111) | EnsureLoaded | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L624-L624) | ManualInspection.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L30-L30) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L43-L43) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L57-L57) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L67-L67) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L71-L71) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L77-L77) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L30-L30) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L64-L64) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L26-L26) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L82-L82) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L96-L96) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L108-L108) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L123-L123) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L143-L143) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L166-L166) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L179-L179) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L199-L199) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L212-L212) | reopened.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L221-L221) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L29-L29) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L44-L44) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L52-L52) | c.EnsureLoaded | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L60-L60) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L12-L12) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L18-L18) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L21-L21) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L25-L25) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L31-L31) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L37-L37) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L43-L43) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L56-L56) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L15-L15) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L25-L25) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L31-L31) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L47-L47) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L55-L55) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L71-L71) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L195-L195) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L202-L202) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L66-L66) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L78-L78) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L81-L81) | d.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L86-L86) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L92-L92) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L100-L100) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L107-L107) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L13-L13) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L20-L20) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L28-L28) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L41-L41) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L42-L42) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L58-L58) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L109-L109) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L110-L110) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L111-L111) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L118-L118) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L119-L119) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs#L68-L68) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs#L21-L21) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L25-L25) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L36-L36) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L39-L39) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L50-L50) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L52-L52) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L60-L60) | c.EnsureLoaded | False |
| [tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L66-L66) | c.EnsureLoaded | False |
| [tests/ManualInspection/PerformanceHarness/Program.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/PerformanceHarness/Program.cs#L63-L63) | controller.EnsureLoaded | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 110 | dispatcher.CheckAccess | unresolved | None |
| 111 | dispatcher.InvokeAsync(()=>EnsureLoaded(token)).Task.Unwrap | unresolved | None |
| 111 | dispatcher.InvokeAsync | unresolved | None |
| 111 | EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:107 |
| 118 | _command.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 119 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 120 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 121 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 124 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |
| 127 | _finalOffsetStatus.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 130 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 131 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |
| 137 | _cancellation.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 138 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 139 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 140 | _idle.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 140 | _command.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 144 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 148 | ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:375 |
| 149 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 109 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 110 | if | 조건에 따라 분기합니다: if (dispatcher is not null&&!dispatcher.CheckAccess()) |
| 111 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(()=>EnsureLoaded(token)).Task.Unwrap() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>EnsureLoaded(token)).Task.Unwrap() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>EnsureLoaded(token)) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureLoaded(token) |
| 111 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 112 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 114 | if | 조건에 따라 분기합니다: if (_backend != _production &#124;&#124; IsBusy) |
| 114 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 115 | local-declaration | 지역 변수를 선언합니다: var refresh = _syncPending &#124;&#124; _source.ReadOnly &#124;&#124; _fileChangeVersion != _loadedFileChangeVersion; |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: refresh = _syncPending &#124;&#124; _source.ReadOnly &#124;&#124; _fileChangeVersion != _loadedFileChangeVersion |
| 116 | if | 조건에 따라 분기합니다: if (!refresh) |
| 118 | await | 비동기 완료를 기다립니다: await _command.WaitAsync(0,token) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.WaitAsync(0,token) |
| 118 | if | 조건에 따라 분기합니다: if (!await _command.WaitAsync(0,token)) |
| 118 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 119 | assignment | 값을 대상에 대입합니다: _busy=true |
| 119 | assignment | 값을 대상에 대입합니다: _idle=new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 120 | assignment | 값을 대상에 대입합니다: _cancellation=CancellationTokenSource.CreateLinkedTokenSource(token) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("PREPARING","현재 모델 기준을 확인하는 중") |
| 122 | try | 예외 처리 범위입니다: try |
| 124 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source,_cancellation.Token) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source,_cancellation.Token) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal) |
| 127 | if | 조건에 따라 분기합니다: if ((_finalOffsets is null&&!_finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal)) &#124;&#124; (HasCurrentSaveConfirmation&&_lastSaveVerificationCode is ("READ_FAILED" or "MISMATCH"))) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("VERIFYING_OFFSET","최종 보정값을 다시 확인하는 중") |
| 131 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(_cancellation.Token,true) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(_cancellation.Token,true) |
| 134 | assignment | 값을 대상에 대입합니다: refresh=true |
| 134 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 135 | finally | 종료 정리 구간입니다: finally |
| 137 | assignment | 값을 대상에 대입합니다: _busy=false |
| 137 | assignment | 값을 대상에 대입합니다: _cancellation=null |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cancellation.Dispose() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("IDLE","",publish:false) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 139 | try | 예외 처리 범위입니다: try |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _idle.TrySetResult() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.Release() |
| 140 | finally | 종료 정리 구간입니다: finally |
| 142 | assignment | 값을 대상에 대입합니다: refresh &#124;= _syncPending &#124;&#124; _fileChangeVersion != _loadedFileChangeVersion |
| 144 | await | 비동기 완료를 기다립니다: await SynchronizeExternalAsync(token) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync(token) |
| 144 | if | 조건에 따라 분기합니다: if (refresh) |
| 145 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 147 | if | 조건에 따라 분기합니다: if (IsBusy) |
| 147 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 148 | await | 비동기 완료를 기다립니다: await ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe, new() { ExpectedVersion = Snapshot.Version }, token) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe, new() { ExpectedVersion = Snapshot.Version }, token) |
| 149 | assignment | 값을 대상에 대입합니다: ExpectedVersion = Snapshot.Version |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ExpectedVersion = Snapshot.Version } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureLoaded"]
 N0["L110 if"]
 M -->|포함| N0
 N1["L112 if"]
 M -->|포함| N1
 N2["L114 if"]
 N1 -->|포함| N2
 N3["L116 if"]
 N1 -->|포함| N3
 N4["L118 if"]
 N3 -->|포함| N4
 N5["L122 try"]
 N3 -->|포함| N5
 N6["L127 if"]
 N5 -->|포함| N6
 N7["L134 catch"]
 N5 -->|포함| N7
 N8["L135 finally"]
 N5 -->|포함| N8
 N9["L139 try"]
 N8 -->|포함| N9
 N10["L140 finally"]
 N9 -->|포함| N10
 N11["L144 if"]
 N1 -->|포함| N11
 N12["L147 if"]
 M -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnableAutomaticUpdates` · L153–163

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:153–163](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L153-L163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.EnableAutomaticUpdates() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>File invalidation only; no catalogue/plan reload after a manual action.</summary>
````

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L148-L148) | ManualInspection.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L190-L190) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L190-L190) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L201-L201) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L34-L34) | c.EnableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L50-L50) | c.EnableAutomaticUpdates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 156 | new CManualInspectionUpdateMonitor | candidate | OverloadResolutionFailure |
| 160 | dispatcher.BeginInvoke | unresolved | None |
| 160 | new Action | unresolved | None |
| 162 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 155 | if | 조건에 따라 분기합니다: if (_updateMonitor is not null &#124;&#124; _production.WatchRoots.Count == 0) |
| 155 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 156 | assignment | 값을 대상에 대입합니다: _updateMonitor = new CManualInspectionUpdateMonitor(_production.WatchRoots, () => { var dispatcher = Application.Current?.Dispatcher; if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) return; dispatcher.BeginInvoke(Dispatch |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUpdateMonitor(_production.WatchRoots, () => { var dispatcher = Application.Current?.Dispatcher; if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) return; dispatcher.BeginInvoke(DispatcherPrior… |
| 156 | try | 예외 처리 범위입니다: try |
| 158 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 159 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) |
| 159 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvoke(DispatcherPriority.Background,new Action(NotifyFilesChanged)) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(NotifyFilesChanged) |
| 162 | assignment | 값을 대상에 대입합니다: _synchronizationText = "자동 갱신 연결 확인 필요 · 새로고침 사용 가능 · " + e.Message |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 162 | catch | 지정 예외를 처리합니다: catch (Exception e) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnableAutomaticUpdates"]
 N0["L155 if"]
 M -->|포함| N0
 N1["L156 try"]
 M -->|포함| N1
 N2["L159 if"]
 N1 -->|포함| N2
 N3["L162 catch"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisableAutomaticUpdates` · L165–165

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L165-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L150-L150) | ManualInspection.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L197-L197) | c.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L206-L206) | c.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L44-L44) | c.DisableAutomaticUpdates | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L60-L60) | c.DisableAutomaticUpdates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 165 | .Dispose | resolved | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Dispose() · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:63 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 165 | assignment | 값을 대상에 대입합니다: _updateMonitor = null |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifyFilesChanged` · L172–175

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:172–175](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L172-L175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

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
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L65-L65) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L67-L67) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L89-L89) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L98-L98) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L100-L100) | c2.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L107-L107) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L108-L108) | c.NotifyFilesChanged | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L115-L115) | c.NotifyFilesChanged | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 172 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1877 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { if(_backend==_production) _fileChangeVersion++; }) |
| 174 | if | 조건에 따라 분기합니다: if (_backend==_production) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NotifyFilesChanged"]
 N0["L174 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifyExternalReviewChangedAsync` · L178–179

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:178–179](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L178-L179)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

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
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:560–560](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L560-L560) | ManualInspection.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L14-L14) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L21-L21) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L28-L28) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L37-L37) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L45-L45) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L53-L53) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L56-L56) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L62-L62) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L69-L69) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L76-L76) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L82-L82) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L103-L103) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L109-L109) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L110-L110) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L117-L117) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L125-L125) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L134-L134) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L135-L135) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L143-L143) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L153-L153) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L154-L154) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L161-L161) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L162-L162) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L170-L170) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L170-L170) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L172-L172) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L80-L80) | c.NotifyExternalReviewChangedAsync | False |
| [tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L83-L83) | c.NotifyExternalReviewChangedAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 179 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync(cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SameSavedFrame` · L181–182

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:181–182](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L181-L182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| saved | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L187-L187) | SameSavedFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1805–1805](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1805-L1805) | SameSavedFrame | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AcceptFinalOffsets` · L184–202

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:184–202](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L184-L202)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.AcceptFinalOffsets(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| saved | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 187 | SameSavedFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:181 |
| 187 | saved.ValuesByPointKey.Any | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.Any<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 188 | _source.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 188 | saved.ValuesByPointKey.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.ContainsKey(string) |
| 189 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 192 | new ReadOnlyDictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 192 | saved.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 193 | saved.InitializedOffsetKeys.ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 193 | saved.AppliedPointKeys.ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 195 | new ReadOnlyDictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>) |
| 195 | saved.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.UI.Views.CManualInspectionUiOffset>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.UI.Views.CManualInspectionUiOffset>, System.Collections.Generic.IEqualityComparer<string>?) |
| 196 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 197 | _source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 198 | saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))))).ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 198 | saved.ValuesByPointKey.Keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 198 | saved.InitializedOffsetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 198 | pointOffsetKeys.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<string, string>.GetValueOrDefault<string, string>(string) |
| 199 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 199 | key.Split('/').Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 199 | key.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 199 | part.StartsWith | resolved | bool string.StartsWith(char) |
| 199 | part.StartsWith | resolved | bool string.StartsWith(char) |
| 200 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 201 | .ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 186 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 186 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="이 연결은 별도 최종 저장 보정 조회를 제공하지 않습니다." |
| 186 | if | 조건에 따라 분기합니다: if (saved is null) |
| 186 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameSavedFrame(_source.Context,saved) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.Any(pair=>!pair.Value.IsFinite) |
| 187 | if | 조건에 따라 분기합니다: if (_source is null &#124;&#124; !SameSavedFrame(_source.Context,saved) &#124;&#124; saved.ValuesByPointKey.Any(pair=>!pair.Value.IsFinite) &#124;&#124; _source.Points.Any(point=>!saved.ValuesByPointKey.ContainsKey(point.Key))) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Any(point=>!saved.ValuesByPointKey.ContainsKey(point.Key)) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.ContainsKey(point.Key) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("최종 저장 보정의 모델·회차·좌표·전체 위치가 현재 작업과 다릅니다.") |
| 189 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("최종 저장 보정의 모델·회차·좌표·전체 위치가 현재 작업과 다릅니다."); |
| 190 | assignment | 값을 대상에 대입합니다: _finalOffsets=saved with { ValuesByPointKey=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal)), InitializedOffsetKeys=saved.InitializedOffse |
| 192 | assignment | 값을 대상에 대입합니다: ValuesByPointKey=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal)) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal)) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal) |
| 193 | assignment | 값을 대상에 대입합니다: InitializedOffsetKeys=saved.InitializedOffsetKeys.ToFrozenSet(StringComparer.Ordinal) |
| 193 | assignment | 값을 대상에 대입합니다: AppliedPointKeys=saved.AppliedPointKeys.ToFrozenSet(StringComparer.Ordinal) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.InitializedOffsetKeys.ToFrozenSet(StringComparer.Ordinal) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.AppliedPointKeys.ToFrozenSet(StringComparer.Ordinal) |
| 195 | assignment | 값을 대상에 대입합니다: _finalUiPoints=new ReadOnlyDictionary<string,CManualInspectionUiOffset>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key, pair=>new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm),StringComparer.Ordinal)) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string,CManualInspectionUiOffset>(saved.ValuesByPointKey.ToDictionary(pair=>pair.Key, pair=>new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm),StringComparer.Ordinal)) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.ToDictionary(pair=>pair.Key, pair=>new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm),StringComparer.Ordinal) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(pair.Value.XUm,pair.Value.YUm) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.ToDictionary(point=>point.Key,point=>point.OffsetKey,StringComparer.Ordinal) |
| 197 | local-declaration | 지역 변수를 선언합니다: var pointOffsetKeys=_source.Points.ToDictionary(point=>point.Key,point=>point.OffsetKey,StringComparer.Ordinal); |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: pointOffsetKeys=_source.Points.ToDictionary(point=>point.Key,point=>point.OffsetKey,StringComparer.Ordinal) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pointOffsetKeys.GetValueOrDefault(key) |
| 198 | assignment | 값을 대상에 대입합니다: _finalInitializedPointKeys=saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))))).ToFrozenSe… |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ValuesByPointKey.Keys.Where(key=>saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))))) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.InitializedOffsetKeys.Contains(pointOffsetKeys.GetValueOrDefault(key) ?? string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S')))) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("/",key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S'))) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Split('/').Where(part=>part.StartsWith('C') &#124;&#124; part.StartsWith('S')) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Split('/') |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: part.StartsWith('C') |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: part.StartsWith('S') |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(saved.FilePath) |
| 200 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus=string.IsNullOrWhiteSpace(saved.FilePath)?"저장된 측정 보정 파일 없음 · 미적용 위치는 값 없음" : $"최종 저장 {saved.SavedAt?.ToLocalTime():MM-dd HH:mm:ss} · {saved.RowCount:N0}행 · Init {saved.InitializedRowCount:N0}행 · 미저장 작업 제외" |
| 200 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(saved.FilePath)?"저장된 측정 보정 파일 없음 · 미적용 위치는 값 없음" : $"최종 저장 {saved.SavedAt?.ToLocalTime():MM-dd HH:mm:ss} · {saved.RowCount:N0}행 · Init {saved.InitializedRowCount:N0}행 · 미저장 작업 제외" |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToLocalTime() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AcceptFinalOffsets"]
 N0["L186 if"]
 M -->|포함| N0
 N1["L187 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshFinalOffsets` · L204–250

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:204–250](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L204-L250)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |
| waitForFresh | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L131-L131) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:293–293](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L293-L293) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L317-L317) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:614–614](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L614-L614) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:707–707](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L707-L707) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:882–882](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L882-L882) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1004–1004](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1004-L1004) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1346–1346](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1346-L1346) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1369–1369](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1369-L1369) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1518–1518](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1518-L1518) | RefreshFinalOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1553–1553](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1553-L1553) | RefreshFinalOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 207 | _finalOffsetReadGate.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 222 | backend.ReadSavedOffsetSnapshotAsync | candidate | OverloadResolutionFailure |
| 223 | CurrentFrame | resolved | bool CurrentFrame() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:218 |
| 224 | AcceptFinalOffsets | candidate | OverloadResolutionFailure |
| 229 | CurrentFrame | resolved | bool CurrentFrame() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:218 |
| 234 | CurrentFrame | resolved | bool CurrentFrame() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:218 |
| 242 | VerifyLastSavedOffsets | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.VerifyLastSavedOffsets() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:260 |
| 245 | _finalOffsetReadGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 246 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 247 | ScheduleFinalOffsetFollowup | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:283 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 206 | if | 조건에 따라 분기합니다: if (_source is null) |
| 206 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 207 | await | 비동기 완료를 기다립니다: await _finalOffsetReadGate.WaitAsync(waitForFresh?Timeout.Infinite:0,token) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.WaitAsync(waitForFresh?Timeout.Infinite:0,token) |
| 207 | conditional-expression | 조건에 따라 결과식을 선택합니다: waitForFresh?Timeout.Infinite:0 |
| 207 | if | 조건에 따라 분기합니다: if (!await _finalOffsetReadGate.WaitAsync(waitForFresh?Timeout.Infinite:0,token)) |
| 208 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=true |
| 208 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 209 | local-declaration | 지역 변수를 선언합니다: var publishCancelledRead=false; |
| 209 | variable-initializer | 변수의 초기값을 지정합니다: publishCancelledRead=false |
| 210 | try | 예외 처리 범위입니다: try |
| 214 | variable-initializer | 변수의 초기값을 지정합니다: attempt=0 |
| 214 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt=0; attempt<2; attempt++) |
| 216 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 217 | local-declaration | 지역 변수를 선언합니다: var source=_source; |
| 217 | local-declaration | 지역 변수를 선언합니다: var backend=_backend; |
| 217 | variable-initializer | 변수의 초기값을 지정합니다: source=_source |
| 217 | variable-initializer | 변수의 초기값을 지정합니다: backend=_backend |
| 220 | try | 예외 처리 범위입니다: try |
| 222 | await | 비동기 완료를 기다립니다: await backend.ReadSavedOffsetSnapshotAsync(source,token) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.ReadSavedOffsetSnapshotAsync(source,token) |
| 222 | local-declaration | 지역 변수를 선언합니다: var saved=await backend.ReadSavedOffsetSnapshotAsync(source,token); |
| 222 | variable-initializer | 변수의 초기값을 지정합니다: saved=await backend.ReadSavedOffsetSnapshotAsync(source,token) |
| 223 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentFrame() |
| 223 | if | 조건에 따라 분기합니다: if (!CurrentFrame()) |
| 223 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcceptFinalOffsets(saved) |
| 226 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 228 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 229 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 229 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="최종 저장 보정 확인 중지 · 다시 확인하세요." |
| 229 | assignment | 값을 대상에 대입합니다: publishCancelledRead=true |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentFrame() |
| 229 | if | 조건에 따라 분기합니다: if (CurrentFrame()) |
| 230 | throw | 예외를 발생/전달합니다: throw; |
| 232 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 234 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentFrame() |
| 234 | if | 조건에 따라 분기합니다: if (!CurrentFrame()) |
| 234 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 235 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 235 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="최종 저장 보정 확인 실패 · "+error.Message |
| 237 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 237 | if | 조건에 따라 분기합니다: if (!_finalOffsetReadQueued) |
| 240 | finally | 종료 정리 구간입니다: finally |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VerifyLastSavedOffsets() |
| 242 | try | 예외 처리 범위입니다: try |
| 243 | finally | 종료 정리 구간입니다: finally |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.Release() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 246 | if | 조건에 따라 분기합니다: if (publishCancelledRead) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleFinalOffsetFollowup() |
| 247 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshFinalOffsets"]
 N0["L206 if"]
 M -->|포함| N0
 N1["L207 if"]
 M -->|포함| N1
 N2["L210 try"]
 M -->|포함| N2
 N3["L214 for"]
 N2 -->|포함| N3
 N4["L220 try"]
 N3 -->|포함| N4
 N5["L223 if"]
 N4 -->|포함| N5
 N6["L226 catch"]
 N4 -->|포함| N6
 N7["L229 if"]
 N6 -->|포함| N7
 N8["L232 catch"]
 N4 -->|포함| N8
 N9["L234 if"]
 N8 -->|포함| N9
 N10["L237 if"]
 N3 -->|포함| N10
 N11["L240 finally"]
 N2 -->|포함| N11
 N12["L242 try"]
 N11 -->|포함| N12
 N13["L243 finally"]
 N12 -->|포함| N13
 N14["L246 if"]
 N13 -->|포함| N14
 N15["L247 else"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CurrentFrame` · L218–219

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:218–219](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L218-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool CurrentFrame() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:223–223](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L223-L223) | CurrentFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L229-L229) | CurrentFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L234-L234) | CurrentFrame | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasCurrentSaveConfirmation` · L252–254

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:252–254](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L252-L254)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasCurrentSaveConfirmation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginSaveConfirmation` · L255–259

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:255–259](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L255-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1345–1345](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1345-L1345) | BeginSaveConfirmation | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1368–1368](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1368-L1368) | BeginSaveConfirmation | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 257 | assignment | 값을 대상에 대입합니다: _lastSavedContext=_engine.Context |
| 258 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode="PENDING" |
| 258 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText="CSV 저장됨 · 재확인 중" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `VerifyLastSavedOffsets` · L260–280

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:260–280](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L260-L280)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.VerifyLastSavedOffsets() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:242–242](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L242-L242) | VerifyLastSavedOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 265 | _finalOffsetStatus.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 272 | _engine.Points.Select(p=>p.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 272 | _engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 273 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 275 | values.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.All<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 275 | final.ValuesByPointKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 276 | Math.Abs | resolved | double System.Math.Abs(double) |
| 276 | Math.Abs | resolved | double System.Math.Abs(double) |
| 277 | initialized.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 277 | final.InitializedOffsetKeys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 262 | if | 조건에 따라 분기합니다: if (!HasCurrentSaveConfirmation) |
| 262 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 263 | if | 조건에 따라 분기합니다: if (_finalOffsets is not { } final) |
| 265 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode=_finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal)?"UNSUPPORTED":"READ_FAILED" |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal) |
| 265 | conditional-expression | 조건에 따라 결과식을 선택합니다: _finalOffsetStatus.StartsWith("이 연결은",StringComparison.Ordinal)?"UNSUPPORTED":"READ_FAILED" |
| 266 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText=_lastSaveVerificationCode=="UNSUPPORTED"?"CSV 저장됨 · 조회 미지원":"CSV 저장됨 · 재확인 실패" |
| 266 | conditional-expression | 조건에 따라 결과식을 선택합니다: _lastSaveVerificationCode=="UNSUPPORTED"?"CSV 저장됨 · 조회 미지원":"CSV 저장됨 · 재확인 실패" |
| 267 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 269 | if | 조건에 따라 분기합니다: if (final.RevisionId!=_lastSavedContext!.RevisionId) |
| 270 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode="SUPERSEDED" |
| 270 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText="CSV 저장됨 · 최신값 변경" |
| 270 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 271 | local-declaration | 지역 변수를 선언합니다: var values=_engine.ActiveOffsets; |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: values=_engine.ActiveOffsets |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.OffsetKey) |
| 272 | local-declaration | 지역 변수를 선언합니다: var offsets=_engine.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: offsets=_engine.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 273 | local-declaration | 지역 변수를 선언합니다: var initialized=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal); |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: initialized=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 274 | local-declaration | 지역 변수를 선언합니다: var same=_engine.Context?.RevisionId==_lastSavedContext.RevisionId && values.All(p=>final.ValuesByPointKey.TryGetValue(p.Key,out var actual) && Math.Abs(p.Value.XUm-actual.XUm)<=1e-7 && Math.Abs(p.Value.YUm-actual.YUm)<=1e-7) && i |
| 274 | variable-initializer | 변수의 초기값을 지정합니다: same=_engine.Context?.RevisionId==_lastSavedContext.RevisionId && values.All(p=>final.ValuesByPointKey.TryGetValue(p.Key,out var actual) && Math.Abs(p.Value.XUm-actual.XUm)<=1e-7 && Math.Abs(p.Value.YUm-actual.YUm)<=1e-7) && initi |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.ValuesByPointKey.TryGetValue(p.Key,out var actual) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.All(p=>final.ValuesByPointKey.TryGetValue(p.Key,out var actual) && Math.Abs(p.Value.XUm-actual.XUm)<=1e-7 && Math.Abs(p.Value.YUm-actual.YUm)<=1e-7) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.Value.XUm-actual.XUm) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.Value.YUm-actual.YUm) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.SetEquals(final.InitializedOffsetKeys.Where(offsets.Contains)) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.InitializedOffsetKeys.Where(offsets.Contains) |
| 278 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationCode=same?"VERIFIED":"MISMATCH" |
| 278 | conditional-expression | 조건에 따라 결과식을 선택합니다: same?"VERIFIED":"MISMATCH" |
| 279 | assignment | 값을 대상에 대입합니다: _lastSaveVerificationText=same?"저장·CSV 확인 완료":"CSV 저장됨 · 내용 불일치" |
| 279 | conditional-expression | 조건에 따라 결과식을 선택합니다: same?"저장·CSV 확인 완료":"CSV 저장됨 · 내용 불일치" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["VerifyLastSavedOffsets"]
 N0["L262 if"]
 M -->|포함| N0
 N1["L263 if"]
 M -->|포함| N1
 N2["L269 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SaveConfirmationSuffix` · L281–281

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:281–281](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L281-L281)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController.SaveConfirmationSuffix |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 281 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation ? " · "+_lastSaveVerificationText : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScheduleFinalOffsetFollowup` · L283–296

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:283–296](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L283-L296)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L247-L247) | ScheduleFinalOffsetFollowup | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1541–1541](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1541-L1541) | ScheduleFinalOffsetFollowup | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1575–1575](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1575-L1575) | ScheduleFinalOffsetFollowup | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 289 | dispatcher.BeginInvoke | unresolved | None |
| 289 | new Action | unresolved | None |
| 293 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |
| 293 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 285 | if | 조건에 따라 분기합니다: if (!_finalOffsetReadQueued &#124;&#124; _finalOffsetFollowupScheduled) |
| 285 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 286 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 286 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 287 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 287 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) |
| 287 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 288 | assignment | 값을 대상에 대입합니다: _finalOffsetFollowupScheduled=true |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvoke(DispatcherPriority.Background,new Action(async()=> { _finalOffsetFollowupScheduled=false; if(!_finalOffsetReadQueued) return; try { await RefreshFinalOffsets(CancellationToken.None);Publish(reusePo… |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(async()=> { _finalOffsetFollowupScheduled=false; if(!_finalOffsetReadQueued) return; try { await RefreshFinalOffsets(CancellationToken.None);Publish(reusePoints:true); } catch(OperationCanceledException) { _fi… |
| 291 | assignment | 값을 대상에 대입합니다: _finalOffsetFollowupScheduled=false |
| 292 | if | 조건에 따라 분기합니다: if (!_finalOffsetReadQueued) |
| 292 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 293 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(CancellationToken.None) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(CancellationToken.None) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 293 | try | 예외 처리 범위입니다: try |
| 294 | assignment | 값을 대상에 대입합니다: _finalOffsetReadQueued=false |
| 294 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScheduleFinalOffsetFollowup"]
 N0["L285 if"]
 M -->|포함| N0
 N1["L287 if"]
 M -->|포함| N1
 N2["L292 if"]
 M -->|포함| N2
 N3["L293 try"]
 M -->|포함| N3
 N4["L294 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SynchronizeExternalAsync` · L302–360

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:302–360](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L302-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L144-L144) | SynchronizeExternalAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L179-L179) | SynchronizeExternalAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:306–306](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L306-L306) | SynchronizeExternalAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L370-L370) | SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L15-L15) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L68-L68) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L97-L97) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L122-L122) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L126-L126) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L168-L168) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L180-L180) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L47-L47) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L63-L63) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L65-L65) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L77-L77) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L86-L86) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L90-L90) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L98-L98) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L108-L108) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L123-L123) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L134-L134) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L145-L145) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L156-L156) | c.SynchronizeExternalAsync | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L165-L165) | c.SynchronizeExternalAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 305 | dispatcher.CheckAccess | unresolved | None |
| 306 | dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)).Task.Unwrap | unresolved | None |
| 306 | dispatcher.InvokeAsync | unresolved | None |
| 306 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 313 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 317 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |
| 319 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 327 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 329 | _command.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 329 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 330 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 331 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 333 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 336 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:611 |
| 338 | DateTimeOffset.Now.ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 354 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635 |
| 355 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 355 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 356 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 357 | .TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 357 | _command.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 358 | ScheduleQueuedSynchronization | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleQueuedSynchronization() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 304 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 304 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 305 | if | 조건에 따라 분기합니다: if (dispatcher is not null && !dispatcher.CheckAccess()) |
| 306 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)).Task.Unwrap() |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)).Task.Unwrap() |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => SynchronizeExternalAsync(cancellationToken)) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync(cancellationToken) |
| 306 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 307 | if | 조건에 따라 분기합니다: if (_source is null &#124;&#124; _backend != _production) |
| 307 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 309 | if | 조건에 따라 분기합니다: if (IsBusy &#124;&#124; _command.CurrentCount==0) |
| 311 | assignment | 값을 대상에 대입합니다: _syncPending=_syncQueued=true |
| 311 | assignment | 값을 대상에 대입합니다: _syncQueued=true |
| 312 | assignment | 값을 대상에 대입합니다: _synchronizationText="새 결과 확인 대기 · 화면 재진입 또는 새로고침에서 확인합니다." |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 313 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 317 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(cancellationToken) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(cancellationToken) |
| 318 | if | 조건에 따라 분기합니다: if (_explicitResultView) |
| 319 | assignment | 값을 대상에 대입합니다: _synchronizationText = "선택한 파일 작업 유지 · 자동으로 다른 자료로 전환하지 않습니다. 원래 작업은 파일 메뉴에서 돌아가세요." |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 319 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 320 | assignment | 값을 대상에 대입합니다: _syncQueued = true |
| 321 | if | 조건에 따라 분기합니다: if (IsBusy &#124;&#124; _engine.HasIncompleteMeasurements &#124;&#124; _engine.Candidate is { State: not EN_MANUAL_CANDIDATE_STATE.Applied }) |
| 323 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 324 | assignment | 값을 대상에 대입합니다: _synchronizationText = IsBusy ? "새 결과 확인 대기 · 현재 동작 정리 후 갱신합니다." : _engine.HasIncompleteMeasurements ? "새 결과 확인 대기 · 미완료 측정은 보존했습니다. 잔여 측정을 먼저 완료하세요." : "새 결과 확인 대기 · 미적용 후보를 보존했습니다. 결과 새로고침에서 확인 후 갱신하세요." |
| 324 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsBusy ? "새 결과 확인 대기 · 현재 동작 정리 후 갱신합니다." : _engine.HasIncompleteMeasurements ? "새 결과 확인 대기 · 미완료 측정은 보존했습니다. 잔여 측정을 먼저 완료하세요." : "새 결과 확인 대기 · 미적용 후보를 보존했습니다. 결과 새로고침에서 확인 후 갱신하세요." |
| 325 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.HasIncompleteMeasurements ? "새 결과 확인 대기 · 미완료 측정은 보존했습니다. 잔여 측정을 먼저 완료하세요." : "새 결과 확인 대기 · 미적용 후보를 보존했습니다. 결과 새로고침에서 확인 후 갱신하세요." |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 327 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 329 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 329 | await | 비동기 완료를 기다립니다: await _command.WaitAsync(0, cancellationToken) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.WaitAsync(0, cancellationToken) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 329 | if | 조건에 따라 분기합니다: if (!await _command.WaitAsync(0, cancellationToken)) |
| 329 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 330 | assignment | 값을 대상에 대입합니다: _busy = true |
| 330 | assignment | 값을 대상에 대입합니다: _syncQueued = false |
| 330 | assignment | 값을 대상에 대입합니다: _idle = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("REFRESHING","최근 결과를 확인하는 중") |
| 332 | assignment | 값을 대상에 대입합니다: _stopRequestError = "" |
| 333 | assignment | 값을 대상에 대입합니다: _cancellation = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 334 | try | 예외 처리 범위입니다: try |
| 336 | await | 비동기 완료를 기다립니다: await LoadSource(null, _cancellation.Token, automatic: true) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(null, _cancellation.Token, automatic: true) |
| 337 | assignment | 값을 대상에 대입합니다: _syncPending = false |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Now.ToString("HH:mm:ss") |
| 338 | assignment | 값을 대상에 대입합니다: _synchronizationText = "최근 측정·활성 보정 동기화 " + DateTimeOffset.Now.ToString("HH:mm:ss") + " · 측정 없는 위치도 실제 적용값으로 Level 표시" |
| 341 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 343 | assignment | 값을 대상에 대입합니다: _source = _source with { ReadOnly = true } |
| 343 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 343 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 344 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 344 | assignment | 값을 대상에 대입합니다: _synchronizationText = "동기화 중지 · 다음 동작 때 현재 모델 기준을 다시 연결합니다." |
| 345 | throw | 예외를 발생/전달합니다: throw; |
| 347 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 349 | assignment | 값을 대상에 대입합니다: _source = _source with { ReadOnly = true } |
| 349 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 349 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 350 | assignment | 값을 대상에 대입합니다: _syncPending = true |
| 350 | assignment | 값을 대상에 대입합니다: _synchronizationText = "동기화 확인 필요 · " + e.Message |
| 352 | finally | 종료 정리 구간입니다: finally |
| 354 | assignment | 값을 대상에 대입합니다: _persistence = "자동 보관 실패 · " + e.Message |
| 354 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 354 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 354 | try | 예외 처리 범위입니다: try |
| 355 | assignment | 값을 대상에 대입합니다: _busy = false |
| 355 | assignment | 값을 대상에 대입합니다: _cancellation = null |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("IDLE","",publish:false) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 356 | try | 예외 처리 범위입니다: try |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .TrySetResult() |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.Release() |
| 357 | finally | 종료 정리 구간입니다: finally |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleQueuedSynchronization() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SynchronizeExternalAsync"]
 N0["L305 if"]
 M -->|포함| N0
 N1["L307 if"]
 M -->|포함| N1
 N2["L309 if"]
 M -->|포함| N2
 N3["L318 if"]
 M -->|포함| N3
 N4["L321 if"]
 M -->|포함| N4
 N5["L329 if"]
 M -->|포함| N5
 N6["L334 try"]
 M -->|포함| N6
 N7["L341 catch"]
 N6 -->|포함| N7
 N8["L343 if"]
 N7 -->|포함| N8
 N9["L347 catch"]
 N6 -->|포함| N9
 N10["L349 if"]
 N9 -->|포함| N10
 N11["L352 finally"]
 N6 -->|포함| N11
 N12["L354 catch"]
 N11 -->|포함| N12
 N13["L354 try"]
 N11 -->|포함| N13
 N14["L356 try"]
 N11 -->|포함| N14
 N15["L357 finally"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScheduleQueuedSynchronization` · L362–373

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:362–373](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L362-L373)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleQueuedSynchronization() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:358–358](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L358-L358) | ScheduleQueuedSynchronization | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 368 | dispatcher.BeginInvoke | unresolved | None |
| 368 | new Action | unresolved | None |
| 370 | SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | if | 조건에 따라 분기합니다: if (!_syncQueued &#124;&#124; _engine.HasIncompleteMeasurements &#124;&#124; _engine.Candidate is { State: not EN_MANUAL_CANDIDATE_STATE.Applied }) |
| 365 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 366 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 366 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 367 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.HasShutdownStarted) |
| 367 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvoke(DispatcherPriority.Background, new Action(async () => { try { await SynchronizeExternalAsync(); } catch (OperationCanceledException) { } })) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(async () => { try { await SynchronizeExternalAsync(); } catch (OperationCanceledException) { } }) |
| 370 | await | 비동기 완료를 기다립니다: await SynchronizeExternalAsync() |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeExternalAsync() |
| 370 | try | 예외 처리 범위입니다: try |
| 371 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScheduleQueuedSynchronization"]
 N0["L364 if"]
 M -->|포함| N0
 N1["L367 if"]
 M -->|포함| N1
 N2["L370 try"]
 M -->|포함| N2
 N3["L371 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAsync` · L375–609

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:375–609](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L375-L609)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:148–149](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L148-L149) | ExecuteAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L380-L380) | ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L16-L16) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L17-L17) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L34-L34) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L23-L23) | c.ExecuteAsync | False |
| [tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L20-L20) | controller.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs#L82-L82) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L16-L16) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L158-L158) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L28-L28) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L289-L289) | c.ExecuteAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:350–350](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L350-L350) | c.ExecuteAsync | False |
| [tests/ManualInspection/PerformanceHarness/Program.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/PerformanceHarness/Program.cs#L69-L69) | controller.ExecuteAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 379 | dispatcher.CheckAccess | unresolved | None |
| 380 | dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)).Task.Unwrap | unresolved | None |
| 380 | dispatcher.InvokeAsync | unresolved | None |
| 380 | ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:375 |
| 381 | RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1375 |
| 383 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 384 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 385 | _command.WaitAsync | resolved | System.Threading.Tasks.Task<bool> System.Threading.SemaphoreSlim.WaitAsync(int, System.Threading.CancellationToken) |
| 385 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 386 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 399 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 402 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 405 | YieldToPresentation | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1661 |
| 416 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 419 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 423 | ReturnToPreviousWorkspace | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:788 |
| 424 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:611 |
| 427 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:611 |
| 429 | ReturnToPreviousWorkspace | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:788 |
| 431 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 432 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:611 |
| 434 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 436 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 438 | new CManualInspectionReplayBackend | candidate | OverloadResolutionFailure |
| 439 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:611 |
| 440 | ImportSession | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ImportSession(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1430 |
| 441 | ExportSession | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportSession(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1455 |
| 442 | ExportCsv | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCsv(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1464 |
| 444 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 445 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 448 | InitializeOffsets | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.InitializeOffsets(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1110 |
| 450 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 451 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 451 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 452 | Apply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1305 |
| 463 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 463 | beforeInit.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 463 | beforeInit.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 465 | actual.Values.All | unresolved | None |
| 465 | beforeInit.ActiveValuesByPointKey.TryGetValue | candidate | OverloadResolutionFailure |
| 466 | (actual.StoredInitializedOffsetKeys??new HashSet<string>()).SetEquals | unresolved | None |
| 466 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 469 | _engine.RestoreSession | candidate | OverloadResolutionFailure |
| 474 | _engine.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:673 |
| 475 | LoadSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:611 |
| 480 | _engine.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:673 |
| 483 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |
| 490 | _engine.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:673 |
| 493 | ExportOffsetBundle | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportOffsetBundle(string?, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1486 |
| 495 | ExportFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportFinalOffsets(string?, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1510 |
| 497 | ExportCurrentOffsetCsv | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCurrentOffsetCsv(string?, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1544 |
| 499 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 500 | RequireCurrentCell | resolved | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1133 |
| 501 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 504 | _backend.ImportOffsetBundleAsync | candidate | OverloadResolutionFailure |
| 505 | _engine.BuildScopedOffsetReplacementCandidate | candidate | OverloadResolutionFailure |
| 506 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 507 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 509 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 510 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 514 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 514 | _engine.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 516 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 517 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 518 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 521 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 525 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 526 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1215 |
| 530 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 531 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1215 |
| 535 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1215 |
| 536 | BulkApply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1215 |
| 538 | RecalculateResultOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1250 |
| 540 | RecalculateResultOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1250 |
| 542 | Restore | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1352 |
| 543 | Restore | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1352 |
| 545 | CopyReference | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.CopyReference(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1147 |
| 547 | ForceMeasurement | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ForceMeasurement(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1200 |
| 549 | StageOffsetValue | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StageOffsetValue(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1174 |
| 551 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 551 | _engine.UndoReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UndoReferenceCopy() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:855 |
| 553 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 554 | _engine.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 554 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 554 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 555 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 556 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 560 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 562 | UpdateLevels | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1400 |
| 563 | ShowPoint | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowPoint(string?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1412 |
| 563 | request.Keys.FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 566 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 567 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 568 | _backend.ReadCurrentPositionAsync | candidate | OverloadResolutionFailure |
| 569 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 570 | _source!.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 571 | double.IsFinite | candidate | OverloadResolutionFailure |
| 571 | double.IsFinite | candidate | OverloadResolutionFailure |
| 572 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 580 | Run | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Run(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1008 |
| 581 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 597 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635 |
| 598 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 598 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 601 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 602 | _report | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 603 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 605 | .TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 605 | _command.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 378 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 378 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 379 | if | 조건에 따라 분기합니다: if (dispatcher is not null && !dispatcher.CheckAccess()) |
| 380 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)).Task.Unwrap() |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)).Task.Unwrap() |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(() => ExecuteAsync(action, request, cancellationToken)) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAsync(action, request, cancellationToken) |
| 380 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequestStop() |
| 381 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 381 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 382 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이동 후 측정 및 보정은 제공하지 않습니다. 이동 후 측정한 뒤 일괄 보정을 사용하세요.") |
| 383 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이동 후 측정 및 보정은 제공하지 않습니다. 이동 후 측정한 뒤 일괄 보정을 사용하세요."); |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("선택/확인 뒤 작업 기준이 바뀌었습니다. 현재 화면에서 다시 요청하세요.") |
| 384 | if | 조건에 따라 분기합니다: if (request.ExpectedVersion != Snapshot.Version) |
| 384 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("선택/확인 뒤 작업 기준이 바뀌었습니다. 현재 화면에서 다시 요청하세요."); |
| 385 | await | 비동기 완료를 기다립니다: await _command.WaitAsync(0, cancellationToken) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.WaitAsync(0, cancellationToken) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("다른 작업이 진행 중입니다.") |
| 385 | if | 조건에 따라 분기합니다: if (!await _command.WaitAsync(0, cancellationToken)) |
| 385 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("다른 작업이 진행 중입니다."); |
| 386 | assignment | 값을 대상에 대입합니다: _busy = true |
| 386 | assignment | 값을 대상에 대입합니다: _idle = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 387 | assignment | 값을 대상에 대입합니다: _stopRequestError = "" |
| 390 | assignment | 값을 대상에 대입합니다: _waitForControlStop = action is EN_MANUAL_INSPECTION_UI_ACTION.Move or EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure or EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect or EN_MANUAL_INSPECTION_UI_ACTION.Measure or EN_MANUAL_INSPECTI |
| 398 | assignment | 값을 대상에 대입합니다: _waitForControlStop &#124;= action==EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition |
| 399 | assignment | 값을 대상에 대입합니다: _cancellation = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 400 | local-declaration | 지역 변수를 선언합니다: var token = _cancellation.Token; |
| 400 | variable-initializer | 변수의 초기값을 지정합니다: token = _cancellation.Token |
| 401 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=false |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("PREPARING","작업 기준을 확인하는 중") |
| 403 | try | 예외 처리 범위입니다: try |
| 405 | await | 비동기 완료를 기다립니다: await YieldToPresentation() |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: YieldToPresentation() |
| 406 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit && action is not (EN_MANUAL_INSPECTION_UI_ACTION.Validate or EN_MANUAL_INSPECTION_UI_ACTION.Apply or EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit or EN_MANUAL_INSPECTION_UI_ACTION.UpdateLi…) |
| 415 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell의 Offset은 아직 저장 전입니다. 현재 Cell 일괄 보정으로 저장하거나 편집 취소 후 이동·측정·파일 전환하세요.") |
| 416 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell의 Offset은 아직 저장 전입니다. 현재 Cell 일괄 보정으로 저장하거나 편집 취소 후 이동·측정·파일 전환하세요."); |
| 418 | if | 조건에 따라 분기합니다: if (action is not (EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint or EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv or EN_MANUAL_INSPECTION_UI_ACTION.ExportSession)) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 420 | switch | 값에 따라 분기합니다: switch (action) |
| 422 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe: |
| 423 | await | 비동기 완료를 기다립니다: await ReturnToPreviousWorkspace(token) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReturnToPreviousWorkspace(token) |
| 423 | if | 조건에 따라 분기합니다: if (_previousWorkspace is not null) |
| 424 | await | 비동기 완료를 기다립니다: await LoadSource(null, token) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(null, token) |
| 424 | else | 앞 조건이 거짓인 경로입니다: else |
| 425 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 426 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Refresh: |
| 427 | await | 비동기 완료를 기다립니다: await LoadSource(_explicitResultView ? _source?.SourcePath : null, token, preserveFileWork:_explicitResultView) |
| 427 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(_explicitResultView ? _source?.SourcePath : null, token, preserveFileWork:_explicitResultView) |
| 427 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView ? _source?.SourcePath : null |
| 428 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace: |
| 429 | await | 비동기 완료를 기다립니다: await ReturnToPreviousWorkspace(token) |
| 429 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReturnToPreviousWorkspace(token) |
| 430 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile: |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(false, "csv") |
| 431 | local-declaration | 지역 변수를 선언합니다: var result = request.ResultPath ?? ChooseFile(false, "csv"); |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: result = request.ResultPath ?? ChooseFile(false, "csv") |
| 432 | await | 비동기 완료를 기다립니다: await LoadSource(result, token) |
| 432 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(result, token) |
| 432 | if | 조건에 따라 분기합니다: if (result is not null) |
| 433 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation: |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("실제 설비 모드에서는 SIM 예제를 열 수 없습니다.") |
| 434 | if | 조건에 따라 분기합니다: if (!_production.IsSimulation) |
| 434 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("실제 설비 모드에서는 SIM 예제를 열 수 없습니다."); |
| 435 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements && _backend == _production) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("실제 작업의 잔여 측정을 예제로 덮을 수 없습니다.") |
| 436 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("실제 작업의 잔여 측정을 예제로 덮을 수 없습니다."); |
| 437 | assignment | 값을 대상에 대입합니다: _simulationScenario = request.Scenario |
| 438 | assignment | 값을 대상에 대입합니다: _backend = new CManualInspectionReplayBackend(_simulationScenario, _production.StateDirectory) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReplayBackend(_simulationScenario, _production.StateDirectory) |
| 439 | await | 비동기 완료를 기다립니다: await LoadSource(null, token, keepBackend: true) |
| 439 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(null, token, keepBackend: true) |
| 440 | await | 비동기 완료를 기다립니다: await ImportSession(token) |
| 440 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ImportSession(token) |
| 440 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ImportSession: |
| 441 | await | 비동기 완료를 기다립니다: await ExportSession(token) |
| 441 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportSession(token) |
| 441 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportSession: |
| 442 | await | 비동기 완료를 기다립니다: await ExportCsv(token) |
| 442 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCsv(token) |
| 442 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv: |
| 443 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets: |
| 444 | await | 비동기 완료를 기다립니다: await Current(token) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 445 | local-declaration | 지역 변수를 선언합니다: var beforeInit=_engine.CaptureSession(); |
| 445 | local-declaration | 지역 변수를 선언합니다: var beforeInitAllowManual=_allowManual; |
| 445 | local-declaration | 지역 변수를 선언합니다: var initPrepared=false; |
| 445 | variable-initializer | 변수의 초기값을 지정합니다: beforeInit=_engine.CaptureSession() |
| 445 | variable-initializer | 변수의 초기값을 지정합니다: beforeInitAllowManual=_allowManual |
| 445 | variable-initializer | 변수의 초기값을 지정합니다: initPrepared=false |
| 446 | try | 예외 처리 범위입니다: try |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeOffsets(request) |
| 449 | assignment | 값을 대상에 대입합니다: initPrepared=true |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 450 | local-declaration | 지역 변수를 선언합니다: var initialCheck=_engine.ValidateCandidate(false); |
| 450 | variable-initializer | 변수의 초기값을 지정합니다: initialCheck=_engine.ValidateCandidate(false) |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset Init을 적용하지 않았습니다.\n"+string.Join("\n",initialCheck.Errors)) |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",initialCheck.Errors) |
| 451 | if | 조건에 따라 분기합니다: if (!initialCheck.Ok) |
| 451 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset Init을 적용하지 않았습니다.\n"+string.Join("\n",initialCheck.Errors)); |
| 452 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 452 | await | 비동기 완료를 기다립니다: await Apply(token,sourceVerified:true) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(token,sourceVerified:true) |
| 453 | assignment | 값을 대상에 대입합니다: _status=$"Cell #{request.CurrentCellNo} Offset Init 저장 완료 · 최신 Review Offset 값 없음 · 다른 Cell·보호 Offset 유지"+SaveConfirmationSuffix |
| 455 | catch | 지정 예외를 처리합니다: catch  |
| 459 | if | 조건에 따라 분기합니다: if (initPrepared&&_engine.Context?.RevisionId==beforeInit.Context.RevisionId) |
| 461 | try | 예외 처리 범위입니다: try |
| 463 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,beforeInit.Points.Select(p=>p.Key).ToArray()) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,beforeInit.Points.Select(p=>p.Key).ToArray()) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beforeInit.Points.Select(p=>p.Key).ToArray() |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beforeInit.Points.Select(p=>p.Key) |
| 463 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source!.SourcePath:null |
| 463 | local-declaration | 지역 변수를 선언합니다: var actual=await _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,beforeInit.Points.Select(p=>p.Key).ToArray()); |
| 463 | variable-initializer | 변수의 초기값을 지정합니다: actual=await _backend.LoadAsync(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,beforeInit.Points.Select(p=>p.Key).ToArray()) |
| 464 | local-declaration | 지역 변수를 선언합니다: var same=actual.Context==beforeInit.Context&&actual.Values.Count==beforeInit.ActiveValuesByPointKey.Count &&actual.Values.All(pair=>beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value)&&value==pair.Value) &&(actua |
| 464 | variable-initializer | 변수의 초기값을 지정합니다: same=actual.Context==beforeInit.Context&&actual.Values.Count==beforeInit.ActiveValuesByPointKey.Count &&actual.Values.All(pair=>beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value)&&value==pair.Value) &&(actual.St |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Values.All(pair=>beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value)&&value==pair.Value) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beforeInit.ActiveValuesByPointKey.TryGetValue(pair.Key,out var value) |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (actual.StoredInitializedOffsetKeys??new HashSet<string>()).SetEquals(_engine.ActiveInitializedOffsetKeys) |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 467 | if | 조건에 따라 분기합니다: if (same) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RestoreSession(beforeInit,actual.Context,actual.Points,actual.Values,actual.FieldEvaluator,actual.StoredInitializedOffsetKeys) |
| 470 | assignment | 값을 대상에 대입합니다: _allowManual=beforeInitAllowManual |
| 472 | else | 앞 조건이 거짓인 경로입니다: else |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CancelOffsetReplacement() |
| 475 | await | 비동기 완료를 기다립니다: await LoadSource(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,keepBackend:true) |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSource(_explicitResultView?_source!.SourcePath:null,CancellationToken.None,keepBackend:true) |
| 475 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source!.SourcePath:null |
| 478 | catch | 지정 예외를 처리합니다: catch (Exception recoveryError) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CancelOffsetReplacement() |
| 480 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 481 | assignment | 값을 대상에 대입합니다: _source=_source with{ReadOnly=true} |
| 481 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 481 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 482 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset Init 저장 상태를 확인할 수 없습니다. 기존값으로 복원하지 않았습니다. 최신 활성 CSV를 다시 확인하세요.",recoveryError) |
| 483 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset Init 저장 상태를 확인할 수 없습니다. 기존값으로 복원하지 않았습니다. 최신 활성 CSV를 다시 확인하세요.",recoveryError); |
| 486 | throw | 예외를 발생/전달합니다: throw; |
| 488 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 489 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit: |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CancelOffsetReplacement() |
| 491 | assignment | 값을 대상에 대입합니다: _status="통합 Offset 편집을 취소했습니다. 실제 활성 보정과 원측정은 그대로입니다." |
| 491 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 492 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle: |
| 493 | await | 비동기 완료를 기다립니다: await ExportOffsetBundle(request.ResultPath,token) |
| 493 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportOffsetBundle(request.ResultPath,token) |
| 494 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportFinalOffsets: |
| 495 | await | 비동기 완료를 기다립니다: await ExportFinalOffsets(request.ResultPath,token) |
| 495 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportFinalOffsets(request.ResultPath,token) |
| 496 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv: |
| 497 | await | 비동기 완료를 기다립니다: await ExportCurrentOffsetCsv(request.ResultPath,token) |
| 497 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCurrentOffsetCsv(request.ResultPath,token) |
| 498 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle: |
| 499 | await | 비동기 완료를 기다립니다: await Current(token) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireCurrentCell(request.CurrentCellNo) |
| 500 | local-declaration | 지역 변수를 선언합니다: var importCell=RequireCurrentCell(request.CurrentCellNo); |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: importCell=RequireCurrentCell(request.CurrentCellNo) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(false,"offset") |
| 501 | local-declaration | 지역 변수를 선언합니다: var importPath=request.ResultPath??ChooseFile(false,"offset"); |
| 501 | variable-initializer | 변수의 초기값을 지정합니다: importPath=request.ResultPath??ChooseFile(false,"offset") |
| 502 | if | 조건에 따라 분기합니다: if (importPath is not null) |
| 504 | await | 비동기 완료를 기다립니다: await _backend.ImportOffsetBundleAsync(_source!,importPath,token) |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ImportOffsetBundleAsync(_source!,importPath,token) |
| 504 | local-declaration | 지역 변수를 선언합니다: var absolute=await _backend.ImportOffsetBundleAsync(_source!,importPath,token); |
| 504 | variable-initializer | 변수의 초기값을 지정합니다: absolute=await _backend.ImportOffsetBundleAsync(_source!,importPath,token) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildScopedOffsetReplacementCandidate(importCell,absolute,_backend.ImportedInitializedOffsetKeys, "현재 Cell 통합 Offset 파일 · 절대값 교체 · "+Path.GetFileName(importPath)) |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(importPath) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 507 | local-declaration | 지역 변수를 선언합니다: var importedCheck=_engine.ValidateCandidate(false); |
| 507 | variable-initializer | 변수의 초기값을 지정합니다: importedCheck=_engine.ValidateCandidate(false) |
| 508 | assignment | 값을 대상에 대입합니다: _status=importedCheck.Ok ? $"Cell #{importCell}의 Offset을 작업값으로 열었습니다. 현재 Cell 일괄 보정으로 저장하세요. 다른 Cell은 유지합니다." : "통합 Offset 파일 작업값 · 저장 검증 확인 필요: "+string.Join("\n",importedCheck.Errors) |
| 508 | conditional-expression | 조건에 따라 결과식을 선택합니다: importedCheck.Ok ? $"Cell #{importCell}의 Offset을 작업값으로 열었습니다. 현재 Cell 일괄 보정으로 저장하세요. 다른 Cell은 유지합니다." : "통합 Offset 파일 작업값 · 저장 검증 확인 필요: "+string.Join("\n",importedCheck.Errors) |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",importedCheck.Errors) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_backend.ImportedOffsetDescription) |
| 510 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _status+=" · "+_backend.ImportedOffsetDescription |
| 510 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(_backend.ImportedOffsetDescription)) |
| 512 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 513 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Calculate: |
| 514 | assignment | 값을 대상에 대입합니다: _status = "현재 측정편차의 교체 후보입니다. 현재 Cell 일괄 보정으로 저장하세요." |
| 514 | await | 비동기 완료를 기다립니다: await Current(token) |
| 514 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildMeasurementReplacementCandidate(request.Keys) |
| 515 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Validate: |
| 516 | assignment | 값을 대상에 대입합니다: _allowManual = request.AllowManual |
| 516 | await | 비동기 완료를 기다립니다: await Current(token) |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(_allowManual) |
| 517 | local-declaration | 지역 변수를 선언합니다: var check = _engine.ValidateCandidate(_allowManual); |
| 517 | variable-initializer | 변수의 초기값을 지정합니다: check = _engine.ValidateCandidate(_allowManual) |
| 518 | assignment | 값을 대상에 대입합니다: _status = check.Ok ? "현재 후보 검증 통과 · 아직 활성 보정에 저장하지 않았습니다." : string.Join("\n", check.Errors) |
| 518 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", check.Errors) |
| 518 | conditional-expression | 조건에 따라 결과식을 선택합니다: check.Ok ? "현재 후보 검증 통과 · 아직 활성 보정에 저장하지 않았습니다." : string.Join("\n", check.Errors) |
| 519 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Apply: |
| 520 | if | 조건에 따라 분기합니다: if (_engine.Candidate is {IsOffsetReplacement:false,IsMeasurementReplacement:false}) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이전 누적 방식 후보는 이 화면에서 적용하지 않습니다. 현재 Cell 일괄 보정을 다시 요청하세요.") |
| 521 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이전 누적 방식 후보는 이 화면에서 적용하지 않습니다. 현재 Cell 일괄 보정을 다시 요청하세요."); |
| 522 | assignment | 값을 대상에 대입합니다: _allowManual = request.AllowManual |
| 523 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이전 모델 전체 초안입니다. 편집 취소 후 현재 Cell에서 다시 가져오거나 초기화하세요.") |
| 525 | if | 조건에 따라 분기합니다: if (_engine.Candidate!.ReplacementCellNo is null) |
| 525 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이전 모델 전체 초안입니다. 편집 취소 후 현재 Cell에서 다시 가져오거나 초기화하세요."); |
| 526 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 528 | else | 앞 조건이 거짓인 경로입니다: else |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell 일괄 보정을 사용하세요.") |
| 530 | if | 조건에 따라 분기합니다: if (_engine.Candidate is null) |
| 530 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell 일괄 보정을 사용하세요."); |
| 531 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 533 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 534 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets: |
| 535 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 535 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 536 | await | 비동기 완료를 기다립니다: await BulkApply(request,token) |
| 536 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkApply(request,token) |
| 536 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.BulkApply: |
| 537 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RecalculateOffsetsReplace: |
| 538 | await | 비동기 완료를 기다립니다: await RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Replace) |
| 538 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Replace) |
| 539 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RecalculateOffsetsAccumulate: |
| 540 | await | 비동기 완료를 기다립니다: await RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Accumulate) |
| 540 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecalculateResultOffsets(request,token,EN_MANUAL_RESULT_OFFSET_MODE.Accumulate) |
| 541 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Rollback: |
| 542 | await | 비동기 완료를 기다립니다: await Restore(token,false) |
| 542 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Restore(token,false) |
| 542 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets: |
| 543 | await | 비동기 완료를 기다립니다: await Restore(token,true) |
| 543 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Restore(token,true) |
| 543 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets: |
| 544 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.CopyReference: |
| 545 | await | 비동기 완료를 기다립니다: await CopyReference(request,token) |
| 545 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CopyReference(request,token) |
| 546 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement: |
| 547 | await | 비동기 완료를 기다립니다: await ForceMeasurement(request,token) |
| 547 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ForceMeasurement(request,token) |
| 548 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.StageOffsetValue: |
| 549 | await | 비동기 완료를 기다립니다: await StageOffsetValue(request,token) |
| 549 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageOffsetValue(request,token) |
| 550 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UndoCopy: |
| 551 | assignment | 값을 대상에 대입합니다: _status = "직전 대표 복사만 취소했습니다." |
| 551 | await | 비동기 완료를 기다립니다: await Current(token) |
| 551 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.UndoReferenceCopy() |
| 552 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits: |
| 553 | await | 비동기 완료를 기다립니다: await Current(token) |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Δ 한계를 입력하세요.") |
| 554 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Δ 한계를 입력하세요.") |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.SetLimits(new(request.DeltaLimitUm ?? throw new InvalidOperationException("Δ 한계를 입력하세요."), request.TotalLimitUm ?? throw new InvalidOperationException("총량 한계를 입력하세요."), request.ScannerFieldMm ?? throw new Invalid… |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(request.DeltaLimitUm ?? throw new InvalidOperationException("Δ 한계를 입력하세요."), request.TotalLimitUm ?? throw new InvalidOperationException("총량 한계를 입력하세요."), request.ScannerFieldMm ?? throw new InvalidOperationException… |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("총량 한계를 입력하세요.") |
| 555 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("총량 한계를 입력하세요.") |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Field를 입력하세요.") |
| 556 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Field를 입력하세요.") |
| 557 | assignment | 값을 대상에 대입합니다: _status = "입력 편차·최종값 한계를 저장했습니다. 현재 Cell 일괄 보정에서 다시 검사합니다." |
| 557 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 558 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.SetAllowManual: |
| 559 | assignment | 값을 대상에 대입합니다: _allowManual = request.AllowManual |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(_allowManual) |
| 560 | if | 조건에 따라 분기합니다: if (_engine.Candidate is not null) |
| 561 | assignment | 값을 대상에 대입합니다: _status = _allowManual ? "사유가 기록된 MANUAL 후보도 검증합니다." : "MANUAL 후보의 활성 적용을 허용하지 않습니다." |
| 561 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 561 | conditional-expression | 조건에 따라 결과식을 선택합니다: _allowManual ? "사유가 기록된 MANUAL 후보도 검증합니다." : "MANUAL 후보의 활성 적용을 허용하지 않습니다." |
| 562 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateLevels(request) |
| 562 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels: |
| 563 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowPoint(request.FocusKey ?? request.Keys.FirstOrDefault()) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.FirstOrDefault() |
| 563 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint: |
| 564 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition: |
| 565 | assignment | 값을 대상에 대입합니다: _stageX=_stageY=double.NaN |
| 565 | assignment | 값을 대상에 대입합니다: _stageY=double.NaN |
| 565 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 566 | await | 비동기 완료를 기다립니다: await Current(token) |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("LOCATING","현재 위치를 확인하는 중") |
| 568 | await | 비동기 완료를 기다립니다: await _backend.ReadCurrentPositionAsync(_source!,token) |
| 568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ReadCurrentPositionAsync(_source!,token) |
| 568 | local-declaration | 지역 변수를 선언합니다: var position=await _backend.ReadCurrentPositionAsync(_source!,token); |
| 568 | variable-initializer | 변수의 초기값을 지정합니다: position=await _backend.ReadCurrentPositionAsync(_source!,token) |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source!.Points.Any(p=>p.Key==currentKey&&!p.Masked) |
| 570 | if | 조건에 따라 분기합니다: if (position.PointKey is {} currentKey && (!_source!.Points.Any(p=>p.Key==currentKey&&!p.Masked) &#124;&#124; !double.IsFinite(position.ReviewXmm)&#124;&#124;!double.IsFinite(position.StageYmm))) |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position.ReviewXmm) |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position.StageYmm) |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 작업과 일치하지 않는 위치 응답입니다. 포인트를 표시하지 않았습니다.") |
| 572 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 작업과 일치하지 않는 위치 응답입니다. 포인트를 표시하지 않았습니다."); |
| 573 | assignment | 값을 대상에 대입합니다: _stageX=position.ReviewXmm |
| 573 | assignment | 값을 대상에 대입합니다: _stageY=position.StageYmm |
| 573 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=position.PointKey |
| 574 | assignment | 값을 대상에 대입합니다: _status=position.PointKey is null?"현재 위치와 일치하는 측정 포인트가 없습니다.":"현재 위치를 지도에 표시했습니다. 이동·측정·보정은 하지 않았습니다." |
| 574 | conditional-expression | 조건에 따라 결과식을 선택합니다: position.PointKey is null?"현재 위치와 일치하는 측정 포인트가 없습니다.":"현재 위치를 지도에 표시했습니다. 이동·측정·보정은 하지 않았습니다." |
| 575 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 576 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Move: |
| 577 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure: |
| 578 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.Measure: |
| 579 | case | 분기값/패턴의 구간입니다: case EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining: |
| 580 | await | 비동기 완료를 기다립니다: await Run(action, request, token) |
| 580 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(action, request, token) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("지원하지 않는 Manual Inspection 동작입니다.") |
| 581 | case | 분기값/패턴의 구간입니다: default: |
| 581 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("지원하지 않는 Manual Inspection 동작입니다."); |
| 583 | assignment | 값을 대상에 대입합니다: _message = _status |
| 585 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 586 | assignment | 값을 대상에 대입합니다: _status = "중지했습니다. 미완료 위치는 잔여 재실행으로 측정하세요. 자동 보정은 재개하지 않습니다." + (_stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "") |
| 587 | assignment | 값을 대상에 대입합니다: _message = _status |
| 587 | conditional-expression | 조건에 따라 결과식을 선택합니다: _stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "" |
| 588 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 590 | if | 조건에 따라 분기합니다: if (action is EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe or EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile or EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 592 | assignment | 값을 대상에 대입합니다: _source = _source with { ReadOnly = true } |
| 592 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 592 | if | 조건에 따라 분기합니다: if (_source is not null && !_loadFailureRecovered) |
| 593 | assignment | 값을 대상에 대입합니다: _status = e.Message |
| 593 | assignment | 값을 대상에 대입합니다: _message = e.Message |
| 593 | throw | 예외를 발생/전달합니다: throw; |
| 595 | finally | 종료 정리 구간입니다: finally |
| 597 | assignment | 값을 대상에 대입합니다: _persistence = "자동 보관 실패 · " + e.Message |
| 597 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 597 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 597 | if | 조건에 따라 분기합니다: if (action!=EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 597 | try | 예외 처리 범위입니다: try |
| 598 | assignment | 값을 대상에 대입합니다: _busy = false |
| 598 | assignment | 값을 대상에 대입합니다: _waitForControlStop = false |
| 598 | assignment | 값을 대상에 대입합니다: _cancellation = null |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("IDLE","",publish:false) |
| 599 | try | 예외 처리 범위입니다: try |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _report(_status) |
| 602 | try | 예외 처리 범위입니다: try |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("status reporter", error) |
| 603 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .TrySetResult() |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _command.Release() |
| 605 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAsync"]
 N0["L379 if"]
 M -->|포함| N0
 N1["L381 if"]
 M -->|포함| N1
 N2["L382 if"]
 M -->|포함| N2
 N3["L384 if"]
 M -->|포함| N3
 N4["L385 if"]
 M -->|포함| N4
 N5["L403 try"]
 M -->|포함| N5
 N6["L406 if"]
 N5 -->|포함| N6
 N7["L418 if"]
 N5 -->|포함| N7
 N8["L420 switch"]
 N5 -->|포함| N8
 N9["L423 if"]
 N8 -->|포함| N9
 N10["L424 else"]
 N9 -->|포함| N10
 N11["L432 if"]
 N8 -->|포함| N11
 N12["L434 if"]
 N8 -->|포함| N12
 N13["L435 if"]
 N8 -->|포함| N13
 N14["L446 try"]
 N8 -->|포함| N14
 N15["L451 if"]
 N14 -->|포함| N15
 N16["L455 catch"]
 N14 -->|포함| N16
 N17["L459 if"]
 N16 -->|포함| N17
 N18["L461 try"]
 N17 -->|포함| N18
 N19["L467 if"]
 N18 -->|포함| N19
 N20["L472 else"]
 N19 -->|포함| N20
 N21["L478 catch"]
 N18 -->|포함| N21
 N22["L480 if"]
 N21 -->|포함| N22
 N23["L481 if"]
 N21 -->|포함| N23
 N24["L502 if"]
 N8 -->|포함| N24
 N25["L510 if"]
 N24 -->|포함| N25
 N26["L520 if"]
 N8 -->|포함| N26
 N27["L523 if"]
 N8 -->|포함| N27
 N28["L525 if"]
 N27 -->|포함| N28
 N29["L528 else"]
 N27 -->|포함| N29
 N30["L530 if"]
 N29 -->|포함| N30
 N31["L560 if"]
 N8 -->|포함| N31
 N32["L570 if"]
 N8 -->|포함| N32
 N33["L585 catch"]
 N5 -->|포함| N33
 N34["L588 catch"]
 N5 -->|포함| N34
 N35["L590 if"]
 N34 -->|포함| N35
 N36["L592 if"]
 N35 -->|포함| N36
 N37["L595 finally"]
 N5 -->|포함| N37
 N38["L597 catch"]
 N37 -->|포함| N38
 N39["L597 if"]
 N37 -->|포함| N39
 N40["L597 try"]
 N37 -->|포함| N40
 N41["L599 try"]
 N37 -->|포함| N41
 N42["L602 try"]
 N41 -->|포함| N42
 N43["L603 catch"]
 N42 -->|포함| N43
 N44["L605 finally"]
 N41 -->|포함| N44
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadSource` · L611–709

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:611–709](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L611-L709)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.LoadSource(string?, System.Threading.CancellationToken, bool, bool, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:336–336](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L336-L336) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:424–424](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L424-L424) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:427–427](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L427-L427) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:432–432](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L432-L432) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:439–439](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L439-L439) | LoadSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:475–475](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L475-L475) | LoadSource | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 614 | OpenResultWorkspace | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.OpenResultWorkspace(string, System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:718 |
| 614 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |
| 616 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1667 |
| 616 | SessionPath | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1595 |
| 616 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 617 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635 |
| 619 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 620 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 623 | SameFrame | candidate | OverloadResolutionFailure |
| 624 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 625 | SameFrame | candidate | OverloadResolutionFailure |
| 626 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1583 |
| 627 | _engine.Load | candidate | OverloadResolutionFailure |
| 629 | SameSavedFrame | candidate | OverloadResolutionFailure |
| 631 | SessionPath | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1595 |
| 632 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 640 | _engine.RestoreSession | candidate | OverloadResolutionFailure |
| 640 | ExpandSession | candidate | OverloadResolutionFailure |
| 643 | System.IO.File.ReadAllBytesAsync | resolved | System.Threading.Tasks.Task<byte[]> System.IO.File.ReadAllBytesAsync(string, System.Threading.CancellationToken) |
| 644 | new StreamReader | resolved | System.IO.StreamReader.StreamReader(System.IO.Stream, System.Text.Encoding?, bool) |
| 644 | new MemoryStream | resolved | System.IO.MemoryStream.MemoryStream(byte[]) |
| 645 | JsonSerializer.Deserialize<SessionBundle> | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(string, System.Text.Json.JsonSerializerOptions?) |
| 645 | reader.ReadToEndAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> System.IO.StreamReader.ReadToEndAsync(System.Threading.CancellationToken) |
| 646 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 647 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 650 | verified.RestoreSession | candidate | OverloadResolutionFailure |
| 650 | ExpandSession | candidate | OverloadResolutionFailure |
| 656 | ArchiveOffsetDraft | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveOffsetDraft(byte[], string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1614 |
| 658 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1667 |
| 661 | verified.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 662 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 663 | verified.RestoreSession | candidate | OverloadResolutionFailure |
| 665 | verified.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:928 |
| 668 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1587 |
| 669 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1667 |
| 671 | _engine.MergeImportedObservations | candidate | OverloadResolutionFailure |
| 671 | next.ImportedResults.ToDictionary | unresolved | None |
| 681 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 688 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 692 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 693 | new IOException | resolved | System.IO.IOException.IOException(string?, System.Exception?) |
| 698 | _engine.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 699 | _displayedImports.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Clear() |
| 700 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 707 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 613 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered = false |
| 614 | await | 비동기 완료를 기다립니다: await OpenResultWorkspace(path, token,preserveFileWork) |
| 614 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenResultWorkspace(path, token,preserveFileWork) |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 614 | if | 조건에 따라 분기합니다: if (path is not null) |
| 614 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 615 | local-declaration | 지역 변수를 선언합니다: var fileChangeAtStart=_fileChangeVersion; |
| 615 | variable-initializer | 변수의 초기값을 지정합니다: fileChangeAtStart=_fileChangeVersion |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(SessionPath()) |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPath() |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 616 | conditional-expression | 조건에 따라 결과식을 선택합니다: _source is not null && !IsOffsetDraftRecoveryBlocked(SessionPath()) ? _engine.CaptureSession() : null |
| 616 | local-declaration | 지역 변수를 선언합니다: var previous = _source is not null && !IsOffsetDraftRecoveryBlocked(SessionPath()) ? _engine.CaptureSession() : null; |
| 616 | variable-initializer | 변수의 초기값을 지정합니다: previous = _source is not null && !IsOffsetDraftRecoveryBlocked(SessionPath()) ? _engine.CaptureSession() : null |
| 617 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 617 | if | 조건에 따라 분기합니다: if (previous is not null) |
| 618 | assignment | 값을 대상에 대입합니다: _backend = _production |
| 618 | if | 조건에 따라 분기합니다: if (!keepBackend) |
| 619 | assignment | 값을 대상에 대입합니다: _status = "실제 Recipe·Setting·보정·측정 위치를 확인하는 중…" |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 620 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(path, token) |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(path, token) |
| 620 | local-declaration | 지역 변수를 선언합니다: var next = await _backend.LoadAsync(path, token); |
| 620 | variable-initializer | 변수의 초기값을 지정합니다: next = await _backend.LoadAsync(path, token) |
| 621 | if | 조건에 따라 분기합니다: if (automatic && _source is not null && !_source.ReadOnly && next.ObservationFingerprint.Length > 0 && next.ObservationFingerprint == _source.ObservationFingerprint && SameFrame(_source.Context, next.Context)) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(_source.Context, next.Context) |
| 624 | assignment | 값을 대상에 대입합니다: _source = next |
| 624 | assignment | 값을 대상에 대입합니다: _loadedFileChangeVersion=fileChangeAtStart |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 624 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(previous.Context, next.Context) |
| 625 | local-declaration | 지역 변수를 선언합니다: var sameFrame = previous is not null && SameFrame(previous.Context, next.Context); |
| 625 | variable-initializer | 변수의 초기값을 지정합니다: sameFrame = previous is not null && SameFrame(previous.Context, next.Context) |
| 626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 626 | if | 조건에 따라 분기합니다: if (!automatic &#124;&#124; !sameFrame) |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Load(next.Context, next.Points, next.Values, next.Limits, next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 628 | assignment | 값을 대상에 대입합니다: _source = next |
| 628 | assignment | 값을 대상에 대입합니다: _allowManual = false |
| 628 | assignment | 값을 대상에 대입합니다: _explicitResultView = path is not null |
| 629 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameSavedFrame(next.Context,_finalOffsets) |
| 629 | if | 조건에 따라 분기합니다: if (_finalOffsets is not null && !SameSavedFrame(next.Context,_finalOffsets)) |
| 630 | assignment | 값을 대상에 대입합니다: _stageX = _stageY = double.NaN |
| 630 | assignment | 값을 대상에 대입합니다: _stageY = double.NaN |
| 630 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPath() |
| 631 | local-declaration | 지역 변수를 선언합니다: var saved = SessionPath(); |
| 631 | variable-initializer | 변수의 초기값을 지정합니다: saved = SessionPath() |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(saved) |
| 632 | if | 조건에 따라 분기합니다: if (path is null && (sameFrame &#124;&#124; System.IO.File.Exists(saved))) |
| 634 | local-declaration | 지역 변수를 선언합니다: var backingUpOffsetDraft = false; |
| 634 | variable-initializer | 변수의 초기값을 지정합니다: backingUpOffsetDraft = false |
| 635 | local-declaration | 지역 변수를 선언합니다: var deferredOffsetDraft = false; |
| 635 | variable-initializer | 변수의 초기값을 지정합니다: deferredOffsetDraft = false |
| 636 | local-declaration | 지역 변수를 선언합니다: var deferredIncomplete = false; |
| 636 | variable-initializer | 변수의 초기값을 지정합니다: deferredIncomplete = false |
| 637 | try | 예외 처리 범위입니다: try |
| 639 | if | 조건에 따라 분기합니다: if (sameFrame) |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RestoreSession(ExpandSession(previous!, next), next.Context, next.Points, next.Values, next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(previous!, next) |
| 641 | else | 앞 조건이 거짓인 경로입니다: else |
| 643 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllBytesAsync(saved, token) |
| 643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytesAsync(saved, token) |
| 643 | local-declaration | 지역 변수를 선언합니다: var bytes = await System.IO.File.ReadAllBytesAsync(saved, token); |
| 643 | variable-initializer | 변수의 초기값을 지정합니다: bytes = await System.IO.File.ReadAllBytesAsync(saved, token) |
| 644 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamReader(new MemoryStream(bytes), Encoding.UTF8, detectEncodingFromByteOrderMarks: true) |
| 644 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MemoryStream(bytes) |
| 644 | using-declaration | 정리할 자원을 선언합니다: using var reader = new StreamReader(new MemoryStream(bytes), Encoding.UTF8, detectEncodingFromByteOrderMarks: true); |
| 644 | variable-initializer | 변수의 초기값을 지정합니다: reader = new StreamReader(new MemoryStream(bytes), Encoding.UTF8, detectEncodingFromByteOrderMarks: true) |
| 645 | await | 비동기 완료를 기다립니다: await reader.ReadToEndAsync(token) |
| 645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<SessionBundle>(await reader.ReadToEndAsync(token)) |
| 645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.ReadToEndAsync(token) |
| 645 | local-declaration | 지역 변수를 선언합니다: var bundle = JsonSerializer.Deserialize<SessionBundle>(await reader.ReadToEndAsync(token)) ?? throw new InvalidDataException("빈 보관 자료"); |
| 645 | variable-initializer | 변수의 초기값을 지정합니다: bundle = JsonSerializer.Deserialize<SessionBundle>(await reader.ReadToEndAsync(token)) ?? throw new InvalidDataException("빈 보관 자료") |
| 646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("빈 보관 자료") |
| 646 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("빈 보관 자료") |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 647 | local-declaration | 지역 변수를 선언합니다: var verified=new CManualInspectionWorkspace(); |
| 647 | variable-initializer | 변수의 초기값을 지정합니다: verified=new CManualInspectionWorkspace() |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.RestoreSession(ExpandSession(bundle.Session,next),next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(bundle.Session,next) |
| 651 | assignment | 값을 대상에 대입합니다: deferredOffsetDraft=_backend is not CManualInspectionReplayBackend && verified.HasPendingOffsetEdit |
| 652 | assignment | 값을 대상에 대입합니다: deferredIncomplete=_backend is not CManualInspectionReplayBackend && verified.HasIncompleteMeasurements |
| 653 | if | 조건에 따라 분기합니다: if (deferredOffsetDraft &#124;&#124; deferredIncomplete) |
| 655 | assignment | 값을 대상에 대입합니다: backingUpOffsetDraft = true |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArchiveOffsetDraft(bytes,deferredIncomplete?deferredOffsetDraft?"startup-workspace":"incomplete-operation":"offset-draft") |
| 656 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredIncomplete?deferredOffsetDraft?"startup-workspace":"incomplete-operation":"offset-draft" |
| 656 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredOffsetDraft?"startup-workspace":"incomplete-operation" |
| 657 | assignment | 값을 대상에 대입합니다: backingUpOffsetDraft = false |
| 658 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = null |
| 658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(saved) |
| 658 | if | 조건에 따라 분기합니다: if (IsOffsetDraftRecoveryBlocked(saved)) |
| 659 | if | 조건에 따라 분기합니다: if (deferredOffsetDraft) |
| 661 | assignment | 값을 대상에 대입합니다: restored=restored with { Candidate=restored.OffsetEditPreviousCandidate,OffsetEditPreviousCandidate=null } |
| 661 | assignment | 값을 대상에 대입합니다: Candidate=restored.OffsetEditPreviousCandidate |
| 661 | assignment | 값을 대상에 대입합니다: OffsetEditPreviousCandidate=null |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.CaptureSession() |
| 661 | local-declaration | 지역 변수를 선언합니다: var restored=verified.CaptureSession(); |
| 661 | variable-initializer | 변수의 초기값을 지정합니다: restored=verified.CaptureSession() |
| 662 | assignment | 값을 대상에 대입합니다: verified=new CManualInspectionWorkspace() |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.RestoreSession(restored,next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: verified.ReleaseIncompleteOperation("최초 자동 로딩 · 미완료 원문 복구 보존 후 저장 모델의 idle 작업으로 시작") |
| 665 | if | 조건에 따라 분기합니다: if (deferredIncomplete) |
| 667 | assignment | 값을 대상에 대입합니다: _engine=verified |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(bundle) |
| 669 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = null |
| 669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(saved) |
| 669 | if | 조건에 따라 분기합니다: if (IsOffsetDraftRecoveryBlocked(saved)) |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MergeImportedObservations(next.Points, next.ImportedResults.ToDictionary(p => p.Key, p => p.Value.SavedAt)) |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ImportedResults.ToDictionary(p => p.Key, p => p.Value.SavedAt) |
| 672 | assignment | 값을 대상에 대입합니다: _status = deferredIncomplete ? "이전 미완료 작업 원문은 Recovery에 보존했습니다. 현재 저장된 모델에서 새 수동 작업을 시작할 수 있습니다." : deferredOffsetDraft ? "이전 미저장 Offset 편집 원문은 Recovery에 보존했습니다. 현재 저장된 모델 기준으로 열어 새 측정할 수 있습니다." : "최근 외부 측정과 같은 기준의 작업 상태를 함께 표시했습니 |
| 672 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredIncomplete ? "이전 미완료 작업 원문은 Recovery에 보존했습니다. 현재 저장된 모델에서 새 수동 작업을 시작할 수 있습니다." : deferredOffsetDraft ? "이전 미저장 Offset 편집 원문은 Recovery에 보존했습니다. 현재 저장된 모델 기준으로 열어 새 측정할 수 있습니다." : "최근 외부 측정과 같은 기준의 작업 상태를 함께 표시했습니다. 자동 동작은  |
| 674 | conditional-expression | 조건에 따라 결과식을 선택합니다: deferredOffsetDraft ? "이전 미저장 Offset 편집 원문은 Recovery에 보존했습니다. 현재 저장된 모델 기준으로 열어 새 측정할 수 있습니다." : "최근 외부 측정과 같은 기준의 작업 상태를 함께 표시했습니다. 자동 동작은 시작하지 않습니다." |
| 678 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 680 | assignment | 값을 대상에 대입합니다: _source = next with { ReadOnly = true } |
| 680 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 681 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = Path.GetFullPath(saved) |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved) |
| 681 | if | 조건에 따라 분기합니다: if (!sameFrame) |
| 682 | throw | 예외를 발생/전달합니다: throw; |
| 684 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 687 | assignment | 값을 대상에 대입합니다: _source = next with { ReadOnly = true } |
| 687 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 688 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = Path.GetFullPath(saved) |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved) |
| 688 | if | 조건에 따라 분기합니다: if (!sameFrame) |
| 689 | assignment | 값을 대상에 대입합니다: _status = "보관 자료는 유지합니다. 다음 동작 때 현재 모델 기준을 연결해 새 측정할 수 있습니다.\n" + e.Message |
| 690 | if | 조건에 따라 분기합니다: if (backingUpOffsetDraft) |
| 692 | assignment | 값을 대상에 대입합니다: _offsetDraftRecoveryBlockedPath = Path.GetFullPath(saved) |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved) |
| 693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("이전 보관 작업의 복구 백업에 실패하여 모델 열기를 중단했습니다. 원본 작업 파일을 보존했으며 저장·측정은 실행하지 않았습니다.\n" + e.Message, e) |
| 693 | throw | 예외를 발생/전달합니다: throw new IOException("이전 보관 작업의 복구 백업에 실패하여 모델 열기를 중단했습니다. 원본 작업 파일을 보존했으며 저장·측정은 실행하지 않았습니다.\n" + e.Message, e); |
| 697 | assignment | 값을 대상에 대입합니다: _status = next.Description + " · 현재 모델에서 편집·새 측정 가능" |
| 697 | else | 앞 조건이 거짓인 경로입니다: else |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.SeedConsumedMeasurements(_backend.ConsumedMeasurements) |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.Clear() |
| 699 | if | 조건에 따라 분기합니다: if (!sameFrame) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 701 | assignment | 값을 대상에 대입합니다: _syncPending = _engine.HasIncompleteMeasurements && next.ImportedResults.Count > 0 |
| 702 | assignment | 값을 대상에 대입합니다: _syncQueued &#124;= _syncPending |
| 702 | if | 조건에 따라 분기합니다: if (automatic) |
| 703 | assignment | 값을 대상에 대입합니다: _syncQueued = _syncPending |
| 703 | else | 앞 조건이 거짓인 경로입니다: else |
| 704 | assignment | 값을 대상에 대입합니다: _synchronizationText = path is null ? "최근 측정·현재 활성 보정 표시 · " + next.Description : "선택 결과 조회 · " + next.SourcePath |
| 704 | conditional-expression | 조건에 따라 결과식을 선택합니다: path is null ? "최근 측정·현재 활성 보정 표시 · " + next.Description : "선택 결과 조회 · " + next.SourcePath |
| 706 | assignment | 값을 대상에 대입합니다: _synchronizationText = "외부 결과 확인 대기 · 미완료 측정을 보존했습니다. 잔여 측정 후 갱신합니다." |
| 706 | if | 조건에 따라 분기합니다: if (_syncPending) |
| 707 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 708 | assignment | 값을 대상에 대입합니다: _loadedFileChangeVersion=fileChangeAtStart |
| 708 | if | 조건에 따라 분기합니다: if (!_source.ReadOnly) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadSource"]
 N0["L614 if"]
 M -->|포함| N0
 N1["L617 if"]
 M -->|포함| N1
 N2["L618 if"]
 M -->|포함| N2
 N3["L621 if"]
 M -->|포함| N3
 N4["L626 if"]
 M -->|포함| N4
 N5["L629 if"]
 M -->|포함| N5
 N6["L632 if"]
 M -->|포함| N6
 N7["L637 try"]
 N6 -->|포함| N7
 N8["L639 if"]
 N7 -->|포함| N8
 N9["L641 else"]
 N8 -->|포함| N9
 N10["L653 if"]
 N9 -->|포함| N10
 N11["L658 if"]
 N10 -->|포함| N11
 N12["L659 if"]
 N10 -->|포함| N12
 N13["L665 if"]
 N10 -->|포함| N13
 N14["L669 if"]
 N9 -->|포함| N14
 N15["L678 catch"]
 N7 -->|포함| N15
 N16["L681 if"]
 N15 -->|포함| N16
 N17["L684 catch"]
 N7 -->|포함| N17
 N18["L688 if"]
 N17 -->|포함| N18
 N19["L690 if"]
 N17 -->|포함| N19
 N20["L697 else"]
 N6 -->|포함| N20
 N21["L699 if"]
 M -->|포함| N21
 N22["L702 if"]
 M -->|포함| N22
 N23["L703 else"]
 N22 -->|포함| N23
 N24["L706 if"]
 M -->|포함| N24
 N25["L708 if"]
 M -->|포함| N25
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CaptureBookmark` · L715–716

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:715–716](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L715-L716)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark Drilling.UI.Menu.Menus.CManualInspectionController.CaptureBookmark() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:725–725](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L725-L725) | CaptureBookmark | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 715 | new | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark.WorkspaceBookmark(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Menu.Menus.CManualInspectionSource, Drilling.UI.Menu.Menus.IManualInspectionBackend, Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>, string, string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:711 |
| 715 | Bundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1585 |
| 716 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>, System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bundle() |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_engine,_source!,_backend,Bundle(), new(_displayedImports,StringComparer.Ordinal),_status,_message) |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_displayedImports,StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenResultWorkspace` · L718–786

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:718–786](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L718-L786)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.OpenResultWorkspace(string, System.Threading.CancellationToken, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| preserveFileWork | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:614–614](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L614-L614) | OpenResultWorkspace | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 723 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 725 | CaptureBookmark | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.WorkspaceBookmark Drilling.UI.Menu.Menus.CManualInspectionController.CaptureBookmark() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:715 |
| 726 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635 |
| 729 | _production.LoadAsync | candidate | OverloadResolutionFailure |
| 730 | SameFrame | candidate | OverloadResolutionFailure |
| 731 | _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal).SetEquals | candidate | OverloadResolutionFailure |
| 731 | _engine.Points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 731 | _engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 731 | next.Points.Select | unresolved | None |
| 733 | _engine.MergeImportedObservations | candidate | OverloadResolutionFailure |
| 733 | next.ImportedResults.ToDictionary | unresolved | None |
| 734 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 738 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 739 | separate.Load | candidate | OverloadResolutionFailure |
| 740 | separate.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 742 | SameFrame | candidate | OverloadResolutionFailure |
| 748 | ExpandSession | candidate | OverloadResolutionFailure |
| 748 | before.Engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 750 | separate.RestoreSession | candidate | OverloadResolutionFailure |
| 751 | separate.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 760 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1583 |
| 762 | _displayedImports.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Clear() |
| 762 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |
| 775 | before.Backend.LoadAsync | candidate | OverloadResolutionFailure |
| 776 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 777 | before.Engine.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 777 | before.Engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 778 | SameFrame | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 720 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 722 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("중단·실패한 묶음 측정의 잔여 위치를 완료한 후 파일을 전환하세요. 파일 전환으로 미완료 범위를 지우지 않습니다.") |
| 723 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("중단·실패한 묶음 측정의 잔여 위치를 완료한 후 파일을 전환하세요. 파일 전환으로 미완료 범위를 지우지 않습니다."); |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CaptureBookmark() |
| 725 | conditional-expression | 조건에 따라 결과식을 선택합니다: _source is null ? null : CaptureBookmark() |
| 725 | local-declaration | 지역 변수를 선언합니다: var before = _source is null ? null : CaptureBookmark(); |
| 725 | variable-initializer | 변수의 초기값을 지정합니다: before = _source is null ? null : CaptureBookmark() |
| 726 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 726 | if | 조건에 따라 분기합니다: if (before is not null) |
| 727 | try | 예외 처리 범위입니다: try |
| 729 | await | 비동기 완료를 기다립니다: await _production.LoadAsync(path,token) |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _production.LoadAsync(path,token) |
| 729 | local-declaration | 지역 변수를 선언합니다: var next = await _production.LoadAsync(path,token); |
| 729 | variable-initializer | 변수의 초기값을 지정합니다: next = await _production.LoadAsync(path,token) |
| 730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(_source.Context,next.Context) |
| 730 | if | 조건에 따라 분기합니다: if (preserveFileWork && _explicitResultView && _source is not null && SameFrame(_source.Context,next.Context) && _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal).SetEquals(next.Points.Select(p=>p.Key))) |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal).SetEquals(next.Points.Select(p=>p.Key)) |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key) |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p.Key) |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MergeImportedObservations(next.Points,next.ImportedResults.ToDictionary(p=>p.Key,p=>p.Value.SavedAt)) |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ImportedResults.ToDictionary(p=>p.Key,p=>p.Value.SavedAt) |
| 734 | assignment | 값을 대상에 대입합니다: _source=next |
| 734 | assignment | 값을 대상에 대입합니다: _syncPending=_syncQueued=false |
| 734 | assignment | 값을 대상에 대입합니다: _syncQueued=false |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 735 | assignment | 값을 대상에 대입합니다: _status="같은 파일을 다시 읽었습니다. 현재 측정·복사·후보·설정과 파일 이전 복귀 지점은 유지합니다." |
| 736 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 738 | local-declaration | 지역 변수를 선언합니다: var separate = new CManualInspectionWorkspace(); |
| 738 | variable-initializer | 변수의 초기값을 지정합니다: separate = new CManualInspectionWorkspace() |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.Load(next.Context,next.Points,next.Values,next.Limits,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.SeedConsumedMeasurements(_production.ConsumedMeasurements) |
| 741 | if | 조건에 따라 분기합니다: if (before is not null && before.Engine.Context is { LineageValid:true } existingContext && SameFrame(existingContext,next.Context)) |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(existingContext,next.Context) |
| 746 | try | 예외 처리 범위입니다: try |
| 748 | assignment | 값을 대상에 대입합니다: Points=next.Points |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(before.Engine.CaptureSession(),next) |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Engine.CaptureSession() |
| 748 | local-declaration | 지역 변수를 선언합니다: var history=ExpandSession(before.Engine.CaptureSession(),next) with { Points=next.Points, Limits=next.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null }; |
| 748 | variable-initializer | 변수의 초기값을 지정합니다: history=ExpandSession(before.Engine.CaptureSession(),next) with { Points=next.Points, Limits=next.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null } |
| 749 | assignment | 값을 대상에 대입합니다: Limits=next.Limits |
| 749 | assignment | 값을 대상에 대입합니다: Candidate=null |
| 749 | assignment | 값을 대상에 대입합니다: Operation=null |
| 749 | assignment | 값을 대상에 대입합니다: OffsetEditPreviousCandidate=null |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.RestoreSession(history,next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: separate.SeedConsumedMeasurements(_production.ConsumedMeasurements) |
| 753 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 754 | assignment | 값을 대상에 대입합니다: _persistence="파일의 현재 좌표 기준으로 시작 · 이전 적용 이력은 원래 작업에 보존 · "+error.Message |
| 758 | assignment | 값을 대상에 대입합니다: _previousWorkspace ??= before |
| 758 | if | 조건에 따라 분기합니다: if (!_explicitResultView && before is not null) |
| 759 | assignment | 값을 대상에 대입합니다: _backend = _production |
| 759 | assignment | 값을 대상에 대입합니다: _engine = separate |
| 759 | assignment | 값을 대상에 대입합니다: _source = next |
| 759 | assignment | 값을 대상에 대입합니다: _explicitResultView = true |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 761 | assignment | 값을 대상에 대입합니다: _allowManual = false |
| 761 | assignment | 값을 대상에 대입합니다: _stageX = _stageY = double.NaN |
| 761 | assignment | 값을 대상에 대입합니다: _stageY = double.NaN |
| 761 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.Clear() |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 763 | assignment | 값을 대상에 대입합니다: _syncPending = _syncQueued = false |
| 763 | assignment | 값을 대상에 대입합니다: _syncQueued = false |
| 764 | assignment | 값을 대상에 대입합니다: _synchronizationText = "불러온 파일 작업 · 현재 Recipe 기준 이동·측정·검증 후 보정 · " + next.SourcePath |
| 765 | assignment | 값을 대상에 대입합니다: _status = next.Description |
| 767 | catch | 지정 예외를 처리합니다: catch  |
| 769 | if | 조건에 따라 분기합니다: if (before is not null) |
| 773 | try | 예외 처리 범위입니다: try |
| 775 | await | 비동기 완료를 기다립니다: await before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, CancellationToken.None,before.Engine.Points.Select(p=>p.Key).ToArray()) |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, CancellationToken.None,before.Engine.Points.Select(p=>p.Key).ToArray()) |
| 775 | local-declaration | 지역 변수를 선언합니다: var reloaded = await before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, CancellationToken.None,before.Engine.Points.Select(p=>p.Key).ToArray()); |
| 775 | variable-initializer | 변수의 초기값을 지정합니다: reloaded = await before.Backend.LoadAsync( string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath, CancellationToken.None,before.Engine.Points.Select(p=>p.Key).ToArray()) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(before.Source.SourcePath) |
| 776 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(before.Source.SourcePath)?null:before.Source.SourcePath |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Engine.Points.Select(p=>p.Key).ToArray() |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Engine.Points.Select(p=>p.Key) |
| 778 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered = SameFrame(before.Source.Context,reloaded.Context) |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(before.Source.Context,reloaded.Context) |
| 779 | assignment | 값을 대상에 대입합니다: _backend=before.Backend |
| 779 | assignment | 값을 대상에 대입합니다: _engine=before.Engine |
| 780 | assignment | 값을 대상에 대입합니다: _source = _loadFailureRecovered ? reloaded : before.Source with { ReadOnly=true } |
| 780 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 780 | conditional-expression | 조건에 따라 결과식을 선택합니다: _loadFailureRecovered ? reloaded : before.Source with { ReadOnly=true } |
| 782 | assignment | 값을 대상에 대입합니다: _source=before.Source with { ReadOnly=true } |
| 782 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 782 | catch | 지정 예외를 처리합니다: catch  |
| 784 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenResultWorkspace"]
 N0["L720 if"]
 M -->|포함| N0
 N1["L726 if"]
 M -->|포함| N1
 N2["L727 try"]
 M -->|포함| N2
 N3["L730 if"]
 N2 -->|포함| N3
 N4["L741 if"]
 N2 -->|포함| N4
 N5["L746 try"]
 N4 -->|포함| N5
 N6["L753 catch"]
 N5 -->|포함| N6
 N7["L758 if"]
 N2 -->|포함| N7
 N8["L767 catch"]
 N2 -->|포함| N8
 N9["L769 if"]
 N8 -->|포함| N9
 N10["L773 try"]
 N9 -->|포함| N10
 N11["L782 catch"]
 N10 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReturnToPreviousWorkspace` · L788–883

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:788–883](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L788-L883)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReturnToPreviousWorkspace(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:423–423](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L423-L423) | ReturnToPreviousWorkspace | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:429–429](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L429-L429) | ReturnToPreviousWorkspace | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 790 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 794 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 796 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635 |
| 797 | bookmark.Engine.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 797 | bookmark.Engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 801 | bookmark.Backend.LoadAsync | candidate | OverloadResolutionFailure |
| 802 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:885 |
| 802 | keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 802 | keys.Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 802 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 803 | bookmark.Backend.LoadAsync | candidate | OverloadResolutionFailure |
| 813 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 814 | _engine.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 814 | _engine.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 815 | SameFrame | candidate | OverloadResolutionFailure |
| 822 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:885 |
| 830 | new | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 834 | bookmark.Engine.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 835 | next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==p.Masked ? value with { Source=!p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared?"MANUAL_STATE":"IMPORTED",Prox… | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 835 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 835 | old.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 850 | restored.Load | candidate | OverloadResolutionFailure |
| 851 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:885 |
| 858 | ExpandSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:904 |
| 858 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 860 | restored.RestoreSession | candidate | OverloadResolutionFailure |
| 866 | restored.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 868 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1583 |
| 869 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1587 |
| 870 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>, System.Collections.Generic.IEqualityComparer<string>?) |
| 870 | ReconcileDisplayedImports | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:888 |
| 872 | restored.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 873 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 882 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다.") |
| 790 | local-declaration | 지역 변수를 선언합니다: var bookmark = _previousWorkspace ?? throw new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다."); |
| 790 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다.") |
| 790 | variable-initializer | 변수의 초기값을 지정합니다: bookmark = _previousWorkspace ?? throw new InvalidOperationException("돌아갈 파일 이전 작업이 없습니다.") |
| 791 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 793 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 묶음 측정의 잔여 위치를 완료한 후 돌아가세요. 완료한 측정 결과는 자동 보관합니다.") |
| 794 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 묶음 측정의 잔여 위치를 완료한 후 돌아가세요. 완료한 측정 결과는 자동 보관합니다."); |
| 796 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Engine.Points.Select(p=>p.Key).ToArray() |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Engine.Points.Select(p=>p.Key) |
| 797 | local-declaration | 지역 변수를 선언합니다: var keys = bookmark.Engine.Points.Select(p=>p.Key).ToArray(); |
| 797 | variable-initializer | 변수의 초기값을 지정합니다: keys = bookmark.Engine.Points.Select(p=>p.Key).ToArray() |
| 798 | local-declaration | 지역 변수를 선언합니다: CManualInspectionSource next; |
| 799 | try | 예외 처리 범위입니다: try |
| 801 | assignment | 값을 대상에 대입합니다: next = await bookmark.Backend.LoadAsync(null,token) |
| 801 | await | 비동기 완료를 기다립니다: await bookmark.Backend.LoadAsync(null,token) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Backend.LoadAsync(null,token) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(bookmark.Source.Context,next.Context) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any() |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p.Key) |
| 802 | if | 조건에 따라 분기합니다: if (SameFrame(bookmark.Source.Context,next.Context) && keys.Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any()) |
| 803 | assignment | 값을 대상에 대입합니다: next=await bookmark.Backend.LoadAsync(null,token,keys) |
| 803 | await | 비동기 완료를 기다립니다: await bookmark.Backend.LoadAsync(null,token,keys) |
| 803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Backend.LoadAsync(null,token,keys) |
| 805 | catch | 지정 예외를 처리합니다: catch  |
| 809 | try | 예외 처리 범위입니다: try |
| 811 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 813 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source.SourcePath:null |
| 813 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, CancellationToken.None,_engine.Points.Select(p=>p.Key).ToArray()) |
| 813 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, CancellationToken.None,_engine.Points.Select(p=>p.Key).ToArray()) |
| 813 | local-declaration | 지역 변수를 선언합니다: var active = await _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, CancellationToken.None,_engine.Points.Select(p=>p.Key).ToArray()); |
| 813 | variable-initializer | 변수의 초기값을 지정합니다: active = await _backend.LoadAsync(_explicitResultView?_source.SourcePath:null, CancellationToken.None,_engine.Points.Select(p=>p.Key).ToArray()) |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key).ToArray() |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p=>p.Key) |
| 815 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=SameFrame(_source.Context,active.Context) |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(_source.Context,active.Context) |
| 816 | assignment | 값을 대상에 대입합니다: _source = _loadFailureRecovered ? active : _source with { ReadOnly=true } |
| 816 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 816 | conditional-expression | 조건에 따라 결과식을 선택합니다: _loadFailureRecovered ? active : _source with { ReadOnly=true } |
| 819 | assignment | 값을 대상에 대입합니다: _source=_source with { ReadOnly=true } |
| 819 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 819 | catch | 지정 예외를 처리합니다: catch  |
| 819 | if | 조건에 따라 분기합니다: if (_source is not null) |
| 820 | throw | 예외를 발생/전달합니다: throw; |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(bookmark.Source.Context,next.Context) |
| 822 | local-declaration | 지역 변수를 선언합니다: var exact = SameFrame(bookmark.Source.Context,next.Context); |
| 822 | variable-initializer | 변수의 초기값을 지정합니다: exact = SameFrame(bookmark.Source.Context,next.Context) |
| 823 | local-declaration | 지역 변수를 선언합니다: var sameCoordinates = bookmark.Source.Context.RecipeId==next.Context.RecipeId && bookmark.Source.Context.RunId==next.Context.RunId && bookmark.Source.Context.CoordinateSignature==next.Context.CoordinateSignature; |
| 823 | variable-initializer | 변수의 초기값을 지정합니다: sameCoordinates = bookmark.Source.Context.RecipeId==next.Context.RecipeId && bookmark.Source.Context.RunId==next.Context.RunId && bookmark.Source.Context.CoordinateSignature==next.Context.CoordinateSignature |
| 826 | local-declaration | 지역 변수를 선언합니다: CManualInspectionWorkspace restored; |
| 827 | assignment | 값을 대상에 대입합니다: restored=bookmark.Engine |
| 827 | if | 조건에 따라 분기합니다: if (exact) |
| 828 | else | 앞 조건이 거짓인 경로입니다: else |
| 830 | assignment | 값을 대상에 대입합니다: restored=new() |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 831 | local-declaration | 지역 변수를 선언합니다: var display = next.Points; |
| 831 | variable-initializer | 변수의 초기값을 지정합니다: display = next.Points |
| 832 | if | 조건에 따라 분기합니다: if (sameCoordinates) |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.Engine.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 834 | local-declaration | 지역 변수를 선언합니다: var old=bookmark.Engine.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal); |
| 834 | variable-initializer | 변수의 초기값을 지정합니다: old=bookmark.Engine.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.TryGetValue(p.Key,out var value) |
| 835 | assignment | 값을 대상에 대입합니다: display=next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==p. |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==… |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==… |
| 835 | conditional-expression | 조건에 따라 결과식을 선택합니다: old.TryGetValue(p.Key,out var value) && value.CellNo==p.CellNo && value.HeadNo==p.HeadNo && value.ShotNo==p.ShotNo && value.BeamNo==p.BeamNo && value.XMm==p.XMm && value.YMm==p.YMm && value.Masked==p.Masked ? value with { Source=! |
| 838 | assignment | 값을 대상에 대입합니다: Source=!p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared?"MANUAL_STATE":"IMPORTED" |
| 838 | assignment | 값을 대상에 대입합니다: ProxySource=null |
| 838 | conditional-expression | 조건에 따라 결과식을 선택합니다: !p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared?"MANUAL_STATE":"IMPORTED" |
| 839 | assignment | 값을 대상에 대입합니다: OperatorResult=null |
| 839 | assignment | 값을 대상에 대입합니다: ArchivedOperatorResult=value.OperatorResult??value.ArchivedOperatorResult |
| 839 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 840 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=p.IsMeasurementOffsetInitialized |
| 841 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=!p.IsMeasurementOffsetInitialized && value.IsMeasurementStateCleared |
| 842 | assignment | 값을 대상에 대입합니다: StateCopySource=p.IsMeasurementOffsetInitialized?null:value.StateCopySource |
| 842 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?null:value.StateCopySource |
| 843 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=p.HasAppliedOffsetEvidence |
| 844 | assignment | 값을 대상에 대입합니다: Judge=p.IsMeasurementOffsetInitialized?"UNMEASURED":value.Judge |
| 844 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?"UNMEASURED":value.Judge |
| 845 | assignment | 값을 대상에 대입합니다: ErrorXUm=p.IsMeasurementOffsetInitialized?null:value.ErrorXUm |
| 845 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?null:value.ErrorXUm |
| 846 | assignment | 값을 대상에 대입합니다: ErrorYUm=p.IsMeasurementOffsetInitialized?null:value.ErrorYUm |
| 846 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized?null:value.ErrorYUm |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Load(next.Context,display,next.Values,sameCoordinates?bookmark.Options.Session.Limits:next.Limits,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 850 | conditional-expression | 조건에 따라 결과식을 선택합니다: sameCoordinates?bookmark.Options.Session.Limits:next.Limits |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(fileContext,next.Context) |
| 851 | if | 조건에 따라 분기합니다: if (sameCoordinates && _engine.Context is { } fileContext && SameFrame(fileContext,next.Context)) |
| 856 | try | 예외 처리 범위입니다: try |
| 858 | assignment | 값을 대상에 대입합니다: Points=display |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(_engine.CaptureSession(),next) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 858 | local-declaration | 지역 변수를 선언합니다: var history=ExpandSession(_engine.CaptureSession(),next) with { Points=display, Limits=bookmark.Options.Session.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null }; |
| 858 | variable-initializer | 변수의 초기값을 지정합니다: history=ExpandSession(_engine.CaptureSession(),next) with { Points=display, Limits=bookmark.Options.Session.Limits,Candidate=null,Operation=null,OffsetEditPreviousCandidate=null } |
| 859 | assignment | 값을 대상에 대입합니다: Limits=bookmark.Options.Session.Limits |
| 859 | assignment | 값을 대상에 대입합니다: Candidate=null |
| 859 | assignment | 값을 대상에 대입합니다: Operation=null |
| 859 | assignment | 값을 대상에 대입합니다: OffsetEditPreviousCandidate=null |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(history,next.Context,next.Points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 862 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 863 | assignment | 값을 대상에 대입합니다: _persistence="현재 모델 기준으로 복귀 · 이전 적용 이력은 원래 작업 파일에 보존 · "+error.Message |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.SeedConsumedMeasurements(bookmark.Backend.ConsumedMeasurements) |
| 867 | assignment | 값을 대상에 대입합니다: _backend=bookmark.Backend |
| 867 | assignment | 값을 대상에 대입합니다: _source=next |
| 867 | assignment | 값을 대상에 대입합니다: _engine=restored |
| 867 | assignment | 값을 대상에 대입합니다: _explicitResultView=false |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(bookmark.Options) |
| 870 | assignment | 값을 대상에 대입합니다: _displayedImports=new(bookmark.DisplayedImports,StringComparer.Ordinal) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(bookmark.DisplayedImports,StringComparer.Ordinal) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |
| 871 | if | 조건에 따라 분기합니다: if (!exact && sameCoordinates) |
| 872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Points.Where(p=>p.Source=="IMPORTED" && p.HasFiniteError) |
| 872 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in restored.Points.Where(p=>p.Source=="IMPORTED" && p.HasFiniteError)) |
| 873 | assignment | 값을 대상에 대입합니다: _displayedImports[point.Key]=new(bookmark.Source.SourcePath, point.ExternalObservedAt??point.OriginalMeasurement?.MeasuredAt??DateTimeOffset.MinValue, "이전 작업의 측정·복사값 · 활성 보정 변경으로 재측정 필요") |
| 873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(bookmark.Source.SourcePath, point.ExternalObservedAt??point.OriginalMeasurement?.MeasuredAt??DateTimeOffset.MinValue, "이전 작업의 측정·복사값 · 활성 보정 변경으로 재측정 필요") |
| 876 | assignment | 값을 대상에 대입합니다: _stageX=_stageY=double.NaN |
| 876 | assignment | 값을 대상에 대입합니다: _stageY=double.NaN |
| 876 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 877 | assignment | 값을 대상에 대입합니다: _syncPending=_syncQueued=false |
| 877 | assignment | 값을 대상에 대입합니다: _syncQueued=false |
| 877 | assignment | 값을 대상에 대입합니다: _previousWorkspace=null |
| 878 | assignment | 값을 대상에 대입합니다: _synchronizationText="파일 불러오기 전 작업으로 돌아왔습니다. 실제 장비 위치·활성 보정은 되돌리지 않습니다." |
| 879 | assignment | 값을 대상에 대입합니다: _status=exact ? "파일 이전의 선택 Recipe 작업·측정·후보·설정을 복구했습니다. 장비 이동은 하지 않았습니다." : sameCoordinates ? "원래 Recipe 화면으로 복귀 · 현재 활성 보정값을 반영했습니다. 이전 측정은 이력으로 보존하고 후보는 다시 측정·계산하세요." : "현재 Recipe·가공 회차로 복귀했습니다. 달라진 기준의 옛 측정·후보는 자동 재사용하지 않으며 이전 자 |
| 879 | conditional-expression | 조건에 따라 결과식을 선택합니다: exact ? "파일 이전의 선택 Recipe 작업·측정·후보·설정을 복구했습니다. 장비 이동은 하지 않았습니다." : sameCoordinates ? "원래 Recipe 화면으로 복귀 · 현재 활성 보정값을 반영했습니다. 이전 측정은 이력으로 보존하고 후보는 다시 측정·계산하세요." : "현재 Recipe·가공 회차로 복귀했습니다. 달라진 기준의 옛 측정·후보는 자동 재사용하지 않으며 이전 자동 보관 파일은 |
| 880 | conditional-expression | 조건에 따라 결과식을 선택합니다: sameCoordinates ? "원래 Recipe 화면으로 복귀 · 현재 활성 보정값을 반영했습니다. 이전 측정은 이력으로 보존하고 후보는 다시 측정·계산하세요." : "현재 Recipe·가공 회차로 복귀했습니다. 달라진 기준의 옛 측정·후보는 자동 재사용하지 않으며 이전 자동 보관 파일은 보존합니다." |
| 882 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReturnToPreviousWorkspace"]
 N0["L791 if"]
 M -->|포함| N0
 N1["L799 try"]
 M -->|포함| N1
 N2["L802 if"]
 N1 -->|포함| N2
 N3["L805 catch"]
 N1 -->|포함| N3
 N4["L809 try"]
 N3 -->|포함| N4
 N5["L811 if"]
 N4 -->|포함| N5
 N6["L819 catch"]
 N4 -->|포함| N6
 N7["L819 if"]
 N4 -->|포함| N7
 N8["L827 if"]
 M -->|포함| N8
 N9["L828 else"]
 N8 -->|포함| N9
 N10["L832 if"]
 N9 -->|포함| N10
 N11["L851 if"]
 N9 -->|포함| N11
 N12["L856 try"]
 N11 -->|포함| N12
 N13["L862 catch"]
 N12 -->|포함| N13
 N14["L871 if"]
 M -->|포함| N14
 N15["L872 foreach"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SameFrame` · L885–886

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:885–886](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L885-L886)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| left | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| right | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:802–802](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L802-L802) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:822–822](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L822-L822) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:851–851](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L851-L851) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:952–952](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L952-L952) | SameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:956–956](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L956-L956) | SameFrame | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReconcileDisplayedImports` · L888–901

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:888–901](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L888-L901)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| next | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:870–870](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L870-L870) | ReconcileDisplayedImports | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1000–1000](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1000-L1000) | ReconcileDisplayedImports | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 890 | next.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 891 | new Dictionary<string, CManualInspectionImportedResult> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 892 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 894 | incoming.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 894 | next.ImportedResults.TryGetValue | unresolved | None |
| 898 | _displayedImports.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionImportedResult) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 890 | local-declaration | 지역 변수를 선언합니다: var incoming = next.Points.ToDictionary(p => p.Key, StringComparer.Ordinal); |
| 890 | variable-initializer | 변수의 초기값을 지정합니다: incoming = next.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |
| 891 | local-declaration | 지역 변수를 선언합니다: var reconciled = new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal); |
| 891 | variable-initializer | 변수의 초기값을 지정합니다: reconciled = new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => p.Source == "IMPORTED" && p.ProxySource is null) |
| 892 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in _engine.Points.Where(p => p.Source == "IMPORTED" && p.ProxySource is null)) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: incoming.TryGetValue(point.Key, out var fresh) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ImportedResults.TryGetValue(point.Key, out var metadata) |
| 894 | if | 조건에 따라 분기합니다: if (incoming.TryGetValue(point.Key, out var fresh) && next.ImportedResults.TryGetValue(point.Key, out var metadata) && point.Judge == fresh.Judge && point.ErrorXUm == fresh.ErrorXUm && point.ErrorYUm == fresh.ErrorYUm && poi…) |
| 897 | assignment | 값을 대상에 대입합니다: reconciled[point.Key] = metadata |
| 898 | assignment | 값을 대상에 대입합니다: reconciled[point.Key] = kept |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.TryGetValue(point.Key, out var kept) |
| 898 | else | 앞 조건이 거짓인 경로입니다: else |
| 898 | if | 조건에 따라 분기합니다: if (_displayedImports.TryGetValue(point.Key, out var kept)) |
| 900 | assignment | 값을 대상에 대입합니다: _displayedImports = reconciled |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReconcileDisplayedImports"]
 N0["L892 foreach"]
 M -->|포함| N0
 N1["L894 if"]
 N0 -->|포함| N1
 N2["L898 else"]
 N1 -->|포함| N2
 N3["L898 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExpandSession` · L904–921

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:904–921](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L904-L921)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:858–858](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L858-L858) | ExpandSession | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:984–984](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L984-L984) | ExpandSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 906 | session.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 907 | next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 907 | next.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 907 | existing.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ContainsKey(string) |
| 918 | session.Points.Concat(added).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 918 | session.Points.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Concat<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 918 | Extend | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:909 |
| 919 | session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>() |
| 919 | session.Revisions.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>) |
| 919 | Extend | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:909 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 906 | local-declaration | 지역 변수를 선언합니다: var existing = session.Points.ToDictionary(p => p.Key, StringComparer.Ordinal); |
| 906 | variable-initializer | 변수의 초기값을 지정합니다: existing = session.Points.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray() |
| 907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Where(p => !existing.ContainsKey(p.Key)) |
| 907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: existing.ContainsKey(p.Key) |
| 907 | local-declaration | 지역 변수를 선언합니다: var added = next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray(); |
| 907 | variable-initializer | 변수의 초기값을 지정합니다: added = next.Points.Where(p => !existing.ContainsKey(p.Key)).ToArray() |
| 908 | if | 조건에 따라 분기합니다: if (added.Length == 0) |
| 908 | return | 호출자에게 값 또는 제어를 반환합니다: return session; |
| 916 | return | 호출자에게 값 또는 제어를 반환합니다: return session with { Points = session.Points.Concat(added).ToArray(), ActiveValuesByPointKey = Extend(session.ActiveValuesByPointKey), Revisions = session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKe |
| 918 | assignment | 값을 대상에 대입합니다: Points = session.Points.Concat(added).ToArray() |
| 918 | assignment | 값을 대상에 대입합니다: ActiveValuesByPointKey = Extend(session.ActiveValuesByPointKey) |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Concat(added).ToArray() |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Concat(added) |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Extend(session.ActiveValuesByPointKey) |
| 919 | assignment | 값을 대상에 대입합니다: Revisions = session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }).ToArray() |
| 919 | assignment | 값을 대상에 대입합니다: ValuesByPointKey = Extend(r.ValuesByPointKey) |
| 919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }).ToArray() |
| 919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Revisions.Select(r => r with { ValuesByPointKey = Extend(r.ValuesByPointKey) }) |
| 919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Extend(r.ValuesByPointKey) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExpandSession"]
 N0["L908 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Extend` · L909–915

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:909–915](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L909-L915)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Extend(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:918–918](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L918-L918) | Extend | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:919–919](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L919-L919) | Extend | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 911 | values.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 912 | session.Points.GroupBy(p => p.OffsetKey).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.ToDictionary<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, string>, System.Func<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 912 | session.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 912 | g.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 913 | byOffset.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 911 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.ToDictionary(p => p.Key, p => p.Value, StringComparer.Ordinal) |
| 911 | local-declaration | 지역 변수를 선언합니다: var result = values.ToDictionary(p => p.Key, p => p.Value, StringComparer.Ordinal); |
| 911 | variable-initializer | 변수의 초기값을 지정합니다: result = values.ToDictionary(p => p.Key, p => p.Value, StringComparer.Ordinal) |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.GroupBy(p => p.OffsetKey).ToDictionary(g => g.Key, g => values[g.First().Key], StringComparer.Ordinal) |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.GroupBy(p => p.OffsetKey) |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |
| 912 | local-declaration | 지역 변수를 선언합니다: var byOffset = session.Points.GroupBy(p => p.OffsetKey).ToDictionary(g => g.Key, g => values[g.First().Key], StringComparer.Ordinal); |
| 912 | variable-initializer | 변수의 초기값을 지정합니다: byOffset = session.Points.GroupBy(p => p.OffsetKey).ToDictionary(g => g.Key, g => values[g.First().Key], StringComparer.Ordinal) |
| 913 | assignment | 값을 대상에 대입합니다: result[point.Key] = byOffset.GetValueOrDefault(point.OffsetKey, next.Values[point.Key]) |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byOffset.GetValueOrDefault(point.OffsetKey, next.Values[point.Key]) |
| 913 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in added) |
| 914 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Extend"]
 N0["L913 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Current` · L923–934

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:923–934](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L923-L934)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:444–444](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L444-L444) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:499–499](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L499-L499) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:514–514](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L514-L514) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:516–516](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L516-L516) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:551–551](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L551-L551) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:553–553](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L553-L553) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:566–566](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L566-L566) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1010–1010](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1010-L1010) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1149–1149](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1149-L1149) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1176–1176](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1176-L1176) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1202–1202](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1202-L1202) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1226–1226](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1226-L1226) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1256–1256](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1256-L1256) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1307–1307](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1307-L1307) | Current | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1354–1354](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1354-L1354) | Current | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 925 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 926 | _backend.GuardOperation | candidate | OverloadResolutionFailure |
| 927 | ReconnectEditableSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:936 |
| 928 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |
| 931 | ReconnectEditableSource | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:936 |
| 932 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 Recipe를 불러오세요.") |
| 925 | if | 조건에 따라 분기합니다: if (_source is null) |
| 925 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 Recipe를 불러오세요."); |
| 926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.GuardOperation() |
| 927 | await | 비동기 완료를 기다립니다: await ReconnectEditableSource(token) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconnectEditableSource(token) |
| 927 | if | 조건에 따라 분기합니다: if (_source.ReadOnly &#124;&#124; _engine.Context?.LineageValid==false) |
| 928 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source!, token) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source!, token) |
| 928 | try | 예외 처리 범위입니다: try |
| 929 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) when (!_engine.HasPendingOffsetEdit) |
| 931 | await | 비동기 완료를 기다립니다: await ReconnectEditableSource(token) |
| 931 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconnectEditableSource(token) |
| 932 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source!,token) |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source!,token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Current"]
 N0["L925 if"]
 M -->|포함| N0
 N1["L927 if"]
 M -->|포함| N1
 N2["L928 try"]
 M -->|포함| N2
 N3["L929 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReconnectEditableSource` · L936–1006

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:936–1006](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L936-L1006)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ReconnectEditableSource(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:927–927](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L927-L927) | ReconnectEditableSource | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:931–931](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L931-L931) | ReconnectEditableSource | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 938 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 942 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 943 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 948 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 952 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:885 |
| 953 | old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 953 | old.Points.Select(p=>p.Key).Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 953 | old.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 953 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 954 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 954 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 954 | old.Points.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 954 | old.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 955 | next.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 956 | SameFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:885 |
| 958 | old.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 958 | geometry.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 961 | SessionPathFor | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1596 |
| 962 | ArchiveCheckpoint | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveCheckpoint(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1599 |
| 966 | _engine.ConfirmEditableMeasurementContext | candidate | OverloadResolutionFailure |
| 971 | Path.Combine | candidate | OverloadResolutionFailure |
| 971 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 971 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, System.Text.Json.JsonSerializerOptions?) |
| 972 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 972 | CManualInspectionBackend.AtomicText | candidate | OverloadResolutionFailure |
| 972 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions?) |
| 972 | Bundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1585 |
| 974 | next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 974 | next.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 975 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 976 | replacement.Load | candidate | OverloadResolutionFailure |
| 977 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 981 | JsonSerializer.Deserialize<SessionBundle> | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(string, System.Text.Json.JsonSerializerOptions?) |
| 981 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 983 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 984 | replacement.RestoreSession | candidate | OverloadResolutionFailure |
| 984 | ExpandSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.UI.Menu.Menus.CManualInspectionController.ExpandSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:904 |
| 985 | replacement.ConfirmEditableMeasurementContext | candidate | OverloadResolutionFailure |
| 986 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1587 |
| 992 | replacement.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1450 |
| 992 | old.ConsumedMeasurementHistory.Select | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, System.Collections.Generic.KeyValuePair<string, string>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, System.Collections.Generic.KeyValuePair<string, string>>) |
| 992 | new KeyValuePair<string,string> | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 993 | replacement.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1450 |
| 996 | connected.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 998 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1583 |
| 1000 | ReconcileDisplayedImports | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ReconcileDisplayedImports(Drilling.UI.Menu.Menus.CManualInspectionSource) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:888 |
| 1004 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |
| 1005 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 938 | local-declaration | 지역 변수를 선언합니다: var before=_source!; |
| 938 | local-declaration | 지역 변수를 선언합니다: var old=_engine.CaptureSession(); |
| 938 | variable-initializer | 변수의 초기값을 지정합니다: before=_source! |
| 938 | variable-initializer | 변수의 초기값을 지정합니다: old=_engine.CaptureSession() |
| 939 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?before.SourcePath:null |
| 939 | local-declaration | 지역 변수를 선언합니다: var path=_explicitResultView?before.SourcePath:null; |
| 939 | variable-initializer | 변수의 초기값을 지정합니다: path=_explicitResultView?before.SourcePath:null |
| 940 | local-declaration | 지역 변수를 선언합니다: var nextExplicitResultView=_explicitResultView; |
| 940 | variable-initializer | 변수의 초기값을 지정합니다: nextExplicitResultView=_explicitResultView |
| 941 | local-declaration | 지역 변수를 선언합니다: CManualInspectionSource next; |
| 942 | assignment | 값을 대상에 대입합니다: next=await _backend.LoadAsync(path,token) |
| 942 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(path,token) |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(path,token) |
| 942 | try | 예외 처리 범위입니다: try |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 943 | catch | 지정 예외를 처리합니다: catch (Exception error) when (!string.IsNullOrWhiteSpace(path) && error is InvalidOperationException or IOException or UnauthorizedAccessException or JsonException or FormatException) |
| 948 | assignment | 값을 대상에 대입합니다: next=await _backend.LoadAsync(null,token) |
| 948 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(null,token) |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(null,token) |
| 949 | assignment | 값을 대상에 대입합니다: next=next with { SourcePath=before.SourcePath } |
| 949 | assignment | 값을 대상에 대입합니다: SourcePath=before.SourcePath |
| 949 | if | 조건에 따라 분기합니다: if (next.Context.RecipeId==before.Context.RecipeId) |
| 950 | assignment | 값을 대상에 대입합니다: nextExplicitResultView=false |
| 950 | else | 앞 조건이 거짓인 경로입니다: else |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(before.Context,next.Context) |
| 952 | local-declaration | 지역 변수를 선언합니다: var same=SameFrame(before.Context,next.Context); |
| 952 | variable-initializer | 변수의 초기값을 지정합니다: same=SameFrame(before.Context,next.Context) |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any() |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal) |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key) |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p.Key) |
| 953 | if | 조건에 따라 분기합니다: if (same && old.Points.Select(p=>p.Key).Except(next.Points.Select(p=>p.Key),StringComparer.Ordinal).Any()) |
| 954 | assignment | 값을 대상에 대입합니다: next=await _backend.LoadAsync(string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path,token,old.Points.Select(p=>p.Key).ToArray()) |
| 954 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path,token,old.Points.Select(p=>p.Key).ToArray()) |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path,token,old.Points.Select(p=>p.Key).ToArray()) |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(next.Context.SourceResultPath) |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key).ToArray() |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Select(p=>p.Key) |
| 954 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(next.Context.SourceResultPath)?null:path |
| 955 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 955 | local-declaration | 지역 변수를 선언합니다: var geometry=next.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal); |
| 955 | variable-initializer | 변수의 초기값을 지정합니다: geometry=next.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameFrame(before.Context,next.Context) |
| 956 | assignment | 값을 대상에 대입합니다: same=SameFrame(before.Context,next.Context) && old.Points.Count==next.Points.Count && old.Points.All(p=>geometry.TryGetValue(p.Key,out var n) && n.CellNo==p.CellNo && n.HeadNo==p.HeadNo && n.ShotNo==p.ShotNo && n.BeamNo==p.BeamNo  |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.TryGetValue(p.Key,out var n) |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.All(p=>geometry.TryGetValue(p.Key,out var n) && n.CellNo==p.CellNo && n.HeadNo==p.HeadNo && n.ShotNo==p.ShotNo && n.BeamNo==p.BeamNo && n.Masked==p.Masked && n.XMm==p.XMm && n.YMm==p.YMm) |
| 960 | assignment | 값을 대상에 대입합니다: LineageValid=true |
| 960 | local-declaration | 지역 변수를 선언합니다: var context=next.Context with { LineageValid=true }; |
| 960 | variable-initializer | 변수의 초기값을 지정합니다: context=next.Context with { LineageValid=true } |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPathFor(context,nextExplicitResultView?next.SourcePath:null) |
| 961 | conditional-expression | 조건에 따라 결과식을 선택합니다: nextExplicitResultView?next.SourcePath:null |
| 961 | local-declaration | 지역 변수를 선언합니다: var nextCheckpoint=SessionPathFor(context,nextExplicitResultView?next.SourcePath:null); |
| 961 | variable-initializer | 변수의 초기값을 지정합니다: nextCheckpoint=SessionPathFor(context,nextExplicitResultView?next.SourcePath:null) |
| 962 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArchiveCheckpoint(nextCheckpoint) |
| 963 | local-declaration | 지역 변수를 선언합니다: var connected=_engine; |
| 963 | variable-initializer | 변수의 초기값을 지정합니다: connected=_engine |
| 964 | if | 조건에 따라 분기합니다: if (same) |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ConfirmEditableMeasurementContext(context,next.StoredInitializedOffsetKeys) |
| 968 | else | 앞 조건이 거짓인 경로입니다: else |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory,"Recovery",CManualInspectionBackend.Digest(JsonSerializer.Serialize(old))+".json") |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(JsonSerializer.Serialize(old)) |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(old) |
| 971 | local-declaration | 지역 변수를 선언합니다: var recovery=Path.Combine(_backend.StateDirectory,"Recovery",CManualInspectionBackend.Digest(JsonSerializer.Serialize(old))+".json"); |
| 971 | variable-initializer | 변수의 초기값을 지정합니다: recovery=Path.Combine(_backend.StateDirectory,"Recovery",CManualInspectionBackend.Digest(JsonSerializer.Serialize(old))+".json") |
| 972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(recovery) |
| 972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.AtomicText(recovery,JsonSerializer.Serialize(Bundle(),JsonOptions)) |
| 972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(Bundle(),JsonOptions) |
| 972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bundle() |
| 972 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(recovery)) |
| 973 | local-declaration | 지역 변수를 선언합니다: var trusted=next.Context.LineageValid && !next.ReadOnly; |
| 973 | variable-initializer | 변수의 초기값을 지정합니다: trusted=next.Context.LineageValid && !next.ReadOnly |
| 974 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 974 | assignment | 값을 대상에 대입합니다: ProxySource=null |
| 974 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray() |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }) |
| 974 | conditional-expression | 조건에 따라 결과식을 선택합니다: trusted?next.Points:next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray() |
| 974 | local-declaration | 지역 변수를 선언합니다: var points=trusted?next.Points:next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray(); |
| 974 | variable-initializer | 변수의 초기값을 지정합니다: points=trusted?next.Points:next.Points.Select(p=>p with { Source="IMPORTED",ProxySource=null,AdoptedFileMeasurement=null }).ToArray() |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 975 | local-declaration | 지역 변수를 선언합니다: var replacement=new CManualInspectionWorkspace(); |
| 975 | variable-initializer | 변수의 초기값을 지정합니다: replacement=new CManualInspectionWorkspace() |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.Load(context,points,next.Values,next.Limits,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 977 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(nextCheckpoint) |
| 977 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(nextCheckpoint)) |
| 979 | try | 예외 처리 범위입니다: try |
| 981 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(nextCheckpoint,token) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<SessionBundle>(await System.IO.File.ReadAllTextAsync(nextCheckpoint,token)) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(nextCheckpoint,token) |
| 981 | local-declaration | 지역 변수를 선언합니다: var saved=JsonSerializer.Deserialize<SessionBundle>(await System.IO.File.ReadAllTextAsync(nextCheckpoint,token)); |
| 981 | variable-initializer | 변수의 초기값을 지정합니다: saved=JsonSerializer.Deserialize<SessionBundle>(await System.IO.File.ReadAllTextAsync(nextCheckpoint,token)) |
| 982 | if | 조건에 따라 분기합니다: if (saved is null &#124;&#124; saved.SchemaVersion!=1 &#124;&#124; saved.Simulation!=(_backend is CManualInspectionReplayBackend)) |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("이전 작업 형식 또는 실행 모드가 다릅니다.") |
| 983 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("이전 작업 형식 또는 실행 모드가 다릅니다."); |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.RestoreSession(ExpandSession(saved.Session,next),context,points,next.Values,next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandSession(saved.Session,next) |
| 985 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.ConfirmEditableMeasurementContext(context,next.StoredInitializedOffsetKeys) |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(saved) |
| 988 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 988 | throw | 예외를 발생/전달합니다: throw; |
| 989 | catch | 지정 예외를 처리합니다: catch (Exception error) when (error is JsonException or InvalidOperationException or InvalidDataException or IOException or ArgumentException) |
| 990 | assignment | 값을 대상에 대입합니다: _persistence="이전 작업 원문은 Recovery에 보존 · 현재 기준으로 새 측정 가능 · "+error.Message |
| 992 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.SeedConsumedMeasurements(old.ConsumedMeasurementHistory.Select(v=>new KeyValuePair<string,string>(v.Key,v.Token))) |
| 992 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.ConsumedMeasurementHistory.Select(v=>new KeyValuePair<string,string>(v.Key,v.Token)) |
| 992 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyValuePair<string,string>(v.Key,v.Token) |
| 993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replacement.SeedConsumedMeasurements(old.AppliedMeasurements) |
| 994 | assignment | 값을 대상에 대입합니다: connected=replacement |
| 996 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: connected.SeedConsumedMeasurements(_backend.ConsumedMeasurements) |
| 997 | assignment | 값을 대상에 대입합니다: _engine=connected |
| 997 | assignment | 값을 대상에 대입합니다: _source=next with { Context=context,ReadOnly=false } |
| 997 | assignment | 값을 대상에 대입합니다: Context=context |
| 997 | assignment | 값을 대상에 대입합니다: ReadOnly=false |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 998 | if | 조건에 따라 분기합니다: if (!same) |
| 999 | assignment | 값을 대상에 대입합니다: _explicitResultView=nextExplicitResultView |
| 1000 | assignment | 값을 대상에 대입합니다: _stageX=_stageY=double.NaN |
| 1000 | assignment | 값을 대상에 대입합니다: _stageY=double.NaN |
| 1000 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 1000 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(_source!) |
| 1001 | assignment | 값을 대상에 대입합니다: _synchronizationText="현재 모델 기준 재연결 · 이전 출처는 보존하며 새 측정 가능합니다." |
| 1002 | assignment | 값을 대상에 대입합니다: _loadFailureRecovered=true |
| 1003 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 1003 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="새 작업 기준의 최종 저장 보정 확인 중" |
| 1003 | if | 조건에 따라 분기합니다: if (!same) |
| 1004 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("모델·가공 회차·좌표 또는 활성 Offset이 바뀌어 새 기준으로 연결했습니다. 대상을 다시 확인하고 측정하세요.") |
| 1005 | if | 조건에 따라 분기합니다: if (!same) |
| 1005 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("모델·가공 회차·좌표 또는 활성 Offset이 바뀌어 새 기준으로 연결했습니다. 대상을 다시 확인하고 측정하세요."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReconnectEditableSource"]
 N0["L942 try"]
 M -->|포함| N0
 N1["L943 catch"]
 N0 -->|포함| N1
 N2["L949 if"]
 N1 -->|포함| N2
 N3["L950 else"]
 N2 -->|포함| N3
 N4["L953 if"]
 M -->|포함| N4
 N5["L964 if"]
 M -->|포함| N5
 N6["L968 else"]
 N5 -->|포함| N6
 N7["L972 if"]
 N6 -->|포함| N7
 N8["L977 if"]
 N6 -->|포함| N8
 N9["L979 try"]
 N8 -->|포함| N9
 N10["L982 if"]
 N9 -->|포함| N10
 N11["L988 catch"]
 N9 -->|포함| N11
 N12["L989 catch"]
 N9 -->|포함| N12
 N13["L998 if"]
 M -->|포함| N13
 N14["L1003 if"]
 M -->|포함| N14
 N15["L1005 if"]
 M -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Run` · L1008–1108

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1008–1108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1008-L1108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Run(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:580–580](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L580-L580) | Run | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1010 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 1012 | .RemainingKeys.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1012 | request.Keys.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1013 | request.MeasurementMode.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1017 | keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row, int BeamNo)>.ToHashSet<(int CellNo, int HeadNo, int Row, int BeamNo)>() |
| 1017 | keys.Select(_engine.GetPoint).Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, (int CellNo, int HeadNo, int Row, int BeamNo)>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, (int CellNo, int HeadNo, int Row, int BeamNo)>) |
| 1017 | keys.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1018 | _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1018 | _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1018 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1018 | groups.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row, int BeamNo)>.Contains((int CellNo, int HeadNo, int Row, int BeamNo)) |
| 1021 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1028 | _engine.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 1028 | _engine.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 1035 | replay.Configure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Configure(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:30 |
| 1037 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 1038 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635 |
| 1038 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 1067 | _backend.ExecuteFlyingAsync | candidate | OverloadResolutionFailure |
| 1070 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1077 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 1079 | _backend.ExecutePointAsync | candidate | OverloadResolutionFailure |
| 1081 | _engine.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 1082 | PublishProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1676 |
| 1084 | Received | candidate | OverloadResolutionFailure |
| 1085 | FlushDueCheckpointAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1625 |
| 1087 | _engine.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 1089 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1094 | _engine.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 1099 | FlushDueCheckpointAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1625 |
| 1105 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1010 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1011 | local-declaration | 지역 변수를 선언합니다: var retry = action == EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining; |
| 1011 | variable-initializer | 변수의 초기값을 지정합니다: retry = action == EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .RemainingKeys.ToArray() |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.ToArray() |
| 1012 | conditional-expression | 조건에 따라 결과식을 선택합니다: retry ? _engine.Operation?.RemainingKeys.ToArray() ?? [] : request.Keys.ToArray() |
| 1012 | local-declaration | 지역 변수를 선언합니다: var keys = retry ? _engine.Operation?.RemainingKeys.ToArray() ?? [] : request.Keys.ToArray(); |
| 1012 | variable-initializer | 변수의 초기값을 지정합니다: keys = retry ? _engine.Operation?.RemainingKeys.ToArray() ?? [] : request.Keys.ToArray() |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.MeasurementMode.Equals("FLYING", StringComparison.OrdinalIgnoreCase) |
| 1013 | local-declaration | 지역 변수를 선언합니다: var flying = !retry && request.MeasurementMode.Equals("FLYING", StringComparison.OrdinalIgnoreCase) && action != EN_MANUAL_INSPECTION_UI_ACTION.Move && action != EN_MANUAL_INSPECTION_UI_ACTION.Measure; |
| 1013 | variable-initializer | 변수의 초기값을 지정합니다: flying = !retry && request.MeasurementMode.Equals("FLYING", StringComparison.OrdinalIgnoreCase) && action != EN_MANUAL_INSPECTION_UI_ACTION.Move && action != EN_MANUAL_INSPECTION_UI_ACTION.Measure |
| 1015 | if | 조건에 따라 분기합니다: if (flying) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet() |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(_engine.GetPoint) |
| 1017 | local-declaration | 지역 변수를 선언합니다: var groups = keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet(); |
| 1017 | variable-initializer | 변수의 초기값을 지정합니다: groups = keys.Select(_engine.GetPoint).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet() |
| 1018 | assignment | 값을 대상에 대입합니다: keys = _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray() |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray() |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p => !p.Masked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo)) |
| 1020 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && keys.Length != 1) |
| 1021 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 위치 측정은 확인된 한 위치에서만 실행합니다.") |
| 1021 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 위치 측정은 확인된 한 위치에서만 실행합니다."); |
| 1022 | conditional-expression | 조건에 따라 결과식을 선택합니다: retry ? EN_MANUAL_OPERATION_KIND.MoveMeasure : action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flying ? EN_MANU |
| 1022 | local-declaration | 지역 변수를 선언합니다: var kind = retry ? EN_MANUAL_OPERATION_KIND.MoveMeasure : action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flyin |
| 1022 | switch-expression | 값별 결과식을 선택합니다: action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flying ? EN_MANUAL_OPERATION_KIND.Flying : EN_MANUAL_OPERATION_ |
| 1022 | variable-initializer | 변수의 초기값을 지정합니다: kind = retry ? EN_MANUAL_OPERATION_KIND.MoveMeasure : action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => EN_MANUAL_OPERATION_KIND.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure => EN_MANUAL_OPERATION_KIND.Measure, _ => flying ?  |
| 1026 | conditional-expression | 조건에 따라 결과식을 선택합니다: flying ? EN_MANUAL_OPERATION_KIND.Flying : EN_MANUAL_OPERATION_KIND.MoveMeasure |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BeginOperation(_engine.PreviewOperation(kind, keys, retry)) |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewOperation(kind, keys, retry) |
| 1028 | local-declaration | 지역 변수를 선언합니다: var operation = _engine.BeginOperation(_engine.PreviewOperation(kind, keys, retry)); |
| 1028 | variable-initializer | 변수의 초기값을 지정합니다: operation = _engine.BeginOperation(_engine.PreviewOperation(kind, keys, retry)) |
| 1029 | assignment | 값을 대상에 대입합니다: _hasProgressTimestamp = false |
| 1029 | assignment | 값을 대상에 대입합니다: _pendingPointPublication = false |
| 1030 | assignment | 값을 대상에 대입합니다: _isMeasurementInProgress = kind != EN_MANUAL_OPERATION_KIND.Move |
| 1031 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = null |
| 1032 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = [] |
| 1033 | try | 예외 처리 범위입니다: try |
| 1035 | assignment | 값을 대상에 대입합니다: Keys = keys |
| 1035 | assignment | 값을 대상에 대입합니다: Fault = retry ? "NONE" : request.Fault |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replay.Configure(request with { Keys = keys, Fault = retry ? "NONE" : request.Fault }) |
| 1035 | conditional-expression | 조건에 따라 결과식을 선택합니다: retry ? "NONE" : request.Fault |
| 1035 | if | 조건에 따라 분기합니다: if (_backend is CManualInspectionReplayBackend replay) |
| 1036 | assignment | 값을 대상에 대입합니다: _status = $"{kind} · {operation.Keys.Count:N0}점 · 완료 후 정리 확인까지 탭을 잠급니다." |
| 1037 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING",kind==EN_MANUAL_OPERATION_KIND.Move?"이동 준비 중":"측정 준비 중",publish:false) |
| 1037 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING" |
| 1037 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind==EN_MANUAL_OPERATION_KIND.Move?"이동 준비 중":"측정 준비 중" |
| 1038 | assignment | 값을 대상에 대입합니다: _checkpointDue=false |
| 1038 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1038 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1038 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 1067 | await | 비동기 완료를 기다립니다: await _backend.ExecuteFlyingAsync(_source!, keys, Received, Progress, ActiveTargets,FlushDueCheckpointAsync, token) |
| 1067 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExecuteFlyingAsync(_source!, keys, Received, Progress, ActiveTargets,FlushDueCheckpointAsync, token) |
| 1067 | if | 조건에 따라 분기합니다: if (flying) |
| 1068 | else | 앞 조건이 거짓인 경로입니다: else |
| 1068 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in operation.Keys) |
| 1070 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1071 | if | 조건에 따라 분기합니다: if (_isMeasurementInProgress) |
| 1073 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = key |
| 1074 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = [key] |
| 1077 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 1079 | await | 비동기 완료를 기다립니다: await _backend.ExecutePointAsync(_source!, key, kind, Progress, token) |
| 1079 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExecutePointAsync(_source!, key, kind, Progress, token) |
| 1079 | local-declaration | 지역 변수를 선언합니다: var value = await _backend.ExecutePointAsync(_source!, key, kind, Progress, token); |
| 1079 | variable-initializer | 변수의 초기값을 지정합니다: value = await _backend.ExecutePointAsync(_source!, key, kind, Progress, token) |
| 1080 | if | 조건에 따라 분기합니다: if (kind == EN_MANUAL_OPERATION_KIND.Move) |
| 1081 | assignment | 값을 대상에 대입합니다: _stageX = value.ReviewXmm |
| 1081 | assignment | 값을 대상에 대입합니다: _stageY = value.StageYmm |
| 1081 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=key |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MarkOperationPointCompleted(operation.Id, key) |
| 1082 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishProgress(pointsChanged: false, force: _engine.Operation!.CompletedKeys.Count == 1 &#124;&#124; _engine.Operation.CompletedKeys.Count == operation.Keys.Count) |
| 1084 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Received(value) |
| 1084 | else | 앞 조건이 거짓인 경로입니다: else |
| 1085 | await | 비동기 완료를 기다립니다: await FlushDueCheckpointAsync(CancellationToken.None) |
| 1085 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushDueCheckpointAsync(CancellationToken.None) |
| 1087 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CompleteOperation(operation.Id) |
| 1087 | local-declaration | 지역 변수를 선언합니다: var completed = _engine.CompleteOperation(operation.Id); |
| 1087 | variable-initializer | 변수의 초기값을 지정합니다: completed = _engine.CompleteOperation(operation.Id) |
| 1088 | assignment | 값을 대상에 대입합니다: _status = "측정/이동 완료 · 보정 저장 없음 · 필요할 때 일괄 보정을 사용하세요." + (completed.Errors.Count > 0 ? "\n" + string.Join("\n", completed.Errors) : "") |
| 1089 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", completed.Errors) |
| 1089 | conditional-expression | 조건에 따라 결과식을 선택합니다: completed.Errors.Count > 0 ? "\n" + string.Join("\n", completed.Errors) : "" |
| 1091 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 1093 | if | 조건에 따라 분기합니다: if (_engine.Operation?.State == EN_MANUAL_OPERATION_STATE.Running) |
| 1094 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CompleteOperation(operation.Id, e is OperationCanceledException ? EN_MANUAL_OPERATION_STATE.Stopped : EN_MANUAL_OPERATION_STATE.Error, e.Message) |
| 1094 | conditional-expression | 조건에 따라 결과식을 선택합니다: e is OperationCanceledException ? EN_MANUAL_OPERATION_STATE.Stopped : EN_MANUAL_OPERATION_STATE.Error |
| 1095 | throw | 예외를 발생/전달합니다: throw; |
| 1097 | finally | 종료 정리 구간입니다: finally |
| 1099 | await | 비동기 완료를 기다립니다: await FlushDueCheckpointAsync(CancellationToken.None) |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushDueCheckpointAsync(CancellationToken.None) |
| 1099 | try | 예외 처리 범위입니다: try |
| 1100 | finally | 종료 정리 구간입니다: finally |
| 1102 | assignment | 값을 대상에 대입합니다: _isMeasurementInProgress = false |
| 1103 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = null |
| 1104 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = [] |
| 1105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Run"]
 N0["L1015 if"]
 M -->|포함| N0
 N1["L1020 if"]
 M -->|포함| N1
 N2["L1022 switch-expression"]
 M -->|포함| N2
 N3["L1033 try"]
 M -->|포함| N3
 N4["L1035 if"]
 N3 -->|포함| N4
 N5["L1067 if"]
 N3 -->|포함| N5
 N6["L1068 else"]
 N5 -->|포함| N6
 N7["L1068 foreach"]
 N5 -->|포함| N7
 N8["L1071 if"]
 N6 -->|포함| N8
 N9["L1080 if"]
 N6 -->|포함| N9
 N10["L1084 else"]
 N9 -->|포함| N10
 N11["L1091 catch"]
 N3 -->|포함| N11
 N12["L1093 if"]
 N11 -->|포함| N12
 N13["L1097 finally"]
 N3 -->|포함| N13
 N14["L1099 try"]
 N13 -->|포함| N14
 N15["L1100 finally"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Received` · L1039–1054

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1039–1054](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1039-L1054)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Received(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Menu.Menus.CManualInspectionMeasurement | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1039 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1877 |
| 1041 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1042 | _engine.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 1044 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 1044 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 1044 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 1044 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 1044 | CManualInspectionUiPoint.Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |
| 1046 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1047 | _engine.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 1050 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 1051 | PublishProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1676 |
| 1053 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1039 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { token.ThrowIfCancellationRequested(); _engine.RecordMeasurement(value.Key, value.Measurement, operation.Id); _lastMeasuredPointKey=value.Key; _measurementSequence++; _lastMeasurementText=$"{_engine.GetPoint(… |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1042 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RecordMeasurement(value.Key, value.Measurement, operation.Id) |
| 1043 | assignment | 값을 대상에 대입합니다: _lastMeasuredPointKey=value.Key |
| 1044 | assignment | 값을 대상에 대입합니다: _lastMeasurementText=$"{_engine.GetPoint(value.Key).CellNo} Cell · H{_engine.GetPoint(value.Key).HeadNo:00} · S{_engine.GetPoint(value.Key).ShotNo} · B{_engine.GetPoint(value.Key).BeamNo} · {value.Measurement.Judge} · ΔX/Y {CManua |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(value.Key) |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(value.Measurement.ErrorXUm,value.Measurement.ErrorYUm) |
| 1045 | if | 조건에 따라 분기합니다: if (value.Measurement.Judge is not ("OK" or "NG")) |
| 1046 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{value.Key}: 유효한 측정 응답이 없습니다.") |
| 1046 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{value.Key}: 유효한 측정 응답이 없습니다."); |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.MarkOperationPointCompleted(operation.Id, value.Key) |
| 1048 | assignment | 값을 대상에 대입합니다: _stageX = value.ReviewXmm |
| 1048 | assignment | 값을 대상에 대입합니다: _stageY = value.StageYmm |
| 1048 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=value.Key |
| 1049 | assignment | 값을 대상에 대입합니다: _status = $"{_engine.Operation!.CompletedKeys.Count:N0} / {operation.Keys.Count:N0}점 · {value.Key} · {value.Measurement.Judge}" |
| 1050 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("MEASURING",_engine.Operation.CompletedKeys.Count==operation.Keys.Count?"측정 결과 수신 · 정리 중":_status,indeterminate:false,publish:false) |
| 1050 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.Operation.CompletedKeys.Count==operation.Keys.Count?"측정 결과 수신 · 정리 중":_status |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishProgress(pointsChanged: true, force: _engine.Operation.CompletedKeys.Count == 1 &#124;&#124; _engine.Operation.CompletedKeys.Count == operation.Keys.Count) |
| 1053 | assignment | 값을 대상에 대입합니다: _checkpointDue=true |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 1053 | if | 조건에 따라 분기합니다: if (DateTimeOffset.UtcNow - _lastCheckpoint > TimeSpan.FromSeconds(2)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Received"]
 N0["L1045 if"]
 M -->|포함| N0
 N1["L1053 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Progress` · L1055–1056

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1055–1056](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1055-L1056)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Progress(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1055 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1877 |
| 1055 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 1056 | PublishProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1676 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1055 | assignment | 값을 대상에 대입합니다: _status = text |
| 1055 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING" |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { _status = text;SetProgress(kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING",text, indeterminate:operation.Keys.Count==1,publish:false);PublishProgress(pointsChanged: false); }) |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(kind==EN_MANUAL_OPERATION_KIND.Move?"MOVING":"MEASURING",text, indeterminate:operation.Keys.Count==1,publish:false) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishProgress(pointsChanged: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ActiveTargets` · L1057–1066

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1057–1066](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1057-L1066)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ActiveTargets(System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| active | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1057 | OnUi | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1877 |
| 1060 | active.Distinct(StringComparer.Ordinal).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1060 | active.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1061 | current.Except(operation.Keys,StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 1061 | current.Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1062 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1065 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1057 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnUi(() => { if (_engine.Operation?.Id != operation.Id &#124;&#124; !_isMeasurementInProgress) return; var current = active.Distinct(StringComparer.Ordinal).ToArray(); if (current.Except(operation.Keys,StringComparer.Ordinal).Any(… |
| 1059 | if | 조건에 따라 분기합니다: if (_engine.Operation?.Id != operation.Id &#124;&#124; !_isMeasurementInProgress) |
| 1059 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1060 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Distinct(StringComparer.Ordinal).ToArray() |
| 1060 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Distinct(StringComparer.Ordinal) |
| 1060 | local-declaration | 지역 변수를 선언합니다: var current = active.Distinct(StringComparer.Ordinal).ToArray(); |
| 1060 | variable-initializer | 변수의 초기값을 지정합니다: current = active.Distinct(StringComparer.Ordinal).ToArray() |
| 1061 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Except(operation.Keys,StringComparer.Ordinal).Any() |
| 1061 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Except(operation.Keys,StringComparer.Ordinal) |
| 1061 | if | 조건에 따라 분기합니다: if (current.Except(operation.Keys,StringComparer.Ordinal).Any()) |
| 1062 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 Flying 작업에 없는 측정 대상 표시를 받았습니다.") |
| 1062 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 Flying 작업에 없는 측정 대상 표시를 받았습니다."); |
| 1063 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKey = null |
| 1064 | assignment | 값을 대상에 대입합니다: _activeMeasurementPointKeys = current |
| 1065 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ActiveTargets"]
 N0["L1059 if"]
 M -->|포함| N0
 N1["L1061 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InitializeOffsets` · L1110–1123

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1110–1123](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1110-L1123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.InitializeOffsets(Drilling.UI.Views.CManualInspectionUiRequest) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:448–448](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L448-L448) | InitializeOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1114 | IdleTransitionPreview | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1139 |
| 1115 | ApplyOffsetInitialization | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1125 |
| 1116 | sandbox.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 1117 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1117 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1120 | _engine.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:928 |
| 1122 | ApplyOffsetInitialization | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1125 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IdleTransitionPreview() |
| 1114 | local-declaration | 지역 변수를 선언합니다: var sandbox=IdleTransitionPreview(); |
| 1114 | variable-initializer | 변수의 초기값을 지정합니다: sandbox=IdleTransitionPreview() |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyOffsetInitialization(sandbox,request) |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.ValidateCandidate(false) |
| 1116 | local-declaration | 지역 변수를 선언합니다: var check=sandbox.ValidateCandidate(false); |
| 1116 | variable-initializer | 변수의 초기값을 지정합니다: check=sandbox.ValidateCandidate(false) |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset Init을 적용하지 않았습니다. 기존 작업과 파일을 유지합니다.\n"+string.Join("\n",check.Errors)) |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",check.Errors) |
| 1117 | if | 조건에 따라 분기합니다: if (!check.Ok) |
| 1117 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset Init을 적용하지 않았습니다. 기존 작업과 파일을 유지합니다.\n"+string.Join("\n",check.Errors)); |
| 1118 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 1120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ReleaseIncompleteOperation("명시 Offset Init 요청으로 미완료 작업 전환") |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyOffsetInitialization(_engine,request) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InitializeOffsets"]
 N0["L1117 if"]
 M -->|포함| N0
 N1["L1118 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyOffsetInitialization` · L1125–1131

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1125–1131](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1125-L1131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ApplyOffsetInitialization(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, Drilling.UI.Views.CManualInspectionUiRequest) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| engine | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1115–1115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1115-L1115) | ApplyOffsetInitialization | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1122–1122](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1122-L1122) | ApplyOffsetInitialization | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1128 | engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1128 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1129 | engine.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:630 |
| 1129 | engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1127 | local-declaration | 지역 변수를 선언합니다: var cell=request.CurrentCellNo; |
| 1127 | variable-initializer | 변수의 초기값을 지정합니다: cell=request.CurrentCellNo |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Points.Any(p=>p.CellNo==cell.Value) |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("초기화할 현재 Cell 하나를 먼저 선택하세요.") |
| 1128 | if | 조건에 따라 분기합니다: if (cell is not >0&#124;&#124;!engine.Points.Any(p=>p.CellNo==cell.Value)) |
| 1128 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("초기화할 현재 Cell 하나를 먼저 선택하세요."); |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildScopedOffsetReplacementCandidate(cell.Value,engine.ActiveOffsets,engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal), "현재 Cell 측정 보정 초기화 · 보호 설정/다른 Cell 유지",true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyOffsetInitialization"]
 N0["L1128 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireCurrentCell` · L1133–1137

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1133–1137](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1133-L1137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:500–500](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L500-L500) | RequireCurrentCell | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1177–1177](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1177-L1177) | RequireCurrentCell | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1255–1255](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1255-L1255) | RequireCurrentCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1135 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1135 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(p=>p.CellNo==cell.Value) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("작업할 현재 Cell 하나를 먼저 선택하세요. 전체 Cell 보기에서는 저장하지 않습니다.") |
| 1135 | if | 조건에 따라 분기합니다: if (cell is not >0&#124;&#124;!_engine.Points.Any(p=>p.CellNo==cell.Value)) |
| 1135 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("작업할 현재 Cell 하나를 먼저 선택하세요. 전체 Cell 보기에서는 저장하지 않습니다."); |
| 1136 | return | 호출자에게 값 또는 제어를 반환합니다: return cell.Value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireCurrentCell"]
 N0["L1135 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IdleTransitionPreview` · L1139–1145

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1139–1145](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1139-L1145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1114–1114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1114-L1114) | IdleTransitionPreview | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1154–1154](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1154-L1154) | IdleTransitionPreview | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1207–1207](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1207-L1207) | IdleTransitionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1141 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 1142 | preview.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 1142 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 1143 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1144 | preview.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:928 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 1141 | local-declaration | 지역 변수를 선언합니다: var preview=new CManualInspectionWorkspace(); |
| 1141 | variable-initializer | 변수의 초기값을 지정합니다: preview=new CManualInspectionWorkspace() |
| 1142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |
| 1142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.RestoreSession(_engine.CaptureSession(),_engine.Context!,_engine.Points,_engine.ActiveOffsets,_source!.FieldEvaluator, _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal)) |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.ReleaseIncompleteOperation("명시 수동 작업 전환 사전검증") |
| 1144 | return | 호출자에게 값 또는 제어를 반환합니다: return preview; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CopyReference` · L1147–1172

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1147–1172](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1147-L1172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.CopyReference(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:545–545](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L545-L545) | CopyReference | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1149 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 1150 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1150 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1154 | IdleTransitionPreview | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1139 |
| 1155 | sandbox.CanCopyMeasurementReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyMeasurementReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:878 |
| 1155 | sandbox.PreviewMeasurementReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:887 |
| 1156 | sandbox.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 1157 | _engine.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:928 |
| 1159 | _engine.CanCopyMeasurementReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyMeasurementReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:878 |
| 1161 | _engine.PreviewMeasurementReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:887 |
| 1162 | _engine.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:903 |
| 1168 | _engine.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 1169 | _engine.ConfirmMeasurementReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmMeasurementReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:847 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1149 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(request.Reason) |
| 1150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("대표 복사 사유를 입력하세요.") |
| 1150 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(request.Reason)) |
| 1150 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("대표 복사 사유를 입력하세요."); |
| 1151 | local-declaration | 지역 변수를 선언합니다: var reference=request.ReferenceKey ?? ""; |
| 1151 | variable-initializer | 변수의 초기값을 지정합니다: reference=request.ReferenceKey ?? "" |
| 1152 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 1154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IdleTransitionPreview() |
| 1154 | local-declaration | 지역 변수를 선언합니다: var sandbox=IdleTransitionPreview(); |
| 1154 | variable-initializer | 변수의 초기값을 지정합니다: sandbox=IdleTransitionPreview() |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.CanCopyMeasurementReferenceState(reference) |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.PreviewMeasurementReferenceStateCopy(reference,request.Keys) |
| 1155 | if | 조건에 따라 분기합니다: if (sandbox.CanCopyMeasurementReferenceState(reference)) |
| 1156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sandbox.PreviewMeasurementReferenceCopy(reference,request.Keys) |
| 1156 | else | 앞 조건이 거짓인 경로입니다: else |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ReleaseIncompleteOperation("명시 대표 복사 요청으로 미완료 작업 전환") |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CanCopyMeasurementReferenceState(reference) |
| 1159 | if | 조건에 따라 분기합니다: if (_engine.CanCopyMeasurementReferenceState(reference)) |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReferenceStateCopy(reference,request.Keys) |
| 1161 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewMeasurementReferenceStateCopy(reference,request.Keys); |
| 1161 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewMeasurementReferenceStateCopy(reference,request.Keys) |
| 1162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ConfirmReferenceStateCopy(preview,request.Keys,request.Reason) |
| 1163 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 1164 | assignment | 값을 대상에 대입합니다: _status=$"{preview.Targets.Count:N0}점에 대표의 {preview.Judge} 빈 상태를 반영했습니다. 실제 모델 Offset·원측정·파일은 유지합니다." |
| 1166 | else | 앞 조건이 거짓인 경로입니다: else |
| 1168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReferenceCopy(reference,request.Keys) |
| 1168 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewMeasurementReferenceCopy(reference,request.Keys); |
| 1168 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewMeasurementReferenceCopy(reference,request.Keys) |
| 1169 | assignment | 값을 대상에 대입합니다: _allowManual=true |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ConfirmMeasurementReferenceCopy(preview,request.Keys,request.Reason) |
| 1170 | assignment | 값을 대상에 대입합니다: _status=$"대표 측정편차·판정 {preview.Targets.Count:N0}점 복사 · 아직 CSV에 저장하지 않았습니다. 현재 Cell 일괄 보정으로 반영하세요. 원측정은 보존합니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CopyReference"]
 N0["L1150 if"]
 M -->|포함| N0
 N1["L1152 if"]
 M -->|포함| N1
 N2["L1155 if"]
 N1 -->|포함| N2
 N3["L1156 else"]
 N2 -->|포함| N3
 N4["L1159 if"]
 M -->|포함| N4
 N5["L1166 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StageOffsetValue` · L1174–1198

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1174–1198](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1174-L1198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StageOffsetValue(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:549–549](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L549-L549) | StageOffsetValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1176 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 1177 | RequireCurrentCell | resolved | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1133 |
| 1178 | request.Keys.Distinct(StringComparer.Ordinal).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1178 | request.Keys.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1179 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1180 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 1181 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1182 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1182 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1183 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1185 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 1186 | _engine.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1190 | _engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1190 | _engine.ActiveInitializedOffsetKeys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1191 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1191 | request.Reason.Trim | resolved | string string.Trim() |
| 1192 | _engine.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:630 |
| 1193 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1194 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 1197 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1176 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireCurrentCell(request.CurrentCellNo) |
| 1177 | local-declaration | 지역 변수를 선언합니다: var cell=RequireCurrentCell(request.CurrentCellNo); |
| 1177 | variable-initializer | 변수의 초기값을 지정합니다: cell=RequireCurrentCell(request.CurrentCellNo) |
| 1178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal).ToArray() |
| 1178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal) |
| 1178 | local-declaration | 지역 변수를 선언합니다: var keys=request.Keys.Distinct(StringComparer.Ordinal).ToArray(); |
| 1178 | variable-initializer | 변수의 초기값을 지정합니다: keys=request.Keys.Distinct(StringComparer.Ordinal).ToArray() |
| 1179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset을 수정할 Shot 한 점을 선택하세요.") |
| 1179 | if | 조건에 따라 분기합니다: if (keys.Length!=1) |
| 1179 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset을 수정할 Shot 한 점을 선택하세요."); |
| 1180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(keys[0]) |
| 1180 | local-declaration | 지역 변수를 선언합니다: var point=_engine.GetPoint(keys[0]); |
| 1180 | variable-initializer | 변수의 초기값을 지정합니다: point=_engine.GetPoint(keys[0]) |
| 1181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell의 유효한 Shot을 선택하세요.") |
| 1181 | if | 조건에 따라 분기합니다: if (point.CellNo!=cell&#124;&#124;point.Masked) |
| 1181 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell의 유효한 Shot을 선택하세요."); |
| 1182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 1182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 1182 | if | 조건에 따라 분기합니다: if (request.OffsetXUm is not double x&#124;&#124;request.OffsetYUm is not double y&#124;&#124;!double.IsFinite(x)&#124;&#124;!double.IsFinite(y)) |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("최종 Offset X/Y를 유효한 숫자로 입력하세요.") |
| 1183 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("최종 Offset X/Y를 유효한 숫자로 입력하세요."); |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(x,y) |
| 1185 | local-declaration | 지역 변수를 선언합니다: var final=new ST_MANUAL_OFFSET(x,y); |
| 1185 | variable-initializer | 변수의 초기값을 지정합니다: final=new ST_MANUAL_OFFSET(x,y) |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.ToDictionary( p=>p.Key, p=>p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key], StringComparer.Ordinal) |
| 1186 | local-declaration | 지역 변수를 선언합니다: var values=_engine.Points.ToDictionary( p=>p.Key, p=>p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key], StringComparer.Ordinal); |
| 1186 | variable-initializer | 변수의 초기값을 지정합니다: values=_engine.Points.ToDictionary( p=>p.Key, p=>p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key], StringComparer.Ordinal) |
| 1188 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.OffsetKey==point.OffsetKey?final:_engine.ActiveOffsets[p.Key] |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey) |
| 1190 | local-declaration | 지역 변수를 선언합니다: var initialized=_engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 1190 | variable-initializer | 변수의 초기값을 지정합니다: initialized=_engine.ActiveInitializedOffsetKeys.Where(key=>key!=point.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(request.Reason) |
| 1191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Reason.Trim() |
| 1191 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(request.Reason)?"사용자 선택 Shot 절대 Offset 편집":request.Reason.Trim() |
| 1191 | local-declaration | 지역 변수를 선언합니다: var reason=string.IsNullOrWhiteSpace(request.Reason)?"사용자 선택 Shot 절대 Offset 편집":request.Reason.Trim(); |
| 1191 | variable-initializer | 변수의 초기값을 지정합니다: reason=string.IsNullOrWhiteSpace(request.Reason)?"사용자 선택 Shot 절대 Offset 편집":request.Reason.Trim() |
| 1192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildScopedOffsetReplacementCandidate(cell,values,initialized,reason,false,"OFFSET_EDIT", new HashSet<string>([point.OffsetKey],StringComparer.Ordinal)) |
| 1193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>([point.OffsetKey],StringComparer.Ordinal) |
| 1194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 1194 | local-declaration | 지역 변수를 선언합니다: var check=_engine.ValidateCandidate(false); |
| 1194 | variable-initializer | 변수의 초기값을 지정합니다: check=_engine.ValidateCandidate(false) |
| 1195 | assignment | 값을 대상에 대입합니다: _status=check.Ok ? $"{point.Key}의 최종 Offset을 Cell #{cell} Draft로 열었습니다. SAVE OFFSET으로 저장하세요." : "Offset Draft 검증 확인 필요: "+string.Join("\n",check.Errors) |
| 1195 | conditional-expression | 조건에 따라 결과식을 선택합니다: check.Ok ? $"{point.Key}의 최종 Offset을 Cell #{cell} Draft로 열었습니다. SAVE OFFSET으로 저장하세요." : "Offset Draft 검증 확인 필요: "+string.Join("\n",check.Errors) |
| 1197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",check.Errors) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StageOffsetValue"]
 N0["L1179 if"]
 M -->|포함| N0
 N1["L1181 if"]
 M -->|포함| N1
 N2["L1182 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ForceMeasurement` · L1200–1213

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1200–1213](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1200-L1213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ForceMeasurement(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:547–547](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L547-L547) | ForceMeasurement | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1202 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 1203 | request.Keys.Select(_engine.GetPoint).Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1203 | request.Keys.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1204 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1207 | IdleTransitionPreview | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Drilling.UI.Menu.Menus.CManualInspectionController.IdleTransitionPreview() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1139 |
| 1207 | preview.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 1208 | _engine.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:928 |
| 1210 | _engine.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 1212 | request.Keys.Distinct(StringComparer.Ordinal).Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 1212 | request.Keys.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1202 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Select(_engine.GetPoint).Any(p=>!p.HasFiniteError&#124;&#124;p.IsMeasurementOffsetInitialized&#124;&#124;p.IsMeasurementStateCleared) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Select(_engine.GetPoint) |
| 1203 | if | 조건에 따라 분기합니다: if (request.ForcedXUm is null&&request.ForcedYUm is null&&request.Keys.Select(_engine.GetPoint).Any(p=>!p.HasFiniteError&#124;&#124;p.IsMeasurementOffsetInitialized&#124;&#124;p.IsMeasurementStateCleared)) |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 측정편차가 없습니다. 편차 X/Y를 직접 입력하세요. 기존 저장 Offset을 편차로 승인하지 않습니다.") |
| 1204 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 측정편차가 없습니다. 편차 X/Y를 직접 입력하세요. 기존 저장 Offset을 편차로 승인하지 않습니다."); |
| 1205 | if | 조건에 따라 분기합니다: if (_engine.HasIncompleteMeasurements) |
| 1207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IdleTransitionPreview() |
| 1207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.RecordMeasurementOperatorResults(request.Keys,request.ForcedXUm,request.ForcedYUm,request.Reason) |
| 1207 | local-declaration | 지역 변수를 선언합니다: var preview=IdleTransitionPreview(); |
| 1207 | variable-initializer | 변수의 초기값을 지정합니다: preview=IdleTransitionPreview() |
| 1208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ReleaseIncompleteOperation("명시 수동 측정 완료 요청으로 미완료 작업 전환") |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RecordMeasurementOperatorResults(request.Keys,request.ForcedXUm,request.ForcedYUm,request.Reason) |
| 1211 | assignment | 값을 대상에 대입합니다: _allowManual=true |
| 1212 | assignment | 값을 대상에 대입합니다: _status=$"{request.Keys.Distinct(StringComparer.Ordinal).Count():N0}점 수동 OK 완료 · 원측정 보존 · 현재 Cell 일괄 보정에서 검사 후 저장" |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal).Count() |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Distinct(StringComparer.Ordinal) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ForceMeasurement"]
 N0["L1203 if"]
 M -->|포함| N0
 N1["L1205 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkApply` · L1215–1248

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1215–1248](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1215-L1248)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.BulkApply(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:526–526](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L526-L526) | BulkApply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:531–531](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L531-L531) | BulkApply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:535–535](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L535-L535) | BulkApply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:536–536](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L536-L536) | BulkApply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1219 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1221 | requestedCells.Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 1221 | requestedCells.Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 1221 | requestedCells.Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1222 | cells.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1222 | cells.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1222 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1223 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1224 | request.CellNos.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1225 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1226 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 1227 | cells.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1227 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1228 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1229 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1229 | cells.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 1232 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1233 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 1234 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1234 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1235 | Apply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1305 |
| 1238 | cells.ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1239 | _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1239 | _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1239 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1239 | scopeCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1240 | _engine.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 1241 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1242 | _engine.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 1243 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 1244 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1244 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1246 | Apply | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1305 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell 범위가 유효하지 않습니다.") |
| 1219 | if | 조건에 따라 분기합니다: if (request.CurrentCellNo is <0) |
| 1219 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell 범위가 유효하지 않습니다."); |
| 1220 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.CurrentCellNo is >0?new[]{request.CurrentCellNo.Value}:request.CellNos |
| 1220 | local-declaration | 지역 변수를 선언합니다: IEnumerable<int> requestedCells=request.CurrentCellNo is >0?new[]{request.CurrentCellNo.Value}:request.CellNos; |
| 1220 | variable-initializer | 변수의 초기값을 지정합니다: requestedCells=request.CurrentCellNo is >0?new[]{request.CurrentCellNo.Value}:request.CellNos |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedCells.Distinct().Order().ToArray() |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedCells.Distinct().Order() |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedCells.Distinct() |
| 1221 | local-declaration | 지역 변수를 선언합니다: var cells=requestedCells.Distinct().Order().ToArray(); |
| 1221 | variable-initializer | 변수의 초기값을 지정합니다: cells=requestedCells.Distinct().Order().ToArray() |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Any(cell=>cell<=0) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell)) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(point=>point.CellNo==cell) |
| 1222 | if | 조건에 따라 분기합니다: if (cells.Length==0&#124;&#124;cells.Any(cell=>cell<=0)&#124;&#124;cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell))) |
| 1223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("일괄 보정할 Cell을 선택하세요. 전체 Cell 보기에서는 선택한 Cell들만 저장합니다.") |
| 1223 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("일괄 보정할 Cell을 선택하세요. 전체 Cell 보기에서는 선택한 Cell들만 저장합니다."); |
| 1224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.CellNos.Any(cell=>cell!=request.CurrentCellNo.Value) |
| 1224 | if | 조건에 따라 분기합니다: if (request.CurrentCellNo is >0&&request.CellNos.Any(cell=>cell!=request.CurrentCellNo.Value)) |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("열린 Cell과 선택 Cell 범위가 다릅니다. 대상을 다시 확인하세요.") |
| 1225 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("열린 Cell과 선택 Cell 범위가 다릅니다. 대상을 다시 확인하세요."); |
| 1226 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell)) |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(point=>point.CellNo==cell) |
| 1227 | if | 조건에 따라 분기합니다: if (cells.Any(cell=>!_engine.Points.Any(point=>point.CellNo==cell))) |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 모델의 Cell 범위가 바뀌었습니다. 다시 선택하세요.") |
| 1228 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 모델의 Cell 범위가 바뀌었습니다. 다시 선택하세요."); |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ",cells.Select(cell=>$"#{cell}")) |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Select(cell=>$"#{cell}") |
| 1229 | local-declaration | 지역 변수를 선언합니다: var scope=string.Join(", ",cells.Select(cell=>$"#{cell}")); |
| 1229 | variable-initializer | 변수의 초기값을 지정합니다: scope=string.Join(", ",cells.Select(cell=>$"#{cell}")) |
| 1230 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("미저장 Offset 파일은 해당 Cell 하나만 저장하세요. 편집 중인 범위를 다른 Cell로 확대하지 않습니다.") |
| 1232 | if | 조건에 따라 분기합니다: if (cells.Length!=1&#124;&#124;_engine.Candidate!.ReplacementCellNo!=cells[0]) |
| 1232 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("미저장 Offset 파일은 해당 Cell 하나만 저장하세요. 편집 중인 범위를 다른 Cell로 확대하지 않습니다."); |
| 1233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 1233 | local-declaration | 지역 변수를 선언합니다: var editCheck=_engine.ValidateCandidate(false); |
| 1233 | variable-initializer | 변수의 초기값을 지정합니다: editCheck=_engine.ValidateCandidate(false) |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Cell의 Offset을 저장하지 않았습니다.\n"+string.Join("\n",editCheck.Errors)) |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",editCheck.Errors) |
| 1234 | if | 조건에 따라 분기합니다: if (!editCheck.Ok) |
| 1234 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Cell의 Offset을 저장하지 않았습니다.\n"+string.Join("\n",editCheck.Errors)); |
| 1235 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 1235 | await | 비동기 완료를 기다립니다: await Apply(token,sourceVerified:true) |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(token,sourceVerified:true) |
| 1236 | assignment | 값을 대상에 대입합니다: _status=$"Cell {scope} 작업 Offset 저장 · 다른 Cell·보호 Offset 보존"+SaveConfirmationSuffix |
| 1236 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.ToHashSet() |
| 1238 | local-declaration | 지역 변수를 선언합니다: var scopeCells=cells.ToHashSet(); |
| 1238 | variable-initializer | 변수의 초기값을 지정합니다: scopeCells=cells.ToHashSet() |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray() |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(p=>scopeCells.Contains(p.CellNo)) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scopeCells.Contains(p.CellNo) |
| 1239 | local-declaration | 지역 변수를 선언합니다: var cellKeys=_engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray(); |
| 1239 | variable-initializer | 변수의 초기값을 지정합니다: cellKeys=_engine.Points.Where(p=>scopeCells.Contains(p.CellNo)).Select(p=>p.Key).ToArray() |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReplacement(cellKeys) |
| 1240 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewMeasurementReplacement(cellKeys); |
| 1240 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewMeasurementReplacement(cellKeys) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Cell {scope}에 일괄 보정할 결과가 없습니다. NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 수치한계 {preview.ExcludedNumeric:N0} / 이미 누적됨 {pr… |
| 1241 | if | 조건에 따라 분기합니다: if (preview.Keys.Count==0) |
| 1241 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Cell {scope}에 일괄 보정할 결과가 없습니다. NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 수치한계 {preview.ExcludedNumeric:N0} / 이미 누적됨 {previe |
| 1242 | assignment | 값을 대상에 대입합니다: _allowManual=preview.ManualCount>0 |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildMeasurementReplacementCandidate(preview.Keys) |
| 1243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(_allowManual) |
| 1243 | local-declaration | 지역 변수를 선언합니다: var validation=_engine.ValidateCandidate(_allowManual); |
| 1243 | variable-initializer | 변수의 초기값을 지정합니다: validation=_engine.ValidateCandidate(_allowManual) |
| 1244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("일괄 보정을 저장하지 않았습니다.\n"+string.Join("\n",validation.Errors)) |
| 1244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",validation.Errors) |
| 1244 | if | 조건에 따라 분기합니다: if (!validation.Ok) |
| 1244 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("일괄 보정을 저장하지 않았습니다.\n"+string.Join("\n",validation.Errors)); |
| 1246 | await | 비동기 완료를 기다립니다: await Apply(token, sourceVerified: true) |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(token, sourceVerified: true) |
| 1247 | assignment | 값을 대상에 대입합니다: _status=$"Cell {scope} 일괄 보정 {preview.Keys.Count:N0}점 저장 · NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 수치한계 {preview.ExcludedNumeric:N0} / 이미 누적됨 {preview.Excluded |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BulkApply"]
 N0["L1219 if"]
 M -->|포함| N0
 N1["L1222 if"]
 M -->|포함| N1
 N2["L1224 if"]
 M -->|포함| N2
 N3["L1227 if"]
 M -->|포함| N3
 N4["L1230 if"]
 M -->|포함| N4
 N5["L1232 if"]
 N4 -->|포함| N5
 N6["L1234 if"]
 N4 -->|포함| N6
 N7["L1241 if"]
 M -->|포함| N7
 N8["L1244 if"]
 M -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RecalculateResultOffsets` · L1250–1295

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1250–1295](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1250-L1295)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RecalculateResultOffsets(Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| mode | Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:538–538](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L538-L538) | RecalculateResultOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:540–540](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L540-L540) | RecalculateResultOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1253 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1254 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1255 | RequireCurrentCell | resolved | int Drilling.UI.Menu.Menus.CManualInspectionController.RequireCurrentCell(int?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1133 |
| 1256 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 1257 | _engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1257 | _engine.Points.Where(point=>point.CellNo==cell).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1257 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1258 | _source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet | unresolved | None |
| 1258 | _source.ImportedResults.Keys .Where | unresolved | None |
| 1259 | _engine.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1261 | _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1261 | _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1261 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1262 | originalResultKeys.Contains | unresolved | None |
| 1262 | HasNewOutsideObservation | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewOutsideObservation(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1301 |
| 1266 | _engine.BuildFineResultRecalculationCandidate | candidate | OverloadResolutionFailure |
| 1267 | candidate.Rows.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Count<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1275 | _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1275 | _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1275 | _engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1275 | HasNewWorkingResult | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewWorkingResult(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1297 |
| 1277 | _engine.PreviewResultRecalculation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewResultRecalculation(System.Collections.Generic.IEnumerable<string>?, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:374 |
| 1281 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1284 | _engine.BuildResultRecalculationCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildResultRecalculationCandidate(int, System.Collections.Generic.IEnumerable<string>, Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:513 |
| 1291 | _engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 1292 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1292 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_source?.SourcePath) |
| 1253 | if | 조건에 따라 분기합니다: if (!_explicitResultView&#124;&#124;string.IsNullOrWhiteSpace(_source?.SourcePath)) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 검사 결과 파일을 여세요. 현재 Offset만 연 상태에서는 결과 재계산을 실행하지 않습니다.") |
| 1254 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 검사 결과 파일을 여세요. 현재 Offset만 연 상태에서는 결과 재계산을 실행하지 않습니다."); |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireCurrentCell(request.CurrentCellNo) |
| 1255 | local-declaration | 지역 변수를 선언합니다: var cell=RequireCurrentCell(request.CurrentCellNo); |
| 1255 | variable-initializer | 변수의 초기값을 지정합니다: cell=RequireCurrentCell(request.CurrentCellNo) |
| 1256 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray() |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key) |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell) |
| 1257 | local-declaration | 지역 변수를 선언합니다: var cellKeys=_engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray(); |
| 1257 | variable-initializer | 변수의 초기값을 지정합니다: cellKeys=_engine.Points.Where(point=>point.CellNo==cell).Select(point=>point.Key).ToArray() |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet(StringComparer.Ordinal) |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)) |
| 1258 | local-declaration | 지역 변수를 선언합니다: var originalResultKeys=_source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet(StringComparer.Ordinal); |
| 1258 | variable-initializer | 변수의 초기값을 지정합니다: originalResultKeys=_source.ImportedResults.Keys .Where(key=>_engine.Points.Any(point=>point.Key==key&&point.CellNo==cell)).ToHashSet(StringComparer.Ordinal) |
| 1259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Any(point=>point.Key==key&&point.CellNo==cell) |
| 1260 | local-declaration | 지역 변수를 선언합니다: var fineResult=_source.ResultType is "FINE" or "AUTO"; |
| 1260 | variable-initializer | 변수의 초기값을 지정합니다: fineResult=_source.ResultType is "FINE" or "AUTO" |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray() |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key) |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)) |
| 1261 | conditional-expression | 조건에 따라 결과식을 선택합니다: fineResult?_engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray():[] |
| 1261 | local-declaration | 지역 변수를 선언합니다: var extraMeasuredKeys=fineResult?_engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray():[]; |
| 1261 | variable-initializer | 변수의 초기값을 지정합니다: extraMeasuredKeys=fineResult?_engine.Points.Where(point=>point.CellNo==cell&&!point.Masked &&!originalResultKeys.Contains(point.Key)&&HasNewOutsideObservation(point)).Select(point=>point.Key).ToArray():[] |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalResultKeys.Contains(point.Key) |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasNewOutsideObservation(point) |
| 1263 | local-declaration | 지역 변수를 선언합니다: string calculationText; |
| 1263 | local-declaration | 지역 변수를 선언합니다: int appliedCount; |
| 1264 | if | 조건에 따라 분기합니다: if (fineResult&&extraMeasuredKeys.Length==0) |
| 1266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildFineResultRecalculationCandidate(cell,originalResultKeys,mode) |
| 1266 | local-declaration | 지역 변수를 선언합니다: var candidate=_engine.BuildFineResultRecalculationCandidate(cell,originalResultKeys,mode); |
| 1266 | variable-initializer | 변수의 초기값을 지정합니다: candidate=_engine.BuildFineResultRecalculationCandidate(cell,originalResultKeys,mode) |
| 1267 | assignment | 값을 대상에 대입합니다: appliedCount=candidate.Rows.Count(row=>row.Source is "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Count(row=>row.Source is "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1268 | assignment | 값을 대상에 대입합니다: calculationText=$"원래 Fine {_source.ResultLineCount:N0}줄 결과를 같은 X열 전체에 Y방향 보간 · {appliedCount:N0} Shot" |
| 1270 | else | 앞 조건이 거짓인 경로입니다: else |
| 1274 | conditional-expression | 조건에 따라 결과식을 선택합니다: fineResult ?_engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() :cellKeys |
| 1274 | local-declaration | 지역 변수를 선언합니다: var population=fineResult ?_engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() :cellKeys; |
| 1274 | variable-initializer | 변수의 초기값을 지정합니다: population=fineResult ?_engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() :cellKeys |
| 1275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key).ToArray() |
| 1275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)).Select(point=>point.Key) |
| 1275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Where(point=>point.CellNo==cell&&HasNewWorkingResult(point)) |
| 1275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasNewWorkingResult(point) |
| 1277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewResultRecalculation(population,mode) |
| 1277 | local-declaration | 지역 변수를 선언합니다: var preview=_engine.PreviewResultRecalculation(population,mode); |
| 1277 | variable-initializer | 변수의 초기값을 지정합니다: preview=_engine.PreviewResultRecalculation(population,mode) |
| 1278 | if | 조건에 따라 분기합니다: if (preview.Keys.Count==0) |
| 1280 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1280 | local-declaration | 지역 변수를 선언합니다: var action=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신"; |
| 1280 | variable-initializer | 변수의 초기값을 지정합니다: action=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Cell #{cell}에 보정값을 {action}할 OK 검사 결과가 없습니다.\n" +$"NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 이미 누적됨 {preview.ExcludedCo… |
| 1281 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Cell #{cell}에 보정값을 {action}할 OK 검사 결과가 없습니다.\n" +$"NG {preview.ExcludedNg:N0} / 미측정 {preview.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {preview.ExcludedInvalid:N0} / 이미 누적됨 {preview.ExcludedConsum |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.BuildResultRecalculationCandidate(cell,preview.Keys,mode) |
| 1285 | assignment | 값을 대상에 대입합니다: appliedCount=preview.Keys.Count |
| 1286 | assignment | 값을 대상에 대입합니다: calculationText=fineResult ?$"Fine 원래 Line 밖 추가 검사 감지 · 전체 보간 없이 새로 검사·수정한 {appliedCount:N0} Shot만 1:1 반영" :$"OK 검사 결과 {appliedCount:N0} Shot을 1:1 반영" |
| 1286 | conditional-expression | 조건에 따라 결과식을 선택합니다: fineResult ?$"Fine 원래 Line 밖 추가 검사 감지 · 전체 보간 없이 새로 검사·수정한 {appliedCount:N0} Shot만 1:1 반영" :$"OK 검사 결과 {appliedCount:N0} Shot을 1:1 반영" |
| 1290 | assignment | 값을 대상에 대입합니다: _allowManual=false |
| 1291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ValidateCandidate(false) |
| 1291 | local-declaration | 지역 변수를 선언합니다: var validation=_engine.ValidateCandidate(false); |
| 1291 | variable-initializer | 변수의 초기값을 지정합니다: validation=_engine.ValidateCandidate(false) |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("검사 결과 보정값 미리보기를 만들지 못했습니다.\n"+string.Join("\n",validation.Errors)) |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n",validation.Errors) |
| 1292 | if | 조건에 따라 분기합니다: if (!validation.Ok) |
| 1292 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("검사 결과 보정값 미리보기를 만들지 못했습니다.\n"+string.Join("\n",validation.Errors)); |
| 1293 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1293 | local-declaration | 지역 변수를 선언합니다: var modeText=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신"; |
| 1293 | variable-initializer | 변수의 초기값을 지정합니다: modeText=mode==EN_MANUAL_RESULT_OFFSET_MODE.Accumulate?"누적":"갱신" |
| 1294 | assignment | 값을 대상에 대입합니다: _status=$"Cell #{cell} 보정값 재계산 및 {modeText} 미리보기 완료 · {calculationText} · 아직 저장되지 않음" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RecalculateResultOffsets"]
 N0["L1253 if"]
 M -->|포함| N0
 N1["L1264 if"]
 M -->|포함| N1
 N2["L1270 else"]
 N1 -->|포함| N2
 N3["L1278 if"]
 N2 -->|포함| N3
 N4["L1292 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasNewWorkingResult` · L1297–1299

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1297–1299](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1297-L1299)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewWorkingResult(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1275–1275](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1275-L1275) | HasNewWorkingResult | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasNewOutsideObservation` · L1301–1303

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1301–1303](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1301-L1303)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.HasNewOutsideObservation(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1262–1262](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1262-L1262) | HasNewOutsideObservation | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L1305–1350

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1305–1350](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1305-L1350)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Apply(System.Threading.CancellationToken, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |
| sourceVerified | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:452–452](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L452-L452) | Apply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1235–1235](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1235-L1235) | Apply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1246–1246](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1246-L1246) | Apply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1307 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 1308 | _engine.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 1312 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 1312 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635 |
| 1312 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 1313 | snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1313 | snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 1313 | snapshot.Rows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1315 | _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1315 | _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1315 | _engine.Revisions.Last | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Last<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, bool>) |
| 1315 | changedShots.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1316 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string Kind, string RecipeId, string RunId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys, System.Collections.Generic.IReadOnlyList<int> InitializationCellNos, string? InputResultPath, string? OffsetEditBaseRevision, bool IsMeasurementReplacement, int? ReplacementCellNo, System.Collections.Generic.IEnumerable<<anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>> FileObservations, System.Linq.IOrderedEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> Tokens>>(<anonymous type: string Kind, string RecipeId, string RunId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys, System.Collections.Generic.IReadOnlyList<int> InitializationCellNos, string? InputResultPath, string? OffsetEditBaseRevision, bool IsMeasurementReplacement, int? ReplacementCellNo, System.Collections.Generic.IEnumerable<<anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>> FileObservations, System.Linq.IOrderedEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> Tokens>, System.Text.Json.JsonSerializerOptions?) |
| 1321 | snapshot.Rows.Where(r=>_engine.GetPoint(r.Key).AdoptedFileMeasurement is not null) .Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Receipt>>) |
| 1321 | snapshot.Rows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1321 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 1322 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 1323 | snapshot.Rows.Select(r => new { r.Key, r.MeasurementToken, r.Source, r.ReferenceKey, r.Reason, r.Final, OperatorResult=_engine.GetPoint(r.Key).OperatorResult, // A representative can be remeasured after the copy. Audit the raw captured by // that copy, not a newer raw currently displayed at the same reference key. ReferenceRaw = r.Source == "MANUAL… | resolved | System.Linq.IOrderedEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> System.Collections.Generic.IEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>>.OrderBy<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>, string>(System.Func<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>, string>) |
| 1323 | snapshot.Rows.Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, <anonymous type: string Key, string MeasurementToken, string Source, string ReferenceKey, string Reason, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Final, Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? OperatorResult, string? ReferenceRaw>>) |
| 1324 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 1327 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 1330 | _backend.SaveCumulativeAsync | candidate | OverloadResolutionFailure |
| 1332 | _backend.SaveAsync | candidate | OverloadResolutionFailure |
| 1333 | _engine.CommitApplied | candidate | OverloadResolutionFailure |
| 1337 | snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1337 | snapshot.Rows.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 1341 | _engine.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1341 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1342 | _source.Points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1342 | _source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1343 | _source.AppliedOffsetKeys.Concat(_source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key)).ToHashSet | unresolved | None |
| 1343 | _source.AppliedOffsetKeys.Concat | unresolved | None |
| 1343 | _source.Points.Where(p => written.Contains(p.OffsetKey)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1343 | _source.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1343 | written.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1345 | BeginSaveConfirmation | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:255 |
| 1346 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |
| 1349 | _engine.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1307 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1307 | if | 조건에 따라 분기합니다: if (!sourceVerified) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CreateApplySnapshot(_allowManual) |
| 1308 | local-declaration | 지역 변수를 선언합니다: var snapshot = _engine.CreateApplySnapshot(_allowManual); |
| 1308 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = _engine.CreateApplySnapshot(_allowManual) |
| 1309 | local-declaration | 지역 변수를 선언합니다: var committed=false; |
| 1309 | variable-initializer | 변수의 초기값을 지정합니다: committed=false |
| 1310 | try | 예외 처리 범위입니다: try |
| 1312 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("SAVING","보정값을 저장하는 중",publish:false) |
| 1312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP") |
| 1313 | local-declaration | 지역 변수를 선언합니다: var changedShots=snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 1313 | variable-initializer | 변수의 초기값을 지정합니다: changedShots=snapshot.Rows.Where(row=>row.Source!="OFFSET_KEEP").Select(row=>row.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1314 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? snapshot.InitializedOffsetKeys : _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray() |
| 1314 | local-declaration | 지역 변수를 선언합니다: var initialized=snapshot.IsOffsetReplacement ? snapshot.InitializedOffsetKeys : _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray(); |
| 1314 | variable-initializer | 변수의 초기값을 지정합니다: initialized=snapshot.IsOffsetReplacement ? snapshot.InitializedOffsetKeys : _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray() |
| 1315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)).ToArray() |
| 1315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId).InitializedOffsetKeys.Where(k=>!changedShots.Contains(k)) |
| 1315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Last(r=>r.Id==_engine.Context!.RevisionId) |
| 1315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: changedShots.Contains(k) |
| 1316 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION" |
| 1316 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE" |
| 1316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { Kind = snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION", snapshot.RecipeId, snapshot.RunId, InitializedOff… |
| 1316 | local-declaration | 지역 변수를 선언합니다: var identity = JsonSerializer.Serialize(new { Kind = snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION", snapshot.RecipeId, snapshot.RunId, Initializ |
| 1316 | variable-initializer | 변수의 초기값을 지정합니다: identity = JsonSerializer.Serialize(new { Kind = snapshot.IsOffsetReplacement ? snapshot.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_BUNDLE_REPLACE":"MANUAL_INSPECTION", snapshot.RecipeId, snapshot.RunId, InitializedOf |
| 1319 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? snapshot.BaseRevisionId : null |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(r=>_engine.GetPoint(r.Key).AdoptedFileMeasurement is not null) |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Where(r=>_engine.GetPoint(r.Key).AdoptedFileMeasurement is not null) .Select(r=>new { r.Key,Receipt=_engine.GetPoint(r.Key).AdoptedFileMeasurement }) |
| 1322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r => new { r.Key, r.MeasurementToken, r.Source, r.ReferenceKey, r.Reason, r.Final, OperatorResult=_engine.GetPoint(r.Key).OperatorResult, // A representative can be remeasured after the copy. Audit t… |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r => new { r.Key, r.MeasurementToken, r.Source, r.ReferenceKey, r.Reason, r.Final, OperatorResult=_engine.GetPoint(r.Key).OperatorResult, // A representative can be remeasured after the copy. Audit t… |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(r.Key) |
| 1327 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Source == "MANUAL" ? _engine.GetPoint(r.Key).ProxySource?.ReferenceMeasurementToken : r.MeasurementToken |
| 1329 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot.Replacement |
| 1329 | local-declaration | 지역 변수를 선언합니다: var revision = snapshot.IsOffsetReplacement ? await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snaps |
| 1329 | variable-initializer | 변수의 초기값을 지정합니다: revision = snapshot.IsOffsetReplacement ? await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot. |
| 1330 | await | 비동기 완료를 기다립니다: await _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue,token,snapshot. |
| 1330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.SaveCumulativeAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, snapshot.InitializeAllReviewRows &#124;&#124; !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue,token,snaps… |
| 1332 | await | 비동기 완료를 기다립니다: await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, token, snapshot.ConsumedMeasurements) |
| 1332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, identity, snapshot.Rows, token, snapshot.ConsumedMeasurements) |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CommitApplied(snapshot, revision, "Manual Inspection 검증된 보정 적용", _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null) |
| 1334 | conditional-expression | 조건에 따라 결과식을 선택합니다: _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null |
| 1335 | assignment | 값을 대상에 대입합니다: committed=true |
| 1336 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement ? changedShots : snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1336 | local-declaration | 지역 변수를 선언합니다: var written = snapshot.IsOffsetReplacement ? changedShots : snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 1336 | variable-initializer | 변수의 초기값을 지정합니다: written = snapshot.IsOffsetReplacement ? changedShots : snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r=>r.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Rows.Select(r=>r.OffsetKey) |
| 1338 | assignment | 값을 대상에 대입합니다: _source = _source! with { Context = _engine.Context!, Values = _engine.ActiveOffsets, Points=_engine.Points.ToArray(),StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal), AppliedOffset |
| 1340 | assignment | 값을 대상에 대입합니다: Context = _engine.Context! |
| 1340 | assignment | 값을 대상에 대입합니다: Values = _engine.ActiveOffsets |
| 1341 | assignment | 값을 대상에 대입합니다: Points=_engine.Points.ToArray() |
| 1341 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.ToArray() |
| 1341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) |
| 1342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p.Key) |
| 1342 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys = snapshot.IsOffsetReplacement && !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue &#124;&#124; snapshot.InitializeAllReviewRows ? _source.Points.Select(p=>p.Key).ToHashSet(StringComparer.O |
| 1342 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.IsOffsetReplacement && !snapshot.IsMeasurementOffsetInitialization&&!snapshot.ReplacementCellNo.HasValue &#124;&#124; snapshot.InitializeAllReviewRows ? _source.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) : _source.Ap |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.AppliedOffsetKeys.Concat(_source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key)).ToHashSet(StringComparer.Ordinal) |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.AppliedOffsetKeys.Concat(_source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key)) |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Where(p => written.Contains(p.OffsetKey)).Select(p => p.Key) |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Where(p => written.Contains(p.OffsetKey)) |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: written.Contains(p.OffsetKey) |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginSaveConfirmation() |
| 1346 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(CancellationToken.None,true) |
| 1346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(CancellationToken.None,true) |
| 1347 | assignment | 값을 대상에 대입합니다: _status = "모델 통합 Offset 저장 완료 · 보호 Offset·기존 파일/원측정 이력 보존"+SaveConfirmationSuffix |
| 1349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.AbortApply(snapshot) |
| 1349 | catch | 지정 예외를 처리합니다: catch  |
| 1349 | if | 조건에 따라 분기합니다: if (!committed) |
| 1349 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Apply"]
 N0["L1307 if"]
 M -->|포함| N0
 N1["L1310 try"]
 M -->|포함| N1
 N2["L1349 catch"]
 N1 -->|포함| N2
 N3["L1349 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Restore` · L1352–1373

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1352–1373](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1352-L1373)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Restore(System.Threading.CancellationToken, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |
| redo | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:542–542](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L542-L542) | Restore | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:543–543](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L543-L543) | Restore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1354 | Current | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.Current(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:923 |
| 1354 | _engine.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 1354 | _engine.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 1358 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 1358 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635 |
| 1358 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |
| 1359 | _backend.SaveAsync | candidate | OverloadResolutionFailure |
| 1360 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string Kind, string RecipeId, string RunId, string BaseRevisionId, string RestoreTargetRevisionId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys>>(<anonymous type: string Kind, string RecipeId, string RunId, string BaseRevisionId, string RestoreTargetRevisionId, System.Collections.Generic.IReadOnlyList<string> InitializedOffsetKeys, System.Collections.Generic.IReadOnlyList<string> InitializationOffsetKeys>, System.Text.Json.JsonSerializerOptions?) |
| 1362 | _engine.CommitRestored | candidate | OverloadResolutionFailure |
| 1365 | _engine.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1366 | _engine.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1367 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1583 |
| 1368 | BeginSaveConfirmation | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.BeginSaveConfirmation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:255 |
| 1369 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |
| 1372 | _engine.AbortRestore | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortRestore(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1298 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1354 | await | 비동기 완료를 기다립니다: await Current(token) |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current(token) |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CreateRestoreNextSnapshot() |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CreateRestorePreviousSnapshot() |
| 1354 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?_engine.CreateRestoreNextSnapshot():_engine.CreateRestorePreviousSnapshot() |
| 1354 | local-declaration | 지역 변수를 선언합니다: var snapshot = redo?_engine.CreateRestoreNextSnapshot():_engine.CreateRestorePreviousSnapshot(); |
| 1354 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = redo?_engine.CreateRestoreNextSnapshot():_engine.CreateRestorePreviousSnapshot() |
| 1355 | local-declaration | 지역 변수를 선언합니다: var committed=false; |
| 1355 | variable-initializer | 변수의 초기값을 지정합니다: committed=false |
| 1356 | try | 예외 처리 범위입니다: try |
| 1358 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("SAVING","저장 보정값을 복원하는 중",publish:false) |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: true) |
| 1359 | await | 비동기 완료를 기다립니다: await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snapshot.Initial |
| 1359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snapshot.Ini… |
| 1359 | local-declaration | 지역 변수를 선언합니다: var revision = await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, s |
| 1359 | variable-initializer | 변수의 초기값을 지정합니다: revision = await _backend.SaveAsync(_source!, snapshot.ValuesByPointKey, JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snaps |
| 1360 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?"REDO":"UNDO" |
| 1360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { Kind = redo?"REDO":"UNDO", snapshot.RecipeId, snapshot.RunId, snapshot.BaseRevisionId, snapshot.RestoreTargetRevisionId, snapshot.InitializedOffsetKeys,snapshot.InitializationOffsetKeys }) |
| 1362 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?"사용자 요청 · 보정 다시 적용":"사용자 요청 · 보정 되돌리기" |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CommitRestored(snapshot, revision, redo?"사용자 요청 · 보정 다시 적용":"사용자 요청 · 보정 되돌리기", _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null) |
| 1363 | conditional-expression | 조건에 따라 결과식을 선택합니다: _backend.LastSavedValues.Count > 0 ? _backend.LastSavedValues : null |
| 1364 | assignment | 값을 대상에 대입합니다: committed=true |
| 1365 | assignment | 값을 대상에 대입합니다: Context = _engine.Context! |
| 1365 | assignment | 값을 대상에 대입합니다: Values = _engine.ActiveOffsets |
| 1365 | assignment | 값을 대상에 대입합니다: Points=_engine.Points.ToArray() |
| 1365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.ToArray() |
| 1365 | assignment | 값을 대상에 대입합니다: _source = _source! with { Context = _engine.Context!, Values = _engine.ActiveOffsets,Points=_engine.Points.ToArray(), StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) } |
| 1366 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=_engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginSaveConfirmation() |
| 1369 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(CancellationToken.None,true) |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(CancellationToken.None,true) |
| 1370 | assignment | 값을 대상에 대입합니다: _status=(redo?"보정을 다시 적용했습니다.":"이전 보정으로 되돌렸습니다.")+$" 되돌리기 {_engine.UndoCount}/10 · 다시 적용 {_engine.RedoCount}회 · 원측정 이력 보존"+SaveConfirmationSuffix |
| 1370 | conditional-expression | 조건에 따라 결과식을 선택합니다: redo?"보정을 다시 적용했습니다.":"이전 보정으로 되돌렸습니다." |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.AbortRestore(snapshot) |
| 1372 | catch | 지정 예외를 처리합니다: catch  |
| 1372 | if | 조건에 따라 분기합니다: if (!committed) |
| 1372 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Restore"]
 N0["L1356 try"]
 M -->|포함| N0
 N1["L1372 catch"]
 N0 -->|포함| N1
 N2["L1372 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequestStop` · L1375–1390

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1375–1390](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1375-L1390)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L381-L381) | RequestStop | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1396–1396](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1396-L1396) | RequestStop | False |
| [tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L54-L54) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs#L12-L12) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs#L16-L16) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/PresentationCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L62-L62) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L44-L44) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L61-L61) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L92-L92) | c.RequestStop | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/SyncCases.cs#L147-L147) | c.RequestStop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1379 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 1380 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 1381 | errors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1381 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 1382 | _backend.Stop | candidate | OverloadResolutionFailure |
| 1383 | errors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1383 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |
| 1384 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1389 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 1389 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 1379 | local-declaration | 지역 변수를 선언합니다: var errors = new List<string>(); |
| 1379 | variable-initializer | 변수의 초기값을 지정합니다: errors = new List<string>() |
| 1380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 1380 | try | 예외 처리 범위입니다: try |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errors.Add("취소 전달: " + error.Message) |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("cancellation callback", error) |
| 1381 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.Stop() |
| 1382 | if | 조건에 따라 분기합니다: if (_engine.Operation?.State == EN_MANUAL_OPERATION_STATE.Running) |
| 1382 | try | 예외 처리 범위입니다: try |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errors.Add("장비 STOP: " + error.Message) |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("device STOP request", error) |
| 1383 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1384 | assignment | 값을 대상에 대입합니다: _stopRequestError = string.Join(" / ", errors) |
| 1384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" / ", errors) |
| 1384 | if | 조건에 따라 분기합니다: if (errors.Count > 0) |
| 1385 | assignment | 값을 대상에 대입합니다: _status = "STOP 요청 · 이동/측정 정리 완료를 기다립니다." + (_stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "") |
| 1386 | conditional-expression | 조건에 따라 결과식을 선택합니다: _stopRequestError.Length > 0 ? "\nSTOP 요청 확인 필요 · " + _stopRequestError : "" |
| 1389 | assignment | 값을 대상에 대입합니다: _message = _status |
| 1389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(IsBusy?"STOPPING":"IDLE",IsBusy?"중지 요청 · 정리 완료를 기다리는 중":"",publish:false) |
| 1389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 1389 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsBusy?"STOPPING":"IDLE" |
| 1389 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsBusy?"중지 요청 · 정리 완료를 기다리는 중":"" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequestStop"]
 N0["L1380 try"]
 M -->|포함| N0
 N1["L1381 catch"]
 N0 -->|포함| N1
 N2["L1382 if"]
 N3 -->|포함| N2
 N3["L1382 try"]
 M -->|포함| N3
 N4["L1383 catch"]
 N3 -->|포함| N4
 N5["L1384 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopAsync` · L1391–1398

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1391–1398](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1391-L1398)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:2767–2767](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2767-L2767) | ManualInspection.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L110-L110) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L133-L133) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/HardeningCases.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L146-L146) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L53-L53) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs#L52-L52) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/PresentationCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L66-L66) | c.StopAsync | False |
| [tests/ManualInspection/ControllerHarness/Program.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/Program.cs#L61-L61) | c.StopAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1396 | RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1375 |
| 1397 | cleanup.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 1397 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1393 | if | 조건에 따라 분기합니다: if (!IsBusy) |
| 1393 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1394 | local-declaration | 지역 변수를 선언합니다: var waitForCleanup = _waitForControlStop &#124;&#124; _engine.IsBusy &#124;&#124; _sessionWriteInProgress; |
| 1394 | variable-initializer | 변수의 초기값을 지정합니다: waitForCleanup = _waitForControlStop &#124;&#124; _engine.IsBusy &#124;&#124; _sessionWriteInProgress |
| 1395 | local-declaration | 지역 변수를 선언합니다: var cleanup = _idle; |
| 1395 | variable-initializer | 변수의 초기값을 지정합니다: cleanup = _idle |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequestStop() |
| 1397 | await | 비동기 완료를 기다립니다: await cleanup.Task.WaitAsync(TimeSpan.FromSeconds(15)) |
| 1397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cleanup.Task.WaitAsync(TimeSpan.FromSeconds(15)) |
| 1397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(15) |
| 1397 | if | 조건에 따라 분기합니다: if (waitForCleanup && cleanup is not null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopAsync"]
 N0["L1393 if"]
 M -->|포함| N0
 N1["L1397 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateLevels` · L1400–1410

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1400–1410](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1400-L1410)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:562–562](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L562-L562) | UpdateLevels | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1589–1589](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1589-L1589) | UpdateLevels | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1403 | request.LevelNames.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 1403 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1403 | n.Trim | resolved | string string.Trim() |
| 1404 | request.LevelNames.Select(n => n.Trim()).Distinct(StringComparer.OrdinalIgnoreCase).Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 1404 | request.LevelNames.Select(n => n.Trim()).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1404 | request.LevelNames.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 1404 | n.Trim | resolved | string string.Trim() |
| 1405 | request.LevelBoundsUm.Any | resolved | bool System.Collections.Generic.IEnumerable<double>.Any<double>(System.Func<double, bool>) |
| 1405 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1407 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1408 | request.LevelBoundsUm.ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 1408 | request.LevelNames.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1402 | if | 조건에 따라 분기합니다: if (request.LevelMetric is not ("MAX_AXIS" or "RADIAL") &#124;&#124; request.LevelBoundsUm is not { Count: 3 } &#124;&#124; request.LevelNames is not { Count: 4 } &#124;&#124; request.LevelNames.Any(n => string.IsNullOrWhiteSpace(n) &#124;&#124; n.Trim().Length > …) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Any(n => string.IsNullOrWhiteSpace(n) &#124;&#124; n.Trim().Length > 20) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(n) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: n.Trim() |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Select(n => n.Trim()).Distinct(StringComparer.OrdinalIgnoreCase).Count() |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Select(n => n.Trim()).Distinct(StringComparer.OrdinalIgnoreCase) |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.Select(n => n.Trim()) |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: n.Trim() |
| 1405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelBoundsUm.Any(x => !double.IsFinite(x) &#124;&#124; x <= 0) |
| 1405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("표시 레벨은 유효한 지표·증가하는 경계3개·이름4개가 필요합니다.") |
| 1407 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("표시 레벨은 유효한 지표·증가하는 경계3개·이름4개가 필요합니다."); |
| 1408 | assignment | 값을 대상에 대입합니다: _levelMetric = request.LevelMetric |
| 1408 | assignment | 값을 대상에 대입합니다: _levelBounds = request.LevelBoundsUm.ToArray() |
| 1408 | assignment | 값을 대상에 대입합니다: _levelNames = request.LevelNames.ToArray() |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelBoundsUm.ToArray() |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.LevelNames.ToArray() |
| 1409 | assignment | 값을 대상에 대입합니다: _status = "표시 레벨만 변경했습니다. 원측정/판정/활성 보정은 바꾸지 않았습니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateLevels"]
 N0["L1402 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowPoint` · L1412–1428

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1412–1428](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1412-L1428)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ShowPoint(string?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:563–563](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L563-L563) | ShowPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1414 | _engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 1415 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 1415 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 1416 | Snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1419 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |
| 1420 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 1421 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1422 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1422 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1423 | _displayedImports.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionImportedResult) |
| 1423 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1425 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1425 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, System.Text.Json.JsonSerializerOptions?) |
| 1425 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 1426 | _engine.History.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY, bool>) |
| 1426 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1426 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>(Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY, System.Text.Json.JsonSerializerOptions?) |
| 1427 | ShowDetails | resolved · 동적 구현 선택 가능 | void System.Action<string, string>.Invoke(string, string) |
| 1427 | text.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.GetPoint(key) |
| 1414 | if | 조건에 따라 분기합니다: if (key is null) |
| 1414 | local-declaration | 지역 변수를 선언합니다: var p = _engine.GetPoint(key); |
| 1414 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1414 | variable-initializer | 변수의 초기값을 지정합니다: p = _engine.GetPoint(key) |
| 1415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 1415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine($"{p.Key}\nDESIGN {p.XMm:R}/{p.YMm:R} mm\n원시 기록의 작업 판정 {p.Judge} · {p.Source}") |
| 1415 | local-declaration | 지역 변수를 선언합니다: var text = new StringBuilder(); |
| 1415 | variable-initializer | 변수의 초기값을 지정합니다: text = new StringBuilder() |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot.Points.FirstOrDefault(point => point.Key == key) |
| 1416 | local-declaration | 지역 변수를 선언합니다: var display = Snapshot.Points.FirstOrDefault(point => point.Key == key); |
| 1416 | variable-initializer | 변수의 초기값을 지정합니다: display = Snapshot.Points.FirstOrDefault(point => point.Key == key) |
| 1417 | if | 조건에 따라 분기합니다: if (display is not null) |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) |
| 1419 | local-declaration | 지역 변수를 선언합니다: var level = CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds); |
| 1419 | variable-initializer | 변수의 초기값을 지정합니다: level = CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine($"표시 상태: {display.MeasurementStatusText}\n표시 편차: {display.MeasurementErrorText} µm · {(level.HasValue && !display.IsMasked ? $"L{level.Value + 1}" : "Level 없음")}\n근거: {display.MeasurementBasisText}") |
| 1420 | conditional-expression | 조건에 따라 결과식을 선택합니다: level.HasValue && !display.IsMasked ? $"L{level.Value + 1}" : "Level 없음" |
| 1421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine("보정에 사용된 측정 이력을 표시합니다. 아래 원측정/raw는 그대로 보존하며 표시 편차를 추가 보정으로 재누적하지 않습니다.") |
| 1421 | if | 조건에 따라 분기합니다: if (display.UsesAppliedMeasurement) |
| 1422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(display.MeasurementSourcePath) |
| 1422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine("표시 근거 파일: " + display.MeasurementSourcePath) |
| 1422 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(display.MeasurementSourcePath)) |
| 1423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.TryGetValue(key, out var imported) |
| 1423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine("최근 결과 파일: " + imported.Path) |
| 1423 | if | 조건에 따라 분기합니다: if (_displayedImports.TryGetValue(key, out var imported)) |
| 1425 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine(JsonSerializer.Serialize(p, new JsonSerializerOptions { WriteIndented = true })) |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(p, new JsonSerializerOptions { WriteIndented = true }) |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.History.Where(h => h.Key == key) |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine(JsonSerializer.Serialize(item)) |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(item) |
| 1426 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in _engine.History.Where(h => h.Key == key)) |
| 1427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowDetails("원측정·변경 이력 · DESIGN µm / 원시 단위 명시", text.ToString()) |
| 1427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.ToString() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowPoint"]
 N0["L1414 if"]
 M -->|포함| N0
 N1["L1417 if"]
 M -->|포함| N1
 N2["L1421 if"]
 N1 -->|포함| N2
 N3["L1422 if"]
 N1 -->|포함| N3
 N4["L1423 if"]
 N1 -->|포함| N4
 N5["L1426 foreach"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportSession` · L1430–1453

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1430–1453](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1430-L1453)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ImportSession(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:440–440](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L440-L440) | ImportSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1432 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1433 | JsonSerializer.Deserialize<SessionBundle> | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(string, System.Text.Json.JsonSerializerOptions?) |
| 1433 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 1434 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1435 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1438 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1439 | new CManualInspectionReplayBackend | candidate | OverloadResolutionFailure |
| 1443 | _backend.LoadAsync | candidate | OverloadResolutionFailure |
| 1443 | bundle.Session.Points.Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1443 | bundle.Session.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1444 | _engine.RestoreSession | candidate | OverloadResolutionFailure |
| 1445 | _engine.SeedConsumedMeasurements | candidate | OverloadResolutionFailure |
| 1446 | ClearMeasurementReceipt | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1583 |
| 1446 | RestoreOptions | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1587 |
| 1452 | _displayedImports.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Clear() |
| 1452 | ReconcileDisplayedImports | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(false, "json") |
| 1432 | if | 조건에 따라 분기합니다: if (file is null) |
| 1432 | local-declaration | 지역 변수를 선언합니다: var file = ChooseFile(false, "json"); |
| 1432 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1432 | variable-initializer | 변수의 초기값을 지정합니다: file = ChooseFile(false, "json") |
| 1433 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(file, token) |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<SessionBundle>(await System.IO.File.ReadAllTextAsync(file, token)) |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(file, token) |
| 1433 | local-declaration | 지역 변수를 선언합니다: var bundle = JsonSerializer.Deserialize<SessionBundle>(await System.IO.File.ReadAllTextAsync(file, token)) ?? throw new InvalidDataException("세션 파일이 비어 있습니다."); |
| 1433 | variable-initializer | 변수의 초기값을 지정합니다: bundle = JsonSerializer.Deserialize<SessionBundle>(await System.IO.File.ReadAllTextAsync(file, token)) ?? throw new InvalidDataException("세션 파일이 비어 있습니다.") |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("세션 파일이 비어 있습니다.") |
| 1434 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("세션 파일이 비어 있습니다.") |
| 1435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("지원하지 않는 네이티브 세션 버전입니다.") |
| 1435 | if | 조건에 따라 분기합니다: if (bundle.SchemaVersion != 1) |
| 1435 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("지원하지 않는 네이티브 세션 버전입니다."); |
| 1436 | if | 조건에 따라 분기합니다: if (bundle.Simulation) |
| 1438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("실제 설비 모드에 SIM 세션을 적용할 수 없습니다.") |
| 1438 | if | 조건에 따라 분기합니다: if (!_production.IsSimulation) |
| 1438 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("실제 설비 모드에 SIM 세션을 적용할 수 없습니다."); |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReplayBackend(bundle.Scenario, _production.StateDirectory, bundle.Session) |
| 1439 | local-declaration | 지역 변수를 선언합니다: var simulation = new CManualInspectionReplayBackend(bundle.Scenario, _production.StateDirectory, bundle.Session); |
| 1439 | variable-initializer | 변수의 초기값을 지정합니다: simulation = new CManualInspectionReplayBackend(bundle.Scenario, _production.StateDirectory, bundle.Session) |
| 1440 | assignment | 값을 대상에 대입합니다: _backend = simulation |
| 1442 | assignment | 값을 대상에 대입합니다: _backend = _production |
| 1442 | else | 앞 조건이 거짓인 경로입니다: else |
| 1443 | await | 비동기 완료를 기다립니다: await _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()) |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()) |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Session.Points.Select(p => p.Key).ToArray() |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Session.Points.Select(p => p.Key) |
| 1443 | local-declaration | 지역 변수를 선언합니다: var next = await _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()); |
| 1443 | variable-initializer | 변수의 초기값을 지정합니다: next = await _backend.LoadAsync(null, token, bundle.Session.Points.Select(p => p.Key).ToArray()) |
| 1444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.RestoreSession(bundle.Session, next.Context, next.Points, next.Values, next.FieldEvaluator,next.StoredInitializedOffsetKeys) |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.SeedConsumedMeasurements(_backend.ConsumedMeasurements) |
| 1446 | assignment | 값을 대상에 대입합니다: _source = next |
| 1446 | assignment | 값을 대상에 대입합니다: _status = "실제 Recipe/Run/보정과 대조해 세션을 불러왔습니다. 자동 동작은 재개하지 않습니다." |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearMeasurementReceipt() |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreOptions(bundle) |
| 1447 | assignment | 값을 대상에 대입합니다: _explicitResultView = false |
| 1448 | assignment | 값을 대상에 대입합니다: _stageX = _stageY = double.NaN |
| 1448 | assignment | 값을 대상에 대입합니다: _stageY = double.NaN |
| 1448 | assignment | 값을 대상에 대입합니다: _currentPositionPointKey=null |
| 1449 | assignment | 값을 대상에 대입합니다: _syncPending = _engine.HasIncompleteMeasurements && next.ImportedResults.Count > 0 |
| 1450 | assignment | 값을 대상에 대입합니다: _syncQueued = _syncPending |
| 1451 | assignment | 값을 대상에 대입합니다: _synchronizationText = "현재 세션 연결 · 최근 측정·활성 보정 자동 확인" |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.Clear() |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReconcileDisplayedImports(next) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ImportSession"]
 N0["L1432 if"]
 M -->|포함| N0
 N1["L1435 if"]
 M -->|포함| N1
 N2["L1436 if"]
 M -->|포함| N2
 N3["L1438 if"]
 N2 -->|포함| N3
 N4["L1442 else"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportSession` · L1455–1462

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1455–1462](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1455-L1462)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportSession(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:441–441](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L441-L441) | ExportSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1457 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1458 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1459 | Bundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1585 |
| 1460 | Task.Run | candidate | OverloadResolutionFailure |
| 1460 | CManualInspectionBackend.AtomicText | candidate | OverloadResolutionFailure |
| 1460 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("내보낼 작업 상태가 없습니다.") |
| 1457 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1457 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("내보낼 작업 상태가 없습니다."); |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true, "json") |
| 1458 | if | 조건에 따라 분기합니다: if (file is null) |
| 1458 | local-declaration | 지역 변수를 선언합니다: var file = ChooseFile(true, "json"); |
| 1458 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1458 | variable-initializer | 변수의 초기값을 지정합니다: file = ChooseFile(true, "json") |
| 1459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bundle() |
| 1459 | local-declaration | 지역 변수를 선언합니다: var captured=Bundle(); |
| 1459 | variable-initializer | 변수의 초기값을 지정합니다: captured=Bundle() |
| 1460 | await | 비동기 완료를 기다립니다: await Task.Run(() => CManualInspectionBackend.AtomicText(file, JsonSerializer.Serialize(captured,JsonOptions)), token) |
| 1460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => CManualInspectionBackend.AtomicText(file, JsonSerializer.Serialize(captured,JsonOptions)), token) |
| 1460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.AtomicText(file, JsonSerializer.Serialize(captured,JsonOptions)) |
| 1460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(captured,JsonOptions) |
| 1461 | assignment | 값을 대상에 대입합니다: _status = "현재 세션을 JSON으로 내보냈습니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportSession"]
 N0["L1457 if"]
 M -->|포함| N0
 N1["L1458 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportCsv` · L1464–1484

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1464–1484](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1464-L1484)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCsv(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:442–442](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L442-L442) | ExportCsv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1466 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1467 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1469 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder(string?) |
| 1470 | .Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 1471 | Snapshot.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1474 | candidates.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(string) |
| 1476 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |
| 1481 | sb.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 1481 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1481 | row.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<object?>.Select<object?, string>(System.Func<object?, string>) |
| 1483 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Text.Encoding, System.Threading.CancellationToken) |
| 1483 | sb.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 1483 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("내보낼 결과가 없습니다.") |
| 1466 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1466 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("내보낼 결과가 없습니다."); |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true, "csv") |
| 1467 | if | 조건에 따라 분기합니다: if (file is null) |
| 1467 | local-declaration | 지역 변수를 선언합니다: var file = ChooseFile(true, "csv"); |
| 1467 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1467 | variable-initializer | 변수의 초기값을 지정합니다: file = ChooseFile(true, "csv") |
| 1469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder("KEY,CELL,HEAD,SHOT,BEAM,ROW,COLUMN,DESIGN_X_MM,DESIGN_Y_MM,WORK_JUDGE,WORK_DX_DESIGN_UM,WORK_DY_DESIGN_UM,ORIGINAL_JUDGE,ORIGINAL_DX_DESIGN_UM,ORIGINAL_DY_DESIGN_UM,STATE_SOURCE,REFERENCE_KEY,BASE_X_DE… |
| 1469 | local-declaration | 지역 변수를 선언합니다: var sb = new StringBuilder("KEY,CELL,HEAD,SHOT,BEAM,ROW,COLUMN,DESIGN_X_MM,DESIGN_Y_MM,WORK_JUDGE,WORK_DX_DESIGN_UM,WORK_DY_DESIGN_UM,ORIGINAL_JUDGE,ORIGINAL_DX_DESIGN_UM,ORIGINAL_DY_DESIGN_UM,STATE_SOURCE,REFERENCE_KEY,BASE_X_DES |
| 1469 | variable-initializer | 변수의 초기값을 지정합니다: sb = new StringBuilder("KEY,CELL,HEAD,SHOT,BEAM,ROW,COLUMN,DESIGN_X_MM,DESIGN_Y_MM,WORK_JUDGE,WORK_DX_DESIGN_UM,WORK_DY_DESIGN_UM,ORIGINAL_JUDGE,ORIGINAL_DX_DESIGN_UM,ORIGINAL_DY_DESIGN_UM,STATE_SOURCE,REFERENCE_KEY,BASE_X_DESIGN_ |
| 1470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Rows.ToDictionary(r => r.Key) |
| 1470 | local-declaration | 지역 변수를 선언합니다: var bases = _engine.ActiveOffsets; |
| 1470 | local-declaration | 지역 변수를 선언합니다: var candidates = _engine.Candidate?.Rows.ToDictionary(r => r.Key) ?? []; |
| 1470 | variable-initializer | 변수의 초기값을 지정합니다: bases = _engine.ActiveOffsets |
| 1470 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _engine.Candidate?.Rows.ToDictionary(r => r.Key) ?? [] |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot.Points.ToDictionary(point => point.Key, StringComparer.Ordinal) |
| 1471 | local-declaration | 지역 변수를 선언합니다: var displayPoints = Snapshot.Points.ToDictionary(point => point.Key, StringComparer.Ordinal); |
| 1471 | variable-initializer | 변수의 초기값을 지정합니다: displayPoints = Snapshot.Points.ToDictionary(point => point.Key, StringComparer.Ordinal) |
| 1472 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in _engine.Points) |
| 1474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.GetValueOrDefault(p.Key) |
| 1474 | local-declaration | 지역 변수를 선언합니다: var b = bases[p.Key]; |
| 1474 | local-declaration | 지역 변수를 선언합니다: var f = candidates.GetValueOrDefault(p.Key)?.Final; |
| 1474 | variable-initializer | 변수의 초기값을 지정합니다: b = bases[p.Key] |
| 1474 | variable-initializer | 변수의 초기값을 지정합니다: f = candidates.GetValueOrDefault(p.Key)?.Final |
| 1475 | local-declaration | 지역 변수를 선언합니다: var display = displayPoints[p.Key]; |
| 1475 | variable-initializer | 변수의 초기값을 지정합니다: display = displayPoints[p.Key] |
| 1476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) |
| 1476 | conditional-expression | 조건에 따라 결과식을 선택합니다: display.HasMeasurementHistory ? CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) : null |
| 1476 | local-declaration | 지역 변수를 선언합니다: var level = display.HasMeasurementHistory ? CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) : null; |
| 1476 | variable-initializer | 변수의 초기값을 지정합니다: level = display.HasMeasurementHistory ? CManualInspectionLevels.Evaluate(display.MeasurementXUm, display.MeasurementYUm, _levelMetric, _levelBounds) : null |
| 1477 | local-declaration | 지역 변수를 선언합니다: object?[] row = [p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.Row+1,p.Column+1,p.XMm,p.YMm,p.Judge,p.ErrorXUm,p.ErrorYUm, p.OriginalMeasurement?.Judge,p.OriginalMeasurement?.ErrorXUm,p.OriginalMeasurement?.ErrorYUm,p.Source,p.Proxy |
| 1477 | variable-initializer | 변수의 초기값을 지정합니다: row = [p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.Row+1,p.Column+1,p.XMm,p.YMm,p.Judge,p.ErrorXUm,p.ErrorYUm, p.OriginalMeasurement?.Judge,p.OriginalMeasurement?.ErrorXUm,p.OriginalMeasurement?.ErrorYUm,p.Source,p.ProxySource?.Re |
| 1480 | conditional-expression | 조건에 따라 결과식을 선택합니다: level.HasValue ? $"L{level.Value+1}" : "" |
| 1481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sb.AppendLine(string.Join(",", row.Select(Q))) |
| 1481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", row.Select(Q)) |
| 1481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Select(Q) |
| 1483 | assignment | 값을 대상에 대입합니다: _status = "작업·원측정·보정 기준을 구분한 CSV를 내보냈습니다." |
| 1483 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(file, sb.ToString(), new UTF8Encoding(true), token) |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(file, sb.ToString(), new UTF8Encoding(true), token) |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sb.ToString() |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportCsv"]
 N0["L1466 if"]
 M -->|포함| N0
 N1["L1467 if"]
 M -->|포함| N1
 N2["L1472 foreach"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Q` · L1468–1468

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1468–1468](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1468-L1468)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Q(object?) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | object? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1468 | (value is double d ? d.ToString("R", CultureInfo.InvariantCulture) : value?.ToString() ?? "").Replace | resolved | string string.Replace(string, string?) |
| 1468 | d.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1468 | .ToString | resolved · 동적 구현 선택 가능 | string? object.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (value is double d ? d.ToString("R", CultureInfo.InvariantCulture) : value?.ToString() ?? "").Replace("\"", "\"\"") |
| 1468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: d.ToString("R", CultureInfo.InvariantCulture) |
| 1468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 1468 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is double d ? d.ToString("R", CultureInfo.InvariantCulture) : value?.ToString() ?? "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportOffsetBundle` · L1486–1508

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1486–1508](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1486-L1508)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportOffsetBundle(string?, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| requestedPath | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:493–493](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L493-L493) | ExportOffsetBundle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1488 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1489 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1491 | _backend.EnsureCurrentAsync | candidate | OverloadResolutionFailure |
| 1493 | _engine.Candidate!.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1499 | edit.InitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1500 | _source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1500 | _source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1500 | initialized.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1501 | edit.InitializationOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1503 | _backend.ExportOffsetBundleAsync | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 모델을 불러오세요.") |
| 1488 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1488 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 모델을 불러오세요."); |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true,"json") |
| 1489 | local-declaration | 지역 변수를 선언합니다: var path=requestedPath??ChooseFile(true,"json"); |
| 1489 | variable-initializer | 변수의 초기값을 지정합니다: path=requestedPath??ChooseFile(true,"json") |
| 1490 | if | 조건에 따라 분기합니다: if (path is null) |
| 1490 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1491 | await | 비동기 완료를 기다립니다: await _backend.EnsureCurrentAsync(_source,token) |
| 1491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.EnsureCurrentAsync(_source,token) |
| 1492 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.HasPendingOffsetEdit ? _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) : _engine.ActiveOffsets |
| 1492 | local-declaration | 지역 변수를 선언합니다: var values=_engine.HasPendingOffsetEdit ? _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) : _engine.ActiveOffsets; |
| 1492 | variable-initializer | 변수의 초기값을 지정합니다: values=_engine.HasPendingOffsetEdit ? _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) : _engine.ActiveOffsets |
| 1493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Candidate!.Rows.ToDictionary(row=>row.Key,row=>row.Final,StringComparer.Ordinal) |
| 1495 | local-declaration | 지역 변수를 선언합니다: var exportSource=_source; |
| 1495 | variable-initializer | 변수의 초기값을 지정합니다: exportSource=_source |
| 1496 | if | 조건에 따라 분기합니다: if (_engine.HasPendingOffsetEdit) |
| 1498 | local-declaration | 지역 변수를 선언합니다: var edit=_engine.Candidate!; |
| 1498 | variable-initializer | 변수의 초기값을 지정합니다: edit=_engine.Candidate! |
| 1499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1499 | local-declaration | 지역 변수를 선언합니다: var initialized=edit.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal); |
| 1499 | variable-initializer | 변수의 초기값을 지정합니다: initialized=edit.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1500 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=true |
| 1500 | assignment | 값을 대상에 대입합니다: Points=_source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray() |
| 1500 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) |
| 1500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray() |
| 1500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }) |
| 1500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Contains(p.OffsetKey) |
| 1500 | assignment | 값을 대상에 대입합니다: exportSource=_source with { HasExplicitMeasurementState=true,Points=_source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) }).ToArray(), InitializationCellNos=edit.InitializationCellNos, |
| 1501 | assignment | 값을 대상에 대입합니다: InitializationCellNos=edit.InitializationCellNos |
| 1501 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=edit.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1503 | await | 비동기 완료를 기다립니다: await _backend.ExportOffsetBundleAsync(exportSource,values,path, _engine.HasPendingOffsetEdit, _engine.HasPendingOffsetEdit && (_engine.Candidate!.InitializeAllReviewRows &#124;&#124; !_engine.Candidate.IsMeasurementOffsetInitialization),to |
| 1503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExportOffsetBundleAsync(exportSource,values,path, _engine.HasPendingOffsetEdit, _engine.HasPendingOffsetEdit && (_engine.Candidate!.InitializeAllReviewRows &#124;&#124; !_engine.Candidate.IsMeasurementOffsetInitialization… |
| 1506 | assignment | 값을 대상에 대입합니다: _status=_engine.HasPendingOffsetEdit?"통합 Offset 작업파일을 내보냈습니다 · 미저장 표시 · 실제 활성 보정 변경 없음" :"현재 적용된 모델 통합 Offset과 보호 설정 참고값·최종 좌표를 파일 하나로 내보냈습니다. 미적용 측정 후보는 제외했습니다." |
| 1506 | conditional-expression | 조건에 따라 결과식을 선택합니다: _engine.HasPendingOffsetEdit?"통합 Offset 작업파일을 내보냈습니다 · 미저장 표시 · 실제 활성 보정 변경 없음" :"현재 적용된 모델 통합 Offset과 보호 설정 참고값·최종 좌표를 파일 하나로 내보냈습니다. 미적용 측정 후보는 제외했습니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportOffsetBundle"]
 N0["L1488 if"]
 M -->|포함| N0
 N1["L1490 if"]
 M -->|포함| N1
 N2["L1496 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportFinalOffsets` · L1510–1542

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1510–1542](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1510-L1542)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportFinalOffsets(string?, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| requestedPath | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:495–495](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L495-L495) | ExportFinalOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1512 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1518 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |
| 1519 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1520 | string.Concat | resolved | string string.Concat<char>(System.Collections.Generic.IEnumerable<char>) |
| 1520 | _source.Context.RecipeId.Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 1520 | Path.GetInvalidFileNameChars().Contains | resolved | bool System.ReadOnlySpan<char>.Contains<char>(char) |
| 1520 | Path.GetInvalidFileNameChars | resolved | char[] System.IO.Path.GetInvalidFileNameChars() |
| 1521 | .ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 1522 | new SaveFileDialog | unresolved | None |
| 1523 | dialog.ShowDialog | unresolved | None |
| 1525 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1528 | _finalOffsetReadGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 1531 | _backend.ExportFinalOffsetBundleAsync | candidate | OverloadResolutionFailure |
| 1532 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1533 | AcceptFinalOffsets | candidate | OverloadResolutionFailure |
| 1541 | _finalOffsetReadGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 1541 | ScheduleFinalOffsetFollowup | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:283 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 모델을 불러오세요.") |
| 1512 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1512 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 모델을 불러오세요."); |
| 1513 | local-declaration | 지역 변수를 선언합니다: var path=requestedPath; |
| 1513 | variable-initializer | 변수의 초기값을 지정합니다: path=requestedPath |
| 1514 | if | 조건에 따라 분기합니다: if (path is null) |
| 1516 | if | 조건에 따라 분기합니다: if (ChooseFile==DefaultChooseFile) |
| 1518 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 1518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(_finalOffsetStatus) |
| 1519 | if | 조건에 따라 분기합니다: if (_finalOffsets is null) |
| 1519 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(_finalOffsetStatus); |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Concat(_source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch)) |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch) |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars().Contains(ch) |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars() |
| 1520 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.GetInvalidFileNameChars().Contains(ch)?'_':ch |
| 1520 | local-declaration | 지역 변수를 선언합니다: var name=string.Concat(_source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch)); |
| 1520 | variable-initializer | 변수의 초기값을 지정합니다: name=string.Concat(_source.Context.RecipeId.Select(ch=>Path.GetInvalidFileNameChars().Contains(ch)?'_':ch)) |
| 1521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("yyyyMMddHHmmssfff",CultureInfo.InvariantCulture) |
| 1521 | local-declaration | 지역 변수를 선언합니다: var revision=_finalOffsets.SavedAt?.ToString("yyyyMMddHHmmssfff",CultureInfo.InvariantCulture)??"initial"; |
| 1521 | variable-initializer | 변수의 초기값을 지정합니다: revision=_finalOffsets.SavedAt?.ToString("yyyyMMddHHmmssfff",CultureInfo.InvariantCulture)??"initial" |
| 1522 | assignment | 값을 대상에 대입합니다: Filter="최종 저장 Offset (*.json)&#124;*.json" |
| 1522 | assignment | 값을 대상에 대입합니다: DefaultExt=".json" |
| 1522 | assignment | 값을 대상에 대입합니다: FileName=$"{name}_final_r{revision}.json" |
| 1522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SaveFileDialog { Filter="최종 저장 Offset (*.json)&#124;*.json",DefaultExt=".json",FileName=$"{name}_final_r{revision}.json" } |
| 1522 | local-declaration | 지역 변수를 선언합니다: var dialog=new SaveFileDialog { Filter="최종 저장 Offset (*.json)&#124;*.json",DefaultExt=".json",FileName=$"{name}_final_r{revision}.json" }; |
| 1522 | variable-initializer | 변수의 초기값을 지정합니다: dialog=new SaveFileDialog { Filter="최종 저장 Offset (*.json)&#124;*.json",DefaultExt=".json",FileName=$"{name}_final_r{revision}.json" } |
| 1523 | assignment | 값을 대상에 대입합니다: path=dialog.ShowDialog()==true?dialog.FileName:null |
| 1523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 1523 | conditional-expression | 조건에 따라 결과식을 선택합니다: dialog.ShowDialog()==true?dialog.FileName:null |
| 1525 | assignment | 값을 대상에 대입합니다: path=ChooseFile(true,"json") |
| 1525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true,"json") |
| 1525 | else | 앞 조건이 거짓인 경로입니다: else |
| 1527 | if | 조건에 따라 분기합니다: if (path is null) |
| 1527 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1528 | await | 비동기 완료를 기다립니다: await _finalOffsetReadGate.WaitAsync(token) |
| 1528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.WaitAsync(token) |
| 1529 | try | 예외 처리 범위입니다: try |
| 1531 | await | 비동기 완료를 기다립니다: await _backend.ExportFinalOffsetBundleAsync(_source,path,token) |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExportFinalOffsetBundleAsync(_source,path,token) |
| 1531 | local-declaration | 지역 변수를 선언합니다: var saved=await _backend.ExportFinalOffsetBundleAsync(_source,path,token); |
| 1531 | variable-initializer | 변수의 초기값을 지정합니다: saved=await _backend.ExportFinalOffsetBundleAsync(_source,path,token) |
| 1532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("최종 저장 보정 내보내기 결과를 확인할 수 없습니다.") |
| 1532 | if | 조건에 따라 분기합니다: if (saved is null) |
| 1532 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("최종 저장 보정 내보내기 결과를 확인할 수 없습니다."); |
| 1533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcceptFinalOffsets(saved) |
| 1534 | assignment | 값을 대상에 대입합니다: _status="현재 모델의 최종 저장 누적 Offset·보호 설정 참고값·최종 좌표를 내보냈습니다. 작업 중인 미저장 후보와 원측정은 유지했습니다." |
| 1536 | catch | 지정 예외를 처리합니다: catch  |
| 1538 | assignment | 값을 대상에 대입합니다: _finalOffsets=null |
| 1538 | assignment | 값을 대상에 대입합니다: _finalOffsetStatus="최종 저장 보정 내보내기 실패 · 최신 기준을 다시 확인하세요." |
| 1539 | throw | 예외를 발생/전달합니다: throw; |
| 1541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.Release() |
| 1541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleFinalOffsetFollowup() |
| 1541 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportFinalOffsets"]
 N0["L1512 if"]
 M -->|포함| N0
 N1["L1514 if"]
 M -->|포함| N1
 N2["L1516 if"]
 N1 -->|포함| N2
 N3["L1519 if"]
 N2 -->|포함| N3
 N4["L1525 else"]
 N2 -->|포함| N4
 N5["L1527 if"]
 M -->|포함| N5
 N6["L1529 try"]
 M -->|포함| N6
 N7["L1532 if"]
 N6 -->|포함| N7
 N8["L1536 catch"]
 N6 -->|포함| N8
 N9["L1541 finally"]
 N6 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportCurrentOffsetCsv` · L1544–1576

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1544–1576](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1544-L1576)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExportCurrentOffsetCsv(string?, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| requestedPath | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:497–497](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L497-L497) | ExportCurrentOffsetCsv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1546 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1553 | RefreshFinalOffsets | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.RefreshFinalOffsets(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:204 |
| 1554 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1555 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1556 | CreateCurrentOffsetCsvSaveDialog | resolved | SaveFileDialog Drilling.UI.Menu.Menus.CManualInspectionController.CreateCurrentOffsetCsvSaveDialog(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1578 |
| 1557 | dialog.ShowDialog | unresolved | None |
| 1560 | ChooseFile | resolved · 동적 구현 선택 가능 | string? System.Func<bool, string?, string?>.Invoke(bool, string?) |
| 1563 | _finalOffsetReadGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 1568 | _backend.ExportCurrentOffsetCsvAsync | candidate | OverloadResolutionFailure |
| 1569 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1570 | AcceptFinalOffsets | candidate | OverloadResolutionFailure |
| 1571 | StringComparer.OrdinalIgnoreCase.Equals | resolved | bool System.StringComparer.Equals(string?, string?) |
| 1571 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 1571 | Path.GetFullPath | candidate | OverloadResolutionFailure |
| 1575 | _finalOffsetReadGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 1575 | ScheduleFinalOffsetFollowup | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.ScheduleFinalOffsetFollowup() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:283 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("먼저 현재 모델을 불러오세요.") |
| 1546 | if | 조건에 따라 분기합니다: if (_source is null) |
| 1546 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("먼저 현재 모델을 불러오세요."); |
| 1547 | local-declaration | 지역 변수를 선언합니다: var path=requestedPath; |
| 1547 | variable-initializer | 변수의 초기값을 지정합니다: path=requestedPath |
| 1548 | local-declaration | 지역 변수를 선언합니다: var overwriteConfirmed=false; |
| 1548 | variable-initializer | 변수의 초기값을 지정합니다: overwriteConfirmed=false |
| 1549 | if | 조건에 따라 분기합니다: if (path is null) |
| 1551 | if | 조건에 따라 분기합니다: if (ChooseFile==DefaultChooseFile) |
| 1553 | await | 비동기 완료를 기다립니다: await RefreshFinalOffsets(token,true) |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsets(token,true) |
| 1554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_finalOffsets.FilePath) |
| 1554 | if | 조건에 따라 분기합니다: if (_finalOffsets is null &#124;&#124; string.IsNullOrWhiteSpace(_finalOffsets.FilePath)) |
| 1555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 모델에 내보낼 최종 Review Offset CSV가 없습니다.") |
| 1555 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 모델에 내보낼 최종 Review Offset CSV가 없습니다."); |
| 1556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateCurrentOffsetCsvSaveDialog(_finalOffsets) |
| 1556 | local-declaration | 지역 변수를 선언합니다: var dialog=CreateCurrentOffsetCsvSaveDialog(_finalOffsets); |
| 1556 | variable-initializer | 변수의 초기값을 지정합니다: dialog=CreateCurrentOffsetCsvSaveDialog(_finalOffsets) |
| 1557 | assignment | 값을 대상에 대입합니다: path=dialog.ShowDialog()==true?dialog.FileName:null |
| 1557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 1557 | conditional-expression | 조건에 따라 결과식을 선택합니다: dialog.ShowDialog()==true?dialog.FileName:null |
| 1558 | assignment | 값을 대상에 대입합니다: overwriteConfirmed=path is not null |
| 1560 | assignment | 값을 대상에 대입합니다: path=ChooseFile(true,"csv") |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChooseFile(true,"csv") |
| 1560 | else | 앞 조건이 거짓인 경로입니다: else |
| 1562 | if | 조건에 따라 분기합니다: if (path is null) |
| 1562 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1563 | await | 비동기 완료를 기다립니다: await _finalOffsetReadGate.WaitAsync(token) |
| 1563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.WaitAsync(token) |
| 1564 | try | 예외 처리 범위입니다: try |
| 1568 | await | 비동기 완료를 기다립니다: await _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed) |
| 1568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed) |
| 1568 | local-declaration | 지역 변수를 선언합니다: var saved=await _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed); |
| 1568 | variable-initializer | 변수의 초기값을 지정합니다: saved=await _backend.ExportCurrentOffsetCsvAsync(_source,path,token,overwriteConfirmed) |
| 1569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Offset CSV 내보내기 결과를 확인할 수 없습니다.") |
| 1569 | if | 조건에 따라 분기합니다: if (saved is null) |
| 1569 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Offset CSV 내보내기 결과를 확인할 수 없습니다."); |
| 1570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcceptFinalOffsets(saved) |
| 1571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StringComparer.OrdinalIgnoreCase.Equals(Path.GetFullPath(path),Path.GetFullPath(saved.FilePath)) |
| 1571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 1571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(saved.FilePath) |
| 1571 | local-declaration | 지역 변수를 선언합니다: var same=StringComparer.OrdinalIgnoreCase.Equals(Path.GetFullPath(path),Path.GetFullPath(saved.FilePath)); |
| 1571 | variable-initializer | 변수의 초기값을 지정합니다: same=StringComparer.OrdinalIgnoreCase.Equals(Path.GetFullPath(path),Path.GetFullPath(saved.FilePath)) |
| 1572 | assignment | 값을 대상에 대입합니다: _status=same?"기존 최종 Offset CSV를 확인했습니다. 원본 파일·작업값은 유지합니다." :"현재 모델의 최종 Offset CSV 전체를 내보냈습니다. 미저장 작업값·원측정은 포함하지 않습니다." |
| 1572 | conditional-expression | 조건에 따라 결과식을 선택합니다: same?"기존 최종 Offset CSV를 확인했습니다. 원본 파일·작업값은 유지합니다." :"현재 모델의 최종 Offset CSV 전체를 내보냈습니다. 미저장 작업값·원측정은 포함하지 않습니다." |
| 1575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _finalOffsetReadGate.Release() |
| 1575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleFinalOffsetFollowup() |
| 1575 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportCurrentOffsetCsv"]
 N0["L1546 if"]
 M -->|포함| N0
 N1["L1549 if"]
 M -->|포함| N1
 N2["L1551 if"]
 N1 -->|포함| N2
 N3["L1554 if"]
 N2 -->|포함| N3
 N4["L1560 else"]
 N2 -->|포함| N4
 N5["L1562 if"]
 M -->|포함| N5
 N6["L1564 try"]
 M -->|포함| N6
 N7["L1569 if"]
 N6 -->|포함| N7
 N8["L1575 finally"]
 N6 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateCurrentOffsetCsvSaveDialog` · L1578–1581

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1578–1581](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1578-L1581)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | SaveFileDialog Drilling.UI.Menu.Menus.CManualInspectionController.CreateCurrentOffsetCsvSaveDialog(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | SaveFileDialog |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| saved | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1556–1556](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1556-L1556) | CreateCurrentOffsetCsvSaveDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1579 | new | unresolved | None |
| 1580 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1581 | Path.GetFileNameWithoutExtension | resolved | string? System.IO.Path.GetFileNameWithoutExtension(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1579 | assignment | 값을 대상에 대입합니다: Filter="현재 Offset CSV (*.csv)&#124;*.csv" |
| 1579 | assignment | 값을 대상에 대입합니다: DefaultExt=".csv" |
| 1579 | assignment | 값을 대상에 대입합니다: AddExtension=true |
| 1579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { Filter="현재 Offset CSV (*.csv)&#124;*.csv",DefaultExt=".csv",AddExtension=true, InitialDirectory=Path.GetDirectoryName(saved.FilePath), FileName=Path.GetFileNameWithoutExtension(saved.FileName)+"_export.csv",OverwriteP… |
| 1580 | assignment | 값을 대상에 대입합니다: InitialDirectory=Path.GetDirectoryName(saved.FilePath) |
| 1580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(saved.FilePath) |
| 1581 | assignment | 값을 대상에 대입합니다: FileName=Path.GetFileNameWithoutExtension(saved.FileName)+"_export.csv" |
| 1581 | assignment | 값을 대상에 대입합니다: OverwritePrompt=true |
| 1581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(saved.FileName) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearMeasurementReceipt` · L1583–1583

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1583–1583](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1583-L1583)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ClearMeasurementReceipt() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:626–626](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L626-L626) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:760–760](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L760-L760) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:868–868](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L868-L868) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:998–998](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L998-L998) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1367–1367](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1367-L1367) | ClearMeasurementReceipt | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1446–1446](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1446-L1446) | ClearMeasurementReceipt | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1583 | assignment | 값을 대상에 대입합니다: _lastMeasuredPointKey=null |
| 1583 | assignment | 값을 대상에 대입합니다: _lastMeasurementText="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Bundle` · L1585–1586

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1585–1586](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1585-L1586)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:715–715](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L715-L715) | Bundle | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:972–972](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L972-L972) | Bundle | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1459–1459](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1459-L1459) | Bundle | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1641–1641](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1641-L1641) | Bundle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1585 | new | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle.SessionBundle(int, bool, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, bool, string, double[], string[]) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1673 |
| 1586 | _engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, _backend is CManualInspectionReplayBackend, _simulationScenario, _engine.CaptureSession(), _allowManual, _levelMetric, _levelBounds, _levelNames) |
| 1586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CaptureSession() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreOptions` · L1587–1594

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1587–1594](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1587-L1594)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.RestoreOptions(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bundle | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:668–668](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L668-L668) | RestoreOptions | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:869–869](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L869-L869) | RestoreOptions | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:986–986](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L986-L986) | RestoreOptions | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1446–1446](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1446-L1446) | RestoreOptions | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1589 | UpdateLevels | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.UpdateLevels(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1400 |
| 1589 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1589 | assignment | 값을 대상에 대입합니다: LevelMetric = bundle.LevelMetric |
| 1589 | assignment | 값을 대상에 대입합니다: LevelBoundsUm = bundle.LevelBounds |
| 1589 | assignment | 값을 대상에 대입합니다: LevelNames = bundle.LevelNames |
| 1589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateLevels(new() { LevelMetric = bundle.LevelMetric, LevelBoundsUm = bundle.LevelBounds, LevelNames = bundle.LevelNames }) |
| 1589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { LevelMetric = bundle.LevelMetric, LevelBoundsUm = bundle.LevelBounds, LevelNames = bundle.LevelNames } |
| 1590 | assignment | 값을 대상에 대입합니다: _allowManual = bundle.AllowManual |
| 1590 | assignment | 값을 대상에 대입합니다: _levelMetric = bundle.LevelMetric |
| 1591 | assignment | 값을 대상에 대입합니다: _levelBounds = bundle.LevelBounds |
| 1591 | if | 조건에 따라 분기합니다: if (bundle.LevelBounds?.Length == 3) |
| 1592 | assignment | 값을 대상에 대입합니다: _levelNames = bundle.LevelNames |
| 1592 | if | 조건에 따라 분기합니다: if (bundle.LevelNames?.Length == 4) |
| 1593 | assignment | 값을 대상에 대입합니다: _simulationScenario = bundle.Scenario |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreOptions"]
 N0["L1591 if"]
 M -->|포함| N0
 N1["L1592 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SessionPath` · L1595–1595

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1595–1595](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1595-L1595)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:616–616](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L616-L616) | SessionPath | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:631–631](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L631-L631) | SessionPath | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1638–1638](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1638-L1638) | SessionPath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1595 | SessionPathFor | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1596 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPathFor(_engine.Context!,_explicitResultView?_source?.SourcePath:null) |
| 1595 | conditional-expression | 조건에 따라 결과식을 선택합니다: _explicitResultView?_source?.SourcePath:null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SessionPathFor` · L1596–1598

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1596–1598](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1596-L1598)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPathFor(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| path | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:961–961](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L961-L961) | SessionPathFor | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1595–1595](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1595-L1595) | SessionPathFor | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1596 | Path.Combine | candidate | OverloadResolutionFailure |
| 1597 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory,"Sessions", CManualInspectionBackend.Digest(context.RecipeId+"&#124;"+context.RunId+"&#124;"+context.CoordinateSignature+"&#124;"+context.RevisionId +(path is not null?"&#124;FILE:"+path:""))+".json") |
| 1597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(context.RecipeId+"&#124;"+context.RunId+"&#124;"+context.CoordinateSignature+"&#124;"+context.RevisionId +(path is not null?"&#124;FILE:"+path:"")) |
| 1598 | conditional-expression | 조건에 따라 결과식을 선택합니다: path is not null?"&#124;FILE:"+path:"" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ArchiveCheckpoint` · L1599–1613

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1599–1613](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1599-L1613)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveCheckpoint(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:962–962](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L962-L962) | ArchiveCheckpoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1601 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1602 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 1603 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 1603 | System.Security.Cryptography.SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(byte[]) |
| 1604 | Path.Combine | candidate | OverloadResolutionFailure |
| 1604 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1605 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 1606 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1608 | System.IO.File.ReadAllBytes(destination).AsSpan().SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 1608 | System.IO.File.ReadAllBytes(destination).AsSpan | resolved | System.Span<byte> byte[].AsSpan<byte>() |
| 1608 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 1608 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 1611 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 1612 | file.Write | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Write(System.ReadOnlySpan<byte>) |
| 1612 | file.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 1601 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 1601 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(path) |
| 1602 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(path); |
| 1602 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(path) |
| 1603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(bytes)) |
| 1603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Security.Cryptography.SHA256.HashData(bytes) |
| 1603 | local-declaration | 지역 변수를 선언합니다: var hash=Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(bytes)); |
| 1603 | variable-initializer | 변수의 초기값을 지정합니다: hash=Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(bytes)) |
| 1604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory,"Recovery") |
| 1604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 1604 | local-declaration | 지역 변수를 선언합니다: var directory=Path.Combine(_backend.StateDirectory,"Recovery"); |
| 1604 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.Combine(_backend.StateDirectory,"Recovery") |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,"checkpoint-"+hash+".json") |
| 1605 | local-declaration | 지역 변수를 선언합니다: var destination=Path.Combine(directory,"checkpoint-"+hash+".json"); |
| 1605 | variable-initializer | 변수의 초기값을 지정합니다: destination=Path.Combine(directory,"checkpoint-"+hash+".json") |
| 1606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(destination) |
| 1606 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(destination)) |
| 1608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(destination).AsSpan().SequenceEqual(bytes) |
| 1608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(destination).AsSpan() |
| 1608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(destination) |
| 1608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("복구 보관 파일의 내용이 일치하지 않습니다.") |
| 1608 | if | 조건에 따라 분기합니다: if (!System.IO.File.ReadAllBytes(destination).AsSpan().SequenceEqual(bytes)) |
| 1608 | throw | 예외를 발생/전달합니다: throw new IOException("복구 보관 파일의 내용이 일치하지 않습니다."); |
| 1609 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(destination,FileMode.CreateNew,FileAccess.Write,FileShare.Read) |
| 1611 | using-declaration | 정리할 자원을 선언합니다: using var file=new FileStream(destination,FileMode.CreateNew,FileAccess.Write,FileShare.Read); |
| 1611 | variable-initializer | 변수의 초기값을 지정합니다: file=new FileStream(destination,FileMode.CreateNew,FileAccess.Write,FileShare.Read) |
| 1612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Write(bytes) |
| 1612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Flush(true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ArchiveCheckpoint"]
 N0["L1601 if"]
 M -->|포함| N0
 N1["L1606 if"]
 M -->|포함| N1
 N2["L1608 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ArchiveOffsetDraft` · L1614–1624

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1614–1624](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1614-L1624)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.ArchiveOffsetDraft(byte[], string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bytes | byte[] | None | False /  |
| kind | string | None | True / "offset-draft" |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:656–656](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L656-L656) | ArchiveOffsetDraft | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1616 | Path.Combine | candidate | OverloadResolutionFailure |
| 1617 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1618 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 1618 | DateTimeOffset.Now.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 1619 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 1619 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 1620 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 1621 | file.Write | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Write(System.ReadOnlySpan<byte>) |
| 1621 | file.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |
| 1622 | System.IO.File.ReadAllBytes(destination).AsSpan().SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 1622 | System.IO.File.ReadAllBytes(destination).AsSpan | resolved | System.Span<byte> byte[].AsSpan<byte>() |
| 1622 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 1623 | new IOException | resolved | System.IO.IOException.IOException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_backend.StateDirectory, "Recovery") |
| 1616 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(_backend.StateDirectory, "Recovery"); |
| 1616 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(_backend.StateDirectory, "Recovery") |
| 1617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, kind + "-" + DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) + "-" + Guid.NewGuid().ToString("N") + ".json") |
| 1618 | local-declaration | 지역 변수를 선언합니다: var destination = Path.Combine(directory, kind + "-" + DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) + "-" + Guid.NewGuid().ToString("N") + ".json"); |
| 1618 | variable-initializer | 변수의 초기값을 지정합니다: destination = Path.Combine(directory, kind + "-" + DateTimeOffset.Now.ToString("yyyyMMdd-HHmmss-fffffff", CultureInfo.InvariantCulture) + "-" + Guid.NewGuid().ToString("N") + ".json") |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 1620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(destination, FileMode.CreateNew, FileAccess.Write, FileShare.Read) |
| 1620 | variable-initializer | 변수의 초기값을 지정합니다: file = new FileStream(destination, FileMode.CreateNew, FileAccess.Write, FileShare.Read) |
| 1620 | using | 자원 사용과 정리 범위를 지정합니다: using (var file = new FileStream(destination, FileMode.CreateNew, FileAccess.Write, FileShare.Read)) |
| 1621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Write(bytes) |
| 1621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Flush(true) |
| 1622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(destination).AsSpan().SequenceEqual(bytes) |
| 1622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(destination).AsSpan() |
| 1622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(destination) |
| 1622 | if | 조건에 따라 분기합니다: if (!System.IO.File.ReadAllBytes(destination).AsSpan().SequenceEqual(bytes)) |
| 1623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("미저장 Offset 복구 백업의 원문 검증에 실패했습니다.") |
| 1623 | throw | 예외를 발생/전달합니다: throw new IOException("미저장 Offset 복구 백업의 원문 검증에 실패했습니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ArchiveOffsetDraft"]
 N0["L1620 using"]
 M -->|포함| N0
 N1["L1622 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FlushDueCheckpointAsync` · L1625–1634

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1625–1634](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1625-L1634)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1085–1085](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1085-L1085) | FlushDueCheckpointAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1099–1099](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1099-L1099) | FlushDueCheckpointAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1629–1629](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1629-L1629) | FlushDueCheckpointAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1628 | dispatcher.CheckAccess | unresolved | None |
| 1629 | dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)).Task.Unwrap | unresolved | None |
| 1629 | dispatcher.InvokeAsync | unresolved | None |
| 1629 | FlushDueCheckpointAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.FlushDueCheckpointAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1625 |
| 1632 | SaveLocalSessionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1627 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 1627 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 1628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 1628 | if | 조건에 따라 분기합니다: if (dispatcher is not null&&!dispatcher.CheckAccess()) |
| 1629 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)).Task.Unwrap() |
| 1629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)).Task.Unwrap() |
| 1629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>FlushDueCheckpointAsync(token)) |
| 1629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushDueCheckpointAsync(token) |
| 1629 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1630 | if | 조건에 따라 분기합니다: if (!_checkpointDue) |
| 1630 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1631 | assignment | 값을 대상에 대입합니다: _checkpointDue=false |
| 1632 | await | 비동기 완료를 기다립니다: await SaveLocalSessionAsync() |
| 1632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveLocalSessionAsync() |
| 1632 | try | 예외 처리 범위입니다: try |
| 1633 | assignment | 값을 대상에 대입합니다: _checkpointDue=true |
| 1633 | catch | 지정 예외를 처리합니다: catch  |
| 1633 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FlushDueCheckpointAsync"]
 N0["L1628 if"]
 M -->|포함| N0
 N1["L1630 if"]
 M -->|포함| N1
 N2["L1632 try"]
 M -->|포함| N2
 N3["L1633 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveLocalSessionAsync` · L1635–1654

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1635–1654](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1635-L1654)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SaveLocalSessionAsync() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L354-L354) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:597–597](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L597-L597) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:617–617](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L617-L617) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:726–726](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L726-L726) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:796–796](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L796-L796) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1038–1038](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1038-L1038) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1312–1312](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1312-L1312) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1358–1358](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1358-L1358) | SaveLocalSessionAsync | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1632–1632](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1632-L1632) | SaveLocalSessionAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1638 | SessionPath | resolved | string Drilling.UI.Menu.Menus.CManualInspectionController.SessionPath() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1595 |
| 1638 | IsOffsetDraftRecoveryBlocked | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1667 |
| 1641 | Bundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle Drilling.UI.Menu.Menus.CManualInspectionController.Bundle() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1585 |
| 1642 | _sessionWriteGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync() |
| 1645 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |
| 1645 | YieldToPresentation | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1661 |
| 1646 | Task.Run | candidate | OverloadResolutionFailure |
| 1646 | CManualInspectionBackend.AtomicText | candidate | OverloadResolutionFailure |
| 1646 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions?) |
| 1647 | DateTimeOffset.Now.ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 1651 | _sessionWriteGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 1652 | SetProgress | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1637 | if | 조건에 따라 분기합니다: if (_source is null&#124;&#124;_source.ReadOnly) |
| 1637 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SessionPath() |
| 1638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOffsetDraftRecoveryBlocked(path) |
| 1638 | if | 조건에 따라 분기합니다: if (IsOffsetDraftRecoveryBlocked(path)) |
| 1638 | local-declaration | 지역 변수를 선언합니다: var path=SessionPath(); |
| 1638 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1638 | variable-initializer | 변수의 초기값을 지정합니다: path=SessionPath() |
| 1641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bundle() |
| 1641 | local-declaration | 지역 변수를 선언합니다: var captured=Bundle(); |
| 1641 | local-declaration | 지역 변수를 선언합니다: var previous=(_progressStage,_progressText,_isProgressIndeterminate); |
| 1641 | variable-initializer | 변수의 초기값을 지정합니다: captured=Bundle() |
| 1641 | variable-initializer | 변수의 초기값을 지정합니다: previous=(_progressStage,_progressText,_isProgressIndeterminate) |
| 1642 | assignment | 값을 대상에 대입합니다: _sessionWriteInProgress=true |
| 1642 | await | 비동기 완료를 기다립니다: await _sessionWriteGate.WaitAsync() |
| 1642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessionWriteGate.WaitAsync() |
| 1643 | try | 예외 처리 범위입니다: try |
| 1645 | await | 비동기 완료를 기다립니다: await YieldToPresentation() |
| 1645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress("SAVING","작업 결과를 자동 보관하는 중") |
| 1645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: YieldToPresentation() |
| 1646 | await | 비동기 완료를 기다립니다: await Task.Run(()=>CManualInspectionBackend.AtomicText(path,JsonSerializer.Serialize(captured,CheckpointJsonOptions))) |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>CManualInspectionBackend.AtomicText(path,JsonSerializer.Serialize(captured,CheckpointJsonOptions))) |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.AtomicText(path,JsonSerializer.Serialize(captured,CheckpointJsonOptions)) |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(captured,CheckpointJsonOptions) |
| 1647 | assignment | 값을 대상에 대입합니다: _lastCheckpoint=DateTimeOffset.UtcNow |
| 1647 | assignment | 값을 대상에 대입합니다: _persistence="자동 보관 "+DateTimeOffset.Now.ToString("HH:mm:ss") |
| 1647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Now.ToString("HH:mm:ss") |
| 1649 | finally | 종료 정리 구간입니다: finally |
| 1651 | assignment | 값을 대상에 대입합니다: _sessionWriteInProgress=false |
| 1651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessionWriteGate.Release() |
| 1652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetProgress(previous._progressStage,previous._progressText,previous._isProgressIndeterminate,publish:false) |
| 1652 | if | 조건에 따라 분기합니다: if (_progressStage=="SAVING") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveLocalSessionAsync"]
 N0["L1637 if"]
 M -->|포함| N0
 N1["L1638 if"]
 M -->|포함| N1
 N2["L1643 try"]
 M -->|포함| N2
 N3["L1649 finally"]
 N2 -->|포함| N3
 N4["L1652 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetProgress` · L1655–1660

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1655–1660](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1655-L1660)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.SetProgress(string, string, bool, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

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
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L121-L121) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L130-L130) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L138-L138) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:331–331](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L331-L331) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L355-L355) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:402–402](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L402-L402) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:567–567](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L567-L567) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:598–598](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L598-L598) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1037–1037](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1037-L1037) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1050–1050](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1050-L1050) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1055–1056](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1055-L1056) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1312–1312](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1312-L1312) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1358–1358](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1358-L1358) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1389–1389](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1389-L1389) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1645–1645](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1645-L1645) | SetProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1652–1652](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1652-L1652) | SetProgress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1659 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1657 | if | 조건에 따라 분기합니다: if (_progressStage=="STOPPING"&&stage!="IDLE") |
| 1657 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1658 | assignment | 값을 대상에 대입합니다: _progressStage=stage |
| 1658 | assignment | 값을 대상에 대입합니다: _progressText=text |
| 1658 | assignment | 값을 대상에 대입합니다: _isProgressIndeterminate=stage!="IDLE"&&indeterminate |
| 1659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints:true) |
| 1659 | if | 조건에 따라 분기합니다: if (publish) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetProgress"]
 N0["L1657 if"]
 M -->|포함| N0
 N1["L1659 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `YieldToPresentation` · L1661–1666

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1661–1666](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1661-L1666)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.YieldToPresentation() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:405–405](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L405-L405) | YieldToPresentation | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1645–1645](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1645-L1645) | YieldToPresentation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1664 | dispatcher.CheckAccess | unresolved | None |
| 1665 | dispatcher.InvokeAsync | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1663 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Application.Current?.Dispatcher; |
| 1663 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Application.Current?.Dispatcher |
| 1664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 1664 | if | 조건에 따라 분기합니다: if (dispatcher is not null&&!dispatcher.HasShutdownStarted&&dispatcher.CheckAccess()) |
| 1665 | await | 비동기 완료를 기다립니다: await dispatcher.InvokeAsync(()=>{},DispatcherPriority.Background) |
| 1665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(()=>{},DispatcherPriority.Background) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["YieldToPresentation"]
 N0["L1664 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsOffsetDraftRecoveryBlocked` · L1667–1668

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1667–1668](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1667-L1668)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionController.IsOffsetDraftRecoveryBlocked(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:616–616](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L616-L616) | IsOffsetDraftRecoveryBlocked | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:658–658](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L658-L658) | IsOffsetDraftRecoveryBlocked | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:669–669](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L669-L669) | IsOffsetDraftRecoveryBlocked | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1638–1638](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1638-L1638) | IsOffsetDraftRecoveryBlocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1668 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 1668 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(Path.GetFullPath(path), _offsetDraftRecoveryBlockedPath, StringComparison.OrdinalIgnoreCase) |
| 1668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `JsonOptions` · L1669–1669

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1669–1669](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1669-L1669)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.Json.JsonSerializerOptions Drilling.UI.Menu.Menus.CManualInspectionController.JsonOptions |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Text.Json.JsonSerializerOptions |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1669 | new | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1669 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 1669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { WriteIndented = true } |
| 1669 | variable-initializer | 변수의 초기값을 지정합니다: JsonOptions = new() { WriteIndented = true } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CheckpointJsonOptions` · L1672–1672

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1672–1672](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1672-L1672)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.Json.JsonSerializerOptions Drilling.UI.Menu.Menus.CManualInspectionController.CheckpointJsonOptions |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Text.Json.JsonSerializerOptions |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1672 | new | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1672 | assignment | 값을 대상에 대입합니다: WriteIndented = false |
| 1672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { WriteIndented = false } |
| 1672 | variable-initializer | 변수의 초기값을 지정합니다: CheckpointJsonOptions = new() { WriteIndented = false } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PublishProgress` · L1676–1687

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1676–1687](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1676-L1687)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.PublishProgress(bool, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| pointsChanged | bool | None | False /  |
| force | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1051–1052](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1051-L1052) | PublishProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1056–1056](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1056-L1056) | PublishProgress | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1082–1083](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1082-L1083) | PublishProgress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1682 | _presentationTime.GetTimestamp | resolved · 동적 구현 선택 가능 | long System.TimeProvider.GetTimestamp() |
| 1684 | _presentationTime.GetElapsedTime | resolved | System.TimeSpan System.TimeProvider.GetElapsedTime(long, long) |
| 1684 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 1686 | Publish | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1681 | assignment | 값을 대상에 대입합니다: _pendingPointPublication &#124;= pointsChanged |
| 1682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _presentationTime.GetTimestamp() |
| 1682 | local-declaration | 지역 변수를 선언합니다: var now = _presentationTime.GetTimestamp(); |
| 1682 | variable-initializer | 변수의 초기값을 지정합니다: now = _presentationTime.GetTimestamp() |
| 1683 | if | 조건에 따라 분기합니다: if (!force && _hasProgressTimestamp && _presentationTime.GetElapsedTime(_lastProgressTimestamp, now) < TimeSpan.FromMilliseconds(80)) |
| 1684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _presentationTime.GetElapsedTime(_lastProgressTimestamp, now) |
| 1684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(80) |
| 1684 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1685 | assignment | 값을 대상에 대입합니다: _lastProgressTimestamp = now |
| 1685 | assignment | 값을 대상에 대입합니다: _hasProgressTimestamp = true |
| 1686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish(reusePoints: !_pendingPointPublication) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PublishProgress"]
 N0["L1683 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Publish` · L1689–1865

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1689–1865](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1689-L1865)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.Publish(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| reusePoints | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L104-L104) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L139-L139) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L162-L162) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L246-L246) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:293–293](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L293-L293) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:313–313](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L313-L313) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:319–319](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L319-L319) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:327–327](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L327-L327) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:329–329](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L329-L329) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:356–356](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L356-L356) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:419–419](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L419-L419) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:601–601](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L601-L601) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:619–619](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L619-L619) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1038–1038](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1038-L1038) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1065–1065](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1065-L1065) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1077–1077](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1077-L1077) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1105–1105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1105-L1105) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1312–1312](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1312-L1312) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1358–1358](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1358-L1358) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1389–1389](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1389-L1389) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1659–1659](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1659-L1659) | Publish | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1686–1686](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1686-L1686) | Publish | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1692 | ReadCommonReviewLevels | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS Drilling.UI.Menu.Menus.CManualInspectionController.ReadCommonReviewLevels() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1871 |
| 1694 | candidate!.Rows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1695 | candidate!.Rows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1699 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 1700 | new Dictionary<int,IReadOnlyList<string>> | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.IReadOnlyList<string>>.Dictionary() |
| 1701 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 1705 | _engine.PreviewMeasurementReplacementByCell | resolved | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW> Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacementByCell() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:382 |
| 1714 | cells.Values.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>() |
| 1715 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW.ST_MANUAL_BULK_PREVIEW(System.Collections.Generic.IReadOnlyList<string>, int, int, int, int, int, int, int, int) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:228 |
| 1715 | all.SelectMany(p=>p.Keys).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1715 | all.SelectMany | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.SelectMany<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, System.Collections.Generic.IEnumerable<string>>) |
| 1715 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1715 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1715 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1716 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1716 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1716 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1716 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1716 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1717 | all.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 1722 | candidate.Rows.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Count<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1725 | .Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1726 | .InitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1727 | .InitializationOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1728 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1731 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.UI.Views.CManualInspectionUiCandidateRow> System.Array.AsReadOnly<Drilling.UI.Views.CManualInspectionUiCandidateRow>(Drilling.UI.Views.CManualInspectionUiCandidateRow[]) |
| 1731 | candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.Reason}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 1731 | candidate.Rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 1731 | new CManualInspectionUiCandidateRow | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow.CManualInspectionUiCandidateRow() · Drilling.UI/Views/CManualInspectionUiContract.cs:129 |
| 1734 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1734 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1735 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1735 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1736 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1737 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1739 | _pointProjectionCache.Clear | resolved | void System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)>.Clear() |
| 1743 | Array.AsReadOnly | candidate | OverloadResolutionFailure |
| 1743 | _engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied)return cached.View; var b = bases.GetValueOrDefault(p.Key); var candidateRow = candidates.GetValueOrDefault(p.Key); var f = candidateRow?.Fin… | unresolved | None |
| 1743 | _engine.Points.Select | candidate | OverloadResolutionFailure |
| 1745 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1746 | _pointProjectionCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)>.TryGetValue(string, out (Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Source, bool Applied, Drilling.UI.Views.CManualInspectionUiPoint View)) |
| 1746 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1747 | bases.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(string) |
| 1747 | candidates.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(string) |
| 1749 | resetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1750 | initializedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1752 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1761 | _engine.ResolveMeasurementReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveMeasurementReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:761 |
| 1763 | new CManualInspectionUiPoint | resolved | Drilling.UI.Views.CManualInspectionUiPoint.CManualInspectionUiPoint() · Drilling.UI/Views/CManualInspectionUiContract.cs:41 |
| 1767 | _engine.CanCopyMeasurementReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyMeasurementReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:878 |
| 1773 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1775 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1775 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |
| 1776 | .AppliedOffsetKeys.Contains | unresolved | None |
| 1776 | CManualInspectionLevels.Metric | resolved | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:159 |
| 1778 | _displayedImports.GetValueOrDefault | resolved | Drilling.UI.Menu.Menus.CManualInspectionImportedResult? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.GetValueOrDefault<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>(string) |
| 1779 | _displayedImports.GetValueOrDefault | resolved | Drilling.UI.Menu.Menus.CManualInspectionImportedResult? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.GetValueOrDefault<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>(string) |
| 1791 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |
| 1792 | CManualInspectionLevels.Metric | resolved | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:159 |
| 1802 | points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])).All | resolved | bool System.Collections.Generic.IEnumerable<bool>.All<bool>(System.Func<bool, bool>) |
| 1802 | points.Select | resolved | System.Collections.Generic.IEnumerable<bool> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, bool>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, bool>) |
| 1802 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1805 | SameSavedFrame | resolved | bool Drilling.UI.Menu.Menus.CManualInspectionController.SameSavedFrame(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:181 |
| 1806 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 1809 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 1832 | .RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType)).ToArray | unresolved | None |
| 1832 | .RecentResults.Select | unresolved | None |
| 1832 | new CManualInspectionUiResultFile | candidate | OverloadResolutionFailure |
| 1833 | r.SavedAt.ToLocalTime | unresolved | None |
| 1838 | _engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiRevision[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision>.ToArray<Drilling.UI.Views.CManualInspectionUiRevision>() |
| 1838 | _engine.Revisions.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.UI.Views.CManualInspectionUiRevision>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.UI.Views.CManualInspectionUiRevision>) |
| 1838 | new CManualInspectionUiRevision | resolved | Drilling.UI.Views.CManualInspectionUiRevision.CManualInspectionUiRevision() · Drilling.UI/Views/CManualInspectionUiContract.cs:145 |
| 1838 | r.CreatedAt.ToLocalTime().ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 1838 | r.CreatedAt.ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |
| 1839 | .State.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1839 | .State.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |
| 1855 | _levelBounds.ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 1855 | _levelNames.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1862 | changed.GetInvocationList | resolved · 동적 구현 선택 가능 | System.Delegate[] System.MulticastDelegate.GetInvocationList() |
| 1863 | observer | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 1864 | TraceObserverFailure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1691 | local-declaration | 지역 변수를 선언합니다: var c = _engine.Context; |
| 1691 | local-declaration | 지역 변수를 선언합니다: var candidate = _engine.Candidate; |
| 1691 | local-declaration | 지역 변수를 선언합니다: var bases = _engine.ActiveOffsets; |
| 1691 | variable-initializer | 변수의 초기값을 지정합니다: c = _engine.Context |
| 1691 | variable-initializer | 변수의 초기값을 지정합니다: candidate = _engine.Candidate |
| 1691 | variable-initializer | 변수의 초기값을 지정합니다: bases = _engine.ActiveOffsets |
| 1692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadCommonReviewLevels() |
| 1692 | local-declaration | 지역 변수를 선언합니다: var commonReviewLevels = ReadCommonReviewLevels(); |
| 1692 | variable-initializer | 변수의 초기값을 지정합니다: commonReviewLevels = ReadCommonReviewLevels() |
| 1693 | local-declaration | 지역 변수를 선언합니다: var offsetEdit=_engine.HasPendingOffsetEdit; |
| 1693 | variable-initializer | 변수의 초기값을 지정합니다: offsetEdit=_engine.HasPendingOffsetEdit |
| 1694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate!.Rows.Any(row=>row.Source=="OFFSET_EDIT") |
| 1694 | local-declaration | 지역 변수를 선언합니다: var directOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source=="OFFSET_EDIT"); |
| 1694 | variable-initializer | 변수의 초기값을 지정합니다: directOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source=="OFFSET_EDIT") |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate!.Rows.Any(row=>row.Source is "RESULT_REPLACE" or "RESULT_ACCUMULATE" or "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1695 | local-declaration | 지역 변수를 선언합니다: var resultOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source is "RESULT_REPLACE" or "RESULT_ACCUMULATE" or "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE"); |
| 1695 | variable-initializer | 변수의 초기값을 지정합니다: resultOffsetEdit=offsetEdit&&candidate!.Rows.Any(row=>row.Source is "RESULT_REPLACE" or "RESULT_ACCUMULATE" or "RESULT_FINE_REPLACE" or "RESULT_FINE_ACCUMULATE") |
| 1697 | local-declaration | 지역 변수를 선언합니다: var preserveWorkingResult=directOffsetEdit&#124;&#124;resultOffsetEdit; |
| 1697 | variable-initializer | 변수의 초기값을 지정합니다: preserveWorkingResult=directOffsetEdit&#124;&#124;resultOffsetEdit |
| 1698 | local-declaration | 지역 변수를 선언합니다: ST_MANUAL_BULK_PREVIEW? bulk=null; |
| 1698 | variable-initializer | 변수의 초기값을 지정합니다: bulk=null |
| 1699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>() |
| 1699 | local-declaration | 지역 변수를 선언합니다: var cellBulkCounts=new Dictionary<int,int>(); |
| 1699 | variable-initializer | 변수의 초기값을 지정합니다: cellBulkCounts=new Dictionary<int,int>() |
| 1700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,IReadOnlyList<string>>() |
| 1700 | local-declaration | 지역 변수를 선언합니다: var cellBulkKeys=new Dictionary<int,IReadOnlyList<string>>(); |
| 1700 | variable-initializer | 변수의 초기값을 지정합니다: cellBulkKeys=new Dictionary<int,IReadOnlyList<string>>() |
| 1701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>() |
| 1701 | local-declaration | 지역 변수를 선언합니다: var cellBulkTexts=new Dictionary<int,string>(); |
| 1701 | variable-initializer | 변수의 초기값을 지정합니다: cellBulkTexts=new Dictionary<int,string>() |
| 1702 | if | 조건에 따라 분기합니다: if (_source is not null && !offsetEdit && !IsBusy) |
| 1703 | try | 예외 처리 범위입니다: try |
| 1705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.PreviewMeasurementReplacementByCell() |
| 1705 | local-declaration | 지역 변수를 선언합니다: var cells=_engine.PreviewMeasurementReplacementByCell(); |
| 1705 | variable-initializer | 변수의 초기값을 지정합니다: cells=_engine.PreviewMeasurementReplacementByCell() |
| 1706 | foreach | 컬렉션 요소를 순회합니다: foreach(var (cellNo,cell) in cells) { cellBulkCounts[cellNo]=cell.Keys.Count; cellBulkKeys[cellNo]=cell.Keys; cellBulkTexts[cellNo]=$"Cell #{cellNo} {cell.Keys.Count:N0}점 · NG {cell.ExcludedNg:N0} / 미측정 {cell.ExcludedUnmeasured:N0 |
| 1708 | assignment | 값을 대상에 대입합니다: cellBulkCounts[cellNo]=cell.Keys.Count |
| 1709 | assignment | 값을 대상에 대입합니다: cellBulkKeys[cellNo]=cell.Keys |
| 1710 | assignment | 값을 대상에 대입합니다: cellBulkTexts[cellNo]=$"Cell #{cellNo} {cell.Keys.Count:N0}점 · NG {cell.ExcludedNg:N0} / 미측정 {cell.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {cell.ExcludedInvalid:N0} / 수치한계 {cell.ExcludedNumeric:N0} / 이미 누적됨 {cell.ExcludedConsumed:N0 |
| 1714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.ToArray() |
| 1714 | local-declaration | 지역 변수를 선언합니다: var all=cells.Values.ToArray(); |
| 1714 | variable-initializer | 변수의 초기값을 지정합니다: all=cells.Values.ToArray() |
| 1715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.SelectMany(p=>p.Keys).ToArray() |
| 1715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.SelectMany(p=>p.Keys) |
| 1715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.Total) |
| 1715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedMasked) |
| 1715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedNg) |
| 1715 | assignment | 값을 대상에 대입합니다: bulk=new(all.SelectMany(p=>p.Keys).ToArray(),all.Sum(p=>p.Total),all.Sum(p=>p.ExcludedMasked),all.Sum(p=>p.ExcludedNg), all.Sum(p=>p.ExcludedUnmeasured),all.Sum(p=>p.ExcludedConsumed),all.Sum(p=>p.ExcludedUnchanged),all.Sum(p=>p.E |
| 1715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(all.SelectMany(p=>p.Keys).ToArray(),all.Sum(p=>p.Total),all.Sum(p=>p.ExcludedMasked),all.Sum(p=>p.ExcludedNg), all.Sum(p=>p.ExcludedUnmeasured),all.Sum(p=>p.ExcludedConsumed),all.Sum(p=>p.ExcludedUnchanged),all.Sum(p… |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedUnmeasured) |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedConsumed) |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedUnchanged) |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedInvalid) |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ManualCount) |
| 1717 | assignment | 값을 대상에 대입합니다: ExcludedNumeric=all.Sum(p=>p.ExcludedNumeric) |
| 1717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Sum(p=>p.ExcludedNumeric) |
| 1719 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 1720 | if | 조건에 따라 분기합니다: if (offsetEdit&&candidate!.ReplacementCellNo is int pendingCell&&!IsBusy) |
| 1722 | assignment | 값을 대상에 대입합니다: cellBulkCounts[pendingCell]=candidate.Rows.Count(row=>row.CellNo==pendingCell&&row.Source!="OFFSET_KEEP") |
| 1722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Count(row=>row.CellNo==pendingCell&&row.Source!="OFFSET_KEEP") |
| 1723 | assignment | 값을 대상에 대입합니다: cellBulkTexts[pendingCell]=$"Cell #{pendingCell} {(candidate.IsMeasurementOffsetInitialization?"초기화":directOffsetEdit?"선택 Offset 편집":resultOffsetEdit?"검사 결과 재계산":"가져온 Offset")} · 현재 Cell 일괄 보정으로 저장" |
| 1723 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidate.IsMeasurementOffsetInitialization?"초기화":directOffsetEdit?"선택 Offset 편집":resultOffsetEdit?"검사 결과 재계산":"가져온 Offset" |
| 1723 | conditional-expression | 조건에 따라 결과식을 선택합니다: directOffsetEdit?"선택 Offset 편집":resultOffsetEdit?"검사 결과 재계산":"가져온 Offset" |
| 1723 | conditional-expression | 조건에 따라 결과식을 선택합니다: resultOffsetEdit?"검사 결과 재계산":"가져온 Offset" |
| 1725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) |
| 1725 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints?[]:candidate?.Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) ?? [] |
| 1725 | local-declaration | 지역 변수를 선언합니다: var candidates = reusePoints?[]:candidate?.Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) ?? []; |
| 1725 | variable-initializer | 변수의 초기값을 지정합니다: candidates = reusePoints?[]:candidate?.Rows.ToDictionary(r => r.Key, StringComparer.Ordinal) ?? [] |
| 1726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1726 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints?[]:candidate?.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1726 | local-declaration | 지역 변수를 선언합니다: var initializedKeys=reusePoints?[]:candidate?.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? []; |
| 1726 | variable-initializer | 변수의 초기값을 지정합니다: initializedKeys=reusePoints?[]:candidate?.InitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 1727 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints?[]:candidate?.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1727 | local-declaration | 지역 변수를 선언합니다: var resetKeys=reusePoints?[]:candidate?.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? []; |
| 1727 | variable-initializer | 변수의 초기값을 지정합니다: resetKeys=reusePoints?[]:candidate?.InitializationOffsetKeys.ToHashSet(StringComparer.Ordinal) ?? [] |
| 1728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_candidateUiSource,candidate?.Rows) |
| 1728 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_candidateUiSource,candidate?.Rows)) |
| 1730 | assignment | 값을 대상에 대입합니다: _candidateUiSource=candidate?.Rows |
| 1731 | assignment | 값을 대상에 대입합니다: _candidateUiRows=candidate is null?[]:Array.AsReadOnly(candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXU |
| 1731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Fin… |
| 1731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.R… |
| 1731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.R… |
| 1731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,FinalYUm=r.Final.YUm,Reason=r.Reason} |
| 1731 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidate is null?[]:Array.AsReadOnly(candidate.Rows.Select(r=>new CManualInspectionUiCandidateRow {Key=r.Key,Source=r.Source,BaseXUm=r.Base.XUm,BaseYUm=r.Base.YUm,DeltaXUm=r.Delta.XUm,DeltaYUm=r.Delta.YUm,FinalXUm=r.Final.XUm,Fin |
| 1732 | assignment | 값을 대상에 대입합니다: Key=r.Key |
| 1732 | assignment | 값을 대상에 대입합니다: Source=r.Source |
| 1732 | assignment | 값을 대상에 대입합니다: BaseXUm=r.Base.XUm |
| 1732 | assignment | 값을 대상에 대입합니다: BaseYUm=r.Base.YUm |
| 1732 | assignment | 값을 대상에 대입합니다: DeltaXUm=r.Delta.XUm |
| 1732 | assignment | 값을 대상에 대입합니다: DeltaYUm=r.Delta.YUm |
| 1732 | assignment | 값을 대상에 대입합니다: FinalXUm=r.Final.XUm |
| 1732 | assignment | 값을 대상에 대입합니다: FinalYUm=r.Final.YUm |
| 1732 | assignment | 값을 대상에 대입합니다: Reason=r.Reason |
| 1734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionSource,_source) |
| 1734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionContext,c) |
| 1734 | if | 조건에 따라 분기합니다: if (!reusePoints&&(!ReferenceEquals(_projectionSource,_source)&#124;&#124;!ReferenceEquals(_projectionContext,c) &#124;&#124;!ReferenceEquals(_projectionBases,bases)&#124;&#124;!ReferenceEquals(_projectionRows,candidate?.Rows) &#124;&#124;!ReferenceEquals(_project…) |
| 1735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionBases,bases) |
| 1735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionRows,candidate?.Rows) |
| 1736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionImports,_displayedImports) |
| 1737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectionBounds,_levelBounds) |
| 1739 | assignment | 값을 대상에 대입합니다: _projectionSource=_source |
| 1739 | assignment | 값을 대상에 대입합니다: _projectionContext=c |
| 1739 | assignment | 값을 대상에 대입합니다: _projectionBases=bases |
| 1739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointProjectionCache.Clear() |
| 1740 | assignment | 값을 대상에 대입합니다: _projectionRows=candidate?.Rows |
| 1740 | assignment | 값을 대상에 대입합니다: _projectionImports=_displayedImports |
| 1740 | assignment | 값을 대상에 대입합니다: _projectionOffsetEdit=offsetEdit |
| 1741 | assignment | 값을 대상에 대입합니다: _projectionMetric=_levelMetric |
| 1741 | assignment | 값을 대상에 대입합니다: _projectionBounds=_levelBounds |
| 1743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==ap… |
| 1743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied)return cach… |
| 1743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied)return cach… |
| 1743 | conditional-expression | 조건에 따라 결과식을 선택합니다: reusePoints ? Snapshot.Points : Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source, |
| 1743 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<CManualInspectionUiPoint> points = reusePoints ? Snapshot.Points : Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Ke |
| 1743 | variable-initializer | 변수의 초기값을 지정합니다: points = reusePoints ? Snapshot.Points : Array.AsReadOnly(_engine.Points.Select(p => { var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; if(_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cache |
| 1745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1745 | local-declaration | 지역 변수를 선언합니다: var applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true; |
| 1745 | variable-initializer | 변수의 초기값을 지정합니다: applied=_source?.AppliedOffsetKeys.Contains(p.Key)==true |
| 1746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointProjectionCache.TryGetValue(p.Key,out var cached) |
| 1746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(cached.Source,p) |
| 1746 | if | 조건에 따라 분기합니다: if (_pointProjectionCache.TryGetValue(p.Key,out var cached)&&ReferenceEquals(cached.Source,p)&&cached.Applied==applied) |
| 1746 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.View; |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bases.GetValueOrDefault(p.Key) |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.GetValueOrDefault(p.Key) |
| 1747 | local-declaration | 지역 변수를 선언합니다: var b = bases.GetValueOrDefault(p.Key); |
| 1747 | local-declaration | 지역 변수를 선언합니다: var candidateRow = candidates.GetValueOrDefault(p.Key); |
| 1747 | local-declaration | 지역 변수를 선언합니다: var f = candidateRow?.Final; |
| 1747 | variable-initializer | 변수의 초기값을 지정합니다: b = bases.GetValueOrDefault(p.Key) |
| 1747 | variable-initializer | 변수의 초기값을 지정합니다: candidateRow = candidates.GetValueOrDefault(p.Key) |
| 1747 | variable-initializer | 변수의 초기값을 지정합니다: f = candidateRow?.Final |
| 1748 | local-declaration | 지역 변수를 선언합니다: var editing=offsetEdit && (candidate!.ReplacementCellNo is not int scope&#124;&#124;p.CellNo==scope) && (!candidate.IsMeasurementOffsetInitialization &#124;&#124; candidate.InitializeAllReviewRows &#124;&#124; resetKeys.Contains(p.OffsetKey)); |
| 1748 | variable-initializer | 변수의 초기값을 지정합니다: editing=offsetEdit && (candidate!.ReplacementCellNo is not int scope&#124;&#124;p.CellNo==scope) && (!candidate.IsMeasurementOffsetInitialization &#124;&#124; candidate.InitializeAllReviewRows &#124;&#124; resetKeys.Contains(p.OffsetKey)) |
| 1749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: resetKeys.Contains(p.OffsetKey) |
| 1750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initializedKeys.Contains(p.OffsetKey) |
| 1750 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing&&!preserveWorkingResult ? initializedKeys.Contains(p.OffsetKey) : p.IsMeasurementOffsetInitialized |
| 1750 | local-declaration | 지역 변수를 선언합니다: var initialized=editing&&!preserveWorkingResult ? initializedKeys.Contains(p.OffsetKey) : p.IsMeasurementOffsetInitialized; |
| 1750 | variable-initializer | 변수의 초기값을 지정합니다: initialized=editing&&!preserveWorkingResult ? initializedKeys.Contains(p.OffsetKey) : p.IsMeasurementOffsetInitialized |
| 1751 | assignment | 값을 대상에 대입합니다: b=workingOffset |
| 1751 | if | 조건에 따라 분기합니다: if (offsetEdit&&!preserveWorkingResult && f is { } workingOffset) |
| 1752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1752 | local-declaration | 지역 변수를 선언합니다: var correctionBased = !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true && !(p.Judge is "OK" or "NG" && p.HasFiniteError); |
| 1752 | variable-initializer | 변수의 초기값을 지정합니다: correctionBased = !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true && !(p.Judge is "OK" or "NG" && p.HasFiniteError) |
| 1754 | local-declaration | 지역 변수를 선언합니다: ST_MANUAL_REFERENCE_VALUE? reference = null; |
| 1754 | variable-initializer | 변수의 초기값을 지정합니다: reference = null |
| 1755 | local-declaration | 지역 변수를 선언합니다: var referenceReason = ""; |
| 1755 | variable-initializer | 변수의 초기값을 지정합니다: referenceReason = "" |
| 1756 | assignment | 값을 대상에 대입합니다: referenceReason = "빈 상태는 복사할 수 있으며 실제 모델 Offset은 유지합니다." |
| 1756 | if | 조건에 따라 분기합니다: if (p.IsMeasurementStateCleared) |
| 1757 | assignment | 값을 대상에 대입합니다: referenceReason = "초기화·미측정 상태에는 복사할 값이 없습니다." |
| 1757 | else | 앞 조건이 거짓인 경로입니다: else |
| 1757 | if | 조건에 따라 분기합니다: if (p.IsMeasurementOffsetInitialized) |
| 1758 | else | 앞 조건이 거짓인 경로입니다: else |
| 1758 | if | 조건에 따라 분기합니다: if (!(p.IsDirectMeasurement && p.HasFiniteError) && p.ProxySource is null && p.OperatorResult is null) |
| 1759 | assignment | 값을 대상에 대입합니다: referenceReason = p.HasAppliedOffsetEvidence?"현재 측정편차가 없습니다. 새로 측정하거나 편차 X/Y를 입력하세요.":"현재 모델에서 새로 측정하거나 저장된 보정값이 필요합니다." |
| 1759 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.HasAppliedOffsetEvidence?"현재 측정편차가 없습니다. 새로 측정하거나 편차 X/Y를 입력하세요.":"현재 모델에서 새로 측정하거나 저장된 보정값이 필요합니다." |
| 1760 | else | 앞 조건이 거짓인 경로입니다: else |
| 1761 | assignment | 값을 대상에 대입합니다: reference = _engine.ResolveMeasurementReferenceValue(p.Key) |
| 1761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.ResolveMeasurementReferenceValue(p.Key) |
| 1761 | try | 예외 처리 범위입니다: try |
| 1762 | assignment | 값을 대상에 대입합니다: referenceReason = error.Message |
| 1762 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 1763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiPoint { Key=p.Key,CellNo=p.CellNo,HeadNo=p.HeadNo,ShotNo=p.ShotNo,BeamNo=p.BeamNo,Row=p.Row,Column=p.Column,IsMasked=p.Masked, IsMeasurementOffsetInitialized=initialized, IsMeasurementStateCleared=… |
| 1763 | local-declaration | 지역 변수를 선언합니다: var projected=new CManualInspectionUiPoint { Key=p.Key,CellNo=p.CellNo,HeadNo=p.HeadNo,ShotNo=p.ShotNo,BeamNo=p.BeamNo,Row=p.Row,Column=p.Column,IsMasked=p.Masked, IsMeasurementOffsetInitialized=initialized, IsMeasurementStateClea |
| 1763 | variable-initializer | 변수의 초기값을 지정합니다: projected=new CManualInspectionUiPoint { Key=p.Key,CellNo=p.CellNo,HeadNo=p.HeadNo,ShotNo=p.ShotNo,BeamNo=p.BeamNo,Row=p.Row,Column=p.Column,IsMasked=p.Masked, IsMeasurementOffsetInitialized=initialized, IsMeasurementStateCleared= |
| 1765 | assignment | 값을 대상에 대입합니다: Key=p.Key |
| 1765 | assignment | 값을 대상에 대입합니다: CellNo=p.CellNo |
| 1765 | assignment | 값을 대상에 대입합니다: HeadNo=p.HeadNo |
| 1765 | assignment | 값을 대상에 대입합니다: ShotNo=p.ShotNo |
| 1765 | assignment | 값을 대상에 대입합니다: BeamNo=p.BeamNo |
| 1765 | assignment | 값을 대상에 대입합니다: Row=p.Row |
| 1765 | assignment | 값을 대상에 대입합니다: Column=p.Column |
| 1765 | assignment | 값을 대상에 대입합니다: IsMasked=p.Masked |
| 1766 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=initialized |
| 1767 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=p.IsMeasurementStateCleared |
| 1767 | assignment | 값을 대상에 대입합니다: CanCopyReferenceState=_engine.CanCopyMeasurementReferenceState(p.Key) |
| 1767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.CanCopyMeasurementReferenceState(p.Key) |
| 1768 | assignment | 값을 대상에 대입합니다: IsOperatorResult=p.OperatorResult is not null |
| 1768 | assignment | 값을 대상에 대입합니다: OperatorReason=p.OperatorResult?.Reason ?? "" |
| 1769 | assignment | 값을 대상에 대입합니다: DesignXmm=p.XMm |
| 1769 | assignment | 값을 대상에 대입합니다: DesignYmm=p.YMm |
| 1769 | assignment | 값을 대상에 대입합니다: WorkingJudge=p.Judge |
| 1769 | assignment | 값을 대상에 대입합니다: OriginalJudge=p.OriginalMeasurement?.Judge ?? (p.Source == "IMPORTED" ? "UNKNOWN" : "UNMEASURED") |
| 1769 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Source == "IMPORTED" ? "UNKNOWN" : "UNMEASURED" |
| 1770 | assignment | 값을 대상에 대입합니다: WorkingXUm=p.ErrorXUm |
| 1770 | assignment | 값을 대상에 대입합니다: WorkingYUm=p.ErrorYUm |
| 1770 | assignment | 값을 대상에 대입합니다: OriginalXUm=p.OriginalMeasurement?.ErrorXUm |
| 1770 | assignment | 값을 대상에 대입합니다: OriginalYUm=p.OriginalMeasurement?.ErrorYUm |
| 1771 | assignment | 값을 대상에 대입합니다: BaseXUm=b.XUm |
| 1771 | assignment | 값을 대상에 대입합니다: BaseYUm=b.YUm |
| 1771 | assignment | 값을 대상에 대입합니다: CandidateXUm=f?.XUm |
| 1771 | assignment | 값을 대상에 대입합니다: CandidateYUm=f?.YUm |
| 1772 | assignment | 값을 대상에 대입합니다: CandidateDeltaXUm=candidateRow?.Delta.XUm |
| 1772 | assignment | 값을 대상에 대입합니다: CandidateDeltaYUm=candidateRow?.Delta.YUm |
| 1772 | assignment | 값을 대상에 대입합니다: Source=p.Source |
| 1772 | assignment | 값을 대상에 대입합니다: IsProxy=p.ProxySource is not null |
| 1773 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=_source?.AppliedOffsetKeys.Contains(p.Key)==true |
| 1773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1774 | assignment | 값을 대상에 대입합니다: CanUseImportedForCorrection=p.AdoptedFileMeasurement is not null && p.IsDirectMeasurement |
| 1775 | assignment | 값을 대상에 대입합니다: AppliedLevel=!initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) : null |
| 1775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1775 | conditional-expression | 조건에 따라 결과식을 선택합니다: !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) : null |
| 1776 | assignment | 값을 대상에 대입합니다: AppliedMetricUm=!initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) : null |
| 1776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .AppliedOffsetKeys.Contains(p.Key) |
| 1776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1776 | conditional-expression | 조건에 따라 결과식을 선택합니다: !initialized && !p.IsMeasurementStateCleared && !p.Masked && _source?.AppliedOffsetKeys.Contains(p.Key)==true ? CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) : null |
| 1777 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin=p.OperatorResult is not null?"수동 OK 완료 · 원측정 보존":p.StateCopySource is not null ? "대표 빈 상태 복사 · " + p.StateCopySource.ReferenceKey : correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is |
| 1777 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.OperatorResult is not null?"수동 OK 완료 · 원측정 보존":p.StateCopySource is not null ? "대표 빈 상태 복사 · " + p.StateCopySource.ReferenceKey : correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is not null ? "대표 측정편차 복사 · " |
| 1777 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.StateCopySource is not null ? "대표 빈 상태 복사 · " + p.StateCopySource.ReferenceKey : correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is not null ? "대표 측정편차 복사 · " + p.ProxySource.ReferenceKey : p.Source=="MEASUR |
| 1777 | conditional-expression | 조건에 따라 결과식을 선택합니다: correctionBased ? "기존 적용 Review Offset · 현재 측정편차 없음" : p.ProxySource is not null ? "대표 측정편차 복사 · " + p.ProxySource.ReferenceKey : p.Source=="MEASURED" ? "직접 측정 · Manual Inspection" : _displayedImports.GetValueOrDefault(p.Key)?.Ori |
| 1777 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.ProxySource is not null ? "대표 측정편차 복사 · " + p.ProxySource.ReferenceKey : p.Source=="MEASURED" ? "직접 측정 · Manual Inspection" : _displayedImports.GetValueOrDefault(p.Key)?.Origin ?? "" |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.GetValueOrDefault(p.Key) |
| 1778 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Source=="MEASURED" ? "직접 측정 · Manual Inspection" : _displayedImports.GetValueOrDefault(p.Key)?.Origin ?? "" |
| 1779 | assignment | 값을 대상에 대입합니다: MeasurementSourcePath=correctionBased ? _source?.Context.RevisionId ?? "" : p.Source=="IMPORTED" ? _displayedImports.GetValueOrDefault(p.Key)?.Path ?? "" : "" |
| 1779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _displayedImports.GetValueOrDefault(p.Key) |
| 1779 | conditional-expression | 조건에 따라 결과식을 선택합니다: correctionBased ? _source?.Context.RevisionId ?? "" : p.Source=="IMPORTED" ? _displayedImports.GetValueOrDefault(p.Key)?.Path ?? "" : "" |
| 1779 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Source=="IMPORTED" ? _displayedImports.GetValueOrDefault(p.Key)?.Path ?? "" : "" |
| 1780 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=reference?.Final.XUm |
| 1780 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=reference?.Final.YUm |
| 1781 | assignment | 값을 대상에 대입합니다: ReferenceValueKind=reference?.Kind ?? "" |
| 1781 | assignment | 값을 대상에 대입합니다: ReferenceValueJudge=reference?.Judge ?? "" |
| 1781 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason=referenceReason |
| 1782 | assignment | 값을 대상에 대입합니다: ReferenceKey=p.ProxySource?.ReferenceKey ?? p.StateCopySource?.ReferenceKey ?? "" |
| 1782 | assignment | 값을 대상에 대입합니다: MeasurementToken=p.CorrectionMeasurement?.RawToken ?? "" |
| 1783 | assignment | 값을 대상에 대입합니다: Details=$"DESIGN µm · {p.Judge}\n원측정: {p.OriginalMeasurement?.RawData}\n파일 입력: {p.AdoptedFileMeasurement?.RawData}\n{p.ProxySource?.Reason}\n수동 완료: {p.OperatorResult?.Reason}\n이전 기준 수동값(정보만): {p.ArchivedOperatorResult?.FinalOffset |
| 1785 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing&&!preserveWorkingResult ? projected with { WorkingJudge=initialized?"UNMEASURED":"OK",WorkingXUm=initialized?null:b.XUm,WorkingYUm=initialized?null:b.YUm,IsProxy=false,ReferenceKey="", IsMeasurementStateCleared=false,CanCo |
| 1785 | local-declaration | 지역 변수를 선언합니다: var displayed=editing&&!preserveWorkingResult ? projected with { WorkingJudge=initialized?"UNMEASURED":"OK",WorkingXUm=initialized?null:b.XUm,WorkingYUm=initialized?null:b.YUm,IsProxy=false,ReferenceKey="", IsMeasurementStateClear |
| 1785 | variable-initializer | 변수의 초기값을 지정합니다: displayed=editing&&!preserveWorkingResult ? projected with { WorkingJudge=initialized?"UNMEASURED":"OK",WorkingXUm=initialized?null:b.XUm,WorkingYUm=initialized?null:b.YUm,IsProxy=false,ReferenceKey="", IsMeasurementStateCleared=f |
| 1787 | assignment | 값을 대상에 대입합니다: WorkingJudge=initialized?"UNMEASURED":"OK" |
| 1787 | assignment | 값을 대상에 대입합니다: WorkingXUm=initialized?null:b.XUm |
| 1787 | assignment | 값을 대상에 대입합니다: WorkingYUm=initialized?null:b.YUm |
| 1787 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 1787 | assignment | 값을 대상에 대입합니다: ReferenceKey="" |
| 1787 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?"UNMEASURED":"OK" |
| 1787 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?null:b.XUm |
| 1787 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?null:b.YUm |
| 1788 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=false |
| 1788 | assignment | 값을 대상에 대입합니다: CanCopyReferenceState=false |
| 1789 | assignment | 값을 대상에 대입합니다: IsOperatorResult=false |
| 1789 | assignment | 값을 대상에 대입합니다: OperatorReason="" |
| 1790 | assignment | 값을 대상에 대입합니다: Source=candidate!.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_FILE" |
| 1790 | assignment | 값을 대상에 대입합니다: CanUseImportedForCorrection=false |
| 1790 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidate!.IsMeasurementOffsetInitialization?"OFFSET_INIT":"OFFSET_FILE" |
| 1791 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=!p.Masked |
| 1791 | assignment | 값을 대상에 대입합니다: AppliedLevel=p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1791 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Evaluate(b.XUm,b.YUm,_levelMetric,_levelBounds) |
| 1792 | assignment | 값을 대상에 대입합니다: AppliedMetricUm=p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1792 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Masked&#124;&#124;initialized?null:CManualInspectionLevels.Metric(b.XUm,b.YUm,_levelMetric) |
| 1793 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=null |
| 1793 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 1794 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="작업 Offset을 저장하거나 편집을 취소한 뒤 복사하세요." |
| 1795 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin=initialized?"현재 Cell 초기화 초안 · 값 없음 · 미저장":"가져온 파일 작업값 · 원측정 아님 · 현재 Cell만 미저장" |
| 1795 | assignment | 값을 대상에 대입합니다: MeasurementSourcePath="저장 전 작업값" |
| 1795 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized?"현재 Cell 초기화 초안 · 값 없음 · 미저장":"가져온 파일 작업값 · 원측정 아님 · 현재 Cell만 미저장" |
| 1797 | assignment | 값을 대상에 대입합니다: _pointProjectionCache[p.Key]=(p,applied,displayed) |
| 1797 | return | 호출자에게 값 또는 제어를 반환합니다: return displayed; |
| 1801 | if | 조건에 따라 분기합니다: if (!reusePoints&&points.Count==Snapshot.Points.Count &&points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])).All(same=>same)) |
| 1802 | assignment | 값을 대상에 대입합니다: points=Snapshot.Points |
| 1802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])).All(same=>same) |
| 1802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((point,index)=>ReferenceEquals(point,Snapshot.Points[index])) |
| 1802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(point,Snapshot.Points[index]) |
| 1803 | assignment | 값을 대상에 대입합니다: _pendingPointPublication = false |
| 1803 | if | 조건에 따라 분기합니다: if (!reusePoints) |
| 1804 | local-declaration | 지역 변수를 선언합니다: var op = _engine.Operation; |
| 1804 | local-declaration | 지역 변수를 선언합니다: var validation = candidate?.Validation; |
| 1804 | variable-initializer | 변수의 초기값을 지정합니다: op = _engine.Operation |
| 1804 | variable-initializer | 변수의 초기값을 지정합니다: validation = candidate?.Validation |
| 1805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameSavedFrame(c,_finalOffsets) |
| 1805 | conditional-expression | 조건에 따라 결과식을 선택합니다: _finalOffsets is not null && c is not null && SameSavedFrame(c,_finalOffsets)?_finalOffsets:null |
| 1805 | local-declaration | 지역 변수를 선언합니다: var final=_finalOffsets is not null && c is not null && SameSavedFrame(c,_finalOffsets)?_finalOffsets:null; |
| 1805 | variable-initializer | 변수의 초기값을 지정합니다: final=_finalOffsets is not null && c is not null && SameSavedFrame(c,_finalOffsets)?_finalOffsets:null |
| 1806 | assignment | 값을 대상에 대입합니다: Snapshot = new() { HasFinalOffsetSnapshot=final is not null, FinalOffsetPoints=final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints, FinalInitializedOffsetKeys=final?.InitializedOf |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { HasFinalOffsetSnapshot=final is not null, FinalOffsetPoints=final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints, FinalInitializedOffsetKeys=final?.InitializedOff… |
| 1808 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot=final is not null |
| 1809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) |
| 1809 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints=final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints |
| 1809 | conditional-expression | 조건에 따라 결과식을 선택합니다: final is null?new Dictionary<string,CManualInspectionUiOffset>(StringComparer.Ordinal) :_finalUiPoints |
| 1811 | assignment | 값을 대상에 대입합니다: FinalInitializedOffsetKeys=final?.InitializedOffsetKeys??FrozenSet<string>.Empty |
| 1811 | assignment | 값을 대상에 대입합니다: FinalInitializedPointKeys=final is null?FrozenSet<string>.Empty:_finalInitializedPointKeys |
| 1811 | conditional-expression | 조건에 따라 결과식을 선택합니다: final is null?FrozenSet<string>.Empty:_finalInitializedPointKeys |
| 1812 | assignment | 값을 대상에 대입합니다: FinalAppliedPointKeys=final?.AppliedPointKeys??FrozenSet<string>.Empty |
| 1813 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath=final?.FilePath??"" |
| 1813 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName=final?.FileName??"" |
| 1813 | assignment | 값을 대상에 대입합니다: FinalOffsetSavedAt=final?.SavedAt |
| 1814 | assignment | 값을 대상에 대입합니다: FinalOffsetContentSha256=final?.ContentSha256??"" |
| 1814 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId=final?.RevisionId??"" |
| 1815 | assignment | 값을 대상에 대입합니다: FinalOffsetRowCount=final?.RowCount??0 |
| 1815 | assignment | 값을 대상에 대입합니다: FinalOffsetInitializedRowCount=final?.InitializedRowCount??0 |
| 1815 | assignment | 값을 대상에 대입합니다: FinalOffsetStatusText=_finalOffsetStatus |
| 1816 | assignment | 값을 대상에 대입합니다: LastSavedRevisionId=HasCurrentSaveConfirmation?_lastSavedContext!.RevisionId:"" |
| 1816 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation?_lastSavedContext!.RevisionId:"" |
| 1817 | assignment | 값을 대상에 대입합니다: LastSaveVerificationCode=HasCurrentSaveConfirmation?_lastSaveVerificationCode:"NONE" |
| 1817 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation?_lastSaveVerificationCode:"NONE" |
| 1818 | assignment | 값을 대상에 대입합니다: LastSaveVerificationText=HasCurrentSaveConfirmation?_lastSaveVerificationText:"" |
| 1818 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasCurrentSaveConfirmation?_lastSaveVerificationText:"" |
| 1819 | assignment | 값을 대상에 대입합니다: CanReturnToPreviousWorkspace=_previousWorkspace is not null |
| 1820 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=offsetEdit |
| 1820 | assignment | 값을 대상에 대입합니다: OffsetInitPending=offsetEdit&&candidate!.IsMeasurementOffsetInitialization |
| 1821 | assignment | 값을 대상에 대입합니다: PendingOffsetCellNo=offsetEdit?candidate!.ReplacementCellNo:null |
| 1821 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetEdit?candidate!.ReplacementCellNo:null |
| 1822 | assignment | 값을 대상에 대입합니다: MeasurementSequence=_measurementSequence |
| 1822 | assignment | 값을 대상에 대입합니다: LastMeasuredPointKey=_lastMeasuredPointKey |
| 1822 | assignment | 값을 대상에 대입합니다: LastMeasurementText=_lastMeasurementText |
| 1823 | assignment | 값을 대상에 대입합니다: IsMeasurementInProgress=_isMeasurementInProgress |
| 1823 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKey=_activeMeasurementPointKey |
| 1824 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKeys=_activeMeasurementPointKeys |
| 1825 | assignment | 값을 대상에 대입합니다: OffsetSummaryText=offsetEdit?"현재 Cell 작업값 · 미저장 · 현재 Cell 일괄 보정으로 저장 · 다른 Cell/보호 Offset 유지" :"Manual 측정편차를 기존 Review Offset에 반영 · 현재 Cell 일괄 보정으로 저장 · 다른 Review/보호 Offset 유지" |
| 1825 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetEdit?"현재 Cell 작업값 · 미저장 · 현재 Cell 일괄 보정으로 저장 · 다른 Cell/보호 Offset 유지" :"Manual 측정편차를 기존 Review Offset에 반영 · 현재 Cell 일괄 보정으로 저장 · 다른 Review/보호 Offset 유지" |
| 1827 | assignment | 값을 대상에 대입합니다: CellLayouts=_source?.CellLayouts ?? [] |
| 1827 | assignment | 값을 대상에 대입합니다: GlassWidthMm=_source?.GlassWidthMm ?? 0 |
| 1827 | assignment | 값을 대상에 대입합니다: GlassHeightMm=_source?.GlassHeightMm ?? 0 |
| 1828 | assignment | 값을 대상에 대입합니다: Version=++_version |
| 1828 | assignment | 값을 대상에 대입합니다: RecipeId=c?.RecipeId ?? "—" |
| 1828 | assignment | 값을 대상에 대입합니다: RunId=c?.RunId ?? "—" |
| 1828 | assignment | 값을 대상에 대입합니다: CoordinateSignature=c?.CoordinateSignature ?? "" |
| 1828 | assignment | 값을 대상에 대입합니다: ActiveRevisionId=c?.RevisionId ?? "—" |
| 1829 | assignment | 값을 대상에 대입합니다: SourcePath=_source?.SourcePath ?? "" |
| 1829 | assignment | 값을 대상에 대입합니다: IsSimulation=_backend.IsSimulation |
| 1829 | assignment | 값을 대상에 대입합니다: IsBusy=IsBusy |
| 1830 | assignment | 값을 대상에 대입합니다: ProgressStage=_progressStage |
| 1830 | assignment | 값을 대상에 대입합니다: ProgressText=_progressText |
| 1830 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate=_isProgressIndeterminate |
| 1831 | assignment | 값을 대상에 대입합니다: SyncPending=_syncPending |
| 1831 | assignment | 값을 대상에 대입합니다: SynchronizationText=_synchronizationText |
| 1831 | assignment | 값을 대상에 대입합니다: ImportedResultCount=_source?.ImportedResults.Count ?? 0 |
| 1832 | assignment | 값을 대상에 대입합니다: RecentResults=_source?.RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType |
| 1832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType)).ToArray() |
| 1832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .RecentResults.Select(r=>new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType)) |
| 1832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiResultFile(r.FilePath, $"{r.SavedAt.ToLocalTime():MM-dd HH:mm:ss} · {r.ResultType} · {r.GlassId} · {r.FileName}",r.GlassId,r.SavedAt,r.Source+" / "+r.ResultType) |
| 1833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.SavedAt.ToLocalTime() |
| 1834 | assignment | 값을 대상에 대입합니다: IsReadOnly=false |
| 1834 | assignment | 값을 대상에 대입합니다: HasIncomplete=_engine.HasIncompleteMeasurements |
| 1835 | assignment | 값을 대상에 대입합니다: RemainingCount=op?.RemainingKeys.Count ?? 0 |
| 1835 | assignment | 값을 대상에 대입합니다: CompletedCount=op?.CompletedKeys.Count ?? 0 |
| 1835 | assignment | 값을 대상에 대입합니다: TotalCount=op?.Keys.Count ?? 0 |
| 1836 | assignment | 값을 대상에 대입합니다: StageXmm=_stageX |
| 1836 | assignment | 값을 대상에 대입합니다: StageYmm=_stageY |
| 1836 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=_currentPositionPointKey |
| 1836 | assignment | 값을 대상에 대입합니다: StatusText=_status |
| 1836 | assignment | 값을 대상에 대입합니다: Message=_message |
| 1836 | assignment | 값을 대상에 대입합니다: PersistenceText=_persistence |
| 1836 | assignment | 값을 대상에 대입합니다: Points=points |
| 1837 | assignment | 값을 대상에 대입합니다: CandidateRows=_candidateUiRows |
| 1838 | assignment | 값을 대상에 대입합니다: Revisions=_engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }).ToArray() |
| 1838 | assignment | 값을 대상에 대입합니다: Id=r.Id |
| 1838 | assignment | 값을 대상에 대입합니다: CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss") |
| 1838 | assignment | 값을 대상에 대입합니다: Reason=r.Reason |
| 1838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }).ToArray() |
| 1838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _engine.Revisions.Select(r=>new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason }) |
| 1838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRevision { Id=r.Id,CreatedAt=r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss"),Reason=r.Reason } |
| 1838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.CreatedAt.ToLocalTime().ToString("MM-dd HH:mm:ss") |
| 1838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.CreatedAt.ToLocalTime() |
| 1839 | assignment | 값을 대상에 대입합니다: CandidateStatus=candidate?.State.ToString().ToUpperInvariant() ?? "후보 없음" |
| 1839 | assignment | 값을 대상에 대입합니다: ValidationPassed=validation?.Ok==true |
| 1839 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .State.ToString().ToUpperInvariant() |
| 1839 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .State.ToString() |
| 1840 | assignment | 값을 대상에 대입합니다: CanApply=candidate?.State==EN_MANUAL_CANDIDATE_STATE.Validated && validation?.Ok==true && !_engine.HasIncompleteMeasurements && c?.LineageValid==true && _source?.ReadOnly!=true |
| 1841 | assignment | 값을 대상에 대입합니다: CanRollback=!offsetEdit && _engine.CanUndoOffsets && !IsBusy && _source?.ReadOnly!=true |
| 1842 | assignment | 값을 대상에 대입합니다: CanUndoOffsets=!offsetEdit && _engine.CanUndoOffsets && !IsBusy && _source?.ReadOnly!=true |
| 1843 | assignment | 값을 대상에 대입합니다: CanRedoOffsets=!offsetEdit && _engine.CanRedoOffsets && !IsBusy && _source?.ReadOnly!=true |
| 1844 | assignment | 값을 대상에 대입합니다: UndoOffsetCount=_engine.UndoCount |
| 1844 | assignment | 값을 대상에 대입합니다: RedoOffsetCount=_engine.RedoCount |
| 1845 | assignment | 값을 대상에 대입합니다: CanBulkApply=!IsBusy && !_engine.HasIncompleteMeasurements && c?.LineageValid==true && _source?.ReadOnly!=true && (offsetEdit?candidate!.ReplacementCellNo.HasValue:bulk?.Keys.Count>0) |
| 1846 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetEdit?candidate!.ReplacementCellNo.HasValue:bulk?.Keys.Count>0 |
| 1847 | assignment | 값을 대상에 대입합니다: BulkEligibleCount=bulk?.Keys.Count ?? 0 |
| 1848 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=cellBulkCounts |
| 1848 | assignment | 값을 대상에 대입합니다: CellBulkEligiblePointKeys=cellBulkKeys |
| 1848 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=cellBulkTexts |
| 1849 | assignment | 값을 대상에 대입합니다: BulkSummaryText=bulk is null?"측정된 보정 대상 없음":$"모델 전체 {bulk.Keys.Count:N0}점 · NG {bulk.ExcludedNg:N0} / 미측정 {bulk.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {bulk.ExcludedInvalid:N0} / 수치한계 {bulk.ExcludedNumeric:N0} / 이미 누적됨 {bulk.Exclud |
| 1849 | conditional-expression | 조건에 따라 결과식을 선택합니다: bulk is null?"측정된 보정 대상 없음":$"모델 전체 {bulk.Keys.Count:N0}점 · NG {bulk.ExcludedNg:N0} / 미측정 {bulk.ExcludedUnmeasured:N0} / 장치 모드·출처 불일치 {bulk.ExcludedInvalid:N0} / 수치한계 {bulk.ExcludedNumeric:N0} / 이미 누적됨 {bulk.ExcludedConsumed:N0} / |
| 1850 | assignment | 값을 대상에 대입합니다: OffsetHistoryText=$"되돌리기 {_engine.UndoCount}/10 · 다시 적용 {_engine.RedoCount}회" |
| 1851 | assignment | 값을 대상에 대입합니다: CanUndoCopy=_engine.CanUndoReferenceCopy |
| 1851 | assignment | 값을 대상에 대입합니다: AllowManual=_allowManual |
| 1852 | assignment | 값을 대상에 대입합니다: ValidationErrors=validation?.Errors ?? [] |
| 1852 | assignment | 값을 대상에 대입합니다: ValidationWarnings=validation?.Warnings ?? [] |
| 1852 | assignment | 값을 대상에 대입합니다: MaxCandidateDeltaUm=validation?.MaxDeltaUm ?? 0 |
| 1853 | assignment | 값을 대상에 대입합니다: MaxCandidateTotalUm=validation?.MaxTotalUm ?? 0 |
| 1853 | assignment | 값을 대상에 대입합니다: ToleranceXUm=_source?.ToleranceXUm ?? 5 |
| 1853 | assignment | 값을 대상에 대입합니다: ToleranceYUm=_source?.ToleranceYUm ?? 5 |
| 1854 | assignment | 값을 대상에 대입합니다: DeltaLimitUm=_engine.Limits?.MaxDeltaUm ?? 30 |
| 1854 | assignment | 값을 대상에 대입합니다: TotalLimitUm=_engine.Limits?.MaxTotalUm ?? 200 |
| 1854 | assignment | 값을 대상에 대입합니다: ScannerFieldMm=_engine.Limits?.FieldWidthMm ?? 5 |
| 1855 | assignment | 값을 대상에 대입합니다: LevelMetric=_levelMetric |
| 1855 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=_levelBounds.ToArray() |
| 1855 | assignment | 값을 대상에 대입합니다: LevelNames=_levelNames.ToArray() |
| 1855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _levelBounds.ToArray() |
| 1855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _levelNames.ToArray() |
| 1856 | assignment | 값을 대상에 대입합니다: CommonReviewLevelBoundsUm=[commonReviewLevels.Level1Maximum*1000.0,commonReviewLevels.Level2Maximum*1000.0,commonReviewLevels.Level3Maximum*1000.0] |
| 1857 | assignment | 값을 대상에 대입합니다: CommonReviewLevelColors=[commonReviewLevels.Level1Color,commonReviewLevels.Level2Color,commonReviewLevels.Level3Color,commonReviewLevels.Level4Color] |
| 1861 | if | 조건에 따라 분기합니다: if (Changed is { } changed) |
| 1862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: changed.GetInvocationList() |
| 1862 | foreach | 컬렉션 요소를 순회합니다: foreach (EventHandler observer in changed.GetInvocationList()) |
| 1863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observer(this, EventArgs.Empty) |
| 1863 | try | 예외 처리 범위입니다: try |
| 1864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TraceObserverFailure("snapshot observer", error) |
| 1864 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Publish"]
 N0["L1702 if"]
 M -->|포함| N0
 N1["L1703 try"]
 N0 -->|포함| N1
 N2["L1706 foreach"]
 N1 -->|포함| N2
 N3["L1719 catch"]
 N1 -->|포함| N3
 N4["L1720 if"]
 M -->|포함| N4
 N5["L1728 if"]
 M -->|포함| N5
 N6["L1734 if"]
 M -->|포함| N6
 N7["L1746 if"]
 M -->|포함| N7
 N8["L1751 if"]
 M -->|포함| N8
 N9["L1756 if"]
 M -->|포함| N9
 N10["L1757 else"]
 N9 -->|포함| N10
 N11["L1757 if"]
 N9 -->|포함| N11
 N12["L1758 else"]
 N10 -->|포함| N12
 N13["L1758 if"]
 N10 -->|포함| N13
 N14["L1760 else"]
 N12 -->|포함| N14
 N15["L1761 try"]
 N14 -->|포함| N15
 N16["L1762 catch"]
 N15 -->|포함| N16
 N17["L1801 if"]
 M -->|포함| N17
 N18["L1803 if"]
 M -->|포함| N18
 N19["L1861 if"]
 M -->|포함| N19
 N20["L1862 foreach"]
 N19 -->|포함| N20
 N21["L1863 try"]
 N20 -->|포함| N21
 N22["L1864 catch"]
 N21 -->|포함| N22
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TraceObserverFailure` · L1866–1870

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1866–1870](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1866-L1870)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.TraceObserverFailure(string, System.Exception) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observer | string | None | False /  |
| error | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:603–603](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L603-L603) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1381–1381](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1381-L1381) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1383–1383](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1383-L1383) | TraceObserverFailure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1864–1864](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1864-L1864) | TraceObserverFailure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1868 | System.Diagnostics.Trace.TraceError | resolved | void System.Diagnostics.Trace.TraceError(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Trace.TraceError($"Manual Inspection {observer}: {error}") |
| 1868 | try | 예외 처리 범위입니다: try |
| 1869 | catch | 지정 예외를 처리합니다: catch  |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TraceObserverFailure"]
 N0["L1868 try"]
 M -->|포함| N0
 N1["L1869 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCommonReviewLevels` · L1871–1876

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1871–1876](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1871-L1876)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS Drilling.UI.Menu.Menus.CManualInspectionController.ReadCommonReviewLevels() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1692–1692](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1692-L1692) | ReadCommonReviewLevels | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1873 | _reviewLevelSettingsProvider | resolved · 동적 구현 선택 가능 | Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewLevelSettingsProvider() |
| 1873 | return | 호출자에게 값 또는 제어를 반환합니다: return _reviewLevelSettingsProvider(); |
| 1873 | try | 예외 처리 범위입니다: try |
| 1874 | catch | 지정 예외를 처리합니다: catch (InvalidDataException) |
| 1874 | return | 호출자에게 값 또는 제어를 반환합니다: return CReviewResultLevelSettings.Default; |
| 1875 | catch | 지정 예외를 처리합니다: catch (FormatException) |
| 1875 | return | 호출자에게 값 또는 제어를 반환합니다: return CReviewResultLevelSettings.Default; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadCommonReviewLevels"]
 N0["L1873 try"]
 M -->|포함| N0
 N1["L1874 catch"]
 N0 -->|포함| N1
 N2["L1875 catch"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnUi` · L1877–1881

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1877–1881](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1877-L1881)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionController.OnUi(System.Action) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | System.Action | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:172–175](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L172-L175) | OnUi | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1039–1054](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1039-L1054) | OnUi | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1055–1056](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1055-L1056) | OnUi | False |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1057–1066](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1057-L1066) | OnUi | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1880 | dispatcher.CheckAccess | unresolved | None |
| 1880 | action | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 1880 | dispatcher.Invoke | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1879 | local-declaration | 지역 변수를 선언합니다: var dispatcher = Application.Current?.Dispatcher; |
| 1879 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher = Application.Current?.Dispatcher |
| 1880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.CheckAccess() |
| 1880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 1880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.Invoke(action, DispatcherPriority.Normal) |
| 1880 | else | 앞 조건이 거짓인 경로입니다: else |
| 1880 | if | 조건에 따라 분기합니다: if (dispatcher is null &#124;&#124; dispatcher.CheckAccess()) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnUi"]
 N0["L1880 else"]
 M -->|포함| N0
 N1["L1880 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DefaultChooseFile` · L1882–1888

[Drilling.UI/Menu/Menus/CManualInspectionController.cs:1882–1888](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1882-L1888)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionController.DefaultChooseFile(bool, string?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionController.cs:718:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| save | bool | None | False /  |
| extension | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1886 | new SaveFileDialog | unresolved | None |
| 1886 | DateTime.Now.ToString | resolved | string System.DateTime.ToString(string?) |
| 1886 | d.ShowDialog | unresolved | None |
| 1887 | new OpenFileDialog | unresolved | None |
| 1887 | open.ShowDialog | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1884 | conditional-expression | 조건에 따라 결과식을 선택합니다: extension=="offset" ? "통합 Offset (*.csv;*.json)&#124;*.csv;*.json&#124;CSV (*.csv)&#124;*.csv&#124;Offset JSON (*.json)&#124;*.json" : extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json" |
| 1884 | local-declaration | 지역 변수를 선언합니다: var filter = extension=="offset" ? "통합 Offset (*.csv;*.json)&#124;*.csv;*.json&#124;CSV (*.csv)&#124;*.csv&#124;Offset JSON (*.json)&#124;*.json" : extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json"; |
| 1884 | variable-initializer | 변수의 초기값을 지정합니다: filter = extension=="offset" ? "통합 Offset (*.csv;*.json)&#124;*.csv;*.json&#124;CSV (*.csv)&#124;*.csv&#124;Offset JSON (*.json)&#124;*.json" : extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json" |
| 1885 | conditional-expression | 조건에 따라 결과식을 선택합니다: extension=="csv" ? "CSV (*.csv)&#124;*.csv" : "Native workspace JSON (*.json)&#124;*.json" |
| 1886 | assignment | 값을 대상에 대입합니다: Filter=filter |
| 1886 | assignment | 값을 대상에 대입합니다: DefaultExt="."+extension |
| 1886 | assignment | 값을 대상에 대입합니다: FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") |
| 1886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SaveFileDialog { Filter=filter,DefaultExt="."+extension,FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") } |
| 1886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTime.Now.ToString("yyyyMMdd_HHmmss") |
| 1886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: d.ShowDialog() |
| 1886 | conditional-expression | 조건에 따라 결과식을 선택합니다: d.ShowDialog()==true?d.FileName:null |
| 1886 | if | 조건에 따라 분기합니다: if (save) |
| 1886 | local-declaration | 지역 변수를 선언합니다: var d=new SaveFileDialog { Filter=filter,DefaultExt="."+extension,FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") }; |
| 1886 | return | 호출자에게 값 또는 제어를 반환합니다: return d.ShowDialog()==true?d.FileName:null; |
| 1886 | variable-initializer | 변수의 초기값을 지정합니다: d=new SaveFileDialog { Filter=filter,DefaultExt="."+extension,FileName="A3_Manual_Inspection_"+DateTime.Now.ToString("yyyyMMdd_HHmmss") } |
| 1887 | assignment | 값을 대상에 대입합니다: Filter=filter |
| 1887 | assignment | 값을 대상에 대입합니다: CheckFileExists=true |
| 1887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OpenFileDialog { Filter=filter,CheckFileExists=true } |
| 1887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: open.ShowDialog() |
| 1887 | conditional-expression | 조건에 따라 결과식을 선택합니다: open.ShowDialog()==true?open.FileName:null |
| 1887 | local-declaration | 지역 변수를 선언합니다: var open=new OpenFileDialog { Filter=filter,CheckFileExists=true }; |
| 1887 | return | 호출자에게 값 또는 제어를 반환합니다: return open.ShowDialog()==true?open.FileName:null; |
| 1887 | variable-initializer | 변수의 초기값을 지정합니다: open=new OpenFileDialog { Filter=filter,CheckFileExists=true } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DefaultChooseFile"]
 N0["L1886 if"]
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
