# Drilling.UI/Menu/Menus/CManualInspectionBackend.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 875c6e3d86fe2e86d2311efdc82aab829c76fb95406ee2c4b376795adf9f0cd5 |
| 파일 분류 | code |
| 원본 크기/행 | 111,088 bytes / 1,458 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/ae66da455eecf95f4ad6.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| IManualInspectionBackend | InterfaceDeclaration | 22–77 | IManualInspectionBackend |
| CManualInspectionSource | RecordDeclaration | 79–109 | CManualInspectionSource |
| CManualInspectionSavedOffsetSnapshot | RecordDeclaration | 115–119 | CManualInspectionSavedOffsetSnapshot |
| CManualInspectionImportedResult | RecordDeclaration | 121–121 | CManualInspectionImportedResult |
| CManualInspectionMeasurement | RecordDeclaration | 123–124 | CManualInspectionMeasurement |
| CManualInspectionPosition | RecordDeclaration | 127–127 | CManualInspectionPosition |
| CManualInspectionBackend | ClassDeclaration | 134–1458 | CManualInspectionBackend: IManualInspectionBackend |
| CachedResult | RecordDeclaration | 606–606 | CachedResult |
| SavedRead | RecordDeclaration | 755–755 | SavedRead |
| Reservation | RecordDeclaration | 1457–1457 | Reservation |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| IsSimulation | PropertyDeclaration | L24–24 | bool Drilling.UI.Menu.Menus.IManualInspectionBackend.IsSimulation |
| get_IsSimulation | GetAccessorDeclaration | L24–24 | bool Drilling.UI.Menu.Menus.IManualInspectionBackend.IsSimulation.get |
| StateDirectory | PropertyDeclaration | L25–25 | string Drilling.UI.Menu.Menus.IManualInspectionBackend.StateDirectory |
| get_StateDirectory | GetAccessorDeclaration | L25–25 | string Drilling.UI.Menu.Menus.IManualInspectionBackend.StateDirectory.get |
| LastSavedValues | PropertyDeclaration | L26–26 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.IManualInspectionBackend.LastSavedValues |
| ConsumedMeasurements | PropertyDeclaration | L27–27 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Drilling.UI.Menu.Menus.IManualInspectionBackend.ConsumedMeasurements |
| WatchRoots | PropertyDeclaration | L28–28 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.IManualInspectionBackend.WatchRoots |
| ImportedInitializedOffsetKeys | PropertyDeclaration | L29–29 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.IManualInspectionBackend.ImportedInitializedOffsetKeys |
| LoadAsync | MethodDeclaration | L30–30 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Drilling.UI.Menu.Menus.IManualInspectionBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| ReadSavedOffsetSnapshotAsync | MethodDeclaration | L31–32 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.IManualInspectionBackend.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ExportFinalOffsetBundleAsync | MethodDeclaration | L33–34 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.IManualInspectionBackend.ExportFinalOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| ExportCurrentOffsetCsvAsync | MethodDeclaration | L35–36 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.IManualInspectionBackend.ExportCurrentOffsetCsvAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken, bool) |
| ImportedOffsetDescription | PropertyDeclaration | L37–37 | string Drilling.UI.Menu.Menus.IManualInspectionBackend.ImportedOffsetDescription |
| EnsureCurrentAsync | MethodDeclaration | L38–38 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.IManualInspectionBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ReadCurrentPositionAsync | MethodDeclaration | L39–40 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> Drilling.UI.Menu.Menus.IManualInspectionBackend.ReadCurrentPositionAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| GuardOperation | MethodDeclaration | L41–41 | void Drilling.UI.Menu.Menus.IManualInspectionBackend.GuardOperation() |
| ExecutePointAsync | MethodDeclaration | L42–43 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Drilling.UI.Menu.Menus.IManualInspectionBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L44–45 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.IManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L46–52 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.IManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L53–60 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.IManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| SaveAsync | MethodDeclaration | L61–63 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.IManualInspectionBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| SaveCumulativeAsync | MethodDeclaration | L64–69 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.IManualInspectionBackend.SaveCumulativeAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| ExportOffsetBundleAsync | MethodDeclaration | L70–72 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.IManualInspectionBackend.ExportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, bool, System.Threading.CancellationToken) |
| ImportOffsetBundleAsync | MethodDeclaration | L73–75 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Drilling.UI.Menu.Menus.IManualInspectionBackend.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| Stop | MethodDeclaration | L76–76 | void Drilling.UI.Menu.Menus.IManualInspectionBackend.Stop() |
| ReadOnly | PropertyDeclaration | L85–85 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.ReadOnly |
| get_ReadOnly | GetAccessorDeclaration | L85–85 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.ReadOnly.get |
| set_ReadOnly | InitAccessorDeclaration | L85–85 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ReadOnly.init |
| AppliedOffsetKeys | PropertyDeclaration | L87–87 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionSource.AppliedOffsetKeys |
| get_AppliedOffsetKeys | GetAccessorDeclaration | L87–87 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionSource.AppliedOffsetKeys.get |
| set_AppliedOffsetKeys | InitAccessorDeclaration | L87–87 | void Drilling.UI.Menu.Menus.CManualInspectionSource.AppliedOffsetKeys.init |
| ImportedResults | PropertyDeclaration | L88–89 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> Drilling.UI.Menu.Menus.CManualInspectionSource.ImportedResults |
| get_ImportedResults | GetAccessorDeclaration | L88–88 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> Drilling.UI.Menu.Menus.CManualInspectionSource.ImportedResults.get |
| set_ImportedResults | InitAccessorDeclaration | L88–88 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ImportedResults.init |
| RecentResults | PropertyDeclaration | L90–90 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Drilling.UI.Menu.Menus.CManualInspectionSource.RecentResults |
| get_RecentResults | GetAccessorDeclaration | L90–90 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Drilling.UI.Menu.Menus.CManualInspectionSource.RecentResults.get |
| set_RecentResults | InitAccessorDeclaration | L90–90 | void Drilling.UI.Menu.Menus.CManualInspectionSource.RecentResults.init |
| ObservationFingerprint | PropertyDeclaration | L91–91 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ObservationFingerprint |
| get_ObservationFingerprint | GetAccessorDeclaration | L91–91 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ObservationFingerprint.get |
| set_ObservationFingerprint | InitAccessorDeclaration | L91–91 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ObservationFingerprint.init |
| CellLayouts | PropertyDeclaration | L92–92 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Menu.Menus.CManualInspectionSource.CellLayouts |
| get_CellLayouts | GetAccessorDeclaration | L92–92 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Menu.Menus.CManualInspectionSource.CellLayouts.get |
| set_CellLayouts | InitAccessorDeclaration | L92–92 | void Drilling.UI.Menu.Menus.CManualInspectionSource.CellLayouts.init |
| GlassWidthMm | PropertyDeclaration | L93–93 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassWidthMm |
| get_GlassWidthMm | GetAccessorDeclaration | L93–93 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassWidthMm.get |
| set_GlassWidthMm | InitAccessorDeclaration | L93–93 | void Drilling.UI.Menu.Menus.CManualInspectionSource.GlassWidthMm.init |
| GlassHeightMm | PropertyDeclaration | L94–94 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassHeightMm |
| get_GlassHeightMm | GetAccessorDeclaration | L94–94 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassHeightMm.get |
| set_GlassHeightMm | InitAccessorDeclaration | L94–94 | void Drilling.UI.Menu.Menus.CManualInspectionSource.GlassHeightMm.init |
| InitializationCellNos | PropertyDeclaration | L96–96 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationCellNos |
| get_InitializationCellNos | GetAccessorDeclaration | L96–96 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationCellNos.get |
| set_InitializationCellNos | InitAccessorDeclaration | L96–96 | void Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationCellNos.init |
| InitializationOffsetKeys | PropertyDeclaration | L98–98 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationOffsetKeys |
| get_InitializationOffsetKeys | GetAccessorDeclaration | L98–98 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationOffsetKeys.get |
| set_InitializationOffsetKeys | InitAccessorDeclaration | L98–98 | void Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationOffsetKeys.init |
| HasExplicitMeasurementState | PropertyDeclaration | L100–100 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.HasExplicitMeasurementState |
| get_HasExplicitMeasurementState | GetAccessorDeclaration | L100–100 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.HasExplicitMeasurementState.get |
| set_HasExplicitMeasurementState | InitAccessorDeclaration | L100–100 | void Drilling.UI.Menu.Menus.CManualInspectionSource.HasExplicitMeasurementState.init |
| StoredInitializedOffsetKeys | PropertyDeclaration | L102–102 | System.Collections.Generic.IReadOnlySet<string>? Drilling.UI.Menu.Menus.CManualInspectionSource.StoredInitializedOffsetKeys |
| get_StoredInitializedOffsetKeys | GetAccessorDeclaration | L102–102 | System.Collections.Generic.IReadOnlySet<string>? Drilling.UI.Menu.Menus.CManualInspectionSource.StoredInitializedOffsetKeys.get |
| set_StoredInitializedOffsetKeys | InitAccessorDeclaration | L102–102 | void Drilling.UI.Menu.Menus.CManualInspectionSource.StoredInitializedOffsetKeys.init |
| ShiftOffsetXmm | PropertyDeclaration | L103–103 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetXmm |
| get_ShiftOffsetXmm | GetAccessorDeclaration | L103–103 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetXmm.get |
| set_ShiftOffsetXmm | InitAccessorDeclaration | L103–103 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetXmm.init |
| ShiftOffsetYmm | PropertyDeclaration | L104–104 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetYmm |
| get_ShiftOffsetYmm | GetAccessorDeclaration | L104–104 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetYmm.get |
| set_ShiftOffsetYmm | InitAccessorDeclaration | L104–104 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetYmm.init |
| SavedOffsets | PropertyDeclaration | L105–105 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionSource.SavedOffsets |
| get_SavedOffsets | GetAccessorDeclaration | L105–105 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionSource.SavedOffsets.get |
| set_SavedOffsets | InitAccessorDeclaration | L105–105 | void Drilling.UI.Menu.Menus.CManualInspectionSource.SavedOffsets.init |
| ResultType | PropertyDeclaration | L107–107 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ResultType |
| get_ResultType | GetAccessorDeclaration | L107–107 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ResultType.get |
| set_ResultType | InitAccessorDeclaration | L107–107 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ResultType.init |
| ResultLineCount | PropertyDeclaration | L108–108 | int Drilling.UI.Menu.Menus.CManualInspectionSource.ResultLineCount |
| get_ResultLineCount | GetAccessorDeclaration | L108–108 | int Drilling.UI.Menu.Menus.CManualInspectionSource.ResultLineCount.get |
| set_ResultLineCount | InitAccessorDeclaration | L108–108 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ResultLineCount.init |
| _recipe | FieldDeclaration | L140–140 | Drilling.Common.Managers.ST_RECIPE_DEFINITION? Drilling.UI.Menu.Menus.CManualInspectionBackend._recipe |
| _latest | FieldDeclaration | L141–141 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? Drilling.UI.Menu.Menus.CManualInspectionBackend._latest |
| _parameters | FieldDeclaration | L142–142 | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CManualInspectionBackend._parameters |
| _targets | FieldDeclaration | L143–143 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT> Drilling.UI.Menu.Menus.CManualInspectionBackend._targets |
| _plans | FieldDeclaration | L144–144 | System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN> Drilling.UI.Menu.Menus.CManualInspectionBackend._plans |
| _shots | FieldDeclaration | L145–145 | System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> Drilling.UI.Menu.Menus.CManualInspectionBackend._shots |
| _baseline | FieldDeclaration | L146–146 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionBackend._baseline |
| _resultCache | FieldDeclaration | L147–147 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult> Drilling.UI.Menu.Menus.CManualInspectionBackend._resultCache |
| _sourceRun | FieldDeclaration | L148–148 | string Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceRun |
| _sourceSimulation | FieldDeclaration | L149–149 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceSimulation |
| _sourceStageSimulation | FieldDeclaration | L150–150 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceStageSimulation |
| _sourceVisionSimulation | FieldDeclaration | L151–151 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceVisionSimulation |
| _shiftX | FieldDeclaration | L152–152 | double Drilling.UI.Menu.Menus.CManualInspectionBackend._shiftX |
| _shiftY | FieldDeclaration | L152–152 | double Drilling.UI.Menu.Menus.CManualInspectionBackend._shiftY |
| _legacyInitializationRevision | FieldDeclaration | L153–153 | string Drilling.UI.Menu.Menus.CManualInspectionBackend._legacyInitializationRevision |
| _legacyInitializationConfirmed | FieldDeclaration | L154–154 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._legacyInitializationConfirmed |
| LastSavedValues | PropertyDeclaration | L155–155 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionBackend.LastSavedValues |
| get_LastSavedValues | GetAccessorDeclaration | L155–155 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionBackend.LastSavedValues.get |
| set_LastSavedValues | SetAccessorDeclaration | L155–155 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.LastSavedValues.set |
| ConsumedMeasurements | PropertyDeclaration | L156–156 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ConsumedMeasurements |
| get_ConsumedMeasurements | GetAccessorDeclaration | L156–156 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ConsumedMeasurements.get |
| set_ConsumedMeasurements | SetAccessorDeclaration | L156–156 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.ConsumedMeasurements.set |
| IsSimulation | PropertyDeclaration | L157–164 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsSimulation |
| get_IsSimulation | GetAccessorDeclaration | L159–163 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsSimulation.get |
| StateDirectory | PropertyDeclaration | L165–165 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.StateDirectory |
| WatchRoots | PropertyDeclaration | L166–167 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.WatchRoots |
| ImportedInitializedOffsetKeys | PropertyDeclaration | L168–168 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedInitializedOffsetKeys |
| get_ImportedInitializedOffsetKeys | GetAccessorDeclaration | L168–168 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedInitializedOffsetKeys.get |
| set_ImportedInitializedOffsetKeys | SetAccessorDeclaration | L168–168 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedInitializedOffsetKeys.set |
| ImportedOffsetDescription | PropertyDeclaration | L169–169 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedOffsetDescription |
| get_ImportedOffsetDescription | GetAccessorDeclaration | L169–169 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedOffsetDescription.get |
| set_ImportedOffsetDescription | SetAccessorDeclaration | L169–169 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedOffsetDescription.set |
| CurrentSimulationModes | MethodDeclaration | L171–186 | (bool Stage, bool Vision) Drilling.UI.Menu.Menus.CManualInspectionBackend.CurrentSimulationModes() |
| DeviceMode | LocalFunctionStatement | L180–184 | bool DeviceMode(Drilling.Common.Interface.EN_EQP_MODULE, int) |
| Mode | MethodDeclaration | L188–193 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Mode(bool?) |
| GuardOperation | MethodDeclaration | L195–206 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.GuardOperation() |
| LoadAsync | MethodDeclaration | L208–439 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Drilling.UI.Menu.Menus.CManualInspectionBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| BuildCellLayouts | MethodDeclaration | L446–474 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Menu.Menus.CManualInspectionBackend.BuildCellLayouts(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| RestoreLegacyInitializationMetadata | MethodDeclaration | L481–526 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.UI.Menu.Menus.CManualInspectionBackend.RestoreLegacyInitializationMetadata(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.CancellationToken) |
| LegacyStateReason | MethodDeclaration | L528–571 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.LegacyStateReason(string, System.DateTimeOffset?, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Threading.CancellationToken) |
| ReadResult | MethodDeclaration | L573–588 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadResult(string, System.Threading.CancellationToken) |
| ObservationFingerprint | MethodDeclaration | L590–599 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ObservationFingerprint(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA?, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, string) |
| FileStamp | MethodDeclaration | L601–605 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.FileStamp(string) |
| EnsureCurrentAsync | MethodDeclaration | L608–632 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ReadRecipesOffUiAsync | MethodDeclaration | L634–635 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadRecipesOffUiAsync(System.Threading.CancellationToken) |
| ReadLatestOffsetOffUiAsync | MethodDeclaration | L637–638 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadLatestOffsetOffUiAsync(string, System.Threading.CancellationToken) |
| ReadSavedOffsetSnapshotAsync | MethodDeclaration | L640–642 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ExportFinalOffsetBundleAsync | MethodDeclaration | L644–652 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.CManualInspectionBackend.ExportFinalOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| ExportCurrentOffsetCsvAsync | MethodDeclaration | L656–691 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.CManualInspectionBackend.ExportCurrentOffsetCsvAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken, bool) |
| RequireOffsetCsvExportPath | MethodDeclaration | L693–718 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.RequireOffsetCsvExportPath(string, string, bool) |
| IsInsidePath | MethodDeclaration | L720–725 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsInsidePath(string, string) |
| FindGitAncestor | MethodDeclaration | L726–731 | string? Drilling.UI.Menu.Menus.CManualInspectionBackend.FindGitAncestor(string) |
| IsRecipeConfigurationPath | MethodDeclaration | L732–738 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsRecipeConfigurationPath(string) |
| FindRecipeOffsetDirectory | MethodDeclaration | L739–745 | string? Drilling.UI.Menu.Menus.CManualInspectionBackend.FindRecipeOffsetDirectory(string) |
| AssertNoLinkedCsvPath | MethodDeclaration | L746–753 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.AssertNoLinkedCsvPath(string) |
| ReadSavedState | MethodDeclaration | L757–832 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionBackend.SavedRead> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadSavedState(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| SavedSnapshot | MethodDeclaration | L834–839 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot Drilling.UI.Menu.Menus.CManualInspectionBackend.SavedSnapshot(Drilling.UI.Menu.Menus.CManualInspectionSource, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| ReadCurrentPositionAsync | MethodDeclaration | L841–861 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadCurrentPositionAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| FindPositionTargets | MethodDeclaration | L863–868 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.FindPositionTargets(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double, double) |
| ExecutePointAsync | MethodDeclaration | L870–900 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L902–904 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L906–909 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L911–958 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| CreateSingleFlyingRequest | MethodDeclaration | L960–970 | Drilling.Common.Review.ST_FINE_REVIEW_REQUEST Drilling.UI.Menu.Menus.CManualInspectionBackend.CreateSingleFlyingRequest(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_FINE_REVIEW_LINE, Drilling.Common.Review.ST_FINE_REVIEW_CONTEXT) |
| SaveAsync | MethodDeclaration | L972–975 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| SaveCumulativeAsync | MethodDeclaration | L977–980 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.SaveCumulativeAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| SaveCoreAsync | MethodDeclaration | L982–1071 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.SaveCoreAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| BuildWorkingRows | MethodDeclaration | L1073–1115 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.UI.Menu.Menus.CManualInspectionBackend.BuildWorkingRows(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool) |
| SourceWithSaveState | MethodDeclaration | L1117–1152 | Drilling.UI.Menu.Menus.CManualInspectionSource Drilling.UI.Menu.Menus.CManualInspectionBackend.SourceWithSaveState(Drilling.UI.Menu.Menus.CManualInspectionSource, string) |
| ReadKeys | LocalFunctionStatement | L1126–1135 | System.Collections.Generic.HashSet<string>? ReadKeys(string) |
| ExportOffsetBundleAsync | MethodDeclaration | L1159–1223 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, bool, System.Threading.CancellationToken) |
| ImportOffsetBundleAsync | MethodDeclaration | L1229–1285 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| ImportOffsetCsvAsync | MethodDeclaration | L1287–1335 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportOffsetCsvAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| ValidateWorkingValues | MethodDeclaration | L1337–1346 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.ValidateWorkingValues(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| WrittenRow | MethodDeclaration | L1348–1352 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.UI.Menu.Menus.CManualInspectionBackend.WrittenRow(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| Written | LocalFunctionStatement | L1350–1350 | double Written(double) |
| RequireBundlePath | MethodDeclaration | L1354–1366 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.RequireBundlePath(string) |
| Stop | MethodDeclaration | L1368–1368 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.Stop() |
| Field | MethodDeclaration | L1369–1372 | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.UI.Menu.Menus.CManualInspectionBackend.Field(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) |
| Parameters | MethodDeclaration | L1373–1380 | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CManualInspectionBackend.Parameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) |
| RunIdentity | MethodDeclaration | L1381–1386 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.RunIdentity() |
| ResolveCompletion | MethodDeclaration | L1387–1396 | (Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION? Completion, bool Ambiguous) Drilling.UI.Menu.Menus.CManualInspectionBackend.ResolveCompletion(string, string?, System.DateTimeOffset?, Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION?) |
| LegacyRunIdentity | MethodDeclaration | L1397–1401 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.LegacyRunIdentity() |
| CreateRunIdentity | MethodDeclaration | L1402–1409 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.CreateRunIdentity(string, string?, string?, string?, System.DateTimeOffset?, System.DateTimeOffset?, double?, double?) |
| Measurement | MethodDeclaration | L1410–1417 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT Drilling.UI.Menu.Menus.CManualInspectionBackend.Measurement(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string, int, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, double, double, string) |
| Signature | MethodDeclaration | L1418–1422 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Signature(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ShiftSignature | MethodDeclaration | L1423–1423 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ShiftSignature() |
| CoordinateSignature | MethodDeclaration | L1424–1424 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.CoordinateSignature() |
| Digest | MethodDeclaration | L1425–1425 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Digest(string) |
| DigestFile | MethodDeclaration | L1426–1426 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.DigestFile(string) |
| Revision | MethodDeclaration | L1427–1428 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Revision(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| Normalize | MethodDeclaration | L1429–1429 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Normalize(string) |
| SamePath | MethodDeclaration | L1430–1435 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.SamePath(string, string) |
| InferResultType | MethodDeclaration | L1436–1446 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.InferResultType(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) |
| OffsetKey | MethodDeclaration | L1447–1447 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.OffsetKey(int, int) |
| Int | MethodDeclaration | L1448–1448 | int Drilling.UI.Menu.Menus.CManualInspectionBackend.Int(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| Number | MethodDeclaration | L1449–1450 | double Drilling.UI.Menu.Menus.CManualInspectionBackend.Number(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, double) |
| AtomicText | MethodDeclaration | L1451–1456 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.AtomicText(string, string) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `IsSimulation` · L24–24

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.IManualInspectionBackend.IsSimulation |
| 접근/수식자 | Public /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSimulation` · L24–24

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.IManualInspectionBackend.IsSimulation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L25–25

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.IManualInspectionBackend.StateDirectory |
| 접근/수식자 | Public /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StateDirectory` · L25–25

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.IManualInspectionBackend.StateDirectory.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSavedValues` · L26–26

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.IManualInspectionBackend.LastSavedValues |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ConsumedMeasurements` · L27–27

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Drilling.UI.Menu.Menus.IManualInspectionBackend.ConsumedMeasurements |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WatchRoots` · L28–28

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.IManualInspectionBackend.WatchRoots |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedInitializedOffsetKeys` · L29–29

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.IManualInspectionBackend.ImportedInitializedOffsetKeys |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 29 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L30–30

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Drilling.UI.Menu.Menus.IManualInspectionBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| resultPath | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| displayKeys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedOffsetSnapshotAsync` · L31–32

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:31–32](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L31-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.IManualInspectionBackend.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 32 | Task.FromResult<CManualInspectionSavedOffsetSnapshot?> | resolved | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> System.Threading.Tasks.Task.FromResult<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?>(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult<CManualInspectionSavedOffsetSnapshot?>(null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportFinalOffsetBundleAsync` · L33–34

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:33–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L33-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.IManualInspectionBackend.ExportFinalOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException("이 연결은 최종 저장 Offset 내보내기를 지원하지 않습니다.") |
| 34 | throw | 예외를 발생/전달합니다: throw new NotSupportedException("이 연결은 최종 저장 Offset 내보내기를 지원하지 않습니다.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportCurrentOffsetCsvAsync` · L35–36

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:35–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L35-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.IManualInspectionBackend.ExportCurrentOffsetCsvAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken, bool) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| overwriteConfirmed | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 36 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException("이 연결은 현재 Offset CSV 내보내기를 지원하지 않습니다.") |
| 36 | throw | 예외를 발생/전달합니다: throw new NotSupportedException("이 연결은 현재 Offset CSV 내보내기를 지원하지 않습니다.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedOffsetDescription` · L37–37

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.IManualInspectionBackend.ImportedOffsetDescription |
| 접근/수식자 | Public /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L38–38

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.IManualInspectionBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCurrentPositionAsync` · L39–40

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:39–40](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L39-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> Drilling.UI.Menu.Menus.IManualInspectionBackend.ReadCurrentPositionAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 40 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException("현재 위치 확인을 지원하지 않는 연결입니다.") |
| 40 | throw | 예외를 발생/전달합니다: throw new NotSupportedException("현재 위치 확인을 지원하지 않는 연결입니다.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L41–41

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.IManualInspectionBackend.GuardOperation() |
| 접근/수식자 | Public /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L42–43

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:42–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L42-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Drilling.UI.Menu.Menus.IManualInspectionBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| key | string | None | False /  |
| kind | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND | None | False /  |
| progress | System.Action<string> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L44–45

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:44–45](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L44-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.IManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L46–52

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:46–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L46-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.IManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| activeTargets | System.Action<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 50 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 50 | ExecuteFlyingAsync | candidate | OverloadResolutionFailure |
| 51 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | await | 비동기 완료를 기다립니다: await ExecuteFlyingAsync(source,keys,measured,progress,token) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets(keys) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFlyingAsync(source,keys,measured,progress,token) |
| 50 | try | 예외 처리 범위입니다: try |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets([]) |
| 51 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteFlyingAsync"]
 N0["L50 try"]
 M -->|포함| N0
 N1["L51 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L53–60

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:53–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L53-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.IManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| activeTargets | System.Action<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| afterLine | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 58 | ExecuteFlyingAsync | candidate | OverloadResolutionFailure |
| 59 | afterLine | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | await | 비동기 완료를 기다립니다: await ExecuteFlyingAsync(source,keys,measured,progress,activeTargets,token) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFlyingAsync(source,keys,measured,progress,activeTargets,token) |
| 59 | await | 비동기 완료를 기다립니다: await afterLine(token) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: afterLine(token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L61–63

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:61–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L61-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.IManualInspectionBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| sourceIdentity | string | None | False /  |
| measuredRows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumedMeasurements | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveCumulativeAsync` · L64–69

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:64–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L64-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.IManualInspectionBackend.SaveCumulativeAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| sourceIdentity | string | None | False /  |
| measuredRows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| initializeAllReviewRows | bool | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumedMeasurements | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 68 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException(string?) |
| 69 | SaveAsync | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 67 | conditional-expression | 조건에 따라 결과식을 선택합니다: initializeAllReviewRows ? throw new NotSupportedException("이 연결은 전체 측정 Offset 초기화 저장을 지원하지 않습니다.") : SaveAsync(source,values,sourceIdentity,measuredRows,token,consumedMeasurements) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException("이 연결은 전체 측정 Offset 초기화 저장을 지원하지 않습니다.") |
| 68 | throw | 예외를 발생/전달합니다: throw new NotSupportedException("이 연결은 전체 측정 Offset 초기화 저장을 지원하지 않습니다.") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveAsync(source,values,sourceIdentity,measuredRows,token,consumedMeasurements) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportOffsetBundleAsync` · L70–72

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:70–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L70-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.IManualInspectionBackend.ExportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| path | string | None | False /  |
| isDraft | bool | None | False /  |
| initializeAllReviewRows | bool | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 72 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException("이 연결은 통합 Offset 파일 내보내기를 지원하지 않습니다.") |
| 72 | throw | 예외를 발생/전달합니다: throw new NotSupportedException("이 연결은 통합 Offset 파일 내보내기를 지원하지 않습니다.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportOffsetBundleAsync` · L73–75

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:73–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L73-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Drilling.UI.Menu.Menus.IManualInspectionBackend.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 75 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException("이 연결은 통합 Offset 파일 불러오기를 지원하지 않습니다.") |
| 75 | throw | 예외를 발생/전달합니다: throw new NotSupportedException("이 연결은 통합 Offset 파일 불러오기를 지원하지 않습니다.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L76–76

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.IManualInspectionBackend.Stop() |
| 접근/수식자 | Public /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReadOnly` · L85–85

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.ReadOnly |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReadOnly` · L85–85

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.ReadOnly.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReadOnly` · L85–85

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ReadOnly.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AppliedOffsetKeys` · L87–87

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionSource.AppliedOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Explicitly stored offsets, including zero rows. Missing rows are not invented as applied.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 87 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AppliedOffsetKeys` · L87–87

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionSource.AppliedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AppliedOffsetKeys` · L87–87

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.AppliedOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlySet<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedResults` · L88–89

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:88–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L88-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> Drilling.UI.Menu.Menus.CManualInspectionSource.ImportedResults |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | new Dictionary<string, CManualInspectionImportedResult> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ImportedResults` · L88–88

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> Drilling.UI.Menu.Menus.CManualInspectionSource.ImportedResults.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ImportedResults` · L88–88

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ImportedResults.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RecentResults` · L90–90

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Drilling.UI.Menu.Menus.CManualInspectionSource.RecentResults |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RecentResults` · L90–90

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Drilling.UI.Menu.Menus.CManualInspectionSource.RecentResults.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RecentResults` · L90–90

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.RecentResults.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ObservationFingerprint` · L91–91

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ObservationFingerprint |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ObservationFingerprint` · L91–91

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ObservationFingerprint.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ObservationFingerprint` · L91–91

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ObservationFingerprint.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CellLayouts` · L92–92

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Menu.Menus.CManualInspectionSource.CellLayouts |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellLayouts` · L92–92

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Menu.Menus.CManualInspectionSource.CellLayouts.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CellLayouts` · L92–92

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.CellLayouts.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `GlassWidthMm` · L93–93

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassWidthMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_GlassWidthMm` · L93–93

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassWidthMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_GlassWidthMm` · L93–93

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.GlassWidthMm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `GlassHeightMm` · L94–94

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassHeightMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_GlassHeightMm` · L94–94

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassHeightMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_GlassHeightMm` · L94–94

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.GlassHeightMm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializationCellNos` · L96–96

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationCellNos |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Explicit Cell reset scope, including saved legacy rows absent from the displayed plan.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializationCellNos` · L96–96

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationCellNos.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializationCellNos` · L96–96

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationCellNos.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializationOffsetKeys` · L98–98

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Shot keys explicitly reset in this draft; retained reset timestamps are not renewed.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 98 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializationOffsetKeys` · L98–98

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializationOffsetKeys` · L98–98

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlySet<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasExplicitMeasurementState` · L100–100

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.HasExplicitMeasurementState |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Distinguishes a deliberate final state map from old full-Init API callers.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HasExplicitMeasurementState` · L100–100

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.HasExplicitMeasurementState.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_HasExplicitMeasurementState` · L100–100

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.HasExplicitMeasurementState.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StoredInitializedOffsetKeys` · L102–102

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string>? Drilling.UI.Menu.Menus.CManualInspectionSource.StoredInitializedOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Authoritative empty/initialized saved Shot state, independent of newer unsaved raw.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StoredInitializedOffsetKeys` · L102–102

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string>? Drilling.UI.Menu.Menus.CManualInspectionSource.StoredInitializedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_StoredInitializedOffsetKeys` · L102–102

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.StoredInitializedOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlySet<string>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShiftOffsetXmm` · L103–103

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetXmm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShiftOffsetXmm` · L103–103

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetXmm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ShiftOffsetXmm` · L103–103

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetXmm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShiftOffsetYmm` · L104–104

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetYmm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShiftOffsetYmm` · L104–104

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetYmm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ShiftOffsetYmm` · L104–104

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetYmm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SavedOffsets` · L105–105

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionSource.SavedOffsets |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SavedOffsets` · L105–105

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionSource.SavedOffsets.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SavedOffsets` · L105–105

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.SavedOffsets.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultType` · L107–107

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ResultType |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>명시적으로 연 결과의 Catalog 종류입니다. FINE/AUTO는 보간 정책 선택에 사용합니다.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultType` · L107–107

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ResultType.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ResultType` · L107–107

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ResultType.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultLineCount` · L108–108

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionSource.ResultLineCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultLineCount` · L108–108

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionSource.ResultLineCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ResultLineCount` · L108–108

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionSource.ResultLineCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_recipe` · L140–140

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L140-L140)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_RECIPE_DEFINITION? Drilling.UI.Menu.Menus.CManualInspectionBackend._recipe |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Managers.ST_RECIPE_DEFINITION? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_latest` · L141–141

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L141-L141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? Drilling.UI.Menu.Menus.CManualInspectionBackend._latest |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_parameters` · L142–142

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L142-L142)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CManualInspectionBackend._parameters |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 142 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: _parameters = new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_targets` · L143–143

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L143-L143)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT> Drilling.UI.Menu.Menus.CManualInspectionBackend._targets |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 143 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: _targets = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_plans` · L144–144

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L144-L144)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN> Drilling.UI.Menu.Menus.CManualInspectionBackend._plans |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: _plans = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_shots` · L145–145

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L145-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> Drilling.UI.Menu.Menus.CManualInspectionBackend._shots |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 145 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: _shots = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_baseline` · L146–146

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L146-L146)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionBackend._baseline |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 146 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 146 | variable-initializer | 변수의 초기값을 지정합니다: _baseline = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultCache` · L147–147

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L147-L147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult> Drilling.UI.Menu.Menus.CManualInspectionBackend._resultCache |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 147 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: _resultCache = new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sourceRun` · L148–148

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L148-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceRun |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: _sourceRun = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sourceSimulation` · L149–149

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L149-L149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceSimulation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sourceStageSimulation` · L150–150

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L150-L150)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceStageSimulation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sourceVisionSimulation` · L151–151

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L151-L151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceVisionSimulation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_shiftX` · L152–152

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L152-L152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionBackend._shiftX |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_shiftY` · L152–152

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L152-L152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionBackend._shiftY |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_legacyInitializationRevision` · L153–153

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L153-L153)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend._legacyInitializationRevision |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: _legacyInitializationRevision = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_legacyInitializationConfirmed` · L154–154

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L154-L154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._legacyInitializationConfirmed |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSavedValues` · L155–155

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L155-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionBackend.LastSavedValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 155 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastSavedValues` · L155–155

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L155-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionBackend.LastSavedValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LastSavedValues` · L155–155

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L155-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.LastSavedValues.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ConsumedMeasurements` · L156–156

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L156-L156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ConsumedMeasurements |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ConsumedMeasurements` · L156–156

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L156-L156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ConsumedMeasurements.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ConsumedMeasurements` · L156–156

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L156-L156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.ConsumedMeasurements.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L157–164

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:157–164](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L157-L164)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSimulation` · L159–163

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:159–163](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L159-L163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsSimulation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 161 | CurrentSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSimulationModes() |
| 161 | local-declaration | 지역 변수를 선언합니다: var modes = CurrentSimulationModes(); |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: modes = CurrentSimulationModes() |
| 162 | return | 호출자에게 값 또는 제어를 반환합니다: return modes.Stage && modes.Vision; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L165–165

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L165-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.StateDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 165 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 165 | Directory.GetParent | resolved | System.IO.DirectoryInfo? System.IO.Directory.GetParent(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Directory.GetParent(results.RootPath)?.FullName ?? results.RootPath, "ManualInspection") |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(results.RootPath) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WatchRoots` · L166–167

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:166–167](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L166-L167)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.WatchRoots |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 166 | results.SearchRootPaths.Append(offsets.RootPath) .Where(path=>!string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgnoreCase).ToArray | unresolved | None |
| 166 | results.SearchRootPaths.Append(offsets.RootPath) .Where(path=>!string.IsNullOrWhiteSpace(path)).Distinct | unresolved | None |
| 166 | results.SearchRootPaths.Append(offsets.RootPath) .Where | unresolved | None |
| 166 | results.SearchRootPaths.Append | candidate | OverloadResolutionFailure |
| 167 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.SearchRootPaths.Append(offsets.RootPath) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.SearchRootPaths.Append(offsets.RootPath) .Where(path=>!string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.SearchRootPaths.Append(offsets.RootPath) .Where(path=>!string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgnoreCase) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.SearchRootPaths.Append(offsets.RootPath) .Where(path=>!string.IsNullOrWhiteSpace(path)) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedInitializedOffsetKeys` · L168–168

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L168-L168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedInitializedOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 168 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ImportedInitializedOffsetKeys` · L168–168

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L168-L168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedInitializedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ImportedInitializedOffsetKeys` · L168–168

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L168-L168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedInitializedOffsetKeys.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlySet<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedOffsetDescription` · L169–169

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L169-L169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedOffsetDescription |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ImportedOffsetDescription` · L169–169

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L169-L169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedOffsetDescription.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ImportedOffsetDescription` · L169–169

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L169-L169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedOffsetDescription.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentSimulationModes` · L171–186

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:171–186](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L171-L186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (bool Stage, bool Vision) Drilling.UI.Menu.Menus.CManualInspectionBackend.CurrentSimulationModes() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (bool Stage, bool Vision) |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 173 | simulationModes | resolved · 동적 구현 선택 가능 | (bool Stage, bool Vision) System.Func<(bool Stage, bool Vision)>.Invoke() |
| 175 | manager.Interface | resolved | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Managers.CManager.Interface() · Drilling.Common/Managers/CManager.cs:351 |
| 176 | interfaces.Melsec.Map .FirstOrDefault | resolved | Drilling.Common.Interface.ST_MELSEC_MAP_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>(System.Func<Drilling.Common.Interface.ST_MELSEC_MAP_DATA, bool>) |
| 177 | row.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 178 | interfaces.GetInterfaceList(EN_EQP_MODULE.Melsec).FirstOrDefault | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_INTERFACE_DATA>() |
| 178 | interfaces.GetInterfaceList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_DATA> Drilling.Common.Interface.CInterfaceManager.GetInterfaceList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:507 |
| 185 | DeviceMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | DeviceMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: simulationModes() |
| 173 | if | 조건에 따라 분기합니다: if (simulationModes is not null) |
| 173 | return | 호출자에게 값 또는 제어를 반환합니다: return simulationModes(); |
| 174 | if | 조건에 따라 분기합니다: if (manager is null) |
| 174 | return | 호출자에게 값 또는 제어를 반환합니다: return (false, false); |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Interface() |
| 175 | local-declaration | 지역 변수를 선언합니다: var interfaces = manager.Interface(); |
| 175 | variable-initializer | 변수의 초기값을 지정합니다: interfaces = manager.Interface() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.Melsec.Map .FirstOrDefault(row => row.Id.Equals("MOTOR_STAGE_Y_CUR_POS", StringComparison.OrdinalIgnoreCase)) |
| 176 | local-declaration | 지역 변수를 선언합니다: var stageNo = interfaces.Melsec.Map .FirstOrDefault(row => row.Id.Equals("MOTOR_STAGE_Y_CUR_POS", StringComparison.OrdinalIgnoreCase))?.DeviceNo ?? interfaces.GetInterfaceList(EN_EQP_MODULE.Melsec).FirstOrDefault()?.Number ?? 0; |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: stageNo = interfaces.Melsec.Map .FirstOrDefault(row => row.Id.Equals("MOTOR_STAGE_Y_CUR_POS", StringComparison.OrdinalIgnoreCase))?.DeviceNo ?? interfaces.GetInterfaceList(EN_EQP_MODULE.Melsec).FirstOrDefault()?.Number ?? 0 |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Id.Equals("MOTOR_STAGE_Y_CUR_POS", StringComparison.OrdinalIgnoreCase) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.GetInterfaceList(EN_EQP_MODULE.Melsec).FirstOrDefault() |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.GetInterfaceList(EN_EQP_MODULE.Melsec) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DeviceMode(EN_EQP_MODULE.Melsec, stageNo) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DeviceMode(EN_EQP_MODULE.Vision, 0) |
| 185 | return | 호출자에게 값 또는 제어를 반환합니다: return (DeviceMode(EN_EQP_MODULE.Melsec, stageNo), DeviceMode(EN_EQP_MODULE.Vision, 0)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CurrentSimulationModes"]
 N0["L173 if"]
 M -->|포함| N0
 N1["L174 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `DeviceMode` · L180–184

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:180–184](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L180-L184)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool DeviceMode(Drilling.Common.Interface.EN_EQP_MODULE, int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| module | Drilling.Common.Interface.EN_EQP_MODULE | None | False /  |
| number | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 182 | interfaces.GetInterfaceCommunicationList(module).FirstOrDefault | resolved | Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS>.FirstOrDefault<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS>(System.Func<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS, bool>) |
| 182 | interfaces.GetInterfaceCommunicationList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS> Drilling.Common.Interface.CInterfaceManager.GetInterfaceCommunicationList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:537 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.GetInterfaceCommunicationList(module).FirstOrDefault(row => row.Number == number) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.GetInterfaceCommunicationList(module) |
| 182 | local-declaration | 지역 변수를 선언합니다: var device = interfaces.GetInterfaceCommunicationList(module).FirstOrDefault(row => row.Number == number); |
| 182 | variable-initializer | 변수의 초기값을 지정합니다: device = interfaces.GetInterfaceCommunicationList(module).FirstOrDefault(row => row.Number == number) |
| 183 | return | 호출자에게 값 또는 제어를 반환합니다: return device?.IsSimulation ?? (interfaces.Devices.Count == 0 && interfaces.IsSimulation); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Mode` · L188–193

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:188–193](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L188-L193)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Mode(bool?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| simulation | bool? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 188 | switch-expression | 값별 결과식을 선택합니다: simulation switch { true => "SIM", false => "REAL", null => "UNKNOWN" } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Mode"]
 N0["L188 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L195–206

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:195–206](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L195-L206)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.GuardOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 197 | guard | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 198 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 199 | manager.Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:326 |
| 201 | manager.Interface | resolved | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Managers.CManager.Interface() · Drilling.Common/Managers/CManager.cs:351 |
| 203 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 204 | manager.Alarm().CurAlarm.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DATA>.Any<Drilling.Common.Alarm.ST_ALARM_DATA>(System.Func<Drilling.Common.Alarm.ST_ALARM_DATA, bool>) |
| 204 | manager.Alarm | resolved | Drilling.Common.Alarm.CAlarmManager Drilling.Common.Managers.CManager.Alarm() · Drilling.Common/Managers/CManager.cs:374 |
| 205 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: guard() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("장비 Manager가 연결되지 않았습니다.") |
| 198 | if | 조건에 따라 분기합니다: if (manager is null) |
| 198 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("장비 Manager가 연결되지 않았습니다."); |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Station() |
| 199 | local-declaration | 지역 변수를 선언합니다: var station = manager.Station(); |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: station = manager.Station() |
| 200 | if | 조건에 따라 분기합니다: if (station.StageRequests.IsRunning &#124;&#124; station.StageRequests.NeedsCleanup &#124;&#124; manager.Interface().StageReviewSequences.IsActive &#124;&#124; station.ManualMofStatus is { IsRunning: true } or { RequiresStop: true }) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Interface() |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("AUTO/Manual MOF 또는 정지 후 정리 작업이 진행 중입니다.") |
| 203 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("AUTO/Manual MOF 또는 정지 후 정리 작업이 진행 중입니다."); |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Alarm().CurAlarm.Any(a => a.Severity == EN_ALARM_LEVEL.Critical) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Alarm() |
| 204 | if | 조건에 따라 분기합니다: if (manager.Alarm().CurAlarm.Any(a => a.Severity == EN_ALARM_LEVEL.Critical)) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 HEAVY 알람을 해제한 후 다시 실행하세요.") |
| 205 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 HEAVY 알람을 해제한 후 다시 실행하세요."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GuardOperation"]
 N0["L198 if"]
 M -->|포함| N0
 N1["L200 if"]
 M -->|포함| N1
 N2["L204 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L208–439

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:208–439](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L208-L439)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Drilling.UI.Menu.Menus.CManualInspectionBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| resultPath | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| displayKeys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 210 | selectedRecipe | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 211 | (await ReadRecipesOffUiAsync(token)).SingleOrDefault | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_DEFINITION>.SingleOrDefault<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(System.Func<Drilling.Common.Managers.ST_RECIPE_DEFINITION, bool>) |
| 211 | ReadRecipesOffUiAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | r.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 212 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 215 | RunIdentity | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 216 | LegacyRunIdentity | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 217 | CurrentSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 221 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 221 | ReadResult | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 222 | file.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 223 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 227 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 228 | ReadLatestOffsetOffUiAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 229 | RestoreLegacyInitializationMetadata | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 230 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 232 | CReviewOffsetData.ApplyToParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.ApplyToParameters(System.Collections.Generic.IDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1193 |
| 233 | Int | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 234 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 235 | Math.Min | resolved | int System.Math.Min(int, int) |
| 236 | .Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:326 |
| 237 | .Product | resolved | Drilling.Common.Product.CProductManager Drilling.Common.Managers.CManager.Product() · Drilling.Common/Managers/CManager.cs:341 |
| 240 | ResolveCompletion | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 242 | product.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 246 | new ST_MANUAL_RESULT_FRAME | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_FRAME.ST_MANUAL_RESULT_FRAME(string, string, System.DateTimeOffset?, double, double, bool, bool) · Drilling.Common/Review/CManualInspectionResultProjection.cs:10 |
| 249 | (await results.ListCorrectionResults(token)) .Where(item => item.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) .OrderByDescending(item => item.SavedAt).ThenBy(item => item.FilePath, StringComparer.OrdinalIgnoreCase).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.ToArray<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>() |
| 249 | (await results.ListCorrectionResults(token)) .Where(item => item.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) .OrderByDescending(item => item.SavedAt).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.ThenBy<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, string>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, string>, System.Collections.Generic.IComparer<string>?) |
| 249 | (await results.ListCorrectionResults(token)) .Where(item => item.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.OrderByDescending<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, System.DateTimeOffset>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, System.DateTimeOffset>) |
| 249 | (await results.ListCorrectionResults(token)) .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.Where<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, bool>) |
| 249 | results.ListCorrectionResults | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> Drilling.Common.Review.CReviewResultFileBase.ListCorrectionResults(System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4340 |
| 250 | item.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 252 | catalog.FirstOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.FirstOrDefault<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, bool>) |
| 252 | SamePath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 253 | .Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 253 | .Trim | resolved | string string.Trim() |
| 253 | InferResultType | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 254 | new List<ST_MANUAL_EXTERNAL_RESULT> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>.List() |
| 261 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 262 | item.GlassId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 266 | ReadResult | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 267 | CManualInspectionResultProjection.IsSameFrame | resolved | bool Drilling.Common.Review.CManualInspectionResultProjection.IsSameFrame(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) · Drilling.Common/Review/CManualInspectionResultProjection.cs:33 |
| 268 | candidate.Rows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Any<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, bool>) |
| 270 | candidate.Rows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Any<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, bool>) |
| 272 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 272 | new[] { item.ResultType, candidate.Rule, candidate.Origin, candidate.RunType } .Where(text => !string.IsNullOrWhiteSpace(text)).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 272 | new[] { item.ResultType, candidate.Rule, candidate.Origin, candidate.RunType } .Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 273 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 274 | external.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>.Add(Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT) |
| 274 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 280 | (file is not null ? file.Rows.Select(r => r.BeamNo > 0 ? r.BeamNo : file.BeamNo) : external.SelectMany(item => item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or "EDITED" or "MANUAL" or "ERROR") .Select(row => row.BeamNo > 0 ? row.BeamNo : item.File.BeamNo))) .Append(defaultBeam).Distinct()… | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 280 | (file is not null ? file.Rows.Select(r => r.BeamNo > 0 ? r.BeamNo : file.BeamNo) : external.SelectMany(item => item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or "EDITED" or "MANUAL" or "ERROR") .Select(row => row.BeamNo > 0 ? row.BeamNo : item.File.BeamNo))) .Append(defaultBeam).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 280 | (file is not null ? file.Rows.Select(r => r.BeamNo > 0 ? r.BeamNo : file.BeamNo) : external.SelectMany(item => item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or "EDITED" or "MANUAL" or "ERROR") .Select(row => row.BeamNo > 0 ? row.BeamNo : item.File.BeamNo))) .Append | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Append<int>(int) |
| 280 | file.Rows.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Select<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, int>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, int>) |
| 281 | external.SelectMany | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>.SelectMany<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT, int>(System.Func<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT, System.Collections.Generic.IEnumerable<int>>) |
| 281 | item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or "EDITED" or "MANUAL" or "ERROR") .Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Select<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, int>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, int>) |
| 281 | item.File.Rows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Where<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, bool>) |
| 285 | .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 288 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 289 | displayKeys.Select(key => Regex.Match(key, @"/B(\d+)$")) .Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Text.RegularExpressions.Match>.Select<System.Text.RegularExpressions.Match, int>(System.Func<System.Text.RegularExpressions.Match, int>) |
| 289 | displayKeys.Select | resolved | System.Collections.Generic.IEnumerable<System.Text.RegularExpressions.Match> System.Collections.Generic.IEnumerable<string>.Select<string, System.Text.RegularExpressions.Match>(System.Func<string, System.Text.RegularExpressions.Match>) |
| 289 | Regex.Match | resolved | System.Text.RegularExpressions.Match System.Text.RegularExpressions.Regex.Match(string, string) |
| 290 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 291 | beamNos.Concat(extra).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 291 | beamNos.Concat(extra).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 291 | beamNos.Concat | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Concat<int>(System.Collections.Generic.IEnumerable<int>) |
| 293 | beamNos.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 293 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 296 | _shiftX.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 297 | _shiftY.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 298 | Task.Run | resolved | System.Threading.Tasks.Task<System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN>> System.Threading.Tasks.Task.Run<System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN>>(System.Func<System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN>>, System.Threading.CancellationToken) |
| 298 | beamNos.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, Drilling.Common.Review.ST_REVIEW_PLAN>(System.Func<int, int>, System.Func<int, Drilling.Common.Review.ST_REVIEW_PLAN>) |
| 298 | review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 299 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN> System.Threading.Tasks.Task.Run<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>(System.Func<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>, System.Threading.CancellationToken) |
| 299 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 300 | process.Shots.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ToDictionary<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 300 | OffsetKey | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | _latest.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 301 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 302 | new Dictionary<string, ST_REVIEW_RESULT_FILE_ROW> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 303 | new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 309 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 310 | fileRows.TryAdd | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryAdd(string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 310 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 311 | new | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION.ST_MANUAL_IMPORTED_OBSERVATION(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, string, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:21 |
| 316 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 316 | _plans.Values.SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN>.SelectMany<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>) |
| 318 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>>, System.Collections.Generic.IEqualityComparer<string>?) |
| 328 | new ST_MANUAL_CONTEXT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.ST_MANUAL_CONTEXT(string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13 |
| 328 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 328 | CoordinateSignature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 330 | new List<ST_MANUAL_POINT> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.List() |
| 331 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 332 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 333 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 334 | new Dictionary<string, CManualInspectionImportedResult> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 335 | _targets.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Clear() |
| 335 | _baseline.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Clear() |
| 336 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 341 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 343 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 344 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 345 | fileRows.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>(string) |
| 349 | Math.Abs | resolved | double System.Math.Abs(double) |
| 350 | Math.Abs | resolved | double System.Math.Abs(double) |
| 351 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 352 | matched.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 355 | requestedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 356 | new ST_MANUAL_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 357 | Math.Max | resolved | int System.Math.Max(int, int) |
| 357 | Math.Max | resolved | int System.Math.Max(int, int) |
| 359 | baselineByRow.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 359 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 360 | CManualInspectionCoordinateBridge.FromFile | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37 |
| 360 | Math.Max | resolved | int System.Math.Max(int, int) |
| 361 | appliedKeys.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 364 | emptyOffsetKeys.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 365 | observations.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.TryGetValue(string, out Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION) |
| 366 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 369 | CManualInspectionCoordinateBridge.FromStage | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromStage(double, double, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:27 |
| 369 | Math.Max | resolved | int System.Math.Max(int, int) |
| 370 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 371 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 384 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 396 | points.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Add(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 400 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 401 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 402 | Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where(x => x > 0).ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 402 | Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Where<double>(System.Func<double, bool>) |
| 402 | Enumerable.Range(1, 8).Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<int>.Select<int, double>(System.Func<int, double>) |
| 402 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 402 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 403 | new ST_MANUAL_LIMITS | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 403 | widths.DefaultIfEmpty(110).Min | resolved | double System.Collections.Generic.IEnumerable<double>.Min() |
| 403 | widths.DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 405 | new List<KeyValuePair<string, string>> | resolved | System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>>.List() |
| 406 | new Dictionary<string, bool> | resolved | System.Collections.Generic.Dictionary<string, bool>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 407 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 407 | Digest | candidate | OverloadResolutionFailure |
| 408 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 408 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string) |
| 410 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 411 | JsonSerializer.Deserialize<Reservation> | resolved | Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation>(string, System.Text.Json.JsonSerializerOptions?) |
| 411 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 412 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 414 | appliedSources.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, bool>.TryGetValue(string, out bool) |
| 415 | offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 416 | consumed.Add | resolved | void System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>>.Add(System.Collections.Generic.KeyValuePair<string, string>) |
| 416 | new | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 418 | consumed.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>>.AsReadOnly() |
| 419 | LegacyStateReason | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 420 | new CManualInspectionSource | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 424 | Mode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 424 | Mode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 424 | Mode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 424 | Mode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 430 | BuildCellLayouts | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 430 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 430 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 431 | ObservationFingerprint | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 433 | Math.Max | resolved | int System.Math.Max(int, int) |
| 434 | SavedSnapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 437 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe() |
| 210 | local-declaration | 지역 변수를 선언합니다: var selected = selectedRecipe(); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: selected = selectedRecipe() |
| 211 | await | 비동기 완료를 기다립니다: await ReadRecipesOffUiAsync(token) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await ReadRecipesOffUiAsync(token)).SingleOrDefault(r => r.Id.Equals(selected, StringComparison.OrdinalIgnoreCase)) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRecipesOffUiAsync(token) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.Id.Equals(selected, StringComparison.OrdinalIgnoreCase) |
| 211 | assignment | 값을 대상에 대입합니다: _recipe = (await ReadRecipesOffUiAsync(token)).SingleOrDefault(r => r.Id.Equals(selected, StringComparison.OrdinalIgnoreCase)) ?? throw new InvalidOperationException("현재 선택된 Recipe가 없습니다. Recipe를 선택한 후 불러오세요.") |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 선택된 Recipe가 없습니다. Recipe를 선택한 후 불러오세요.") |
| 212 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 선택된 Recipe가 없습니다. Recipe를 선택한 후 불러오세요.") |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunIdentity() |
| 215 | local-declaration | 지역 변수를 선언합니다: var capturedRun = RunIdentity(); |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: capturedRun = RunIdentity() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LegacyRunIdentity() |
| 216 | local-declaration | 지역 변수를 선언합니다: var legacyRun = LegacyRunIdentity(); |
| 216 | variable-initializer | 변수의 초기값을 지정합니다: legacyRun = LegacyRunIdentity() |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSimulationModes() |
| 217 | local-declaration | 지역 변수를 선언합니다: var currentModes = CurrentSimulationModes(); |
| 217 | variable-initializer | 변수의 초기값을 지정합니다: currentModes = CurrentSimulationModes() |
| 218 | assignment | 값을 대상에 대입합니다: _sourceStageSimulation = currentModes.Stage |
| 219 | assignment | 값을 대상에 대입합니다: _sourceVisionSimulation = currentModes.Vision |
| 220 | assignment | 값을 대상에 대입합니다: _sourceSimulation = currentModes.Stage && currentModes.Vision |
| 221 | await | 비동기 완료를 기다립니다: await ReadResult(resultPath, token) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(resultPath) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadResult(resultPath, token) |
| 221 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(resultPath) ? null : await ReadResult(resultPath, token) |
| 221 | local-declaration | 지역 변수를 선언합니다: var file = string.IsNullOrWhiteSpace(resultPath) ? null : await ReadResult(resultPath, token); |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: file = string.IsNullOrWhiteSpace(resultPath) ? null : await ReadResult(resultPath, token) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase) |
| 222 | if | 조건에 따라 분기합니다: if (file is not null && !file.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("측정 결과와 현재 Recipe가 다릅니다. 다른 Recipe의 위치로 이동하지 않습니다.") |
| 223 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("측정 결과와 현재 Recipe가 다릅니다. 다른 Recipe의 위치로 이동하지 않습니다."); |
| 224 | local-declaration | 지역 변수를 선언합니다: var fileMeasurementModeMatches = file is null &#124;&#124; file.IsStageSimulation == _sourceStageSimulation && file.IsVisionSimulation == _sourceVisionSimulation; |
| 224 | variable-initializer | 변수의 초기값을 지정합니다: fileMeasurementModeMatches = file is null &#124;&#124; file.IsStageSimulation == _sourceStageSimulation && file.IsVisionSimulation == _sourceVisionSimulation |
| 227 | assignment | 값을 대상에 대입합니다: _parameters = Parameters(_recipe) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters(_recipe) |
| 228 | assignment | 값을 대상에 대입합니다: _latest = await ReadLatestOffsetOffUiAsync(_recipe.Id, token) |
| 228 | await | 비동기 완료를 기다립니다: await ReadLatestOffsetOffUiAsync(_recipe.Id, token) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadLatestOffsetOffUiAsync(_recipe.Id, token) |
| 229 | assignment | 값을 대상에 대입합니다: _latest = await RestoreLegacyInitializationMetadata(_latest, token) |
| 229 | await | 비동기 완료를 기다립니다: await RestoreLegacyInitializationMetadata(_latest, token) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreLegacyInitializationMetadata(_latest, token) |
| 230 | assignment | 값을 대상에 대입합니다: ImportedInitializedOffsetKeys = new HashSet<string>(StringComparer.Ordinal) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 231 | assignment | 값을 대상에 대입합니다: ImportedOffsetDescription = "" |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(_parameters, _latest) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Int(_parameters, "SPLITED_BEAM_COUNT") |
| 233 | local-declaration | 지역 변수를 선언합니다: var split = Int(_parameters, "SPLITED_BEAM_COUNT"); |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: split = Int(_parameters, "SPLITED_BEAM_COUNT") |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("SPLITED_BEAM_COUNT를 확인하세요.") |
| 234 | if | 조건에 따라 분기합니다: if (split <= 0) |
| 234 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("SPLITED_BEAM_COUNT를 확인하세요."); |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(11, checked(split * split)) |
| 235 | local-declaration | 지역 변수를 선언합니다: var defaultBeam = Math.Min(11, checked(split * split)); |
| 235 | variable-initializer | 변수의 초기값을 지정합니다: defaultBeam = Math.Min(11, checked(split * split)) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station() |
| 236 | local-declaration | 지역 변수를 선언합니다: var completion = manager?.Station().LastCompletedManualMof; |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: completion = manager?.Station().LastCompletedManualMof |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Product() |
| 237 | local-declaration | 지역 변수를 선언합니다: var product = manager?.Product().Current; |
| 237 | variable-initializer | 변수의 초기값을 지정합니다: product = manager?.Product().Current |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveCompletion(_recipe.Id, product?.RecipeId, product?.CreatedAt, completion) |
| 240 | local-declaration | 지역 변수를 선언합니다: var resolvedCompletion = ResolveCompletion(_recipe.Id, product?.RecipeId, product?.CreatedAt, completion); |
| 240 | variable-initializer | 변수의 초기값을 지정합니다: resolvedCompletion = ResolveCompletion(_recipe.Id, product?.RecipeId, product?.CreatedAt, completion) |
| 241 | assignment | 값을 대상에 대입합니다: completion = resolvedCompletion.Completion |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: product.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase) |
| 242 | conditional-expression | 조건에 따라 결과식을 선택합니다: product is not null && product.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase) ? product.GlassId : "" |
| 242 | local-declaration | 지역 변수를 선언합니다: var currentGlass = product is not null && product.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase) ? product.GlassId : ""; |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: currentGlass = product is not null && product.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase) ? product.GlassId : "" |
| 244 | local-declaration | 지역 변수를 선언합니다: var minimumTime = product?.CreatedAt; |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: minimumTime = product?.CreatedAt |
| 245 | assignment | 값을 대상에 대입합니다: minimumTime = completion.CompletedAt |
| 245 | if | 조건에 따라 분기합니다: if (completion is not null && (minimumTime is null &#124;&#124; completion.CompletedAt > minimumTime)) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_RESULT_FRAME(_recipe.Id, currentGlass, minimumTime, completion?.ShiftOffsetX ?? 0, completion?.ShiftOffsetY ?? 0, _sourceStageSimulation, _sourceVisionSimulation) |
| 246 | local-declaration | 지역 변수를 선언합니다: var currentFrame = new ST_MANUAL_RESULT_FRAME(_recipe.Id, currentGlass, minimumTime, completion?.ShiftOffsetX ?? 0, completion?.ShiftOffsetY ?? 0, _sourceStageSimulation, _sourceVisionSimulation); |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: currentFrame = new ST_MANUAL_RESULT_FRAME(_recipe.Id, currentGlass, minimumTime, completion?.ShiftOffsetX ?? 0, completion?.ShiftOffsetY ?? 0, _sourceStageSimulation, _sourceVisionSimulation) |
| 249 | await | 비동기 완료를 기다립니다: await results.ListCorrectionResults(token) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.ListCorrectionResults(token) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await results.ListCorrectionResults(token)) .Where(item => item.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await results.ListCorrectionResults(token)) .Where(item => item.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) .OrderByDescending(item => item.SavedAt).ThenBy(item => item.FilePath, StringComparer.Ordi… |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await results.ListCorrectionResults(token)) .Where(item => item.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) .OrderByDescending(item => item.SavedAt).ThenBy(item => item.FilePath, StringComparer.Ordi… |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await results.ListCorrectionResults(token)) .Where(item => item.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) .OrderByDescending(item => item.SavedAt) |
| 249 | local-declaration | 지역 변수를 선언합니다: var catalog = (await results.ListCorrectionResults(token)) .Where(item => item.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) .OrderByDescending(item => item.SavedAt).ThenBy(item => item.FilePath, StringComparer. |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: catalog = (await results.ListCorrectionResults(token)) .Where(item => item.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) .OrderByDescending(item => item.SavedAt).ThenBy(item => item.FilePath, StringComparer.Ordi |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.RecipeId.Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: catalog.FirstOrDefault(item => SamePath(item.FilePath, file.FilePath)) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamePath(item.FilePath, file.FilePath) |
| 252 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is null ? null : catalog.FirstOrDefault(item => SamePath(item.FilePath, file.FilePath)) |
| 252 | local-declaration | 지역 변수를 선언합니다: var selectedCatalog = file is null ? null : catalog.FirstOrDefault(item => SamePath(item.FilePath, file.FilePath)); |
| 252 | variable-initializer | 변수의 초기값을 지정합니다: selectedCatalog = file is null ? null : catalog.FirstOrDefault(item => SamePath(item.FilePath, file.FilePath)) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim().ToUpperInvariant() |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InferResultType(file) |
| 253 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is null ? "" : selectedCatalog?.ResultType?.Trim().ToUpperInvariant() ?? InferResultType(file) |
| 253 | local-declaration | 지역 변수를 선언합니다: var selectedResultType = file is null ? "" : selectedCatalog?.ResultType?.Trim().ToUpperInvariant() ?? InferResultType(file); |
| 253 | variable-initializer | 변수의 초기값을 지정합니다: selectedResultType = file is null ? "" : selectedCatalog?.ResultType?.Trim().ToUpperInvariant() ?? InferResultType(file) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_MANUAL_EXTERNAL_RESULT>() |
| 254 | local-declaration | 지역 변수를 선언합니다: var external = new List<ST_MANUAL_EXTERNAL_RESULT>(); |
| 254 | variable-initializer | 변수의 초기값을 지정합니다: external = new List<ST_MANUAL_EXTERNAL_RESULT>() |
| 255 | local-declaration | 지역 변수를 선언합니다: var rejectedFiles = 0; |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: rejectedFiles = 0 |
| 256 | local-declaration | 지역 변수를 선언합니다: var rejectedRows = 0; |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: rejectedRows = 0 |
| 257 | if | 조건에 따라 분기합니다: if (file is null && currentFrame.IsLinked) |
| 259 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in catalog) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GlassId.Equals(currentGlass, StringComparison.OrdinalIgnoreCase) |
| 262 | if | 조건에 따라 분기합니다: if (!item.GlassId.Equals(currentGlass, StringComparison.OrdinalIgnoreCase) &#124;&#124; item.SavedAt < minimumTime &#124;&#124; item.ResultStatus == "INVALID") |
| 263 | continue | 다음 반복으로 진행합니다: continue; |
| 264 | try | 예외 처리 범위입니다: try |
| 266 | await | 비동기 완료를 기다립니다: await ReadResult(item.FilePath, token) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadResult(item.FilePath, token) |
| 266 | local-declaration | 지역 변수를 선언합니다: var candidate = await ReadResult(item.FilePath, token); |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: candidate = await ReadResult(item.FilePath, token) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.IsSameFrame(currentFrame, candidate) |
| 267 | if | 조건에 따라 분기합니다: if (!CManualInspectionResultProjection.IsSameFrame(currentFrame, candidate) &#124;&#124; candidate.Rows.Any(row => (row.BeamNo > 0 ? row.BeamNo : candidate.BeamNo) is var b && (b < 1 &#124;&#124; b > split * split))) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Any(row => (row.BeamNo > 0 ? row.BeamNo : candidate.BeamNo) is var b && (b < 1 &#124;&#124; b > split * split)) |
| 268 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.BeamNo > 0 ? row.BeamNo : candidate.BeamNo |
| 269 | continue | 다음 반복으로 진행합니다: continue; |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.Rows.Any(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or "EDITED" or "MANUAL" or "ERROR") |
| 270 | if | 조건에 따라 분기합니다: if (!candidate.Rows.Any(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or "EDITED" or "MANUAL" or "ERROR")) |
| 271 | continue | 다음 반복으로 진행합니다: continue; |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" · ", new[] { item.ResultType, candidate.Rule, candidate.Origin, candidate.RunType } .Where(text => !string.IsNullOrWhiteSpace(text)).Distinct(StringComparer.OrdinalIgnoreCase)) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { item.ResultType, candidate.Rule, candidate.Origin, candidate.RunType } .Where(text => !string.IsNullOrWhiteSpace(text)).Distinct(StringComparer.OrdinalIgnoreCase) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { item.ResultType, candidate.Rule, candidate.Origin, candidate.RunType } .Where(text => !string.IsNullOrWhiteSpace(text)) |
| 272 | local-declaration | 지역 변수를 선언합니다: var origin = string.Join(" · ", new[] { item.ResultType, candidate.Rule, candidate.Origin, candidate.RunType } .Where(text => !string.IsNullOrWhiteSpace(text)).Distinct(StringComparer.OrdinalIgnoreCase)); |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: origin = string.Join(" · ", new[] { item.ResultType, candidate.Rule, candidate.Origin, candidate.RunType } .Where(text => !string.IsNullOrWhiteSpace(text)).Distinct(StringComparer.OrdinalIgnoreCase)) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(text) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Add(new(candidate, origin)) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(candidate, origin) |
| 276 | catch | 지정 예외를 처리합니다: catch (Exception e) when (e is IOException or UnauthorizedAccessException or InvalidDataException or FormatException or OverflowException) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Select(r => r.BeamNo > 0 ? r.BeamNo : file.BeamNo) |
| 280 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.BeamNo > 0 ? r.BeamNo : file.BeamNo |
| 280 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is not null ? file.Rows.Select(r => r.BeamNo > 0 ? r.BeamNo : file.BeamNo) : external.SelectMany(item => item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or "EDITED" o |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (file is not null ? file.Rows.Select(r => r.BeamNo > 0 ? r.BeamNo : file.BeamNo) : external.SelectMany(item => item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or… |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (file is not null ? file.Rows.Select(r => r.BeamNo > 0 ? r.BeamNo : file.BeamNo) : external.SelectMany(item => item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or… |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (file is not null ? file.Rows.Select(r => r.BeamNo > 0 ? r.BeamNo : file.BeamNo) : external.SelectMany(item => item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or… |
| 280 | local-declaration | 지역 변수를 선언합니다: var beamNos = (file is not null ? file.Rows.Select(r => r.BeamNo > 0 ? r.BeamNo : file.BeamNo) : external.SelectMany(item => item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED |
| 280 | variable-initializer | 변수의 초기값을 지정합니다: beamNos = (file is not null ? file.Rows.Select(r => r.BeamNo > 0 ? r.BeamNo : file.BeamNo) : external.SelectMany(item => item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or "EDITED" or "MANUAL" or "ERROR") |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.SelectMany(item => item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or "EDITED" or "MANUAL" or "ERROR") .Select(row => row.BeamNo > 0 ? row.BeamNo : item… |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.File.Rows.Where(row => row.DesignX.HasValue && row.DesignY.HasValue && row.ResultSource is "MEASURED" or "EDITED" or "MANUAL" or "ERROR") .Select(row => row.BeamNo > 0 ? row.BeamNo : item.File.BeamNo) |
| 283 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.BeamNo > 0 ? row.BeamNo : item.File.BeamNo |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToHashSet(StringComparer.Ordinal) |
| 285 | local-declaration | 지역 변수를 선언합니다: var requestedKeys = displayKeys?.ToHashSet(StringComparer.Ordinal); |
| 285 | variable-initializer | 변수의 초기값을 지정합니다: requestedKeys = displayKeys?.ToHashSet(StringComparer.Ordinal) |
| 286 | if | 조건에 따라 분기합니다: if (displayKeys is not null) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("세션 위치가 비었거나 중복됐습니다.") |
| 288 | if | 조건에 따라 분기합니다: if (displayKeys.Count == 0 &#124;&#124; requestedKeys!.Count != displayKeys.Count) |
| 288 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("세션 위치가 비었거나 중복됐습니다."); |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayKeys.Select(key => Regex.Match(key, @"/B(\d+)$")) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.Match(key, @"/B(\d+)$") |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayKeys.Select(key => Regex.Match(key, @"/B(\d+)$")) .Select(m => m.Success ? int.Parse(m.Groups[1].Value, CultureInfo.InvariantCulture) : 0) |
| 289 | local-declaration | 지역 변수를 선언합니다: var extra = displayKeys.Select(key => Regex.Match(key, @"/B(\d+)$")) .Select(m => m.Success ? int.Parse(m.Groups[1].Value, CultureInfo.InvariantCulture) : 0); |
| 289 | variable-initializer | 변수의 초기값을 지정합니다: extra = displayKeys.Select(key => Regex.Match(key, @"/B(\d+)$")) .Select(m => m.Success ? int.Parse(m.Groups[1].Value, CultureInfo.InvariantCulture) : 0) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(m.Groups[1].Value, CultureInfo.InvariantCulture) |
| 290 | conditional-expression | 조건에 따라 결과식을 선택합니다: m.Success ? int.Parse(m.Groups[1].Value, CultureInfo.InvariantCulture) : 0 |
| 291 | assignment | 값을 대상에 대입합니다: beamNos = beamNos.Concat(extra).Distinct().ToArray() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamNos.Concat(extra).Distinct().ToArray() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamNos.Concat(extra).Distinct() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamNos.Concat(extra) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamNos.Any(b => b < 1 &#124;&#124; b > split * split) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("결과 파일의 Beam 번호가 현재 Recipe 범위를 벗어납니다.") |
| 293 | if | 조건에 따라 분기합니다: if (beamNos.Any(b => b < 1 &#124;&#124; b > split * split)) |
| 293 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("결과 파일의 Beam 번호가 현재 Recipe 범위를 벗어납니다."); |
| 294 | assignment | 값을 대상에 대입합니다: _shiftX = file?.ShiftOffsetX ?? completion?.ShiftOffsetX ?? 0 |
| 295 | assignment | 값을 대상에 대입합니다: _shiftY = file?.ShiftOffsetY ?? completion?.ShiftOffsetY ?? 0 |
| 296 | assignment | 값을 대상에 대입합니다: _parameters["SHIFT_OFFSET_X"] = _shiftX.ToString("R", CultureInfo.InvariantCulture) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _shiftX.ToString("R", CultureInfo.InvariantCulture) |
| 297 | assignment | 값을 대상에 대입합니다: _parameters["SHIFT_OFFSET_Y"] = _shiftY.ToString("R", CultureInfo.InvariantCulture) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _shiftY.ToString("R", CultureInfo.InvariantCulture) |
| 298 | assignment | 값을 대상에 대입합니다: _plans = await Task.Run(() => beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)), token) |
| 298 | await | 비동기 완료를 기다립니다: await Task.Run(() => beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)), token) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)), token) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.CreateAllPlan(_recipe, b, _shiftX, _shiftY) |
| 299 | await | 비동기 완료를 기다립니다: await Task.Run(() => CShotCoordinatePlanBuilder.Build(_parameters), token) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => CShotCoordinatePlanBuilder.Build(_parameters), token) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(_parameters) |
| 299 | local-declaration | 지역 변수를 선언합니다: var process = await Task.Run(() => CShotCoordinatePlanBuilder.Build(_parameters), token); |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: process = await Task.Run(() => CShotCoordinatePlanBuilder.Build(_parameters), token) |
| 300 | assignment | 값을 대상에 대입합니다: _shots = process.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: process.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetKey(s.CellNo, s.CellShotNo) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _latest.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}", StringComparer.OrdinalIgnoreCase) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 301 | local-declaration | 지역 변수를 선언합니다: var baselineByRow = _latest.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}", StringComparer.OrdinalIgnoreCase); |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: baselineByRow = _latest.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}", StringComparer.OrdinalIgnoreCase) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_REVIEW_RESULT_FILE_ROW>(StringComparer.OrdinalIgnoreCase) |
| 302 | local-declaration | 지역 변수를 선언합니다: var fileRows = new Dictionary<string, ST_REVIEW_RESULT_FILE_ROW>(StringComparer.OrdinalIgnoreCase); |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: fileRows = new Dictionary<string, ST_REVIEW_RESULT_FILE_ROW>(StringComparer.OrdinalIgnoreCase) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(StringComparer.OrdinalIgnoreCase) |
| 303 | local-declaration | 지역 변수를 선언합니다: var observations = new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(StringComparer.OrdinalIgnoreCase); |
| 303 | variable-initializer | 변수의 초기값을 지정합니다: observations = new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(StringComparer.OrdinalIgnoreCase) |
| 304 | if | 조건에 따라 분기합니다: if (file is not null) |
| 306 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in file.Rows) |
| 308 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.BeamNo > 0 ? row.BeamNo : file.BeamNo |
| 308 | local-declaration | 지역 변수를 선언합니다: var beam = row.BeamNo > 0 ? row.BeamNo : file.BeamNo; |
| 308 | variable-initializer | 변수의 초기값을 지정합니다: beam = row.BeamNo > 0 ? row.BeamNo : file.BeamNo |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotName) |
| 309 | local-declaration | 지역 변수를 선언합니다: var key = $"{row.CellNo}:{Normalize(row.ShotName)}:B{beam}"; |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: key = $"{row.CellNo}:{Normalize(row.ShotName)}:B{beam}" |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fileRows.TryAdd(key, row) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"동일 Cell/Shot/Beam 결과가 중복됐습니다: {key}") |
| 310 | if | 조건에 따라 분기합니다: if (!fileRows.TryAdd(key, row)) |
| 310 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"동일 Cell/Shot/Beam 결과가 중복됐습니다: {key}"); |
| 311 | assignment | 값을 대상에 대입합니다: observations[key] = new(row, file.FilePath, file.RunType.Length > 0 ? file.RunType : "직접 연 결과") |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(row, file.FilePath, file.RunType.Length > 0 ? file.RunType : "직접 연 결과") |
| 311 | conditional-expression | 조건에 따라 결과식을 선택합니다: file.RunType.Length > 0 ? file.RunType : "직접 연 결과" |
| 314 | else | 앞 조건이 거짓인 경로입니다: else |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(currentFrame, external, _plans.Values.SelectMany(p => p.Points)) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _plans.Values.SelectMany(p => p.Points) |
| 316 | local-declaration | 지역 변수를 선언합니다: var projection = CManualInspectionResultProjection.Merge(currentFrame, external, _plans.Values.SelectMany(p => p.Points)); |
| 316 | variable-initializer | 변수의 초기값을 지정합니다: projection = CManualInspectionResultProjection.Merge(currentFrame, external, _plans.Values.SelectMany(p => p.Points)) |
| 317 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: rejectedFiles += projection.RejectedFileCount |
| 318 | assignment | 값을 대상에 대입합니다: observations = new(projection.Rows, StringComparer.OrdinalIgnoreCase) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(projection.Rows, StringComparer.OrdinalIgnoreCase) |
| 319 | assignment | 값을 대상에 대입합니다: fileRows[pair.Key] = pair.Value.Row |
| 319 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in observations) |
| 320 | assignment | 값을 대상에 대입합니다: rejectedRows = projection.RejectedRowCount |
| 322 | assignment | 값을 대상에 대입합니다: _sourceRun = capturedRun |
| 327 | local-declaration | 지역 변수를 선언합니다: var lineage = true; |
| 327 | variable-initializer | 변수의 초기값을 지정합니다: lineage = true |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(_latest) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CoordinateSignature() |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_CONTEXT(_recipe.Id, _sourceRun, Revision(_latest), CoordinateSignature()) { LineageValid = lineage, SourceResultPath = file?.FilePath ?? "" } |
| 328 | local-declaration | 지역 변수를 선언합니다: var context = new ST_MANUAL_CONTEXT(_recipe.Id, _sourceRun, Revision(_latest), CoordinateSignature()) { LineageValid = lineage, SourceResultPath = file?.FilePath ?? "" }; |
| 328 | variable-initializer | 변수의 초기값을 지정합니다: context = new ST_MANUAL_CONTEXT(_recipe.Id, _sourceRun, Revision(_latest), CoordinateSignature()) { LineageValid = lineage, SourceResultPath = file?.FilePath ?? "" } |
| 329 | assignment | 값을 대상에 대입합니다: LineageValid = lineage |
| 329 | assignment | 값을 대상에 대입합니다: SourceResultPath = file?.FilePath ?? "" |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_MANUAL_POINT>() |
| 330 | local-declaration | 지역 변수를 선언합니다: var points = new List<ST_MANUAL_POINT>(); |
| 330 | variable-initializer | 변수의 초기값을 지정합니다: points = new List<ST_MANUAL_POINT>() |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 331 | local-declaration | 지역 변수를 선언합니다: var bases = new Dictionary<string, ST_MANUAL_OFFSET>(StringComparer.Ordinal); |
| 331 | variable-initializer | 변수의 초기값을 지정합니다: bases = new Dictionary<string, ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 332 | local-declaration | 지역 변수를 선언합니다: var appliedKeys = new HashSet<string>(StringComparer.Ordinal); |
| 332 | variable-initializer | 변수의 초기값을 지정합니다: appliedKeys = new HashSet<string>(StringComparer.Ordinal) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 333 | local-declaration | 지역 변수를 선언합니다: var emptyOffsetKeys = new HashSet<string>(StringComparer.Ordinal); |
| 333 | variable-initializer | 변수의 초기값을 지정합니다: emptyOffsetKeys = new HashSet<string>(StringComparer.Ordinal) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |
| 334 | local-declaration | 지역 변수를 선언합니다: var imported = new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal); |
| 334 | variable-initializer | 변수의 초기값을 지정합니다: imported = new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _targets.Clear() |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _baseline.Clear() |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 336 | local-declaration | 지역 변수를 선언합니다: var matched = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 336 | variable-initializer | 변수의 초기값을 지정합니다: matched = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 337 | foreach | 컬렉션 요소를 순회합니다: foreach (var beam in beamNos) |
| 339 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in _plans[beam].Points) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(target.ShotNo, target.PixelCountX) |
| 343 | local-declaration | 지역 변수를 선언합니다: var matrix = CReviewShotNameFormatter.ToMatrixName(target.ShotNo, target.PixelCountX); |
| 343 | variable-initializer | 변수의 초기값을 지정합니다: matrix = CReviewShotNameFormatter.ToMatrixName(target.ShotNo, target.PixelCountX) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(matrix) |
| 344 | local-declaration | 지역 변수를 선언합니다: var rowKey = $"{target.CellNo}:{Normalize(matrix)}:B{beam}"; |
| 344 | variable-initializer | 변수의 초기값을 지정합니다: rowKey = $"{target.CellNo}:{Normalize(matrix)}:B{beam}" |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fileRows.GetValueOrDefault(rowKey) |
| 345 | local-declaration | 지역 변수를 선언합니다: var row = fileRows.GetValueOrDefault(rowKey); |
| 345 | variable-initializer | 변수의 초기값을 지정합니다: row = fileRows.GetValueOrDefault(rowKey) |
| 346 | continue | 다음 반복으로 진행합니다: continue; |
| 346 | if | 조건에 따라 분기합니다: if (beam != defaultBeam && row is null && requestedKeys is null) |
| 347 | if | 조건에 따라 분기합니다: if (row is not null) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(row.DesignX.Value - target.DesignX) |
| 349 | if | 조건에 따라 분기합니다: if (row.HeadNo != target.HeadNo &#124;&#124; (row.DesignX.HasValue && Math.Abs(row.DesignX.Value - target.DesignX) > .000001) &#124;&#124; (row.DesignY.HasValue && Math.Abs(row.DesignY.Value - target.DesignY) > .000001)) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(row.DesignY.Value - target.DesignY) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{rowKey}: 결과의 Head/설계 좌표와 현재 Recipe가 다릅니다.") |
| 351 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{rowKey}: 결과의 Head/설계 좌표와 현재 Recipe가 다릅니다."); |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: matched.Add(rowKey) |
| 354 | local-declaration | 지역 변수를 선언합니다: var key = $"C{target.CellNo}/H{target.HeadNo}/S{target.ShotNo}/B{beam}"; |
| 354 | variable-initializer | 변수의 초기값을 지정합니다: key = $"C{target.CellNo}/H{target.HeadNo}/S{target.ShotNo}/B{beam}" |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedKeys.Contains(key) |
| 355 | continue | 다음 반복으로 진행합니다: continue; |
| 355 | if | 조건에 따라 분기합니다: if (requestedKeys is not null && !requestedKeys.Contains(key)) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_POINT(key, target.CellNo, target.HeadNo, target.ShotNo, beam, target.DesignX, target.DesignY) { Row = (target.ShotNo - 1) / Math.Max(1, target.PixelCountX), Column = (target.ShotNo - 1) % Math.Max(1, target… |
| 356 | local-declaration | 지역 변수를 선언합니다: var p = new ST_MANUAL_POINT(key, target.CellNo, target.HeadNo, target.ShotNo, beam, target.DesignX, target.DesignY) { Row = (target.ShotNo - 1) / Math.Max(1, target.PixelCountX), Column = (target.ShotNo - 1) % Math.Max(1, target.P |
| 356 | variable-initializer | 변수의 초기값을 지정합니다: p = new ST_MANUAL_POINT(key, target.CellNo, target.HeadNo, target.ShotNo, beam, target.DesignX, target.DesignY) { Row = (target.ShotNo - 1) / Math.Max(1, target.PixelCountX), Column = (target.ShotNo - 1) % Math.Max(1, target.Pixel |
| 357 | assignment | 값을 대상에 대입합니다: Row = (target.ShotNo - 1) / Math.Max(1, target.PixelCountX) |
| 357 | assignment | 값을 대상에 대입합니다: Column = (target.ShotNo - 1) % Math.Max(1, target.PixelCountX) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, target.PixelCountX) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, target.PixelCountX) |
| 358 | assignment | 값을 대상에 대입합니다: Masked = !target.Use &#124;&#124; target.HeadNo <= 0 &#124;&#124; target.ExclusionReason.Length > 0 |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: baselineByRow.TryGetValue($"{target.CellNo}:{Normalize(matrix)}", out var offset) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(matrix) |
| 359 | conditional-expression | 조건에 따라 결과식을 선택합니다: baselineByRow.TryGetValue($"{target.CellNo}:{Normalize(matrix)}", out var offset) ? CManualInspectionCoordinateBridge.FromFile(offset, _parameters, Math.Max(1, target.HeadNo)) : ST_MANUAL_OFFSET.Zero |
| 359 | local-declaration | 지역 변수를 선언합니다: var basis = baselineByRow.TryGetValue($"{target.CellNo}:{Normalize(matrix)}", out var offset) ? CManualInspectionCoordinateBridge.FromFile(offset, _parameters, Math.Max(1, target.HeadNo)) : ST_MANUAL_OFFSET.Zero; |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: basis = baselineByRow.TryGetValue($"{target.CellNo}:{Normalize(matrix)}", out var offset) ? CManualInspectionCoordinateBridge.FromFile(offset, _parameters, Math.Max(1, target.HeadNo)) : ST_MANUAL_OFFSET.Zero |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(offset, _parameters, Math.Max(1, target.HeadNo)) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, target.HeadNo) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: appliedKeys.Add(key) |
| 361 | if | 조건에 따라 분기합니다: if (offset is not null) |
| 362 | assignment | 값을 대상에 대입합니다: p = p with { HasAppliedOffsetEvidence=offset is { IsMeasurementOffsetInitialized: false } && (offset.IsDesignCoordinate &#124;&#124; target.HeadNo is >= 1 and <= 8) } |
| 362 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=offset is { IsMeasurementOffsetInitialized: false } && (offset.IsDesignCoordinate &#124;&#124; target.HeadNo is >= 1 and <= 8) |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: emptyOffsetKeys.Add(p.OffsetKey) |
| 364 | if | 조건에 따라 분기합니다: if (offset is null &#124;&#124; offset.IsMeasurementOffsetInitialized) |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.TryGetValue(rowKey, out var observation) |
| 365 | if | 조건에 따라 분기합니다: if (observations.TryGetValue(rowKey, out var observation)) |
| 366 | assignment | 값을 대상에 대입합니다: imported[key] = new(observation.FilePath, observation.Row.SavedAt, observation.Origin) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(observation.FilePath, observation.Row.SavedAt, observation.Origin) |
| 367 | if | 조건에 따라 분기합니다: if (row is not null && row.Judge is "OK" or "NG") |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, _parameters, Math.Max(1, target.HeadNo)) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, target.HeadNo) |
| 369 | local-declaration | 지역 변수를 선언합니다: var design = CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, _parameters, Math.Max(1, target.HeadNo)); |
| 369 | variable-initializer | 변수의 초기값을 지정합니다: design = CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, _parameters, Math.Max(1, target.HeadNo)) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(context, key, target.HeadNo, row.Judge, design, row.ErrorX, row.ErrorY, FormattableString.Invariant($"Stage-mm:{row.ErrorX:R},{row.ErrorY:R};Judge:{row.Judge}")) |
| 370 | local-declaration | 지역 변수를 선언합니다: var measurement = Measurement(context, key, target.HeadNo, row.Judge, design, row.ErrorX, row.ErrorY, FormattableString.Invariant($"Stage-mm:{row.ErrorX:R},{row.ErrorY:R};Judge:{row.Judge}")) with { MeasuredAt = row.SavedAt }; |
| 370 | variable-initializer | 변수의 초기값을 지정합니다: measurement = Measurement(context, key, target.HeadNo, row.Judge, design, row.ErrorX, row.ErrorY, FormattableString.Invariant($"Stage-mm:{row.ErrorX:R},{row.ErrorY:R};Judge:{row.Judge}")) with { MeasuredAt = row.SavedAt } |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"Stage-mm:{row.ErrorX:R},{row.ErrorY:R};Judge:{row.Judge}") |
| 372 | assignment | 값을 대상에 대입합니다: MeasuredAt = row.SavedAt |
| 373 | assignment | 값을 대상에 대입합니다: Judge = row.Judge |
| 373 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 373 | assignment | 값을 대상에 대입합니다: ErrorXUm = design.XUm |
| 373 | assignment | 값을 대상에 대입합니다: ErrorYUm = design.YUm |
| 373 | assignment | 값을 대상에 대입합니다: p = p with { Judge = row.Judge, Source = "IMPORTED", ErrorXUm = design.XUm, ErrorYUm = design.YUm, // An EDITED/MANUAL legacy row has a known working value, but its missing // original raw must not be invented from that value. Ori |
| 376 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = row.ResultSource is "MEASURED" or "RETAINED" ? measurement : null |
| 376 | assignment | 값을 대상에 대입합니다: MeasurementVersion = 0 |
| 376 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.ResultSource is "MEASURED" or "RETAINED" ? measurement : null |
| 377 | if | 조건에 따라 분기합니다: if (file is not null && fileMeasurementModeMatches) |
| 378 | assignment | 값을 대상에 대입합니다: p = p with { AdoptedFileMeasurement = measurement with { RawData = $"FILE RESULT · source={row.ResultSource} · glass={file.GlassId} · {measurement.RawData}" } } |
| 378 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement = measurement with { RawData = $"FILE RESULT · source={row.ResultSource} · glass={file.GlassId} · {measurement.RawData}" } |
| 380 | assignment | 값을 대상에 대입합니다: RawData = $"FILE RESULT · source={row.ResultSource} · glass={file.GlassId} · {measurement.RawData}" |
| 383 | assignment | 값을 대상에 대입합니다: Judge = "ERROR" |
| 383 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 383 | assignment | 값을 대상에 대입합니다: p = p with { Judge = "ERROR", Source = "IMPORTED", OriginalMeasurement = new("ERROR", null, null, "", context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = "IMPORTED ERROR · 원본 수신 실패, 숫자 편차 없음", MeasuredAt = ro |
| 383 | else | 앞 조건이 거짓인 경로입니다: else |
| 383 | if | 조건에 따라 분기합니다: if (row is not null && row.Judge == "ERROR") |
| 384 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = new("ERROR", null, null, "", context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = "IMPORTED ERROR · 원본 수신 실패, 숫자 편차 없음", MeasuredAt = row.SavedAt } |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("ERROR", null, null, "", context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = "IMPORTED ERROR · 원본 수신 실패, 숫자 편차 없음", MeasuredAt = row.SavedAt } |
| 385 | assignment | 값을 대상에 대입합니다: RawData = "IMPORTED ERROR · 원본 수신 실패, 숫자 편차 없음" |
| 385 | assignment | 값을 대상에 대입합니다: MeasuredAt = row.SavedAt |
| 386 | assignment | 값을 대상에 대입합니다: p = p with { ExternalObservedAt = row.SavedAt } |
| 386 | assignment | 값을 대상에 대입합니다: ExternalObservedAt = row.SavedAt |
| 386 | if | 조건에 따라 분기합니다: if (row is not null && p.Source == "IMPORTED") |
| 390 | if | 조건에 따라 분기합니다: if (file is null && offset?.IsMeasurementOffsetInitialized == true && (row is null &#124;&#124; row.SavedAt <= (offset.MeasurementInitializedAt ?? _latest.SavedAt))) |
| 392 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = true |
| 392 | assignment | 값을 대상에 대입합니다: Judge = "UNMEASURED" |
| 392 | assignment | 값을 대상에 대입합니다: Source = "OFFSET_INIT" |
| 392 | assignment | 값을 대상에 대입합니다: p = p with { IsMeasurementOffsetInitialized = true, Judge = "UNMEASURED", Source = "OFFSET_INIT", ErrorXUm = null, ErrorYUm = null, AdoptedFileMeasurement = null } |
| 393 | assignment | 값을 대상에 대입합니다: ErrorXUm = null |
| 393 | assignment | 값을 대상에 대입합니다: ErrorYUm = null |
| 393 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement = null |
| 394 | else | 앞 조건이 거짓인 경로입니다: else |
| 394 | if | 조건에 따라 분기합니다: if (offset is null && p.Judge is not ("OK" or "NG")) |
| 395 | assignment | 값을 대상에 대입합니다: p=p with { IsMeasurementOffsetInitialized=true } |
| 395 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 396 | assignment | 값을 대상에 대입합니다: bases[key] = basis |
| 396 | assignment | 값을 대상에 대입합니다: _targets[key] = target |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Add(p) |
| 397 | assignment | 값을 대상에 대입합니다: _baseline[p.OffsetKey] = basis |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 Recipe에서 찾을 수 없는 결과 위치가 있습니다. 행을 생략해 적용하지 않습니다.") |
| 400 | if | 조건에 따라 분기합니다: if (matched.Count != fileRows.Count) |
| 400 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 Recipe에서 찾을 수 없는 결과 위치가 있습니다. 행을 생략해 적용하지 않습니다."); |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("세션 위치를 실제 Recipe에서 전부 확인하지 못했습니다.") |
| 401 | if | 조건에 따라 분기합니다: if (requestedKeys is not null && requestedKeys.Count != points.Count) |
| 401 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("세션 위치를 실제 Recipe에서 전부 확인하지 못했습니다."); |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where(x => x > 0).ToArray() |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where(x => x > 0) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110) |
| 402 | local-declaration | 지역 변수를 선언합니다: var widths = Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where(x => x > 0).ToArray(); |
| 402 | variable-initializer | 변수의 초기값을 지정합니다: widths = Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where(x => x > 0).ToArray() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_LIMITS(30, 200, widths.DefaultIfEmpty(110).Min()) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: widths.DefaultIfEmpty(110).Min() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: widths.DefaultIfEmpty(110) |
| 403 | local-declaration | 지역 변수를 선언합니다: var limits = new ST_MANUAL_LIMITS(30, 200, widths.DefaultIfEmpty(110).Min()); |
| 403 | variable-initializer | 변수의 초기값을 지정합니다: limits = new ST_MANUAL_LIMITS(30, 200, widths.DefaultIfEmpty(110).Min()) |
| 404 | local-declaration | 지역 변수를 선언합니다: var plan = _plans[defaultBeam]; |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: plan = _plans[defaultBeam] |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<KeyValuePair<string, string>>() |
| 405 | local-declaration | 지역 변수를 선언합니다: var consumed = new List<KeyValuePair<string, string>>(); |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: consumed = new List<KeyValuePair<string, string>>() |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, bool>(StringComparer.OrdinalIgnoreCase) |
| 406 | local-declaration | 지역 변수를 선언합니다: var appliedSources = new Dictionary<string, bool>(StringComparer.OrdinalIgnoreCase); |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: appliedSources = new Dictionary<string, bool>(StringComparer.OrdinalIgnoreCase) |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "ApplySources", Digest(context.RunId)) |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(context.RunId) |
| 407 | local-declaration | 지역 변수를 선언합니다: var receipts = Path.Combine(StateDirectory, "ApplySources", Digest(context.RunId)); |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: receipts = Path.Combine(StateDirectory, "ApplySources", Digest(context.RunId)) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(receipts) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(receipts, "point-*.json") |
| 408 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in Directory.EnumerateFiles(receipts, "point-*.json")) |
| 408 | if | 조건에 따라 분기합니다: if (Directory.Exists(receipts)) |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 411 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path, token) |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)) |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path, token) |
| 411 | local-declaration | 지역 변수를 선언합니다: var reservation = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)) ?? throw new InvalidDataException("보정 소비 기록이 비었습니다."); |
| 411 | variable-initializer | 변수의 초기값을 지정합니다: reservation = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)) ?? throw new InvalidDataException("보정 소비 기록이 비었습니다.") |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("보정 소비 기록이 비었습니다.") |
| 412 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("보정 소비 기록이 비었습니다.") |
| 413 | continue | 다음 반복으로 진행합니다: continue; |
| 413 | if | 조건에 따라 분기합니다: if (reservation.RunId != context.RunId) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: appliedSources.TryGetValue(reservation.SourcePath, out var applied) |
| 414 | if | 조건에 따라 분기합니다: if (!appliedSources.TryGetValue(reservation.SourcePath, out var applied)) |
| 415 | assignment | 값을 대상에 대입합니다: appliedSources[reservation.SourcePath] = applied = await offsets.FindCommittedSourceApplication(context.RecipeId, reservation.SourcePath, token) is not null |
| 415 | assignment | 값을 대상에 대입합니다: applied = await offsets.FindCommittedSourceApplication(context.RecipeId, reservation.SourcePath, token) is not null |
| 415 | await | 비동기 완료를 기다립니다: await offsets.FindCommittedSourceApplication(context.RecipeId, reservation.SourcePath, token) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.FindCommittedSourceApplication(context.RecipeId, reservation.SourcePath, token) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: consumed.Add(new(reservation.PointKey, reservation.MeasurementToken)) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(reservation.PointKey, reservation.MeasurementToken) |
| 416 | if | 조건에 따라 분기합니다: if (applied) |
| 418 | assignment | 값을 대상에 대입합니다: ConsumedMeasurements = consumed.AsReadOnly() |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: consumed.AsReadOnly() |
| 419 | await | 비동기 완료를 기다립니다: await LegacyStateReason(legacyRun, product?.CreatedAt, context, token) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LegacyStateReason(legacyRun, product?.CreatedAt, context, token) |
| 419 | local-declaration | 지역 변수를 선언합니다: var legacyReason = await LegacyStateReason(legacyRun, product?.CreatedAt, context, token); |
| 419 | variable-initializer | 변수의 초기값을 지정합니다: legacyReason = await LegacyStateReason(legacyRun, product?.CreatedAt, context, token) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSource(context, points, bases, limits, Field, plan.ToleranceX * 1000, plan.ToleranceY * 1000, file?.FilePath ?? "", $"Beam {defaultBeam} · Shift {_shiftX:0.###}/{_shiftY:0.###} mm · DESIGN µm · {poin… |
| 420 | local-declaration | 지역 변수를 선언합니다: var source = new CManualInspectionSource(context, points, bases, limits, Field, plan.ToleranceX * 1000, plan.ToleranceY * 1000, file?.FilePath ?? "", $"Beam {defaultBeam} · Shift {_shiftX:0.###}/{_shiftY:0.###} mm · DESIGN µm · {p |
| 420 | variable-initializer | 변수의 초기값을 지정합니다: source = new CManualInspectionSource(context, points, bases, limits, Field, plan.ToleranceX * 1000, plan.ToleranceY * 1000, file?.FilePath ?? "", $"Beam {defaultBeam} · Shift {_shiftX:0.###}/{_shiftY:0.###} mm · DESIGN µm · {point |
| 422 | conditional-expression | 조건에 따라 결과식을 선택합니다: imported.Count == 0 ? "" : $" · 다른 경로 결과 {imported.Count:N0}점 연결 · IMPORTED" |
| 423 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is null ? "" : " · 불러온 값을 현재 Recipe 작업에 사용 · 이동/측정/검증 후 보정 가능" |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Mode(file?.IsStageSimulation) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Mode(file?.IsVisionSimulation) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Mode(_sourceStageSimulation) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Mode(_sourceVisionSimulation) |
| 424 | conditional-expression | 조건에 따라 결과식을 선택합니다: fileMeasurementModeMatches ? "" : $" · 장치 모드 불일치: 파일 Stage {Mode(file?.IsStageSimulation)}/Vision {Mode(file?.IsVisionSimulation)}, 현재 Stage {Mode(_sourceStageSimulation)}/Vision {Mode(_sourceVisionSimulation)} · 표시와 이동은 가능하지만 이 파 |
| 425 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is null && !currentFrame.IsLinked ? " · 현재 기판/회차 미확인: 결과는 목록에서 선택 조회" : "" |
| 426 | conditional-expression | 조건에 따라 결과식을 선택합니다: rejectedFiles == 0 && rejectedRows == 0 ? "" : $" · 불일치/읽기 실패 {rejectedFiles:N0}파일/{rejectedRows:N0}행 자동 제외" |
| 427 | conditional-expression | 조건에 따라 결과식을 선택합니다: legacyReason.Length > 0 ? " · 이전 작업 이력은 보존합니다. 현재 Recipe 기준으로 새 측정·보정을 진행할 수 있습니다." : "" |
| 428 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is null && resolvedCompletion.Ambiguous ? " · 현재 Product의 가공 Shift 출처가 달라 현재 Recipe의 Shift 0 기준을 사용합니다. 현재 위치를 확인하고 새로 측정하세요." : "" |
| 429 | assignment | 값을 대상에 대입합니다: ReadOnly = false |
| 429 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys = appliedKeys |
| 429 | assignment | 값을 대상에 대입합니다: ImportedResults = imported |
| 429 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=emptyOffsetKeys |
| 430 | assignment | 값을 대상에 대입합니다: CellLayouts = BuildCellLayouts(_parameters) |
| 430 | assignment | 값을 대상에 대입합니다: GlassWidthMm = Number(_parameters,"GLASS_SIZE_X",0) |
| 430 | assignment | 값을 대상에 대입합니다: GlassHeightMm = Number(_parameters,"GLASS_SIZE_Y",0) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCellLayouts(_parameters) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(_parameters,"GLASS_SIZE_X",0) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(_parameters,"GLASS_SIZE_Y",0) |
| 431 | assignment | 값을 대상에 대입합니다: RecentResults = catalog |
| 431 | assignment | 값을 대상에 대입합니다: ObservationFingerprint = ObservationFingerprint(external, file, _latest, context.CoordinateSignature) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ObservationFingerprint(external, file, _latest, context.CoordinateSignature) |
| 432 | assignment | 값을 대상에 대입합니다: ShiftOffsetXmm=_shiftX |
| 432 | assignment | 값을 대상에 대입합니다: ShiftOffsetYmm=_shiftY |
| 432 | assignment | 값을 대상에 대입합니다: ResultType=selectedResultType |
| 433 | assignment | 값을 대상에 대입합니다: ResultLineCount=file is null?0:Math.Max(file.LineCount,file.FineLineCount) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(file.LineCount,file.FineLineCount) |
| 433 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is null?0:Math.Max(file.LineCount,file.FineLineCount) |
| 434 | assignment | 값을 대상에 대입합니다: source=source with { SavedOffsets=SavedSnapshot(source,_latest) } |
| 434 | assignment | 값을 대상에 대입합니다: SavedOffsets=SavedSnapshot(source,_latest) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedSnapshot(source,_latest) |
| 437 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 438 | return | 호출자에게 값 또는 제어를 반환합니다: return source; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadAsync"]
 N0["L222 if"]
 M -->|포함| N0
 N1["L234 if"]
 M -->|포함| N1
 N2["L245 if"]
 M -->|포함| N2
 N3["L257 if"]
 M -->|포함| N3
 N4["L259 foreach"]
 N3 -->|포함| N4
 N5["L262 if"]
 N4 -->|포함| N5
 N6["L264 try"]
 N4 -->|포함| N6
 N7["L267 if"]
 N6 -->|포함| N7
 N8["L270 if"]
 N6 -->|포함| N8
 N9["L276 catch"]
 N6 -->|포함| N9
 N10["L286 if"]
 M -->|포함| N10
 N11["L288 if"]
 N10 -->|포함| N11
 N12["L293 if"]
 M -->|포함| N12
 N13["L304 if"]
 M -->|포함| N13
 N14["L306 foreach"]
 N13 -->|포함| N14
 N15["L310 if"]
 N14 -->|포함| N15
 N16["L314 else"]
 N13 -->|포함| N16
 N17["L319 foreach"]
 N16 -->|포함| N17
 N18["L337 foreach"]
 M -->|포함| N18
 N19["L339 foreach"]
 N18 -->|포함| N19
 N20["L346 if"]
 N19 -->|포함| N20
 N21["L347 if"]
 N19 -->|포함| N21
 N22["L349 if"]
 N21 -->|포함| N22
 N23["L355 if"]
 N19 -->|포함| N23
 N24["L361 if"]
 N19 -->|포함| N24
 N25["L364 if"]
 N19 -->|포함| N25
 N26["L365 if"]
 N19 -->|포함| N26
 N27["L367 if"]
 N19 -->|포함| N27
 N28["L377 if"]
 N27 -->|포함| N28
 N29["L383 else"]
 N27 -->|포함| N29
 N30["L383 if"]
 N27 -->|포함| N30
 N31["L386 if"]
 N19 -->|포함| N31
 N32["L390 if"]
 N19 -->|포함| N32
 N33["L394 else"]
 N32 -->|포함| N33
 N34["L394 if"]
 N32 -->|포함| N34
 N35["L400 if"]
 M -->|포함| N35
 N36["L401 if"]
 M -->|포함| N36
 N37["L408 foreach"]
 M -->|포함| N37
 N38["L408 if"]
 M -->|포함| N38
 N39["L413 if"]
 N37 -->|포함| N39
 N40["L414 if"]
 N37 -->|포함| N40
 N41["L416 if"]
 N37 -->|포함| N41
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCellLayouts` · L446–474

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:446–474](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L446-L474)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Menu.Menus.CManualInspectionBackend.BuildCellLayouts(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// Mirrors Recipe preview's cell boundary (CMenuRecipe.BuildCellBoundaryGeometry), not point
    /// bounding boxes or a guessed row/column order. Pixel centres start at FirstTarget; the cell
    /// outline includes half a pixel on each edge. Display metadata never changes processing math.
    /// </summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 448 | CCellPatternCalculator.TryParseCellCount | resolved | bool Drilling.Common.Recipe.CCellPatternCalculator.TryParseCellCount(string?, out int, out string) · Drilling.Common/Recipe/CCellPatternCalculator.cs:30 |
| 448 | parameters.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<string, string>.GetValueOrDefault<string, string>(string) |
| 449 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 450 | CAlignKeyMarginSettings.Read | resolved | Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS Drilling.Common.Managers.CAlignKeyMarginSettings.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Managers/CAlignKeyMarginSettings.cs:21 |
| 451 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 452 | CRecipeModelPixelCountReader.ReadModelTypeCount | resolved | int Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadModelTypeCount(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CCellPatternCalculator.cs:428 |
| 453 | new List<Views.CManualInspectionUiCellLayout> | resolved | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionUiCellLayout>.List() |
| 456 | CRecipeModelPixelCountReader.ReadCellModelType | resolved | int Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadCellModelType(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:433 |
| 457 | CRecipeModelPixelCountReader.ReadPatternForModel | resolved | Drilling.Common.Recipe.ST_RECIPE_MODEL_PATTERN Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadPatternForModel(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:455 |
| 458 | new ST_CELL_PATTERN_DEFINITION | resolved | Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION.ST_CELL_PATTERN_DEFINITION(int, double, double, double, double, int, int, int, int, double, double) · Drilling.Common/Recipe/CCellPatternCalculator.cs:277 |
| 459 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 459 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 460 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 461 | Int | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 462 | CCellPatternCalculator.Calculate | resolved | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT Drilling.Common.Recipe.CCellPatternCalculator.Calculate(Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION, bool) · Drilling.Common/Recipe/CCellPatternCalculator.cs:66 |
| 463 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 464 | Math.Cos | resolved | double System.Math.Cos(double) |
| 464 | Math.Sin | resolved | double System.Math.Sin(double) |
| 467 | local.Select(p => new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.ToArray<Drilling.UI.Views.CManualInspectionUiLayoutVertex>() |
| 467 | local.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex> System.Collections.Generic.IEnumerable<(double, double)>.Select<(double, double), Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<(double, double), Drilling.UI.Views.CManualInspectionUiLayoutVertex>) |
| 467 | new Views.CManualInspectionUiLayoutVertex | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 470 | boundary.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Any<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, bool>) |
| 470 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 470 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 470 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 471 | cells.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionUiCellLayout>.Add(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 471 | new | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout.CManualInspectionUiCellLayout() · Drilling.UI/Views/CManualInspectionUiContract.cs:32 |
| 471 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.UI.Views.CManualInspectionUiLayoutVertex> System.Array.AsReadOnly<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(Drilling.UI.Views.CManualInspectionUiLayoutVertex[]) |
| 473 | cells.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionUiCellLayout>.AsReadOnly() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPatternCalculator.TryParseCellCount(parameters.GetValueOrDefault("MAX_CELL_NUMBER"),out var count,out var reason) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.GetValueOrDefault("MAX_CELL_NUMBER") |
| 448 | if | 조건에 따라 분기합니다: if (!CCellPatternCalculator.TryParseCellCount(parameters.GetValueOrDefault("MAX_CELL_NUMBER"),out var count,out var reason)) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException(reason) |
| 449 | throw | 예외를 발생/전달합니다: throw new InvalidDataException(reason); |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignKeyMarginSettings.Read(parameters) |
| 450 | local-declaration | 지역 변수를 선언합니다: var margins = CAlignKeyMarginSettings.Read(parameters); |
| 450 | variable-initializer | 변수의 초기값을 지정합니다: margins = CAlignKeyMarginSettings.Read(parameters) |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(parameters,"PIXEL_SIZE",.09) |
| 451 | local-declaration | 지역 변수를 선언합니다: var pixel = Number(parameters,"PIXEL_SIZE",.09); |
| 451 | variable-initializer | 변수의 초기값을 지정합니다: pixel = Number(parameters,"PIXEL_SIZE",.09) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadModelTypeCount(parameters) |
| 452 | local-declaration | 지역 변수를 선언합니다: var modelCount = CRecipeModelPixelCountReader.ReadModelTypeCount(parameters); |
| 452 | variable-initializer | 변수의 초기값을 지정합니다: modelCount = CRecipeModelPixelCountReader.ReadModelTypeCount(parameters) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Views.CManualInspectionUiCellLayout>() |
| 453 | local-declaration | 지역 변수를 선언합니다: var cells = new List<Views.CManualInspectionUiCellLayout>(); |
| 453 | variable-initializer | 변수의 초기값을 지정합니다: cells = new List<Views.CManualInspectionUiCellLayout>() |
| 454 | variable-initializer | 변수의 초기값을 지정합니다: cell = 1 |
| 454 | for | 초기화·조건·증감이 있는 반복입니다: for (var cell = 1; cell <= count; cell++) |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadCellModelType(parameters,cell,modelCount) |
| 456 | local-declaration | 지역 변수를 선언합니다: var model = CRecipeModelPixelCountReader.ReadCellModelType(parameters,cell,modelCount); |
| 456 | variable-initializer | 변수의 초기값을 지정합니다: model = CRecipeModelPixelCountReader.ReadCellModelType(parameters,cell,modelCount) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadPatternForModel(parameters,model) |
| 457 | local-declaration | 지역 변수를 선언합니다: var pattern = CRecipeModelPixelCountReader.ReadPatternForModel(parameters,model); |
| 457 | variable-initializer | 변수의 초기값을 지정합니다: pattern = CRecipeModelPixelCountReader.ReadPatternForModel(parameters,model) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CELL_PATTERN_DEFINITION(cell, Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_X",0),Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_Y",0), Number(parameters,$"CELL{cell}_ROTATION",0),pixel,pattern.PixelCountX,… |
| 458 | local-declaration | 지역 변수를 선언합니다: var definition = new ST_CELL_PATTERN_DEFINITION(cell, Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_X",0),Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_Y",0), Number(parameters,$"CELL{cell}_ROTATION",0),pixel,pattern.Pixel |
| 458 | variable-initializer | 변수의 초기값을 지정합니다: definition = new ST_CELL_PATTERN_DEFINITION(cell, Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_X",0),Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_Y",0), Number(parameters,$"CELL{cell}_ROTATION",0),pixel,pattern.PixelCoun |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_X",0) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_Y",0) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(parameters,$"CELL{cell}_ROTATION",0) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Int(parameters,"SPLITED_BEAM_COUNT") |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPatternCalculator.Calculate(definition,includeShotCenters:false) |
| 462 | local-declaration | 지역 변수를 선언합니다: var layout = CCellPatternCalculator.Calculate(definition,includeShotCenters:false); |
| 462 | variable-initializer | 변수의 초기값을 지정합니다: layout = CCellPatternCalculator.Calculate(definition,includeShotCenters:false) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException(layout.ValidationMessage) |
| 463 | if | 조건에 따라 분기합니다: if (!layout.IsValid) |
| 463 | throw | 예외를 발생/전달합니다: throw new InvalidDataException(layout.ValidationMessage); |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Cos(angle) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sin(angle) |
| 464 | local-declaration | 지역 변수를 선언합니다: var angle = definition.RotationDegrees * Math.PI / 180; |
| 464 | local-declaration | 지역 변수를 선언합니다: var cos = Math.Cos(angle); |
| 464 | local-declaration | 지역 변수를 선언합니다: var sin = Math.Sin(angle); |
| 464 | variable-initializer | 변수의 초기값을 지정합니다: angle = definition.RotationDegrees * Math.PI / 180 |
| 464 | variable-initializer | 변수의 초기값을 지정합니다: cos = Math.Cos(angle) |
| 464 | variable-initializer | 변수의 초기값을 지정합니다: sin = Math.Sin(angle) |
| 465 | local-declaration | 지역 변수를 선언합니다: var half = pixel / 2; |
| 465 | local-declaration | 지역 변수를 선언합니다: var width = (pattern.PixelCountX - .5) * pixel; |
| 465 | local-declaration | 지역 변수를 선언합니다: var height = (pattern.PixelCountY - .5) * pixel; |
| 465 | variable-initializer | 변수의 초기값을 지정합니다: half = pixel / 2 |
| 465 | variable-initializer | 변수의 초기값을 지정합니다: width = (pattern.PixelCountX - .5) * pixel |
| 465 | variable-initializer | 변수의 초기값을 지정합니다: height = (pattern.PixelCountY - .5) * pixel |
| 466 | local-declaration | 지역 변수를 선언합니다: var local = new[] { (-half,-half),(width,-half),(width,height),(-half,height) }; |
| 466 | variable-initializer | 변수의 초기값을 지정합니다: local = new[] { (-half,-half),(width,-half),(width,height),(-half,height) } |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: local.Select(p => new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos)).ToArray() |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: local.Select(p => new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos)) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos) |
| 467 | local-declaration | 지역 변수를 선언합니다: var boundary = local.Select(p => new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos)).ToArray(); |
| 467 | variable-initializer | 변수의 초기값을 지정합니다: boundary = local.Select(p => new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos)).ToArray() |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: boundary.Any(p=> !double.IsFinite(p.Xmm) &#124;&#124; !double.IsFinite(p.Ymm)) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(p.Xmm) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(p.Ymm) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Cell 배치 좌표가 유한하지 않습니다.") |
| 470 | if | 조건에 따라 분기합니다: if (boundary.Any(p=> !double.IsFinite(p.Xmm) &#124;&#124; !double.IsFinite(p.Ymm))) |
| 470 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Cell 배치 좌표가 유한하지 않습니다."); |
| 471 | assignment | 값을 대상에 대입합니다: CellNo=cell |
| 471 | assignment | 값을 대상에 대입합니다: ModelType=model |
| 471 | assignment | 값을 대상에 대입합니다: BoundaryMm=Array.AsReadOnly(boundary) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Add(new() { CellNo=cell,ModelType=model,BoundaryMm=Array.AsReadOnly(boundary) }) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { CellNo=cell,ModelType=model,BoundaryMm=Array.AsReadOnly(boundary) } |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(boundary) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.AsReadOnly() |
| 473 | return | 호출자에게 값 또는 제어를 반환합니다: return cells.AsReadOnly(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCellLayouts"]
 N0["L448 if"]
 M -->|포함| N0
 N1["L454 for"]
 M -->|포함| N1
 N2["L463 if"]
 N1 -->|포함| N2
 N3["L470 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreLegacyInitializationMetadata` · L481–526

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:481–526](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L481-L526)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.UI.Menu.Menus.CManualInspectionBackend.RestoreLegacyInitializationMetadata(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// The 11.21.1 writer had no per-row state. Recover only a proven global OFFSET_INIT commit
    /// targeting this exact active file; numerical zeros by themselves never prove an Init.
    /// This read-only compatibility lookup is cached by immutable active-file revision.
    /// </summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| latest | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 484 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 485 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 489 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 490 | latest.Rows.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.All<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 491 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 492 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 494 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 495 | Path.GetFileName(path).StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 495 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 498 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 498 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 500 | root.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 500 | kind.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 501 | root.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 502 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 502 | recipe.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 503 | offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 505 | string.Equals | candidate | OverloadResolutionFailure |
| 505 | Path.GetFileName | candidate | OverloadResolutionFailure |
| 507 | committed.AppliedAt.ToUnixTimeMilliseconds | unresolved | None |
| 507 | latest.SavedAt.ToUnixTimeMilliseconds | resolved | long System.DateTimeOffset.ToUnixTimeMilliseconds() |
| 523 | latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }).ToArray | unresolved | None |
| 523 | latest.Rows.Select | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latest.FilePath) |
| 484 | if | 조건에 따라 분기합니다: if (latest.HasMeasurementStateMetadata &#124;&#124; string.IsNullOrWhiteSpace(latest.FilePath)) |
| 484 | return | 호출자에게 값 또는 제어를 반환합니다: return latest; |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(latest) |
| 485 | local-declaration | 지역 변수를 선언합니다: var revision = latest.RecipeId + "&#124;" + Revision(latest); |
| 485 | variable-initializer | 변수의 초기값을 지정합니다: revision = latest.RecipeId + "&#124;" + Revision(latest) |
| 486 | if | 조건에 따라 분기합니다: if (_legacyInitializationRevision != revision) |
| 488 | assignment | 값을 대상에 대입합니다: _legacyInitializationConfirmed = false |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "ApplySources") |
| 489 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(StateDirectory, "ApplySources"); |
| 489 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(StateDirectory, "ApplySources") |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.Rows.All(r => r.ReviewOffsetX == 0 && r.ReviewOffsetY == 0) |
| 490 | if | 조건에 따라 분기합니다: if (latest.Rows.Count > 0 && latest.Rows.All(r => r.ReviewOffsetX == 0 && r.ReviewOffsetY == 0) && Directory.Exists(directory)) |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, "*.json", SearchOption.AllDirectories) |
| 492 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in Directory.EnumerateFiles(directory, "*.json", SearchOption.AllDirectories)) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path).StartsWith("point-", StringComparison.OrdinalIgnoreCase) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path) |
| 495 | continue | 다음 반복으로 진행합니다: continue; |
| 495 | if | 조건에 따라 분기합니다: if (Path.GetFileName(path).StartsWith("point-", StringComparison.OrdinalIgnoreCase)) |
| 496 | try | 예외 처리 범위입니다: try |
| 498 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path, token) |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(path, token)) |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path, token) |
| 498 | using-declaration | 정리할 자원을 선언합니다: using var document = JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(path, token)); |
| 498 | variable-initializer | 변수의 초기값을 지정합니다: document = JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(path, token)) |
| 499 | local-declaration | 지역 변수를 선언합니다: var root = document.RootElement; |
| 499 | variable-initializer | 변수의 초기값을 지정합니다: root = document.RootElement |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.TryGetProperty("Kind", out var kind) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: kind.GetString() |
| 500 | if | 조건에 따라 분기합니다: if (!root.TryGetProperty("Kind", out var kind) &#124;&#124; kind.GetString() != "OFFSET_INIT" &#124;&#124; !root.TryGetProperty("RecipeId", out var recipe) &#124;&#124; !string.Equals(recipe.GetString(), latest.RecipeId, StringComparison.OrdinalIgnoreCas…) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.TryGetProperty("RecipeId", out var recipe) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(recipe.GetString(), latest.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.GetString() |
| 502 | continue | 다음 반복으로 진행합니다: continue; |
| 503 | await | 비동기 완료를 기다립니다: await offsets.FindCommittedSourceApplication(latest.RecipeId, path, token) |
| 503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.FindCommittedSourceApplication(latest.RecipeId, path, token) |
| 503 | local-declaration | 지역 변수를 선언합니다: var committed = await offsets.FindCommittedSourceApplication(latest.RecipeId, path, token); |
| 503 | variable-initializer | 변수의 초기값을 지정합니다: committed = await offsets.FindCommittedSourceApplication(latest.RecipeId, path, token) |
| 504 | if | 조건에 따라 분기합니다: if (committed is not null && string.Equals(Path.GetFileName(committed.OffsetFile), latest.FileName, StringComparison.OrdinalIgnoreCase) // File names retain milliseconds; the ledger's O timestamp can keep finer ticks. && com…) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(Path.GetFileName(committed.OffsetFile), latest.FileName, StringComparison.OrdinalIgnoreCase) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(committed.OffsetFile) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: committed.AppliedAt.ToUnixTimeMilliseconds() |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.SavedAt.ToUnixTimeMilliseconds() |
| 509 | assignment | 값을 대상에 대입합니다: _legacyInitializationConfirmed = true |
| 510 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 513 | catch | 지정 예외를 처리합니다: catch (Exception error) when (error is IOException or UnauthorizedAccessException or JsonException or InvalidOperationException or ArgumentException) |
| 519 | assignment | 값을 대상에 대입합니다: _legacyInitializationRevision = revision |
| 521 | conditional-expression | 조건에 따라 결과식을 선택합니다: !_legacyInitializationConfirmed ? latest : latest with { Rows = latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }).ToArray() } |
| 521 | return | 호출자에게 값 또는 제어를 반환합니다: return !_legacyInitializationConfirmed ? latest : latest with { Rows = latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }).ToArray() }; |
| 523 | assignment | 값을 대상에 대입합니다: Rows = latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }).ToArray() |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }).ToArray() |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }) |
| 524 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = true |
| 524 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt = latest.SavedAt |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreLegacyInitializationMetadata"]
 N0["L484 if"]
 M -->|포함| N0
 N1["L486 if"]
 M -->|포함| N1
 N2["L490 if"]
 N1 -->|포함| N2
 N3["L492 foreach"]
 N2 -->|포함| N3
 N4["L495 if"]
 N3 -->|포함| N4
 N5["L496 try"]
 N3 -->|포함| N5
 N6["L500 if"]
 N5 -->|포함| N6
 N7["L504 if"]
 N5 -->|포함| N7
 N8["L513 catch"]
 N5 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LegacyStateReason` · L528–571

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:528–571](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L528-L571)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.LegacyStateReason(string, System.DateTimeOffset?, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| legacyRun | string | None | False /  |
| productCreatedAt | System.DateTimeOffset? | None | False /  |
| context | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 532 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 532 | Digest | candidate | OverloadResolutionFailure |
| 533 | new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION?> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 534 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 534 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string) |
| 536 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 539 | JsonSerializer.Deserialize<Reservation> | resolved | Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation>(string, System.Text.Json.JsonSerializerOptions?) |
| 539 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 542 | checkedSources.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?) |
| 543 | offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 551 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 551 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 552 | Path.Combine | candidate | OverloadResolutionFailure |
| 552 | Digest | candidate | OverloadResolutionFailure |
| 554 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 558 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 558 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 559 | document.RootElement.GetProperty("Session").Deserialize<ST_MANUAL_SESSION> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? System.Text.Json.JsonElement.Deserialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(System.Text.Json.JsonSerializerOptions?) |
| 559 | document.RootElement.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 562 | session.Audit.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 531 | local-declaration | 지역 변수를 선언합니다: const string message = "이전 버전의 회차 이력은 보존합니다. 현재 모델에서 새 측정할 수 있으며 옛 측정값을 새 원측정으로 자동 승격하지 않습니다."; |
| 531 | variable-initializer | 변수의 초기값을 지정합니다: message = "이전 버전의 회차 이력은 보존합니다. 현재 모델에서 새 측정할 수 있으며 옛 측정값을 새 원측정으로 자동 승격하지 않습니다." |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "ApplySources", Digest(legacyRun)) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(legacyRun) |
| 532 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(StateDirectory, "ApplySources", Digest(legacyRun)); |
| 532 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(StateDirectory, "ApplySources", Digest(legacyRun)) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION?>(StringComparer.OrdinalIgnoreCase) |
| 533 | local-declaration | 지역 변수를 선언합니다: var checkedSources = new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION?>(StringComparer.OrdinalIgnoreCase); |
| 533 | variable-initializer | 변수의 초기값을 지정합니다: checkedSources = new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION?>(StringComparer.OrdinalIgnoreCase) |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, "point-*.json") |
| 534 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in Directory.EnumerateFiles(directory, "point-*.json")) |
| 534 | if | 조건에 따라 분기합니다: if (Directory.Exists(directory)) |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 537 | try | 예외 처리 범위입니다: try |
| 539 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path, token) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path, token) |
| 539 | local-declaration | 지역 변수를 선언합니다: var marker = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)); |
| 539 | variable-initializer | 변수의 초기값을 지정합니다: marker = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)) |
| 540 | if | 조건에 따라 분기합니다: if (marker is null) |
| 540 | return | 호출자에게 값 또는 제어를 반환합니다: return message; |
| 541 | continue | 다음 반복으로 진행합니다: continue; |
| 541 | if | 조건에 따라 분기합니다: if (marker.RunId != legacyRun) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checkedSources.TryGetValue(marker.SourcePath, out var application) |
| 542 | if | 조건에 따라 분기합니다: if (!checkedSources.TryGetValue(marker.SourcePath, out var application)) |
| 543 | assignment | 값을 대상에 대입합니다: checkedSources[marker.SourcePath] = application = await offsets.FindCommittedSourceApplication(context.RecipeId, marker.SourcePath, token) |
| 543 | assignment | 값을 대상에 대입합니다: application = await offsets.FindCommittedSourceApplication(context.RecipeId, marker.SourcePath, token) |
| 543 | await | 비동기 완료를 기다립니다: await offsets.FindCommittedSourceApplication(context.RecipeId, marker.SourcePath, token) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.FindCommittedSourceApplication(context.RecipeId, marker.SourcePath, token) |
| 544 | if | 조건에 따라 분기합니다: if (application is not null && (productCreatedAt is null &#124;&#124; application.AppliedAt >= productCreatedAt)) |
| 544 | return | 호출자에게 값 또는 제어를 반환합니다: return message; |
| 546 | catch | 지정 예외를 처리합니다: catch (Exception error) when (error is JsonException or IOException or UnauthorizedAccessException or ArgumentException) |
| 547 | return | 호출자에게 값 또는 제어를 반환합니다: return message + " 기록 확인 필요: " + error.Message; |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_latest!.FilePath) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(_latest.FilePath) |
| 551 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(_latest!.FilePath) ? "INITIAL_ZERO" : Path.GetFullPath(_latest.FilePath) |
| 551 | local-declaration | 지역 변수를 선언합니다: var oldRevision = string.IsNullOrWhiteSpace(_latest!.FilePath) ? "INITIAL_ZERO" : Path.GetFullPath(_latest.FilePath); |
| 551 | variable-initializer | 변수의 초기값을 지정합니다: oldRevision = string.IsNullOrWhiteSpace(_latest!.FilePath) ? "INITIAL_ZERO" : Path.GetFullPath(_latest.FilePath) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "Sessions", Digest(context.RecipeId + "&#124;" + legacyRun + "&#124;" + context.CoordinateSignature + "&#124;" + oldRevision) + ".json") |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(context.RecipeId + "&#124;" + legacyRun + "&#124;" + context.CoordinateSignature + "&#124;" + oldRevision) |
| 552 | local-declaration | 지역 변수를 선언합니다: var sessionPath = Path.Combine(StateDirectory, "Sessions", Digest(context.RecipeId + "&#124;" + legacyRun + "&#124;" + context.CoordinateSignature + "&#124;" + oldRevision) + ".json"); |
| 552 | variable-initializer | 변수의 초기값을 지정합니다: sessionPath = Path.Combine(StateDirectory, "Sessions", Digest(context.RecipeId + "&#124;" + legacyRun + "&#124;" + context.CoordinateSignature + "&#124;" + oldRevision) + ".json") |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(sessionPath) |
| 554 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(sessionPath)) |
| 556 | try | 예외 처리 범위입니다: try |
| 558 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(sessionPath, token) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(sessionPath, token)) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(sessionPath, token) |
| 558 | using-declaration | 정리할 자원을 선언합니다: using var document = JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(sessionPath, token)); |
| 558 | variable-initializer | 변수의 초기값을 지정합니다: document = JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(sessionPath, token)) |
| 559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: document.RootElement.GetProperty("Session").Deserialize<ST_MANUAL_SESSION>() |
| 559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: document.RootElement.GetProperty("Session") |
| 559 | local-declaration | 지역 변수를 선언합니다: var session = document.RootElement.GetProperty("Session").Deserialize<ST_MANUAL_SESSION>(); |
| 559 | variable-initializer | 변수의 초기값을 지정합니다: session = document.RootElement.GetProperty("Session").Deserialize<ST_MANUAL_SESSION>() |
| 560 | if | 조건에 따라 분기합니다: if (session is null) |
| 560 | return | 호출자에게 값 또는 제어를 반환합니다: return message; |
| 561 | if | 조건에 따라 분기합니다: if (session.Context.RecipeId == context.RecipeId && session.Context.RunId == legacyRun && (productCreatedAt is null &#124;&#124; session.Audit.Any(a => a.At >= productCreatedAt)) && (session.ConsumedMeasurementHistory.Count > 0 &#124;&#124; ses…) |
| 562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Audit.Any(a => a.At >= productCreatedAt) |
| 565 | return | 호출자에게 값 또는 제어를 반환합니다: return message; |
| 567 | catch | 지정 예외를 처리합니다: catch (Exception error) when (error is JsonException or IOException or UnauthorizedAccessException or KeyNotFoundException or InvalidOperationException) |
| 568 | return | 호출자에게 값 또는 제어를 반환합니다: return message + " 기록 확인 필요: " + error.Message; |
| 570 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LegacyStateReason"]
 N0["L534 foreach"]
 M -->|포함| N0
 N1["L534 if"]
 M -->|포함| N1
 N2["L537 try"]
 N0 -->|포함| N2
 N3["L540 if"]
 N2 -->|포함| N3
 N4["L541 if"]
 N2 -->|포함| N4
 N5["L542 if"]
 N2 -->|포함| N5
 N6["L544 if"]
 N2 -->|포함| N6
 N7["L546 catch"]
 N2 -->|포함| N7
 N8["L554 if"]
 M -->|포함| N8
 N9["L556 try"]
 N8 -->|포함| N9
 N10["L560 if"]
 N9 -->|포함| N10
 N11["L561 if"]
 N9 -->|포함| N11
 N12["L567 catch"]
 N9 -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadResult` · L573–588

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:573–588](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L573-L588)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadResult(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 575 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 578 | Task.Run | resolved | System.Threading.Tasks.Task<(string, string)> System.Threading.Tasks.Task.Run<(string, string)>(System.Func<(string, string)>, System.Threading.CancellationToken) |
| 578 | FileStamp | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 578 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 578 | DigestFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 579 | _resultCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult) |
| 581 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>(System.Func<System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>?>, System.Threading.CancellationToken) |
| 581 | results.Load | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.Common.Review.CReviewResultFileBase.Load(string, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4343 |
| 582 | Task.Run | candidate | OverloadResolutionFailure |
| 582 | FileStamp | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 582 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 583 | DigestFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 583 | Digest | candidate | OverloadResolutionFailure |
| 583 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Text.Json.JsonSerializerOptions?) |
| 584 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 585 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 586 | new | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 575 | local-declaration | 지역 변수를 선언합니다: var fullPath = Path.GetFullPath(path); |
| 575 | variable-initializer | 변수의 초기값을 지정합니다: fullPath = Path.GetFullPath(path) |
| 578 | assignment | 값을 대상에 대입합니다: var (stamp, beforeDigest) = await Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : ""), token) |
| 578 | await | 비동기 완료를 기다립니다: await Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : ""), token) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : ""), token) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileStamp(fullPath) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(fullPath) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DigestFile(fullPath) |
| 578 | conditional-expression | 조건에 따라 결과식을 선택합니다: System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : "" |
| 579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _resultCache.TryGetValue(fullPath, out var cached) |
| 579 | if | 조건에 따라 분기합니다: if (_resultCache.TryGetValue(fullPath, out var cached) && stamp.Length > 0 && cached.Stamp == stamp && cached.Sha256 == beforeDigest) |
| 580 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.File; |
| 581 | await | 비동기 완료를 기다립니다: await Task.Run(() => results.Load(fullPath, token), token) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => results.Load(fullPath, token), token) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Load(fullPath, token) |
| 581 | local-declaration | 지역 변수를 선언합니다: var loaded = await Task.Run(() => results.Load(fullPath, token), token); |
| 581 | variable-initializer | 변수의 초기값을 지정합니다: loaded = await Task.Run(() => results.Load(fullPath, token), token) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileStamp(fullPath) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(fullPath) |
| 582 | assignment | 값을 대상에 대입합니다: var (after, digest) = await Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : Digest(JsonSerializer.Serialize(loaded))), token) |
| 582 | await | 비동기 완료를 기다립니다: await Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : Digest(JsonSerializer.Serialize(loaded))), token) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : Digest(JsonSerializer.Serialize(loaded))), token) |
| 582 | conditional-expression | 조건에 따라 결과식을 선택합니다: System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : Digest(JsonSerializer.Serialize(loaded)) |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DigestFile(fullPath) |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(JsonSerializer.Serialize(loaded)) |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(loaded) |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("측정 결과가 저장 중입니다. 저장 완료 후 다시 연결합니다.") |
| 584 | if | 조건에 따라 분기합니다: if (stamp != after) |
| 584 | throw | 예외를 발생/전달합니다: throw new IOException("측정 결과가 저장 중입니다. 저장 완료 후 다시 연결합니다."); |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("측정 결과 내용이 변경 중입니다. 저장 완료 후 다시 연결합니다.") |
| 585 | if | 조건에 따라 분기합니다: if (beforeDigest.Length > 0 && digest != beforeDigest) |
| 585 | throw | 예외를 발생/전달합니다: throw new IOException("측정 결과 내용이 변경 중입니다. 저장 완료 후 다시 연결합니다."); |
| 586 | assignment | 값을 대상에 대입합니다: _resultCache[fullPath] = new(stamp, loaded, digest) |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(stamp, loaded, digest) |
| 586 | if | 조건에 따라 분기합니다: if (stamp.Length > 0) |
| 587 | return | 호출자에게 값 또는 제어를 반환합니다: return loaded; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadResult"]
 N0["L579 if"]
 M -->|포함| N0
 N1["L584 if"]
 M -->|포함| N1
 N2["L585 if"]
 M -->|포함| N2
 N3["L586 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ObservationFingerprint` · L590–599

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:590–599](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L590-L599)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ObservationFingerprint(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA?, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| external | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT> | None | False /  |
| explicitFile | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA? | None | False /  |
| latest | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |
| coordinateSignature | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 593 | external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgnoreCase) .OrderBy | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderBy<string, string>(System.Func<string, string>, System.Collections.Generic.IComparer<string>?) |
| 593 | external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 593 | external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 593 | external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Append<string>(string) |
| 593 | external.Select(item => item.File.FilePath).Concat | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Concat<string>(System.Collections.Generic.IEnumerable<string>) |
| 593 | external.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>.Select<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT, string>(System.Func<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT, string>) |
| 594 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 596 | Digest | candidate | OverloadResolutionFailure |
| 596 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 596 | paths.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 596 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 597 | FileStamp | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 597 | _resultCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult) |
| 597 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 598 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 598 | DigestFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath) |
| 593 | conditional-expression | 조건에 따라 결과식을 선택합니다: explicitFile is null ? [] : new[] { explicitFile.FilePath } |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgno… |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)) |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath) |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgno… |
| 593 | local-declaration | 지역 변수를 선언합니다: var paths = external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIg |
| 593 | variable-initializer | 변수의 초기값을 지정합니다: paths = external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgnore |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(coordinateSignature + "\n" + string.Join("\n", paths.Select(path => Path.GetFullPath(path) + "&#124;" + FileStamp(path) + "&#124;" + (_resultCache.TryGetValue(Path.GetFullPath(path), out var cached) ? cached.Sha256 : System… |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", paths.Select(path => Path.GetFullPath(path) + "&#124;" + FileStamp(path) + "&#124;" + (_resultCache.TryGetValue(Path.GetFullPath(path), out var cached) ? cached.Sha256 : System.IO.File.Exists(path) ? DigestFile(p… |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: paths.Select(path => Path.GetFullPath(path) + "&#124;" + FileStamp(path) + "&#124;" + (_resultCache.TryGetValue(Path.GetFullPath(path), out var cached) ? cached.Sha256 : System.IO.File.Exists(path) ? DigestFile(path) : "")) |
| 596 | return | 호출자에게 값 또는 제어를 반환합니다: return Digest(coordinateSignature + "\n" + string.Join("\n", paths.Select(path => Path.GetFullPath(path) + "&#124;" + FileStamp(path) + "&#124;" + (_resultCache.TryGetValue(Path.GetFullPath(path), out var cached) ? cached.Sha256 : System.IO |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileStamp(path) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _resultCache.TryGetValue(Path.GetFullPath(path), out var cached) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 597 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultCache.TryGetValue(Path.GetFullPath(path), out var cached) ? cached.Sha256 : System.IO.File.Exists(path) ? DigestFile(path) : "" |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DigestFile(path) |
| 598 | conditional-expression | 조건에 따라 결과식을 선택합니다: System.IO.File.Exists(path) ? DigestFile(path) : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FileStamp` · L601–605

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:601–605](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L601-L605)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.FileStamp(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 603 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 604 | info.Length.ToString | resolved | string long.ToString(System.IFormatProvider?) |
| 604 | info.LastWriteTimeUtc.Ticks.ToString | resolved | string long.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(path) |
| 603 | local-declaration | 지역 변수를 선언합니다: var info = new FileInfo(path); |
| 603 | variable-initializer | 변수의 초기값을 지정합니다: info = new FileInfo(path) |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.Length.ToString(CultureInfo.InvariantCulture) |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.LastWriteTimeUtc.Ticks.ToString(CultureInfo.InvariantCulture) |
| 604 | conditional-expression | 조건에 따라 결과식을 선택합니다: info.Exists ? info.Length.ToString(CultureInfo.InvariantCulture) + ":" + info.LastWriteTimeUtc.Ticks.ToString(CultureInfo.InvariantCulture) : "" |
| 604 | return | 호출자에게 값 또는 제어를 반환합니다: return info.Exists ? info.Length.ToString(CultureInfo.InvariantCulture) + ":" + info.LastWriteTimeUtc.Ticks.ToString(CultureInfo.InvariantCulture) : ""; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L608–632

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:608–632](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L608-L632)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 610 | selectedRecipe().Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 610 | selectedRecipe | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 611 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 616 | ReadRecipesOffUiAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 617 | ReadLatestOffsetOffUiAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 618 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 619 | selectedRecipe().Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 619 | selectedRecipe | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 620 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 621 | (await recipes.LoadRecipes(token)).SingleOrDefault | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_DEFINITION>.SingleOrDefault<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(System.Func<Drilling.Common.Managers.ST_RECIPE_DEFINITION, bool>) |
| 621 | recipes.LoadRecipes | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Drilling.Common.Managers.CRecipeManager.LoadRecipes(System.Threading.CancellationToken) · Drilling.Common/Managers/CRecipeManager.cs:40 |
| 622 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 623 | Signature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 623 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 623 | ShiftSignature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 624 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 625 | RunIdentity | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 626 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 627 | CurrentSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 629 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 630 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 630 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 630 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 631 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe().Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase) |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe() |
| 610 | if | 조건에 따라 분기합니다: if (_recipe is null &#124;&#124; !selectedRecipe().Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("선택 Recipe가 바뀌었습니다. 현재 Recipe를 다시 불러오세요.") |
| 611 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("선택 Recipe가 바뀌었습니다. 현재 Recipe를 다시 불러오세요."); |
| 612 | local-declaration | 지역 변수를 선언합니다: var recipeId = _recipe.Id; |
| 612 | variable-initializer | 변수의 초기값을 지정합니다: recipeId = _recipe.Id |
| 616 | await | 비동기 완료를 기다립니다: await ReadRecipesOffUiAsync(token) |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRecipesOffUiAsync(token) |
| 617 | await | 비동기 완료를 기다립니다: await ReadLatestOffsetOffUiAsync(recipeId, token) |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadLatestOffsetOffUiAsync(recipeId, token) |
| 617 | local-declaration | 지역 변수를 선언합니다: var current = await ReadLatestOffsetOffUiAsync(recipeId, token); |
| 617 | variable-initializer | 변수의 초기값을 지정합니다: current = await ReadLatestOffsetOffUiAsync(recipeId, token) |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe().Equals(recipeId, StringComparison.OrdinalIgnoreCase) |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe() |
| 619 | if | 조건에 따라 분기합니다: if (!selectedRecipe().Equals(recipeId, StringComparison.OrdinalIgnoreCase)) |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("선택 Recipe가 바뀌었습니다. 현재 Recipe를 다시 불러오세요.") |
| 620 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("선택 Recipe가 바뀌었습니다. 현재 Recipe를 다시 불러오세요."); |
| 621 | await | 비동기 완료를 기다립니다: await recipes.LoadRecipes(token) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await recipes.LoadRecipes(token)).SingleOrDefault(r => r.Id == recipeId) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipes.LoadRecipes(token) |
| 621 | local-declaration | 지역 변수를 선언합니다: var recipe = (await recipes.LoadRecipes(token)).SingleOrDefault(r => r.Id == recipeId) ?? throw new InvalidOperationException("현재 Recipe가 없습니다."); |
| 621 | variable-initializer | 변수의 초기값을 지정합니다: recipe = (await recipes.LoadRecipes(token)).SingleOrDefault(r => r.Id == recipeId) ?? throw new InvalidOperationException("현재 Recipe가 없습니다.") |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe가 없습니다.") |
| 622 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe가 없습니다.") |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Signature(Parameters(recipe)) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters(recipe) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShiftSignature() |
| 623 | if | 조건에 따라 분기합니다: if (Signature(Parameters(recipe)) + ShiftSignature() != source.Context.CoordinateSignature) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Recipe 또는 좌표 Setting이 바뀌었습니다. 다시 불러오세요.") |
| 624 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Recipe 또는 좌표 Setting이 바뀌었습니다. 다시 불러오세요."); |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunIdentity() |
| 625 | if | 조건에 따라 분기합니다: if (RunIdentity() != source.Context.RunId) |
| 626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("기판/가공 완료 회차가 바뀌었습니다. 새 작업공간을 불러오세요.") |
| 626 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("기판/가공 완료 회차가 바뀌었습니다. 새 작업공간을 불러오세요."); |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSimulationModes() |
| 627 | local-declaration | 지역 변수를 선언합니다: var currentModes = CurrentSimulationModes(); |
| 627 | variable-initializer | 변수의 초기값을 지정합니다: currentModes = CurrentSimulationModes() |
| 628 | if | 조건에 따라 분기합니다: if (currentModes.Stage != _sourceStageSimulation &#124;&#124; currentModes.Vision != _sourceVisionSimulation) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("설비/시뮬레이션 모드가 바뀌었습니다. 현재 모드에서 다시 불러오세요.") |
| 629 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("설비/시뮬레이션 모드가 바뀌었습니다. 현재 모드에서 다시 불러오세요."); |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(current) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(_latest) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(current) |
| 630 | if | 조건에 따라 분기합니다: if (_latest is null &#124;&#124; Revision(current) != Revision(_latest) &#124;&#124; Revision(current) != source.Context.RevisionId) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("다른 작업에서 활성 보정이 바뀌었습니다. 현재 보정을 다시 불러오세요.") |
| 631 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("다른 작업에서 활성 보정이 바뀌었습니다. 현재 보정을 다시 불러오세요."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureCurrentAsync"]
 N0["L610 if"]
 M -->|포함| N0
 N1["L619 if"]
 M -->|포함| N1
 N2["L623 if"]
 M -->|포함| N2
 N3["L625 if"]
 M -->|포함| N3
 N4["L628 if"]
 M -->|포함| N4
 N5["L630 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadRecipesOffUiAsync` · L634–635

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:634–635](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L634-L635)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadRecipesOffUiAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 635 | Task.Run | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> System.Threading.Tasks.Task.Run<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>>(System.Func<System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>>?>, System.Threading.CancellationToken) |
| 635 | recipes.LoadRecipes | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Drilling.Common.Managers.CRecipeManager.LoadRecipes(System.Threading.CancellationToken) · Drilling.Common/Managers/CRecipeManager.cs:40 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => recipes.LoadRecipes(token), token) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipes.LoadRecipes(token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadLatestOffsetOffUiAsync` · L637–638

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:637–638](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L637-L638)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadLatestOffsetOffUiAsync(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 638 | Task.Run | candidate | OverloadResolutionFailure |
| 638 | offsets.LoadLatest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => offsets.LoadLatest(recipeId, token), token) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.LoadLatest(recipeId, token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedOffsetSnapshotAsync` · L640–642

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:640–642](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L640-L642)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 642 | ReadSavedState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 642 | await | 비동기 완료를 기다립니다: await ReadSavedState(source,token) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSavedState(source,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportFinalOffsetBundleAsync` · L644–652

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:644–652](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L644-L652)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.CManualInspectionBackend.ExportFinalOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 649 | ReadSavedState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 650 | saved.Adapter.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 649 | await | 비동기 완료를 기다립니다: await ReadSavedState(source,token) |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSavedState(source,token) |
| 649 | local-declaration | 지역 변수를 선언합니다: var saved=await ReadSavedState(source,token); |
| 649 | variable-initializer | 변수의 초기값을 지정합니다: saved=await ReadSavedState(source,token) |
| 650 | await | 비동기 완료를 기다립니다: await saved.Adapter.ExportOffsetBundleAsync(saved.Source,saved.Source.Values,path,false,false,token) |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Adapter.ExportOffsetBundleAsync(saved.Source,saved.Source.Values,path,false,false,token) |
| 651 | return | 호출자에게 값 또는 제어를 반환합니다: return saved.Source.SavedOffsets; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportCurrentOffsetCsvAsync` · L656–691

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:656–691](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L656-L691)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.CManualInspectionBackend.ExportCurrentOffsetCsvAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken, bool) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Copy the authoritative CSV byte-for-byte, never a measurement or unsaved draft.
    /// Download names in the live folder must not join LoadLatest's *_reviewoffset.csv candidates.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| overwriteConfirmed | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 659 | ReadSavedState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 661 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 662 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 663 | Path.GetFullPath | candidate | OverloadResolutionFailure |
| 664 | RequireOffsetCsvExportPath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 665 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 666 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 666 | SHA256.HashDataAsync | resolved | System.Threading.Tasks.ValueTask<byte[]> System.Security.Cryptography.SHA256.HashDataAsync(System.IO.Stream, System.Threading.CancellationToken) |
| 667 | actualSha.Equals | candidate | OverloadResolutionFailure |
| 668 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 670 | saved.Adapter.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 671 | destination.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 672 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 673 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 674 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 674 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 674 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 677 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 679 | input.CopyToAsync | resolved | System.Threading.Tasks.Task System.IO.Stream.CopyToAsync(System.IO.Stream, System.Threading.CancellationToken) |
| 680 | output.FlushAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.IO.FileStream.FlushAsync(System.Threading.CancellationToken) |
| 680 | output.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |
| 682 | DigestFile(temporary).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 682 | DigestFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 683 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 684 | saved.Adapter.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 685 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 686 | RequireOffsetCsvExportPath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 687 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 690 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 690 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 659 | await | 비동기 완료를 기다립니다: await ReadSavedState(source,token) |
| 659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSavedState(source,token) |
| 659 | local-declaration | 지역 변수를 선언합니다: var saved = await ReadSavedState(source,token); |
| 659 | variable-initializer | 변수의 초기값을 지정합니다: saved = await ReadSavedState(source,token) |
| 660 | local-declaration | 지역 변수를 선언합니다: var snapshot = saved.Source.SavedOffsets!; |
| 660 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = saved.Source.SavedOffsets! |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(snapshot.FilePath) |
| 661 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(snapshot.FilePath)) |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("저장된 최종 Review Offset CSV가 없습니다. 모델 Offset을 먼저 저장하세요.") |
| 662 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("저장된 최종 Review Offset CSV가 없습니다. 모델 Offset을 먼저 저장하세요."); |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(snapshot.FilePath) |
| 663 | local-declaration | 지역 변수를 선언합니다: var origin = Path.GetFullPath(snapshot.FilePath); |
| 663 | variable-initializer | 변수의 초기값을 지정합니다: origin = Path.GetFullPath(snapshot.FilePath) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireOffsetCsvExportPath(origin,path,overwriteConfirmed) |
| 664 | local-declaration | 지역 변수를 선언합니다: var destination = RequireOffsetCsvExportPath(origin,path,overwriteConfirmed); |
| 664 | variable-initializer | 변수의 초기값을 지정합니다: destination = RequireOffsetCsvExportPath(origin,path,overwriteConfirmed) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(origin,FileMode.Open,FileAccess.Read,FileShare.Read) |
| 665 | using-declaration | 정리할 자원을 선언합니다: await using var input = new FileStream(origin,FileMode.Open,FileAccess.Read,FileShare.Read); |
| 665 | variable-initializer | 변수의 초기값을 지정합니다: input = new FileStream(origin,FileMode.Open,FileAccess.Read,FileShare.Read) |
| 666 | await | 비동기 완료를 기다립니다: await SHA256.HashDataAsync(input,token) |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(await SHA256.HashDataAsync(input,token)) |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashDataAsync(input,token) |
| 666 | local-declaration | 지역 변수를 선언합니다: var actualSha = Convert.ToHexString(await SHA256.HashDataAsync(input,token)); |
| 666 | variable-initializer | 변수의 초기값을 지정합니다: actualSha = Convert.ToHexString(await SHA256.HashDataAsync(input,token)) |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actualSha.Equals(snapshot.ContentSha256,StringComparison.OrdinalIgnoreCase) |
| 667 | if | 조건에 따라 분기합니다: if (!actualSha.Equals(snapshot.ContentSha256,StringComparison.OrdinalIgnoreCase)) |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("내보낼 최종 CSV가 변경됐습니다. 현재 파일을 다시 확인하세요.") |
| 668 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("내보낼 최종 CSV가 변경됐습니다. 현재 파일을 다시 확인하세요."); |
| 669 | assignment | 값을 대상에 대입합니다: input.Position = 0 |
| 670 | await | 비동기 완료를 기다립니다: await saved.Adapter.EnsureCurrentAsync(saved.Source,token) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Adapter.EnsureCurrentAsync(saved.Source,token) |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: destination.Equals(origin,StringComparison.OrdinalIgnoreCase) |
| 671 | if | 조건에 따라 분기합니다: if (destination.Equals(origin,StringComparison.OrdinalIgnoreCase)) |
| 671 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot; |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(destination) |
| 672 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(destination)!; |
| 672 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(destination)! |
| 673 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,"."+Guid.NewGuid().ToString("N")+".tmp") |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 674 | local-declaration | 지역 변수를 선언합니다: var temporary = Path.Combine(directory,"."+Guid.NewGuid().ToString("N")+".tmp"); |
| 674 | variable-initializer | 변수의 초기값을 지정합니다: temporary = Path.Combine(directory,"."+Guid.NewGuid().ToString("N")+".tmp") |
| 675 | try | 예외 처리 범위입니다: try |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(temporary,FileMode.CreateNew,FileAccess.Write,FileShare.None) |
| 677 | variable-initializer | 변수의 초기값을 지정합니다: output = new FileStream(temporary,FileMode.CreateNew,FileAccess.Write,FileShare.None) |
| 677 | using | 자원 사용과 정리 범위를 지정합니다: using (var output = new FileStream(temporary,FileMode.CreateNew,FileAccess.Write,FileShare.None)) |
| 679 | await | 비동기 완료를 기다립니다: await input.CopyToAsync(output,token) |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: input.CopyToAsync(output,token) |
| 680 | await | 비동기 완료를 기다립니다: await output.FlushAsync(token) |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.FlushAsync(token) |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Flush(true) |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DigestFile(temporary).Equals(actualSha,StringComparison.OrdinalIgnoreCase) |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DigestFile(temporary) |
| 682 | if | 조건에 따라 분기합니다: if (!DigestFile(temporary).Equals(actualSha,StringComparison.OrdinalIgnoreCase)) |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("내보낸 CSV의 원문 SHA를 확인하지 못했습니다. 최종 파일은 만들지 않았습니다.") |
| 683 | throw | 예외를 발생/전달합니다: throw new IOException("내보낸 CSV의 원문 SHA를 확인하지 못했습니다. 최종 파일은 만들지 않았습니다."); |
| 684 | await | 비동기 완료를 기다립니다: await saved.Adapter.EnsureCurrentAsync(saved.Source,token) |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Adapter.EnsureCurrentAsync(saved.Source,token) |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireOffsetCsvExportPath(origin,destination,overwriteConfirmed) |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporary,destination,overwrite:overwriteConfirmed) |
| 688 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot; |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporary) |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporary) |
| 690 | finally | 종료 정리 구간입니다: finally |
| 690 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporary)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportCurrentOffsetCsvAsync"]
 N0["L661 if"]
 M -->|포함| N0
 N1["L667 if"]
 M -->|포함| N1
 N2["L671 if"]
 M -->|포함| N2
 N3["L675 try"]
 M -->|포함| N3
 N4["L677 using"]
 N3 -->|포함| N4
 N5["L682 if"]
 N3 -->|포함| N5
 N6["L690 finally"]
 N3 -->|포함| N6
 N7["L690 if"]
 N3 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireOffsetCsvExportPath` · L693–718

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:693–718](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L693-L718)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.RequireOffsetCsvExportPath(string, string, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| origin | string | None | False /  |
| path | string | None | False /  |
| overwriteConfirmed | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 695 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 696 | Path.GetExtension(destination).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 696 | Path.GetExtension | resolved | string? System.IO.Path.GetExtension(string?) |
| 697 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 698 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 699 | Regex.IsMatch | resolved | bool System.Text.RegularExpressions.Regex.IsMatch(string, string, System.Text.RegularExpressions.RegexOptions) |
| 700 | name.EndsWith | resolved | bool string.EndsWith(char) |
| 700 | name.EndsWith | resolved | bool string.EndsWith(char) |
| 701 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 702 | AssertNoLinkedCsvPath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 703 | destination.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 704 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 705 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 706 | directory.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 707 | name.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 708 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 709 | Directory.GetParent | candidate | OverloadResolutionFailure |
| 710 | Directory.GetParent | resolved | System.IO.DirectoryInfo? System.IO.Directory.GetParent(string) |
| 711 | IsInsidePath | candidate | OverloadResolutionFailure |
| 712 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 713 | FindGitAncestor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 713 | IsRecipeConfigurationPath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 714 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 715 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 715 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 716 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 695 | local-declaration | 지역 변수를 선언합니다: var destination = Path.GetFullPath(path); |
| 695 | variable-initializer | 변수의 초기값을 지정합니다: destination = Path.GetFullPath(path) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(destination).Equals(".csv",StringComparison.OrdinalIgnoreCase) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(destination) |
| 696 | if | 조건에 따라 분기합니다: if (!Path.GetExtension(destination).Equals(".csv",StringComparison.OrdinalIgnoreCase)) |
| 697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 Offset은 .csv 파일로 내보내세요.") |
| 697 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 Offset은 .csv 파일로 내보내세요."); |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(destination) |
| 698 | local-declaration | 지역 변수를 선언합니다: var name = Path.GetFileName(destination); |
| 698 | variable-initializer | 변수의 초기값을 지정합니다: name = Path.GetFileName(destination) |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.IsMatch(name,@"^(CON&#124;PRN&#124;AUX&#124;NUL&#124;COM[1-9]&#124;LPT[1-9])(?:\.&#124;$)",RegexOptions.IgnoreCase&#124;RegexOptions.CultureInvariant) |
| 699 | if | 조건에 따라 분기합니다: if (Regex.IsMatch(name,@"^(CON&#124;PRN&#124;AUX&#124;NUL&#124;COM[1-9]&#124;LPT[1-9])(?:\.&#124;$)",RegexOptions.IgnoreCase&#124;RegexOptions.CultureInvariant) &#124;&#124; name.EndsWith('.') &#124;&#124; name.EndsWith(' ')) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.EndsWith('.') |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.EndsWith(' ') |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("일반 CSV 파일 이름을 사용하세요.") |
| 701 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("일반 CSV 파일 이름을 사용하세요."); |
| 702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertNoLinkedCsvPath(destination) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: destination.Equals(origin,StringComparison.OrdinalIgnoreCase) |
| 703 | if | 조건에 따라 분기합니다: if (destination.Equals(origin,StringComparison.OrdinalIgnoreCase)) |
| 703 | return | 호출자에게 값 또는 제어를 반환합니다: return destination; |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(origin) |
| 704 | local-declaration | 지역 변수를 선언합니다: var live = Path.GetDirectoryName(origin)!; |
| 704 | variable-initializer | 변수의 초기값을 지정합니다: live = Path.GetDirectoryName(origin)! |
| 705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(destination) |
| 705 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(destination)!; |
| 705 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(destination)! |
| 706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: directory.Equals(live,StringComparison.OrdinalIgnoreCase) |
| 706 | local-declaration | 지역 변수를 선언합니다: var inLiveDirectory = directory.Equals(live,StringComparison.OrdinalIgnoreCase); |
| 706 | variable-initializer | 변수의 초기값을 지정합니다: inLiveDirectory = directory.Equals(live,StringComparison.OrdinalIgnoreCase) |
| 707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.EndsWith("_reviewoffset.csv",StringComparison.OrdinalIgnoreCase) |
| 707 | if | 조건에 따라 분기합니다: if (inLiveDirectory && name.EndsWith("_reviewoffset.csv",StringComparison.OrdinalIgnoreCase)) |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("이 폴더의 *_reviewoffset.csv 이름은 활성 보정 이력용입니다. 예: 비교용_export.csv로 내보내세요. 기존 활성 파일은 바꾸지 않습니다.") |
| 708 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("이 폴더의 *_reviewoffset.csv 이름은 활성 보정 이력용입니다. 예: 비교용_export.csv로 내보내세요. 기존 활성 파일은 바꾸지 않습니다."); |
| 709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(offsets.RootPath) |
| 709 | foreach | 컬렉션 요소를 순회합니다: foreach (var root in new[]{Directory.GetParent(offsets.RootPath)?.FullName ?? offsets.RootPath, Directory.GetParent(results.RootPath)?.FullName ?? results.RootPath,StateDirectory}) |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(results.RootPath) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsInsidePath(destination,root) |
| 711 | if | 조건에 따라 분기합니다: if (!inLiveDirectory && IsInsidePath(destination,root)) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("다른 모델·설정·측정·자동보관 폴더에는 내보내지 않습니다. 현재 CSV 폴더 또는 일반 사용자 폴더를 선택하세요.") |
| 712 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("다른 모델·설정·측정·자동보관 폴더에는 내보내지 않습니다. 현재 CSV 폴더 또는 일반 사용자 폴더를 선택하세요."); |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindGitAncestor(directory) |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsRecipeConfigurationPath(directory) |
| 713 | if | 조건에 따라 분기합니다: if (!inLiveDirectory && (FindGitAncestor(directory) is not null &#124;&#124; IsRecipeConfigurationPath(directory))) |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("다른 프로젝트 또는 Recipe 설정 폴더에는 내보내지 않습니다. 일반 사용자 폴더를 선택하세요.") |
| 714 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("다른 프로젝트 또는 Recipe 설정 폴더에는 내보내지 않습니다. 일반 사용자 폴더를 선택하세요."); |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(destination) |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(destination) |
| 715 | if | 조건에 따라 분기합니다: if (Directory.Exists(destination) &#124;&#124; System.IO.File.Exists(destination) && !overwriteConfirmed) |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("동일한 이름의 파일이 이미 있습니다. 저장창에서 덮어쓰기를 직접 확인하거나 다른 이름을 선택하세요.") |
| 716 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("동일한 이름의 파일이 이미 있습니다. 저장창에서 덮어쓰기를 직접 확인하거나 다른 이름을 선택하세요."); |
| 717 | return | 호출자에게 값 또는 제어를 반환합니다: return destination; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireOffsetCsvExportPath"]
 N0["L696 if"]
 M -->|포함| N0
 N1["L699 if"]
 M -->|포함| N1
 N2["L703 if"]
 M -->|포함| N2
 N3["L707 if"]
 M -->|포함| N3
 N4["L709 foreach"]
 M -->|포함| N4
 N5["L711 if"]
 N4 -->|포함| N5
 N6["L713 if"]
 M -->|포함| N6
 N7["L715 if"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsInsidePath` · L720–725

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:720–725](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L720-L725)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsInsidePath(string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| root | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 722 | Path.GetFullPath(root).TrimEnd | resolved | string string.TrimEnd(params System.ReadOnlySpan<char>) |
| 722 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 723 | path.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 724 | path.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar) |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(root) |
| 722 | local-declaration | 지역 변수를 선언합니다: var prefix = Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar); |
| 722 | variable-initializer | 변수의 초기값을 지정합니다: prefix = Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar) |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: path.Equals(prefix,StringComparison.OrdinalIgnoreCase) |
| 723 | return | 호출자에게 값 또는 제어를 반환합니다: return path.Equals(prefix,StringComparison.OrdinalIgnoreCase) &#124;&#124; path.StartsWith(prefix+Path.DirectorySeparatorChar,StringComparison.OrdinalIgnoreCase); |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: path.StartsWith(prefix+Path.DirectorySeparatorChar,StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindGitAncestor` · L726–731

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:726–731](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L726-L731)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionBackend.FindGitAncestor(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| directory | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 728 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 729 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 729 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 729 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 729 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 728 | assignment | 값을 대상에 대입합니다: current=current.Parent |
| 728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(directory) |
| 728 | variable-initializer | 변수의 초기값을 지정합니다: current = new DirectoryInfo(directory) |
| 728 | for | 초기화·조건·증감이 있는 반복입니다: for (var current = new DirectoryInfo(directory); current is not null; current=current.Parent) |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(Path.Combine(current.FullName,".git")) |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(current.FullName,".git") |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(Path.Combine(current.FullName,".git")) |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(current.FullName,".git") |
| 729 | if | 조건에 따라 분기합니다: if (Directory.Exists(Path.Combine(current.FullName,".git")) &#124;&#124; System.IO.File.Exists(Path.Combine(current.FullName,".git"))) |
| 729 | return | 호출자에게 값 또는 제어를 반환합니다: return current.FullName; |
| 730 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindGitAncestor"]
 N0["L728 for"]
 M -->|포함| N0
 N1["L729 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsRecipeConfigurationPath` · L732–738

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:732–738](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L732-L738)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsRecipeConfigurationPath(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| directory | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 734 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 735 | current.Name.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 736 | .Name.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 734 | assignment | 값을 대상에 대입합니다: current=current.Parent |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(directory) |
| 734 | variable-initializer | 변수의 초기값을 지정합니다: current = new DirectoryInfo(directory) |
| 734 | for | 초기화·조건·증감이 있는 반복입니다: for (var current = new DirectoryInfo(directory); current is not null; current=current.Parent) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Name.Equals("RECIPE",StringComparison.OrdinalIgnoreCase) |
| 735 | if | 조건에 따라 분기합니다: if (current.Name.Equals("RECIPE",StringComparison.OrdinalIgnoreCase) && current.Parent?.Name.Equals("Config",StringComparison.OrdinalIgnoreCase)==true) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Name.Equals("Config",StringComparison.OrdinalIgnoreCase) |
| 736 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 737 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsRecipeConfigurationPath"]
 N0["L734 for"]
 M -->|포함| N0
 N1["L735 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindRecipeOffsetDirectory` · L739–745

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:739–745](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L739-L745)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionBackend.FindRecipeOffsetDirectory(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| directory | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 741 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 742 | current.Name.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 743 | .Name.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 741 | assignment | 값을 대상에 대입합니다: current=current.Parent |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(directory) |
| 741 | variable-initializer | 변수의 초기값을 지정합니다: current = new DirectoryInfo(directory) |
| 741 | for | 초기화·조건·증감이 있는 반복입니다: for (var current = new DirectoryInfo(directory); current is not null; current=current.Parent) |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Name.EndsWith("_reviewoffset",StringComparison.OrdinalIgnoreCase) |
| 742 | if | 조건에 따라 분기합니다: if (current.Name.EndsWith("_reviewoffset",StringComparison.OrdinalIgnoreCase) && current.Parent?.Name.Equals("RECIPE",StringComparison.OrdinalIgnoreCase)==true) |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Name.Equals("RECIPE",StringComparison.OrdinalIgnoreCase) |
| 743 | return | 호출자에게 값 또는 제어를 반환합니다: return current.FullName; |
| 744 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindRecipeOffsetDirectory"]
 N0["L741 for"]
 M -->|포함| N0
 N1["L742 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AssertNoLinkedCsvPath` · L746–753

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:746–753](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L746-L753)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.AssertNoLinkedCsvPath(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 748 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 748 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 750 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 751 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 751 | System.IO.File.GetAttributes | resolved | System.IO.FileAttributes System.IO.File.GetAttributes(string) |
| 752 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 748 | assignment | 값을 대상에 대입합니다: current=current.Parent |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(Path.GetDirectoryName(path)!) |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 748 | variable-initializer | 변수의 초기값을 지정합니다: current = new DirectoryInfo(Path.GetDirectoryName(path)!) |
| 748 | for | 초기화·조건·증감이 있는 반복입니다: for (var current = new DirectoryInfo(Path.GetDirectoryName(path)!); current is not null; current=current.Parent) |
| 749 | if | 조건에 따라 분기합니다: if (current.Exists && (current.Attributes & FileAttributes.ReparsePoint)!=0) |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("연결된 경로에는 CSV를 내보내지 않습니다. 실제 폴더를 선택하세요.") |
| 750 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("연결된 경로에는 CSV를 내보내지 않습니다. 실제 폴더를 선택하세요."); |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.GetAttributes(path) |
| 751 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(path) && (System.IO.File.GetAttributes(path)&FileAttributes.ReparsePoint)!=0) |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("연결된 CSV 파일은 자동으로 바꾸지 않습니다.") |
| 752 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("연결된 CSV 파일은 자동으로 바꾸지 않습니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AssertNoLinkedCsvPath"]
 N0["L748 for"]
 M -->|포함| N0
 N1["L749 if"]
 N0 -->|포함| N1
 N2["L751 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedState` · L757–832

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:757–832](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L757-L832)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionBackend.SavedRead> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadSavedState(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionBackend.SavedRead> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 761 | new CManualInspectionBackend | candidate | NotCreatable |
| 762 | selectedRecipe | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 763 | selected.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 764 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 765 | (await reader.ReadRecipesOffUiAsync(token)).SingleOrDefault | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_DEFINITION>.SingleOrDefault<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(System.Func<Drilling.Common.Managers.ST_RECIPE_DEFINITION, bool>) |
| 765 | reader.ReadRecipesOffUiAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 765 | recipe.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 766 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 767 | CurrentSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 771 | reader.RunIdentity | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 773 | reader.Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 774 | reader.CoordinateSignature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 775 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 776 | Task.Run | candidate | OverloadResolutionFailure |
| 776 | offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 777 | reader._latest.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 778 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 779 | reader.RestoreLegacyInitializationMetadata | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 780 | CReviewOffsetData.ApplyToParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.ApplyToParameters(System.Collections.Generic.IDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1193 |
| 781 | reader._shiftX.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 782 | reader._shiftY.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 783 | Int | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 784 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 785 | source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 785 | source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 785 | source.Points.Select(point=>point.BeamNo).Append | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Append<int>(int) |
| 785 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 785 | Math.Min | resolved | int System.Math.Min(int, int) |
| 786 | beams.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 786 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 787 | Task.Run | resolved | System.Threading.Tasks.Task<System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN>> System.Threading.Tasks.Task.Run<System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN>>(System.Func<System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN>>, System.Threading.CancellationToken) |
| 787 | beams.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, Drilling.Common.Review.ST_REVIEW_PLAN>(System.Func<int, int>, System.Func<int, Drilling.Common.Review.ST_REVIEW_PLAN>) |
| 788 | review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 789 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN> System.Threading.Tasks.Task.Run<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>(System.Func<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>, System.Threading.CancellationToken) |
| 789 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 790 | process.Shots.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ToDictionary<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 790 | OffsetKey | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 791 | reader._latest.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 791 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 792 | new List<ST_MANUAL_POINT> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.List() |
| 793 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 794 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 795 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 796 | reader._plans.Values.SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN>.SelectMany<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>) |
| 798 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 800 | new ST_MANUAL_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 802 | Math.Max | resolved | int System.Math.Max(int, int) |
| 802 | Math.Max | resolved | int System.Math.Max(int, int) |
| 805 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 806 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 806 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 808 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 809 | CManualInspectionCoordinateBridge.FromFile | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37 |
| 809 | Math.Max | resolved | int System.Math.Max(int, int) |
| 810 | applied.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 811 | empty.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 812 | empty.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 814 | points.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Add(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 814 | values.Add | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Add(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 814 | reader._targets.Add | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Add(string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 816 | points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 818 | geometry.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 821 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 824 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 825 | points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray() |
| 825 | new ReadOnlyDictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 825 | applied.ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 826 | empty.ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 827 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 829 | SavedSnapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 830 | reader.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 831 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionBackend(review,recipes,settings,results,offsets,selectedRecipe,manager,guard,simulationModes) |
| 761 | local-declaration | 지역 변수를 선언합니다: var reader=new CManualInspectionBackend(review,recipes,settings,results,offsets,selectedRecipe,manager,guard,simulationModes); |
| 761 | variable-initializer | 변수의 초기값을 지정합니다: reader=new CManualInspectionBackend(review,recipes,settings,results,offsets,selectedRecipe,manager,guard,simulationModes) |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe() |
| 762 | local-declaration | 지역 변수를 선언합니다: var selected=selectedRecipe(); |
| 762 | variable-initializer | 변수의 초기값을 지정합니다: selected=selectedRecipe() |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Equals(source.Context.RecipeId,StringComparison.OrdinalIgnoreCase) |
| 763 | if | 조건에 따라 분기합니다: if (!selected.Equals(source.Context.RecipeId,StringComparison.OrdinalIgnoreCase)) |
| 764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("선택 모델이 달라 최종 저장 보정을 연결하지 않았습니다.") |
| 764 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("선택 모델이 달라 최종 저장 보정을 연결하지 않았습니다."); |
| 765 | await | 비동기 완료를 기다립니다: await reader.ReadRecipesOffUiAsync(token) |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await reader.ReadRecipesOffUiAsync(token)).SingleOrDefault(recipe=>recipe.Id.Equals(selected,StringComparison.OrdinalIgnoreCase)) |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.ReadRecipesOffUiAsync(token) |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Id.Equals(selected,StringComparison.OrdinalIgnoreCase) |
| 765 | assignment | 값을 대상에 대입합니다: reader._recipe=(await reader.ReadRecipesOffUiAsync(token)).SingleOrDefault(recipe=>recipe.Id.Equals(selected,StringComparison.OrdinalIgnoreCase)) ?? throw new InvalidOperationException("현재 모델이 없습니다.") |
| 766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 모델이 없습니다.") |
| 766 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 모델이 없습니다.") |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSimulationModes() |
| 767 | local-declaration | 지역 변수를 선언합니다: var currentModes=CurrentSimulationModes(); |
| 767 | variable-initializer | 변수의 초기값을 지정합니다: currentModes=CurrentSimulationModes() |
| 768 | assignment | 값을 대상에 대입합니다: reader._sourceStageSimulation=currentModes.Stage |
| 769 | assignment | 값을 대상에 대입합니다: reader._sourceVisionSimulation=currentModes.Vision |
| 770 | assignment | 값을 대상에 대입합니다: reader._sourceSimulation=currentModes.Stage&&currentModes.Vision |
| 771 | assignment | 값을 대상에 대입합니다: reader._sourceRun=reader.RunIdentity() |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.RunIdentity() |
| 772 | assignment | 값을 대상에 대입합니다: reader._shiftX=source.ShiftOffsetXmm |
| 772 | assignment | 값을 대상에 대입합니다: reader._shiftY=source.ShiftOffsetYmm |
| 773 | assignment | 값을 대상에 대입합니다: reader._parameters=reader.Parameters(reader._recipe) |
| 773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.Parameters(reader._recipe) |
| 774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.CoordinateSignature() |
| 774 | if | 조건에 따라 분기합니다: if (reader._sourceRun!=source.Context.RunId &#124;&#124; reader.CoordinateSignature()!=source.Context.CoordinateSignature) |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("모델·기판 회차·좌표 기준이 달라 최종 저장 보정을 연결하지 않았습니다.") |
| 775 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("모델·기판 회차·좌표 기준이 달라 최종 저장 보정을 연결하지 않았습니다."); |
| 776 | assignment | 값을 대상에 대입합니다: reader._latest=await Task.Run(()=>offsets.LoadLatest(selected,token),token) |
| 776 | await | 비동기 완료를 기다립니다: await Task.Run(()=>offsets.LoadLatest(selected,token),token) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>offsets.LoadLatest(selected,token),token) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.LoadLatest(selected,token) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._latest.RecipeId.Equals(selected,StringComparison.OrdinalIgnoreCase) |
| 777 | if | 조건에 따라 분기합니다: if (!reader._latest.RecipeId.Equals(selected,StringComparison.OrdinalIgnoreCase)) |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("최종 보정 파일의 모델이 다릅니다.") |
| 778 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("최종 보정 파일의 모델이 다릅니다."); |
| 779 | assignment | 값을 대상에 대입합니다: reader._latest=await reader.RestoreLegacyInitializationMetadata(reader._latest,token) |
| 779 | await | 비동기 완료를 기다립니다: await reader.RestoreLegacyInitializationMetadata(reader._latest,token) |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.RestoreLegacyInitializationMetadata(reader._latest,token) |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(reader._parameters,reader._latest) |
| 781 | assignment | 값을 대상에 대입합니다: reader._parameters["SHIFT_OFFSET_X"]=reader._shiftX.ToString("R",CultureInfo.InvariantCulture) |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._shiftX.ToString("R",CultureInfo.InvariantCulture) |
| 782 | assignment | 값을 대상에 대입합니다: reader._parameters["SHIFT_OFFSET_Y"]=reader._shiftY.ToString("R",CultureInfo.InvariantCulture) |
| 782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._shiftY.ToString("R",CultureInfo.InvariantCulture) |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Int(reader._parameters,"SPLITED_BEAM_COUNT") |
| 783 | local-declaration | 지역 변수를 선언합니다: var split=Int(reader._parameters,"SPLITED_BEAM_COUNT"); |
| 783 | variable-initializer | 변수의 초기값을 지정합니다: split=Int(reader._parameters,"SPLITED_BEAM_COUNT") |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("최종 보정의 Beam 구성을 확인하세요.") |
| 784 | if | 조건에 따라 분기합니다: if (split<1) |
| 784 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("최종 보정의 Beam 구성을 확인하세요."); |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray() |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct() |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.BeamNo) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(11,checked(split*split)) |
| 785 | local-declaration | 지역 변수를 선언합니다: var beams=source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray(); |
| 785 | variable-initializer | 변수의 초기값을 지정합니다: beams=source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray() |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beams.Any(beam=>beam<1 &#124;&#124; beam>checked(split*split)) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("최종 보정의 Beam 범위가 다릅니다.") |
| 786 | if | 조건에 따라 분기합니다: if (beams.Any(beam=>beam<1 &#124;&#124; beam>checked(split*split))) |
| 786 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("최종 보정의 Beam 범위가 다릅니다."); |
| 787 | assignment | 값을 대상에 대입합니다: reader._plans=await Task.Run(()=>beams.ToDictionary(beam=>beam, beam=>review.CreateAllPlan(reader._recipe,beam,reader._shiftX,reader._shiftY)),token) |
| 787 | await | 비동기 완료를 기다립니다: await Task.Run(()=>beams.ToDictionary(beam=>beam, beam=>review.CreateAllPlan(reader._recipe,beam,reader._shiftX,reader._shiftY)),token) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>beams.ToDictionary(beam=>beam, beam=>review.CreateAllPlan(reader._recipe,beam,reader._shiftX,reader._shiftY)),token) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beams.ToDictionary(beam=>beam, beam=>review.CreateAllPlan(reader._recipe,beam,reader._shiftX,reader._shiftY)) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.CreateAllPlan(reader._recipe,beam,reader._shiftX,reader._shiftY) |
| 789 | await | 비동기 완료를 기다립니다: await Task.Run(()=>CShotCoordinatePlanBuilder.Build(reader._parameters),token) |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>CShotCoordinatePlanBuilder.Build(reader._parameters),token) |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(reader._parameters) |
| 789 | local-declaration | 지역 변수를 선언합니다: var process=await Task.Run(()=>CShotCoordinatePlanBuilder.Build(reader._parameters),token); |
| 789 | variable-initializer | 변수의 초기값을 지정합니다: process=await Task.Run(()=>CShotCoordinatePlanBuilder.Build(reader._parameters),token) |
| 790 | assignment | 값을 대상에 대입합니다: reader._shots=process.Shots.ToDictionary(shot=>OffsetKey(shot.CellNo,shot.CellShotNo),StringComparer.Ordinal) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: process.Shots.ToDictionary(shot=>OffsetKey(shot.CellNo,shot.CellShotNo),StringComparer.Ordinal) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetKey(shot.CellNo,shot.CellShotNo) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotId) |
| 791 | local-declaration | 지역 변수를 선언합니다: var rows=reader._latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.OrdinalIgnoreCase); |
| 791 | variable-initializer | 변수의 초기값을 지정합니다: rows=reader._latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_MANUAL_POINT>() |
| 792 | local-declaration | 지역 변수를 선언합니다: var points=new List<ST_MANUAL_POINT>(); |
| 792 | variable-initializer | 변수의 초기값을 지정합니다: points=new List<ST_MANUAL_POINT>() |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 793 | local-declaration | 지역 변수를 선언합니다: var values=new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal); |
| 793 | variable-initializer | 변수의 초기값을 지정합니다: values=new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 794 | local-declaration | 지역 변수를 선언합니다: var applied=new HashSet<string>(StringComparer.Ordinal); |
| 794 | variable-initializer | 변수의 초기값을 지정합니다: applied=new HashSet<string>(StringComparer.Ordinal) |
| 795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 795 | local-declaration | 지역 변수를 선언합니다: var empty=new HashSet<string>(StringComparer.Ordinal); |
| 795 | variable-initializer | 변수의 초기값을 지정합니다: empty=new HashSet<string>(StringComparer.Ordinal) |
| 796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._plans.Values.SelectMany(plan=>plan.Points) |
| 796 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in reader._plans.Values.SelectMany(plan=>plan.Points)) |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 799 | local-declaration | 지역 변수를 선언합니다: var key=$"C{target.CellNo}/H{target.HeadNo}/S{target.ShotNo}/B{target.BeamNo}"; |
| 799 | variable-initializer | 변수의 초기값을 지정합니다: key=$"C{target.CellNo}/H{target.HeadNo}/S{target.ShotNo}/B{target.BeamNo}" |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_POINT(key,target.CellNo,target.HeadNo,target.ShotNo,target.BeamNo,target.DesignX,target.DesignY) { Row=(target.ShotNo-1)/Math.Max(1,target.PixelCountX),Column=(target.ShotNo-1)%Math.Max(1,target.PixelCountX… |
| 800 | local-declaration | 지역 변수를 선언합니다: var point=new ST_MANUAL_POINT(key,target.CellNo,target.HeadNo,target.ShotNo,target.BeamNo,target.DesignX,target.DesignY) { Row=(target.ShotNo-1)/Math.Max(1,target.PixelCountX),Column=(target.ShotNo-1)%Math.Max(1,target.PixelCountX |
| 800 | variable-initializer | 변수의 초기값을 지정합니다: point=new ST_MANUAL_POINT(key,target.CellNo,target.HeadNo,target.ShotNo,target.BeamNo,target.DesignX,target.DesignY) { Row=(target.ShotNo-1)/Math.Max(1,target.PixelCountX),Column=(target.ShotNo-1)%Math.Max(1,target.PixelCountX), M |
| 802 | assignment | 값을 대상에 대입합니다: Row=(target.ShotNo-1)/Math.Max(1,target.PixelCountX) |
| 802 | assignment | 값을 대상에 대입합니다: Column=(target.ShotNo-1)%Math.Max(1,target.PixelCountX) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1,target.PixelCountX) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1,target.PixelCountX) |
| 803 | assignment | 값을 대상에 대입합니다: Masked=!target.Use &#124;&#124; target.HeadNo<=0 &#124;&#124; target.ExclusionReason.Length>0 |
| 805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 805 | local-declaration | 지역 변수를 선언합니다: var matrix=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX); |
| 805 | variable-initializer | 변수의 초기값을 지정합니다: matrix=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue($"{target.CellNo}:{Normalize(matrix)}",out var row) |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(matrix) |
| 807 | if | 조건에 따라 분기합니다: if (row is { IsDesignCoordinate:false,IsMeasurementOffsetInitialized:false } && target.HeadNo is <1 or >8) |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"최종 보정의 Head가 미배정되어 SCANNER→DESIGN 변환을 확정할 수 없습니다. 파일: {reader._latest.FilePath} · Cell {target.CellNo} / Shot {matrix}. 실제 Head 배정 또는 원본 좌표계를 확인하세요.") |
| 808 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"최종 보정의 Head가 미배정되어 SCANNER→DESIGN 변환을 확정할 수 없습니다. 파일: {reader._latest.FilePath} · Cell {target.CellNo} / Shot {matrix}. 실제 Head 배정 또는 원본 좌표계를 확인하세요."); |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(row,reader._parameters,Math.Max(1,target.HeadNo)) |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1,target.HeadNo) |
| 809 | conditional-expression | 조건에 따라 결과식을 선택합니다: row is null?ST_MANUAL_OFFSET.Zero:CManualInspectionCoordinateBridge.FromFile(row,reader._parameters,Math.Max(1,target.HeadNo)) |
| 809 | local-declaration | 지역 변수를 선언합니다: var basis=row is null?ST_MANUAL_OFFSET.Zero:CManualInspectionCoordinateBridge.FromFile(row,reader._parameters,Math.Max(1,target.HeadNo)); |
| 809 | variable-initializer | 변수의 초기값을 지정합니다: basis=row is null?ST_MANUAL_OFFSET.Zero:CManualInspectionCoordinateBridge.FromFile(row,reader._parameters,Math.Max(1,target.HeadNo)) |
| 810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: applied.Add(key) |
| 810 | if | 조건에 따라 분기합니다: if (row is not null) |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: empty.Add(point.OffsetKey) |
| 811 | if | 조건에 따라 분기합니다: if (row is null &#124;&#124; row.IsMeasurementOffsetInitialized) |
| 812 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=empty.Contains(point.OffsetKey) |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: empty.Contains(point.OffsetKey) |
| 812 | assignment | 값을 대상에 대입합니다: point=point with { IsMeasurementOffsetInitialized=empty.Contains(point.OffsetKey),HasAppliedOffsetEvidence=row is { IsMeasurementOffsetInitialized:false } && (row.IsDesignCoordinate &#124;&#124; target.HeadNo is >=1 and <=8) } |
| 812 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=row is { IsMeasurementOffsetInitialized:false } && (row.IsDesignCoordinate &#124;&#124; target.HeadNo is >=1 and <=8) |
| 814 | assignment | 값을 대상에 대입합니다: reader._baseline[point.OffsetKey]=basis |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Add(point) |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Add(key,basis) |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._targets.Add(key,target) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToDictionary(point=>point.Key,StringComparer.Ordinal) |
| 816 | local-declaration | 지역 변수를 선언합니다: var geometry=points.ToDictionary(point=>point.Key,StringComparer.Ordinal); |
| 816 | variable-initializer | 변수의 초기값을 지정합니다: geometry=points.ToDictionary(point=>point.Key,StringComparer.Ordinal) |
| 817 | foreach | 컬렉션 요소를 순회합니다: foreach (var original in source.Points) |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.TryGetValue(original.Key,out var actual) |
| 818 | if | 조건에 따라 분기합니다: if (!geometry.TryGetValue(original.Key,out var actual) &#124;&#124; original.CellNo!=actual.CellNo &#124;&#124; original.HeadNo!=actual.HeadNo &#124;&#124; original.ShotNo!=actual.ShotNo &#124;&#124; original.BeamNo!=actual.BeamNo &#124;&#124; original.Masked!=actual.Masked…) |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("작업 화면과 현재 모델의 실제 위치가 달라 최종 저장 보정을 연결하지 않았습니다.") |
| 821 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("작업 화면과 현재 모델의 실제 위치가 달라 최종 저장 보정을 연결하지 않았습니다."); |
| 822 | local-declaration | 지역 변수를 선언합니다: var current=source with { Context=source.Context with { RevisionId=Revision(reader._latest),SourceResultPath="" }, Points=points.ToArray(),Values=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(values),AppliedOffsetKeys=applied.To |
| 822 | variable-initializer | 변수의 초기값을 지정합니다: current=source with { Context=source.Context with { RevisionId=Revision(reader._latest),SourceResultPath="" }, Points=points.ToArray(),Values=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(values),AppliedOffsetKeys=applied.ToFroz |
| 824 | assignment | 값을 대상에 대입합니다: Context=source.Context with { RevisionId=Revision(reader._latest),SourceResultPath="" } |
| 824 | assignment | 값을 대상에 대입합니다: RevisionId=Revision(reader._latest) |
| 824 | assignment | 값을 대상에 대입합니다: SourceResultPath="" |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(reader._latest) |
| 825 | assignment | 값을 대상에 대입합니다: Points=points.ToArray() |
| 825 | assignment | 값을 대상에 대입합니다: Values=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(values) |
| 825 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys=applied.ToFrozenSet(StringComparer.Ordinal) |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToArray() |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(values) |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: applied.ToFrozenSet(StringComparer.Ordinal) |
| 826 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=empty.ToFrozenSet(StringComparer.Ordinal) |
| 826 | assignment | 값을 대상에 대입합니다: SourcePath="" |
| 826 | assignment | 값을 대상에 대입합니다: SavedOffsets=null |
| 826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: empty.ToFrozenSet(StringComparer.Ordinal) |
| 827 | assignment | 값을 대상에 대입합니다: InitializationCellNos=[] |
| 827 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=new HashSet<string>(StringComparer.Ordinal) |
| 827 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=true |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 829 | assignment | 값을 대상에 대입합니다: current=current with { SavedOffsets=SavedSnapshot(current,reader._latest) } |
| 829 | assignment | 값을 대상에 대입합니다: SavedOffsets=SavedSnapshot(current,reader._latest) |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedSnapshot(current,reader._latest) |
| 830 | await | 비동기 완료를 기다립니다: await reader.EnsureCurrentAsync(current,token) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.EnsureCurrentAsync(current,token) |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(reader,current) |
| 831 | return | 호출자에게 값 또는 제어를 반환합니다: return new(reader,current); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadSavedState"]
 N0["L763 if"]
 M -->|포함| N0
 N1["L774 if"]
 M -->|포함| N1
 N2["L777 if"]
 M -->|포함| N2
 N3["L784 if"]
 M -->|포함| N3
 N4["L786 if"]
 M -->|포함| N4
 N5["L796 foreach"]
 M -->|포함| N5
 N6["L807 if"]
 N5 -->|포함| N6
 N7["L810 if"]
 N5 -->|포함| N7
 N8["L811 if"]
 N5 -->|포함| N8
 N9["L817 foreach"]
 M -->|포함| N9
 N10["L818 if"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SavedSnapshot` · L834–839

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:834–839](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L834-L839)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot Drilling.UI.Menu.Menus.CManualInspectionBackend.SavedSnapshot(Drilling.UI.Menu.Menus.CManualInspectionSource, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| file | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 835 | new | candidate | OverloadResolutionFailure |
| 835 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 836 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 836 | file.Rows.Count | candidate | OverloadResolutionFailure |
| 837 | new ReadOnlyDictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 837 | source.Values.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IEqualityComparer<string>?) |
| 838 | (source.StoredInitializedOffsetKeys??source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select(point=>point.OffsetKey).ToHashSet(StringComparer.Ordinal)).ToFrozenSet | unresolved | None |
| 838 | source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select(point=>point.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 838 | source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 838 | source.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 839 | source.AppliedOffsetKeys.ToFrozenSet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(file) |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature,Revision(file),file.FilePath,file.FileName, string.IsNullOrWhiteSpace(file.FilePath)?null:file.SavedAt,file.ContentSha256,file.Rows.Coun… |
| 836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(file.FilePath) |
| 836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Count(row=>row.IsMeasurementOffsetInitialized) |
| 836 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(file.FilePath)?null:file.SavedAt |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(source.Values.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal)) |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Values.ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (source.StoredInitializedOffsetKeys??source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select(point=>point.OffsetKey).ToHashSet(StringComparer.Ordinal)).ToFrozenSet(StringComparer.Ordinal) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select(point=>point.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select(point=>point.OffsetKey) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(point=>point.IsMeasurementOffsetInitialized) |
| 839 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.AppliedOffsetKeys.ToFrozenSet(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCurrentPositionAsync` · L841–861

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:841–861](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L841-L861)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadCurrentPositionAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 843 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 843 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 844 | manager!.Interface | resolved | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Managers.CManager.Interface() · Drilling.Common/Managers/CManager.cs:351 |
| 845 | interfaces.Melsec.Map.FirstOrDefault | resolved | Drilling.Common.Interface.ST_MELSEC_MAP_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>(System.Func<Drilling.Common.Interface.ST_MELSEC_MAP_DATA, bool>) |
| 846 | interfaces.StageReviewSequences.Open | resolved | Drilling.Common.Station.CStageReviewSequences.Session Drilling.Common.Station.CStageReviewSequences.Open(int, System.Func<bool>?, bool, bool) · Drilling.Common/Station/CStageReviewSequences.cs:176 |
| 847 | lease.ReadStationaryPosition | resolved | System.Threading.Tasks.Task<double> Drilling.Common.Station.CStageReviewSequences.Session.ReadStationaryPosition(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, System.Threading.CancellationToken) · Drilling.Common/Station/CStageReviewSequences.cs:528 |
| 848 | lease.ReadStationaryPosition | resolved | System.Threading.Tasks.Task<double> Drilling.Common.Station.CStageReviewSequences.Session.ReadStationaryPosition(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, System.Threading.CancellationToken) · Drilling.Common/Station/CStageReviewSequences.cs:528 |
| 849 | FindPositionTargets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 850 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 851 | matches.SingleOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.SingleOrDefault<string>() |
| 854 | ST_REVIEW_MOTION_PARAMETERS.Read | resolved | Drilling.Common.Review.ST_REVIEW_MOTION_PARAMETERS Drilling.Common.Review.ST_REVIEW_MOTION_PARAMETERS.Read(Drilling.Common.Managers.CSettingManager) · Drilling.Common/Review/CReviewManager.cs:4548 |
| 856 | lease.VerifyCurrentTarget | resolved | System.Threading.Tasks.Task Drilling.Common.Station.CStageReviewSequences.Session.VerifyCurrentTarget(Drilling.Common.Station.ST_STAGE_MOVE_TARGET, System.Threading.CancellationToken) · Drilling.Common/Station/CStageReviewSequences.cs:660 |
| 856 | new | resolved | Drilling.Common.Station.ST_STAGE_MOVE_TARGET.ST_STAGE_MOVE_TARGET(double, double, double, double, double, Drilling.Common.Station.EN_STAGE_MOVE_MODE) · Drilling.Common/Station/CStageReviewSequences.cs:948 |
| 859 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 860 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 843 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager!.Interface() |
| 844 | local-declaration | 지역 변수를 선언합니다: var interfaces=manager!.Interface(); |
| 844 | variable-initializer | 변수의 초기값을 지정합니다: interfaces=manager!.Interface() |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.Melsec.Map.FirstOrDefault(row=>row.Id=="MOTOR_STAGE_Y_CUR_POS") |
| 845 | local-declaration | 지역 변수를 선언합니다: var device=interfaces.Melsec.Map.FirstOrDefault(row=>row.Id=="MOTOR_STAGE_Y_CUR_POS")?.DeviceNo??0; |
| 845 | variable-initializer | 변수의 초기값을 지정합니다: device=interfaces.Melsec.Map.FirstOrDefault(row=>row.Id=="MOTOR_STAGE_Y_CUR_POS")?.DeviceNo??0 |
| 846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.StageReviewSequences.Open(device,()=>token.IsCancellationRequested) |
| 846 | using-declaration | 정리할 자원을 선언합니다: using var lease=interfaces.StageReviewSequences.Open(device,()=>token.IsCancellationRequested); |
| 846 | variable-initializer | 변수의 초기값을 지정합니다: lease=interfaces.StageReviewSequences.Open(device,()=>token.IsCancellationRequested) |
| 847 | await | 비동기 완료를 기다립니다: await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.ReviewX,token) |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.ReviewX,token) |
| 847 | local-declaration | 지역 변수를 선언합니다: var x=await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.ReviewX,token); |
| 847 | variable-initializer | 변수의 초기값을 지정합니다: x=await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.ReviewX,token) |
| 848 | await | 비동기 완료를 기다립니다: await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.StageY,token) |
| 848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.StageY,token) |
| 848 | local-declaration | 지역 변수를 선언합니다: var y=await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.StageY,token); |
| 848 | variable-initializer | 변수의 초기값을 지정합니다: y=await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.StageY,token) |
| 849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindPositionTargets(_targets,x,y) |
| 849 | local-declaration | 지역 변수를 선언합니다: var matches=FindPositionTargets(_targets,x,y); |
| 849 | variable-initializer | 변수의 초기값을 지정합니다: matches=FindPositionTargets(_targets,x,y) |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 위치에 여러 측정 좌표가 겹칩니다. 포인트를 임의로 선택하지 않았습니다.") |
| 850 | if | 조건에 따라 분기합니다: if (matches.Count>1) |
| 850 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 위치에 여러 측정 좌표가 겹칩니다. 포인트를 임의로 선택하지 않았습니다."); |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: matches.SingleOrDefault() |
| 851 | local-declaration | 지역 변수를 선언합니다: var key=matches.SingleOrDefault(); |
| 851 | variable-initializer | 변수의 초기값을 지정합니다: key=matches.SingleOrDefault() |
| 852 | if | 조건에 따라 분기합니다: if (key is not null) |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_MOTION_PARAMETERS.Read(settings) |
| 854 | local-declaration | 지역 변수를 선언합니다: var point=_targets[key]; |
| 854 | local-declaration | 지역 변수를 선언합니다: var motion=ST_REVIEW_MOTION_PARAMETERS.Read(settings); |
| 854 | variable-initializer | 변수의 초기값을 지정합니다: point=_targets[key] |
| 854 | variable-initializer | 변수의 초기값을 지정합니다: motion=ST_REVIEW_MOTION_PARAMETERS.Read(settings) |
| 856 | await | 비동기 완료를 기다립니다: await lease.VerifyCurrentTarget(new(point.ReviewTargetX,point.ReviewTargetY,motion.Speed, _plans[point.BeamNo].StageSpeed??motion.Speed,motion.Acceleration),token) |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lease.VerifyCurrentTarget(new(point.ReviewTargetX,point.ReviewTargetY,motion.Speed, _plans[point.BeamNo].StageSpeed??motion.Speed,motion.Acceleration),token) |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.ReviewTargetX,point.ReviewTargetY,motion.Speed, _plans[point.BeamNo].StageSpeed??motion.Speed,motion.Acceleration) |
| 859 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(key,x,y) |
| 860 | return | 호출자에게 값 또는 제어를 반환합니다: return new(key,x,y); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadCurrentPositionAsync"]
 N0["L850 if"]
 M -->|포함| N0
 N1["L852 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindPositionTargets` · L863–868

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:863–868](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L863-L868)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.FindPositionTargets(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double, double) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targets | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT> | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 865 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 865 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 866 | targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005).Select(pair=>pair.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 866 | targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Select<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, string>) |
| 866 | targets.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Where<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, bool>) |
| 866 | Math.Abs | resolved | double System.Math.Abs(double) |
| 867 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 865 | if | 조건에 따라 분기합니다: if (!double.IsFinite(x)&#124;&#124;!double.IsFinite(y)) |
| 865 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(pair.Value.ReviewTargetX-x) |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005).Select(pair=>pair.Key).ToArray() |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005).Select(pair=>pair.Key) |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005) |
| 866 | return | 호출자에게 값 또는 제어를 반환합니다: return targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005).Select(pair=>pair.Key).ToArray(); |
| 867 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(pair.Value.ReviewTargetY-y) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindPositionTargets"]
 N0["L865 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L870–900

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:870–900](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L870-L900)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| key | string | None | False /  |
| kind | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND | None | False /  |
| progress | System.Action<string> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 873 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 873 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 881 | manager!.Interface | resolved | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Managers.CManager.Interface() · Drilling.Common/Managers/CManager.cs:351 |
| 882 | interfaces.Melsec.Map.FirstOrDefault | resolved | Drilling.Common.Interface.ST_MELSEC_MAP_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>(System.Func<Drilling.Common.Interface.ST_MELSEC_MAP_DATA, bool>) |
| 883 | interfaces.StageReviewSequences.Open | resolved | Drilling.Common.Station.CStageReviewSequences.Session Drilling.Common.Station.CStageReviewSequences.Open(int, System.Func<bool>?, bool, bool) · Drilling.Common/Station/CStageReviewSequences.cs:176 |
| 884 | ST_REVIEW_MOTION_PARAMETERS.Read | resolved | Drilling.Common.Review.ST_REVIEW_MOTION_PARAMETERS Drilling.Common.Review.ST_REVIEW_MOTION_PARAMETERS.Read(Drilling.Common.Managers.CSettingManager) · Drilling.Common/Review/CReviewManager.cs:4548 |
| 885 | positionLease.VerifyCurrentTarget | resolved | System.Threading.Tasks.Task Drilling.Common.Station.CStageReviewSequences.Session.VerifyCurrentTarget(Drilling.Common.Station.ST_STAGE_MOVE_TARGET, System.Threading.CancellationToken) · Drilling.Common/Station/CStageReviewSequences.cs:660 |
| 885 | new | resolved | Drilling.Common.Station.ST_STAGE_MOVE_TARGET.ST_STAGE_MOVE_TARGET(double, double, double, double, double, Drilling.Common.Station.EN_STAGE_MOVE_MODE) · Drilling.Common/Station/CStageReviewSequences.cs:948 |
| 890 | review.ExecuteOneShot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 891 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 891 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 892 | CManualInspectionCoordinateBridge.FromVision | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15 |
| 894 | CReviewManager.VisionErrorToStageOffset | candidate | OverloadResolutionFailure |
| 895 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 896 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 896 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 899 | .Dispose | resolved | void Drilling.Common.Station.CStageReviewSequences.Session.Dispose() · Drilling.Common/Station/CStageReviewSequences.cs:502 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 873 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 874 | local-declaration | 지역 변수를 선언합니다: var point = _targets[key]; |
| 874 | local-declaration | 지역 변수를 선언합니다: var plan = _plans[point.BeamNo]; |
| 874 | variable-initializer | 변수의 초기값을 지정합니다: point = _targets[key] |
| 874 | variable-initializer | 변수의 초기값을 지정합니다: plan = _plans[point.BeamNo] |
| 875 | local-declaration | 지역 변수를 선언합니다: CStageReviewSequences.Session? positionLease = null; |
| 875 | variable-initializer | 변수의 초기값을 지정합니다: positionLease = null |
| 876 | try | 예외 처리 범위입니다: try |
| 878 | if | 조건에 따라 분기합니다: if (kind == EN_MANUAL_OPERATION_KIND.Measure) |
| 881 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager!.Interface() |
| 881 | local-declaration | 지역 변수를 선언합니다: var interfaces = manager!.Interface(); |
| 881 | variable-initializer | 변수의 초기값을 지정합니다: interfaces = manager!.Interface() |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.Melsec.Map.FirstOrDefault(r => r.Id == "MOTOR_STAGE_Y_CUR_POS") |
| 882 | local-declaration | 지역 변수를 선언합니다: var number = interfaces.Melsec.Map.FirstOrDefault(r => r.Id == "MOTOR_STAGE_Y_CUR_POS")?.DeviceNo ?? 0; |
| 882 | variable-initializer | 변수의 초기값을 지정합니다: number = interfaces.Melsec.Map.FirstOrDefault(r => r.Id == "MOTOR_STAGE_Y_CUR_POS")?.DeviceNo ?? 0 |
| 883 | assignment | 값을 대상에 대입합니다: positionLease = interfaces.StageReviewSequences.Open(number, () => token.IsCancellationRequested) |
| 883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.StageReviewSequences.Open(number, () => token.IsCancellationRequested) |
| 884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_MOTION_PARAMETERS.Read(settings) |
| 884 | local-declaration | 지역 변수를 선언합니다: var motion = ST_REVIEW_MOTION_PARAMETERS.Read(settings); |
| 884 | variable-initializer | 변수의 초기값을 지정합니다: motion = ST_REVIEW_MOTION_PARAMETERS.Read(settings) |
| 885 | await | 비동기 완료를 기다립니다: await positionLease.VerifyCurrentTarget(new(point.ReviewTargetX, point.ReviewTargetY, motion.Speed, plan.StageSpeed ?? motion.Speed, motion.Acceleration), token) |
| 885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: positionLease.VerifyCurrentTarget(new(point.ReviewTargetX, point.ReviewTargetY, motion.Speed, plan.StageSpeed ?? motion.Speed, motion.Acceleration), token) |
| 885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.ReviewTargetX, point.ReviewTargetY, motion.Speed, plan.StageSpeed ?? motion.Speed, motion.Acceleration) |
| 888 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind == EN_MANUAL_OPERATION_KIND.Move ? EN_ONE_SHOT_ACTION.Move : kind == EN_MANUAL_OPERATION_KIND.Measure ? EN_ONE_SHOT_ACTION.Inspection : EN_ONE_SHOT_ACTION.MoveAndInspection |
| 888 | local-declaration | 지역 변수를 선언합니다: var action = kind == EN_MANUAL_OPERATION_KIND.Move ? EN_ONE_SHOT_ACTION.Move : kind == EN_MANUAL_OPERATION_KIND.Measure ? EN_ONE_SHOT_ACTION.Inspection : EN_ONE_SHOT_ACTION.MoveAndInspection; |
| 888 | variable-initializer | 변수의 초기값을 지정합니다: action = kind == EN_MANUAL_OPERATION_KIND.Move ? EN_ONE_SHOT_ACTION.Move : kind == EN_MANUAL_OPERATION_KIND.Measure ? EN_ONE_SHOT_ACTION.Inspection : EN_ONE_SHOT_ACTION.MoveAndInspection |
| 889 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind == EN_MANUAL_OPERATION_KIND.Measure ? EN_ONE_SHOT_ACTION.Inspection : EN_ONE_SHOT_ACTION.MoveAndInspection |
| 890 | await | 비동기 완료를 기다립니다: await review.ExecuteOneShot(plan, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, progress, token) |
| 890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.ExecuteOneShot(plan, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, progress, token) |
| 890 | local-declaration | 지역 변수를 선언합니다: var measured = await review.ExecuteOneShot(plan, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, progress, token); |
| 890 | variable-initializer | 변수의 초기값을 지정합니다: measured = await review.ExecuteOneShot(plan, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, progress, token) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(measured.ResultSaveError) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("측정 결과 저장 실패: " + measured.ResultSaveError) |
| 891 | if | 조건에 따라 분기합니다: if (!string.IsNullOrEmpty(measured.ResultSaveError)) |
| 891 | throw | 예외를 발생/전달합니다: throw new IOException("측정 결과 저장 실패: " + measured.ResultSaveError); |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType, _parameters, point.HeadNo) |
| 892 | local-declaration | 지역 변수를 선언합니다: var converted = CManualInspectionCoordinateBridge.FromVision(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType, _parameters, point.HeadNo); |
| 892 | variable-initializer | 변수의 초기값을 지정합니다: converted = CManualInspectionCoordinateBridge.FromVision(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType, _parameters, point.HeadNo) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.VisionErrorToStageOffset(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType) |
| 894 | local-declaration | 지역 변수를 선언합니다: var stage = CReviewManager.VisionErrorToStageOffset(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType); |
| 894 | variable-initializer | 변수의 초기값을 지정합니다: stage = CReviewManager.VisionErrorToStageOffset(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType) |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{measured.Point.Judge}") |
| 895 | local-declaration | 지역 변수를 선언합니다: var packet = FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{measured.Point.Judge}"); |
| 895 | variable-initializer | 변수의 초기값을 지정합니다: packet = FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{measured.Point.Judge}") |
| 896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(source.Context, key, point.HeadNo, measured.Point.Judge, converted, stage.X, stage.Y, packet) |
| 896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(key, Measurement(source.Context, key, point.HeadNo, measured.Point.Judge, converted, stage.X, stage.Y, packet), point.ReviewTargetX, point.ReviewTargetY) |
| 896 | return | 호출자에게 값 또는 제어를 반환합니다: return new(key, Measurement(source.Context, key, point.HeadNo, measured.Point.Judge, converted, stage.X, stage.Y, packet), point.ReviewTargetX, point.ReviewTargetY); |
| 899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 899 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePointAsync"]
 N0["L876 try"]
 M -->|포함| N0
 N1["L878 if"]
 N0 -->|포함| N1
 N2["L891 if"]
 N0 -->|포함| N2
 N3["L899 finally"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L902–904

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:902–904](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L902-L904)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 904 | ExecuteFlyingAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 904 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFlyingAsync(source,keys,measured,progress,_=>{},token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L906–909

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:906–909](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L906-L909)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| activeTargets | System.Action<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 909 | ExecuteFlyingAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFlyingAsync(source,keys,measured,progress,activeTargets,_=>Task.CompletedTask,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L911–958

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:911–958](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L911-L958)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| activeTargets | System.Action<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| afterLine | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 915 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 915 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 916 | keys.Select(k => (Key: k, Target: _targets[k])).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>> System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>.GroupBy<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), int>(System.Func<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), int>) |
| 916 | keys.Select | resolved | System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)> System.Collections.Generic.IEnumerable<string>.Select<string, (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>(System.Func<string, (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>) |
| 918 | beamGroup.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>.ToDictionary<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), string, string>(System.Func<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), string>, System.Func<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 918 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 920 | beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select((g, i) => new ST_FINE_REVIEW_LINE($"MANUAL_{i + 1}", i + 1, 1, g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, … | resolved | Drilling.Common.Review.ST_FINE_REVIEW_LINE[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_FINE_REVIEW_LINE>.ToArray<Drilling.Common.Review.ST_FINE_REVIEW_LINE>() |
| 920 | beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_FINE_REVIEW_LINE> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, Drilling.Common.Review.ST_FINE_REVIEW_LINE>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int, Drilling.Common.Review.ST_FINE_REVIEW_LINE>) |
| 920 | beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>) |
| 920 | beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>) |
| 920 | beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>>.OrderBy<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>) |
| 920 | beamGroup.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>> System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>.GroupBy<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), (int CellNo, int HeadNo, int Row)>(System.Func<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), (int CellNo, int HeadNo, int Row)>) |
| 920 | Math.Max | resolved | int System.Math.Max(int, int) |
| 922 | new ST_FINE_REVIEW_LINE | resolved | Drilling.Common.Review.ST_FINE_REVIEW_LINE.ST_FINE_REVIEW_LINE(string, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_FINE_REVIEW_LINE_STATE) · Drilling.Common/Review/CReviewManager.cs:4477 |
| 923 | g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }).OrderBy(p => p.ReviewTargetX).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 923 | g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.OrderBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double>) |
| 923 | g.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>.Select<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) |
| 924 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 927 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 927 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 928 | CreateSingleFlyingRequest | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 929 | new | resolved | Drilling.Common.Review.ST_FINE_REVIEW_CONTEXT.ST_FINE_REVIEW_CONTEXT(string, string, string, int, System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Review/CAutoFineReviewCoordinator.cs:361 |
| 929 | .Product | resolved | Drilling.Common.Product.CProductManager Drilling.Common.Managers.CManager.Product() · Drilling.Common/Managers/CManager.cs:341 |
| 930 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IDictionary<string, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 933 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 933 | line.Points.Select(p=>lookup[Normalize(p.ShotKey)]).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 933 | line.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>) |
| 933 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 936 | review.StartFineCorrection | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 937 | progress | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 938 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 938 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 939 | finished.Lines.SelectMany(l => l.Points).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 939 | finished.Lines.SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_FINE_REVIEW_LINE>.SelectMany<Drilling.Common.Review.ST_FINE_REVIEW_LINE, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_FINE_REVIEW_LINE, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>) |
| 941 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 941 | received.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 942 | CManualInspectionCoordinateBridge.FromVision | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15 |
| 943 | CReviewManager.VisionErrorToStageOffset | candidate | OverloadResolutionFailure |
| 944 | measured | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>.Invoke(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| 944 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 944 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 945 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 947 | line.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Any<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 947 | received.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 947 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 948 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 951 | afterLine | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |
| 953 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 955 | beamGroup.Count | resolved | int System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>.Count<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>() |
| 956 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 915 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 915 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 915 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(k => (Key: k, Target: _targets[k])).GroupBy(x => x.Target.BeamNo) |
| 916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(k => (Key: k, Target: _targets[k])) |
| 916 | foreach | 컬렉션 요소를 순회합니다: foreach (var beamGroup in keys.Select(k => (Key: k, Target: _targets[k])).GroupBy(x => x.Target.BeamNo)) |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.ToDictionary(x => Normalize(x.Target.ShotKey), x => x.Key, StringComparer.OrdinalIgnoreCase) |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(x.Target.ShotKey) |
| 918 | local-declaration | 지역 변수를 선언합니다: var lookup = beamGroup.ToDictionary(x => Normalize(x.Target.ShotKey), x => x.Key, StringComparer.OrdinalIgnoreCase); |
| 918 | variable-initializer | 변수의 초기값을 지정합니다: lookup = beamGroup.ToDictionary(x => Normalize(x.Target.ShotKey), x => x.Key, StringComparer.OrdinalIgnoreCase) |
| 919 | local-declaration | 지역 변수를 선언합니다: var plan = _plans[beamGroup.Key]; |
| 919 | variable-initializer | 변수의 초기값을 지정합니다: plan = _plans[beamGroup.Key] |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, x.Target.PixelCountX) |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo) |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo) |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select((g, i) => ne… |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select((g, i) => ne… |
| 920 | local-declaration | 지역 변수를 선언합니다: var lines = beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select((g, i) =>  |
| 920 | variable-initializer | 변수의 초기값을 지정합니다: lines = beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select((g, i) => new  |
| 922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_FINE_REVIEW_LINE($"MANUAL_{i + 1}", i + 1, 1, g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }).OrderBy(p => p.ReviewTargetX).ToArray()) |
| 923 | assignment | 값을 대상에 대입합니다: Use = true |
| 923 | assignment | 값을 대상에 대입합니다: State = EN_REVIEW_POINT_STATE.Ready |
| 923 | assignment | 값을 대상에 대입합니다: Judge = "WAIT" |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }).OrderBy(p => p.ReviewTargetX).ToArray() |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }).OrderBy(p => p.ReviewTargetX) |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }) |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 924 | local-declaration | 지역 변수를 선언합니다: var received = new HashSet<string>(StringComparer.Ordinal); |
| 924 | variable-initializer | 변수의 초기값을 지정합니다: received = new HashSet<string>(StringComparer.Ordinal) |
| 925 | foreach | 컬렉션 요소를 순회합니다: foreach (var line in lines) |
| 927 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSingleFlyingRequest(plan, line, new(_recipe!.Name, manager?.Product().Current?.GlassId ?? "", "MANUAL_INSPECTION", 1, new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase))) |
| 928 | local-declaration | 지역 변수를 선언합니다: var request = CreateSingleFlyingRequest(plan, line, new(_recipe!.Name, manager?.Product().Current?.GlassId ?? "", "MANUAL_INSPECTION", 1, new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase))); |
| 928 | variable-initializer | 변수의 초기값을 지정합니다: request = CreateSingleFlyingRequest(plan, line, new(_recipe!.Name, manager?.Product().Current?.GlassId ?? "", "MANUAL_INSPECTION", 1, new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase))) |
| 929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Product() |
| 929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_recipe!.Name, manager?.Product().Current?.GlassId ?? "", "MANUAL_INSPECTION", 1, new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase)) |
| 930 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase) |
| 931 | try | 예외 처리 범위입니다: try |
| 933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets(line.Points.Select(p=>lookup[Normalize(p.ShotKey)]).ToArray()) |
| 933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Points.Select(p=>lookup[Normalize(p.ShotKey)]).ToArray() |
| 933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Points.Select(p=>lookup[Normalize(p.ShotKey)]) |
| 933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(p.ShotKey) |
| 936 | await | 비동기 완료를 기다립니다: await review.StartFineCorrection(request, snapshot => progress($"Flying {line.Number}/{lines.Length} · {snapshot.Message}"), token) |
| 936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.StartFineCorrection(request, snapshot => progress($"Flying {line.Number}/{lines.Length} · {snapshot.Message}"), token) |
| 936 | local-declaration | 지역 변수를 선언합니다: var finished = await review.StartFineCorrection(request, snapshot => progress($"Flying {line.Number}/{lines.Length} · {snapshot.Message}"), token); |
| 936 | variable-initializer | 변수의 초기값을 지정합니다: finished = await review.StartFineCorrection(request, snapshot => progress($"Flying {line.Number}/{lines.Length} · {snapshot.Message}"), token) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: progress($"Flying {line.Number}/{lines.Length} · {snapshot.Message}") |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(finished.ResultSaveError) |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Flying 결과 저장 실패: " + finished.ResultSaveError) |
| 938 | if | 조건에 따라 분기합니다: if (!string.IsNullOrEmpty(finished.ResultSaveError)) |
| 938 | throw | 예외를 발생/전달합니다: throw new IOException("Flying 결과 저장 실패: " + finished.ResultSaveError); |
| 939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: finished.Lines.SelectMany(l => l.Points).Where(p => p.State is EN_REVIEW_POINT_STATE.Ok or EN_REVIEW_POINT_STATE.Ng) |
| 939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: finished.Lines.SelectMany(l => l.Points) |
| 939 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in finished.Lines.SelectMany(l => l.Points).Where(p => p.State is EN_REVIEW_POINT_STATE.Ok or EN_REVIEW_POINT_STATE.Ng)) |
| 941 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(p.ShotKey) |
| 941 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: received.Add(key) |
| 941 | continue | 다음 반복으로 진행합니다: continue; |
| 941 | if | 조건에 따라 분기합니다: if (!received.Add(key)) |
| 941 | local-declaration | 지역 변수를 선언합니다: var key = lookup[Normalize(p.ShotKey)]; |
| 941 | variable-initializer | 변수의 초기값을 지정합니다: key = lookup[Normalize(p.ShotKey)] |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision(p.ErrorX, p.ErrorY, plan.VisionFlipType, _parameters, p.HeadNo) |
| 942 | local-declaration | 지역 변수를 선언합니다: var value = CManualInspectionCoordinateBridge.FromVision(p.ErrorX, p.ErrorY, plan.VisionFlipType, _parameters, p.HeadNo); |
| 942 | variable-initializer | 변수의 초기값을 지정합니다: value = CManualInspectionCoordinateBridge.FromVision(p.ErrorX, p.ErrorY, plan.VisionFlipType, _parameters, p.HeadNo) |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.VisionErrorToStageOffset(p.ErrorX, p.ErrorY, plan.VisionFlipType) |
| 943 | local-declaration | 지역 변수를 선언합니다: var stage = CReviewManager.VisionErrorToStageOffset(p.ErrorX, p.ErrorY, plan.VisionFlipType); |
| 943 | variable-initializer | 변수의 초기값을 지정합니다: stage = CReviewManager.VisionErrorToStageOffset(p.ErrorX, p.ErrorY, plan.VisionFlipType) |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured(new(key, Measurement(source.Context, key, p.HeadNo, p.Judge, value, stage.X, stage.Y, FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{p.Judge}")), p.ReviewTargetX, p.ReviewTargetY)) |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(key, Measurement(source.Context, key, p.HeadNo, p.Judge, value, stage.X, stage.Y, FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{p.Judge}")), p.ReviewTargetX, p.ReviewTargetY) |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(source.Context, key, p.HeadNo, p.Judge, value, stage.X, stage.Y, FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{p.Judge}")) |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{p.Judge}") |
| 947 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Points.Any(p => !received.Contains(lookup[Normalize(p.ShotKey)])) |
| 947 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: received.Contains(lookup[Normalize(p.ShotKey)]) |
| 947 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(p.ShotKey) |
| 947 | if | 조건에 따라 분기합니다: if (finished.State != EN_REVIEW_SEQUENCE_STATE.Completed &#124;&#124; line.Points.Any(p => !received.Contains(lookup[Normalize(p.ShotKey)]))) |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Flying 행이 전수 완료되지 않았습니다. 저장된 정상 응답은 보존하고 잔여 위치를 다시 측정하세요.") |
| 948 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Flying 행이 전수 완료되지 않았습니다. 저장된 정상 응답은 보존하고 잔여 위치를 다시 측정하세요."); |
| 951 | await | 비동기 완료를 기다립니다: await afterLine(token) |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: afterLine(token) |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets([]) |
| 953 | finally | 종료 정리 구간입니다: finally |
| 955 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.Count() |
| 955 | if | 조건에 따라 분기합니다: if (received.Count != beamGroup.Count()) |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Flying 결과가 전수 완료되지 않았습니다. 미측정 위치를 다시 측정하세요.") |
| 956 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Flying 결과가 전수 완료되지 않았습니다. 미측정 위치를 다시 측정하세요."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteFlyingAsync"]
 N0["L916 foreach"]
 M -->|포함| N0
 N1["L925 foreach"]
 N0 -->|포함| N1
 N2["L931 try"]
 N1 -->|포함| N2
 N3["L938 if"]
 N2 -->|포함| N3
 N4["L939 foreach"]
 N2 -->|포함| N4
 N5["L941 if"]
 N4 -->|포함| N5
 N6["L947 if"]
 N2 -->|포함| N6
 N7["L953 finally"]
 N2 -->|포함| N7
 N8["L955 if"]
 N0 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateSingleFlyingRequest` · L960–970

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:960–970](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L960-L970)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_FINE_REVIEW_REQUEST Drilling.UI.Menu.Menus.CManualInspectionBackend.CreateSingleFlyingRequest(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_FINE_REVIEW_LINE, Drilling.Common.Review.ST_FINE_REVIEW_CONTEXT) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Drilling.Common.Review.ST_FINE_REVIEW_REQUEST |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| line | Drilling.Common.Review.ST_FINE_REVIEW_LINE | None | False /  |
| context | Drilling.Common.Review.ST_FINE_REVIEW_CONTEXT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 968 | new | resolved | Drilling.Common.Review.ST_FINE_REVIEW_REQUEST.ST_FINE_REVIEW_REQUEST(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_FINE_REVIEW_LINE>, Drilling.Common.Review.EN_FINE_INSPECTION_METHOD, int, bool) · Drilling.Common/Review/CReviewManager.cs:4478 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 966 | assignment | 값을 대상에 대입합니다: Number = 1 |
| 966 | local-declaration | 지역 변수를 선언합니다: var localLine = line with { Number = 1 }; |
| 966 | variable-initializer | 변수의 초기값을 지정합니다: localLine = line with { Number = 1 } |
| 967 | assignment | 값을 대상에 대입합니다: Points = localLine.Points |
| 967 | assignment | 값을 대상에 대입합니다: ResultType = "ONE_LINE" |
| 967 | assignment | 값을 대상에 대입합니다: InspectionMethod = "Flying" |
| 967 | local-declaration | 지역 변수를 선언합니다: var executionPlan = plan with { Points = localLine.Points, ResultType = "ONE_LINE", InspectionMethod = "Flying" }; |
| 967 | variable-initializer | 변수의 초기값을 지정합니다: executionPlan = plan with { Points = localLine.Points, ResultType = "ONE_LINE", InspectionMethod = "Flying" } |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(executionPlan, [localLine], EN_FINE_INSPECTION_METHOD.Flying, StartLineNo: 1) { StopOnNgLine = false, Context = context } |
| 968 | return | 호출자에게 값 또는 제어를 반환합니다: return new(executionPlan, [localLine], EN_FINE_INSPECTION_METHOD.Flying, StartLineNo: 1) { StopOnNgLine = false, Context = context }; |
| 969 | assignment | 값을 대상에 대입합니다: StopOnNgLine = false |
| 969 | assignment | 값을 대상에 대입합니다: Context = context |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L972–975

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:972–975](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L972-L975)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| sourceIdentity | string | None | False /  |
| measuredRows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumedMeasurements | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 975 | SaveCoreAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveCoreAsync(source,values,sourceIdentity,measuredRows,false,token,consumedMeasurements) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveCumulativeAsync` · L977–980

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:977–980](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L977-L980)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.SaveCumulativeAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| sourceIdentity | string | None | False /  |
| measuredRows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| initializeAllReviewRows | bool | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumedMeasurements | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 980 | SaveCoreAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveCoreAsync(source,values,sourceIdentity,measuredRows,initializeAllReviewRows,token,consumedMeasurements) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveCoreAsync` · L982–1071

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:982–1071](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L982-L1071)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.SaveCoreAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| sourceIdentity | string | None | False /  |
| measuredRows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| initializeAllReviewRows | bool | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumedMeasurements | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 986 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 986 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 987 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 988 | ValidateWorkingValues | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 989 | BuildWorkingRows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 989 | SourceWithSaveState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 990 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 990 | Digest | candidate | OverloadResolutionFailure |
| 991 | Path.Combine | candidate | OverloadResolutionFailure |
| 991 | Digest | candidate | OverloadResolutionFailure |
| 994 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 998 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 999 | saveIdentity.RootElement.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 1002 | source.Points.ToLookup | resolved | System.Linq.ILookup<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToLookup<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1003 | measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany(row=>isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementToken)) :new[]{new KeyValuePair<string,string>(row.Key,row.MeasurementToken)}).ToHashSet | resolved | System.Collections.Generic.HashSet<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.ToHashSet<System.Collections.Generic.KeyValuePair<string, string>>() |
| 1003 | measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.SelectMany<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, System.Collections.Generic.KeyValuePair<string, string>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>>) |
| 1003 | measuredRows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1004 | pointsByOffset[row.OffsetKey].Select | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, System.Collections.Generic.KeyValuePair<string, string>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, System.Collections.Generic.KeyValuePair<string, string>>) |
| 1004 | new KeyValuePair<string,string> | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 1005 | new KeyValuePair<string,string> | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 1007 | (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct().ToArray | resolved | System.Collections.Generic.KeyValuePair<string, string>[] System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.ToArray<System.Collections.Generic.KeyValuePair<string, string>>() |
| 1007 | (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Distinct<System.Collections.Generic.KeyValuePair<string, string>>() |
| 1007 | (consumedMeasurements ?? new Dictionary<string, string>()).Concat | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Concat<System.Collections.Generic.KeyValuePair<string, string>>(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) |
| 1007 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 1008 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1009 | Task.Run | candidate | OverloadResolutionFailure |
| 1011 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1012 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1012 | AtomicText | candidate | OverloadResolutionFailure |
| 1015 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1016 | Path.Combine | candidate | OverloadResolutionFailure |
| 1016 | Digest | candidate | OverloadResolutionFailure |
| 1017 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1019 | JsonSerializer.Deserialize<Reservation> | resolved | Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation>(string, System.Text.Json.JsonSerializerOptions?) |
| 1019 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 1020 | offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 1022 | driving.Contains | resolved | bool System.Collections.Generic.HashSet<System.Collections.Generic.KeyValuePair<string, string>>.Contains(System.Collections.Generic.KeyValuePair<string, string>) |
| 1023 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1026 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1028 | AtomicText | candidate | OverloadResolutionFailure |
| 1028 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation>(Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation, System.Text.Json.JsonSerializerOptions?) |
| 1028 | new Reservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1029 | reservations.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1035 | rows.Values.Select(WrittenRow).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 1035 | rows.Values.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>) |
| 1036 | nextRows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1036 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1037 | source.Points.ToDictionary | candidate | OverloadResolutionFailure |
| 1038 | nextLookup.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 1038 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1038 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1039 | CManualInspectionCoordinateBridge.FromFile | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37 |
| 1039 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1040 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IDictionary<string, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1041 | CReviewOffsetData.ApplyToParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.ApplyToParameters(System.Collections.Generic.IDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1193 |
| 1042 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN> System.Threading.Tasks.Task.Run<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>(System.Func<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>, System.Threading.CancellationToken) |
| 1042 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 1043 | rebuilt.Shots.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ToDictionary<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1043 | OffsetKey | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1044 | .Station().InvalidatePreparedReviewOffset | resolved | void Drilling.Common.Station.CStationManager.InvalidatePreparedReviewOffset() · Drilling.Common/Station/CStationManager.cs:117 |
| 1044 | .Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:326 |
| 1049 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1049 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1051 | Task.Run | candidate | OverloadResolutionFailure |
| 1051 | offsets.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 1052 | nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 1052 | nextRows.OrderBy(r => r.CellId).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ThenBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IComparer<string>?) |
| 1052 | nextRows.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.OrderBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>) |
| 1059 | Revision | candidate | OverloadResolutionFailure |
| 1064 | Task.Run | candidate | OverloadResolutionFailure |
| 1066 | offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 1067 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 986 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 987 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("작업 기준을 다시 확인한 후 새 측정·보정을 진행하세요.") |
| 987 | if | 조건에 따라 분기합니다: if (source.ReadOnly &#124;&#124; !source.Context.LineageValid) |
| 987 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("작업 기준을 다시 확인한 후 새 측정·보정을 진행하세요."); |
| 988 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateWorkingValues(source,values) |
| 989 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildWorkingRows(SourceWithSaveState(source,sourceIdentity),values,initializeAllReviewRows) |
| 989 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SourceWithSaveState(source,sourceIdentity) |
| 989 | local-declaration | 지역 변수를 선언합니다: var rows = BuildWorkingRows(SourceWithSaveState(source,sourceIdentity),values,initializeAllReviewRows); |
| 989 | variable-initializer | 변수의 초기값을 지정합니다: rows = BuildWorkingRows(SourceWithSaveState(source,sourceIdentity),values,initializeAllReviewRows) |
| 990 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "ApplySources", Digest(source.Context.RunId)) |
| 990 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(source.Context.RunId) |
| 990 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(StateDirectory, "ApplySources", Digest(source.Context.RunId)); |
| 990 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(StateDirectory, "ApplySources", Digest(source.Context.RunId)) |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, Digest(sourceIdentity) + ".json") |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(sourceIdentity) |
| 991 | local-declaration | 지역 변수를 선언합니다: var sourcePath = Path.Combine(directory, Digest(sourceIdentity) + ".json"); |
| 991 | variable-initializer | 변수의 초기값을 지정합니다: sourcePath = Path.Combine(directory, Digest(sourceIdentity) + ".json") |
| 994 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 994 | local-declaration | 지역 변수를 선언합니다: var reservations = new List<string>(); |
| 994 | variable-initializer | 변수의 초기값을 지정합니다: reservations = new List<string>() |
| 995 | local-declaration | 지역 변수를 선언합니다: var isMeasurementIncrement=false; |
| 995 | variable-initializer | 변수의 초기값을 지정합니다: isMeasurementIncrement=false |
| 996 | try | 예외 처리 범위입니다: try |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(sourceIdentity) |
| 998 | using-declaration | 정리할 자원을 선언합니다: using var saveIdentity=JsonDocument.Parse(sourceIdentity); |
| 998 | variable-initializer | 변수의 초기값을 지정합니다: saveIdentity=JsonDocument.Parse(sourceIdentity) |
| 999 | assignment | 값을 대상에 대입합니다: isMeasurementIncrement=saveIdentity.RootElement.ValueKind==JsonValueKind.Object&&saveIdentity.RootElement.TryGetProperty("IsMeasurementReplacement",out var mode)&&mode.ValueKind==JsonValueKind.True |
| 999 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saveIdentity.RootElement.TryGetProperty("IsMeasurementReplacement",out var mode) |
| 1001 | catch | 지정 예외를 처리합니다: catch (JsonException) |
| 1002 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.ToLookup(point=>point.OffsetKey,StringComparer.Ordinal) |
| 1002 | local-declaration | 지역 변수를 선언합니다: var pointsByOffset=source.Points.ToLookup(point=>point.OffsetKey,StringComparer.Ordinal); |
| 1002 | variable-initializer | 변수의 초기값을 지정합니다: pointsByOffset=source.Points.ToLookup(point=>point.OffsetKey,StringComparer.Ordinal) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measuredRows.Where(r => r.MeasurementToken.Length > 0) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany(row=>isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementTo… |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany(row=>isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementTo… |
| 1003 | conditional-expression | 조건에 따라 결과식을 선택합니다: isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementToken)) :new[]{new KeyValuePair<string,string>(row.Key,row.MeasurementToken)} |
| 1003 | local-declaration | 지역 변수를 선언합니다: var driving = measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany(row=>isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.Measureme |
| 1003 | variable-initializer | 변수의 초기값을 지정합니다: driving = measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany(row=>isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementTo |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementToken)) |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyValuePair<string,string>(point.Key,row.MeasurementToken) |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyValuePair<string,string>(row.Key,row.MeasurementToken) |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct().ToArray() |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct() |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving) |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>() |
| 1007 | local-declaration | 지역 변수를 선언합니다: var consumed = (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct().ToArray(); |
| 1007 | variable-initializer | 변수의 초기값을 지정합니다: consumed = (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct().ToArray() |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(_latest!) |
| 1008 | local-declaration | 지역 변수를 선언합니다: var reservationRevision = Revision(_latest!); |
| 1008 | variable-initializer | 변수의 초기값을 지정합니다: reservationRevision = Revision(_latest!) |
| 1009 | await | 비동기 완료를 기다립니다: await Task.Run(async () => { Directory.CreateDirectory(directory); if (!System.IO.File.Exists(sourcePath)) AtomicText(sourcePath, sourceIdentity); foreach (var pair in consumed) { token.ThrowIfCancellationRequested(); var marker = |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { Directory.CreateDirectory(directory); if (!System.IO.File.Exists(sourcePath)) AtomicText(sourcePath, sourceIdentity); foreach (var pair in consumed) { token.ThrowIfCancellationRequested(); var mark… |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(sourcePath) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtomicText(sourcePath, sourceIdentity) |
| 1012 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(sourcePath)) |
| 1013 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in consumed) |
| 1015 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "point-" + Digest(source.Context.RunId + pair.Key + pair.Value) + ".json") |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(source.Context.RunId + pair.Key + pair.Value) |
| 1016 | local-declaration | 지역 변수를 선언합니다: var marker = Path.Combine(directory, "point-" + Digest(source.Context.RunId + pair.Key + pair.Value) + ".json"); |
| 1016 | variable-initializer | 변수의 초기값을 지정합니다: marker = Path.Combine(directory, "point-" + Digest(source.Context.RunId + pair.Key + pair.Value) + ".json") |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(marker) |
| 1017 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(marker)) |
| 1019 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(marker, token) |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(marker, token)) |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(marker, token) |
| 1019 | local-declaration | 지역 변수를 선언합니다: var old = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(marker, token))!; |
| 1019 | variable-initializer | 변수의 초기값을 지정합니다: old = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(marker, token))! |
| 1020 | await | 비동기 완료를 기다립니다: await offsets.FindCommittedSourceApplication(source.Context.RecipeId, old.SourcePath, token) |
| 1020 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.FindCommittedSourceApplication(source.Context.RecipeId, old.SourcePath, token) |
| 1020 | if | 조건에 따라 분기합니다: if (await offsets.FindCommittedSourceApplication(source.Context.RecipeId, old.SourcePath, token) is not null) |
| 1022 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: driving.Contains(pair) |
| 1022 | if | 조건에 따라 분기합니다: if (driving.Contains(pair)) |
| 1023 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{pair.Key}: 같은 Run의 측정 원본이 이미 적용됐습니다. 새 가공 후 재측정하세요.") |
| 1023 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{pair.Key}: 같은 Run의 측정 원본이 이미 적용됐습니다. 새 가공 후 재측정하세요."); |
| 1024 | continue | 다음 반복으로 진행합니다: continue; |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("미완료 보정 저장 기록과 활성 파일이 다릅니다. 이력을 확인하세요.") |
| 1026 | if | 조건에 따라 분기합니다: if (old.BaseRevision != reservationRevision) |
| 1026 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("미완료 보정 저장 기록과 활성 파일이 다릅니다. 이력을 확인하세요."); |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtomicText(marker, JsonSerializer.Serialize(new Reservation(sourcePath, reservationRevision, source.Context.RunId, pair.Key, pair.Value))) |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new Reservation(sourcePath, reservationRevision, source.Context.RunId, pair.Key, pair.Value)) |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Reservation(sourcePath, reservationRevision, source.Context.RunId, pair.Key, pair.Value) |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reservations.Add(marker) |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.Select(WrittenRow).ToArray() |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.Select(WrittenRow) |
| 1035 | local-declaration | 지역 변수를 선언합니다: var nextRows = rows.Values.Select(WrittenRow).ToArray(); |
| 1035 | variable-initializer | 변수의 초기값을 지정합니다: nextRows = rows.Values.Select(WrittenRow).ToArray() |
| 1036 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextRows.ToDictionary(row => $"{row.CellId}:{Normalize(row.ShotId)}", StringComparer.OrdinalIgnoreCase) |
| 1036 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotId) |
| 1036 | local-declaration | 지역 변수를 선언합니다: var nextLookup = nextRows.ToDictionary(row => $"{row.CellId}:{Normalize(row.ShotId)}", StringComparer.OrdinalIgnoreCase); |
| 1036 | variable-initializer | 변수의 초기값을 지정합니다: nextLookup = nextRows.ToDictionary(row => $"{row.CellId}:{Normalize(row.ShotId)}", StringComparer.OrdinalIgnoreCase) |
| 1037 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.ToDictionary(p => p.Key, p => nextLookup.TryGetValue($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX))}", out var row) ? CManualInspectionCoordinateBridge… |
| 1037 | local-declaration | 지역 변수를 선언합니다: var actualValues = source.Points.ToDictionary(p => p.Key, p => nextLookup.TryGetValue($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX))}", out var row) ? CManualInspectionCoordin |
| 1037 | variable-initializer | 변수의 초기값을 지정합니다: actualValues = source.Points.ToDictionary(p => p.Key, p => nextLookup.TryGetValue($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX))}", out var row) ? CManualInspectionCoordinateB |
| 1038 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextLookup.TryGetValue($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX))}", out var row) |
| 1038 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX)) |
| 1038 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX) |
| 1038 | conditional-expression | 조건에 따라 결과식을 선택합니다: nextLookup.TryGetValue($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX))}", out var row) ? CManualInspectionCoordinateBridge.FromFile(row, _parameters, Math.Max(1, p.HeadNo)) : S |
| 1039 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(row, _parameters, Math.Max(1, p.HeadNo)) |
| 1039 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, p.HeadNo) |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase) |
| 1040 | local-declaration | 지역 변수를 선언합니다: var nextParameters = new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase); |
| 1040 | variable-initializer | 변수의 초기값을 지정합니다: nextParameters = new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase) |
| 1041 | assignment | 값을 대상에 대입합니다: Rows = nextRows |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(nextParameters, _latest! with { Rows = nextRows }) |
| 1042 | await | 비동기 완료를 기다립니다: await Task.Run(() => CShotCoordinatePlanBuilder.Build(nextParameters), token) |
| 1042 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => CShotCoordinatePlanBuilder.Build(nextParameters), token) |
| 1042 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(nextParameters) |
| 1042 | local-declaration | 지역 변수를 선언합니다: var rebuilt = await Task.Run(() => CShotCoordinatePlanBuilder.Build(nextParameters), token); |
| 1042 | variable-initializer | 변수의 초기값을 지정합니다: rebuilt = await Task.Run(() => CShotCoordinatePlanBuilder.Build(nextParameters), token) |
| 1043 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rebuilt.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal) |
| 1043 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetKey(s.CellNo, s.CellShotNo) |
| 1043 | local-declaration | 지역 변수를 선언합니다: var nextShots = rebuilt.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal); |
| 1043 | variable-initializer | 변수의 초기값을 지정합니다: nextShots = rebuilt.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal) |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station().InvalidatePreparedReviewOffset() |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station() |
| 1045 | try | 예외 처리 범위입니다: try |
| 1049 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 1049 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 1049 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 1050 | local-declaration | 지역 변수를 선언합니다: var expected = _latest!; |
| 1050 | variable-initializer | 변수의 초기값을 지정합니다: expected = _latest! |
| 1051 | await | 비동기 완료를 기다립니다: await Task.Run(() => offsets.SaveNewIfUnchanged(source.Context.RecipeId, expected.FilePath, nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray(), sourcePath, token, expectedLatestConten |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => offsets.SaveNewIfUnchanged(source.Context.RecipeId, expected.FilePath, nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray(), sourcePath, token, expectedLatestCo… |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.SaveNewIfUnchanged(source.Context.RecipeId, expected.FilePath, nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray(), sourcePath, token, expectedLatestContentSha256: ex… |
| 1051 | local-declaration | 지역 변수를 선언합니다: var saved = await Task.Run(() => offsets.SaveNewIfUnchanged(source.Context.RecipeId, expected.FilePath, nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray(), sourcePath, token, expected |
| 1051 | variable-initializer | 변수의 초기값을 지정합니다: saved = await Task.Run(() => offsets.SaveNewIfUnchanged(source.Context.RecipeId, expected.FilePath, nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray(), sourcePath, token, expectedLate |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray() |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextRows.OrderBy(r => r.CellId) |
| 1054 | assignment | 값을 대상에 대입합니다: _latest = saved |
| 1055 | assignment | 값을 대상에 대입합니다: LastSavedValues = actualValues |
| 1056 | assignment | 값을 대상에 대입합니다: _baseline[p.OffsetKey] = actualValues[p.Key] |
| 1056 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in source.Points) |
| 1057 | assignment | 값을 대상에 대입합니다: _parameters = nextParameters |
| 1058 | assignment | 값을 대상에 대입합니다: _shots = nextShots |
| 1059 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(saved) |
| 1059 | return | 호출자에게 값 또는 제어를 반환합니다: return Revision(saved); |
| 1061 | catch | 지정 예외를 처리합니다: catch  |
| 1064 | await | 비동기 완료를 기다립니다: await Task.Run(async () => { if (await offsets.FindCommittedSourceApplication(source.Context.RecipeId, sourcePath, CancellationToken.None) is null) foreach (var path in reservations) System.IO.File.Delete(path); }) |
| 1064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { if (await offsets.FindCommittedSourceApplication(source.Context.RecipeId, sourcePath, CancellationToken.None) is null) foreach (var path in reservations) System.IO.File.Delete(path); }) |
| 1066 | await | 비동기 완료를 기다립니다: await offsets.FindCommittedSourceApplication(source.Context.RecipeId, sourcePath, CancellationToken.None) |
| 1066 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.FindCommittedSourceApplication(source.Context.RecipeId, sourcePath, CancellationToken.None) |
| 1066 | if | 조건에 따라 분기합니다: if (await offsets.FindCommittedSourceApplication(source.Context.RecipeId, sourcePath, CancellationToken.None) is null) |
| 1067 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(path) |
| 1067 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in reservations) |
| 1069 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveCoreAsync"]
 N0["L987 if"]
 M -->|포함| N0
 N1["L996 try"]
 M -->|포함| N1
 N2["L1001 catch"]
 N1 -->|포함| N2
 N3["L1012 if"]
 M -->|포함| N3
 N4["L1013 foreach"]
 M -->|포함| N4
 N5["L1017 if"]
 N4 -->|포함| N5
 N6["L1020 if"]
 N5 -->|포함| N6
 N7["L1022 if"]
 N6 -->|포함| N7
 N8["L1026 if"]
 N5 -->|포함| N8
 N9["L1045 try"]
 M -->|포함| N9
 N10["L1056 foreach"]
 N9 -->|포함| N10
 N11["L1061 catch"]
 N9 -->|포함| N11
 N12["L1066 if"]
 N11 -->|포함| N12
 N13["L1067 foreach"]
 N12 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildWorkingRows` · L1073–1115

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1073–1115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1073-L1115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.UI.Menu.Menus.CManualInspectionBackend.BuildWorkingRows(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| initializeAllReviewRows | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1078 | source.InitializationCellNos.ToHashSet | unresolved | None |
| 1079 | _latest!.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1079 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1080 | _latest.Rows.Select(r=>initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r) .ToDictionary | unresolved | None |
| 1080 | _latest.Rows.Select | candidate | OverloadResolutionFailure |
| 1080 | cells.Contains | unresolved | None |
| 1082 | Normalize | candidate | OverloadResolutionFailure |
| 1083 | source.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1085 | group.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1086 | group.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1086 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1089 | group.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1090 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1092 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1094 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1095 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1096 | previousRows.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(string) |
| 1099 | cells.Contains | unresolved | None |
| 1100 | source.InitializationOffsetKeys.Contains | unresolved | None |
| 1101 | cells.Contains | unresolved | None |
| 1102 | source.InitializationOffsetKeys.Contains | unresolved | None |
| 1104 | cells.Contains | unresolved | None |
| 1105 | _baseline.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 1107 | CManualInspectionCoordinateBridge.ToFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Review.CManualInspectionCoordinateBridge.ToFile(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:45 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1078 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InitializationCellNos.ToHashSet() |
| 1078 | local-declaration | 지역 변수를 선언합니다: var cells = source.InitializationCellNos.ToHashSet(); |
| 1078 | variable-initializer | 변수의 초기값을 지정합니다: cells = source.InitializationCellNos.ToHashSet() |
| 1079 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _latest!.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1079 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1079 | local-declaration | 지역 변수를 선언합니다: var previousRows = _latest!.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase); |
| 1079 | variable-initializer | 변수의 초기값을 지정합니다: previousRows = _latest!.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(r.CellId) |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _latest.Rows.Select(r=>initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r) |
| 1080 | conditional-expression | 조건에 따라 결과식을 선택합니다: initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _latest.Rows.Select(r=>initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r) .ToDictionary(r => $"{r.CellI… |
| 1080 | local-declaration | 지역 변수를 선언합니다: var rows = _latest.Rows.Select(r=>initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r) .ToDictionary(r => $"{r.Cell |
| 1080 | variable-initializer | 변수의 초기값을 지정합니다: rows = _latest.Rows.Select(r=>initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r) .ToDictionary(r => $"{r.CellId}: |
| 1081 | assignment | 값을 대상에 대입합니다: ReviewOffsetX=0 |
| 1081 | assignment | 값을 대상에 대입합니다: ReviewOffsetY=0 |
| 1081 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 1081 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=null |
| 1082 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1083 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p => p.OffsetKey) |
| 1083 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in source.Points.GroupBy(p => p.OffsetKey)) |
| 1085 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 1085 | local-declaration | 지역 변수를 선언합니다: var point = group.First(); |
| 1085 | local-declaration | 지역 변수를 선언합니다: var final = values[point.Key]; |
| 1085 | variable-initializer | 변수의 초기값을 지정합니다: point = group.First() |
| 1085 | variable-initializer | 변수의 초기값을 지정합니다: final = values[point.Key] |
| 1086 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Any(p => values[p.Key] != final) |
| 1086 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{point.OffsetKey}: Beam별 보정값이 충돌합니다.") |
| 1086 | if | 조건에 따라 분기합니다: if (group.Any(p => values[p.Key] != final)) |
| 1086 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{point.OffsetKey}: Beam별 보정값이 충돌합니다."); |
| 1087 | local-declaration | 지역 변수를 선언합니다: var initialized = initializeAllReviewRows && !source.HasExplicitMeasurementState &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1087 | variable-initializer | 변수의 초기값을 지정합니다: initialized = initializeAllReviewRows && !source.HasExplicitMeasurementState &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1088 | if | 조건에 따라 분기합니다: if (!(initializeAllReviewRows && !source.HasExplicitMeasurementState) && group.Any(p => p.IsMeasurementOffsetInitialized != initialized)) |
| 1089 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Any(p => p.IsMeasurementOffsetInitialized != initialized) |
| 1090 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{point.OffsetKey}: Beam별 측정 초기화 상태가 충돌합니다.") |
| 1090 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{point.OffsetKey}: Beam별 측정 초기화 상태가 충돌합니다."); |
| 1091 | if | 조건에 따라 분기합니다: if (initialized && final != ST_MANUAL_OFFSET.Zero) |
| 1092 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{point.OffsetKey}: 초기화된 측정 Offset은 X/Y 모두 0이어야 합니다.") |
| 1092 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{point.OffsetKey}: 초기화된 측정 Offset은 X/Y 모두 0이어야 합니다."); |
| 1093 | local-declaration | 지역 변수를 선언합니다: var target = _targets[point.Key]; |
| 1093 | variable-initializer | 변수의 초기값을 지정합니다: target = _targets[point.Key] |
| 1094 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo,target.PixelCountX) |
| 1094 | local-declaration | 지역 변수를 선언합니다: var shotId = CReviewShotNameFormatter.ToMatrixName(point.ShotNo,target.PixelCountX); |
| 1094 | variable-initializer | 변수의 초기값을 지정합니다: shotId = CReviewShotNameFormatter.ToMatrixName(point.ShotNo,target.PixelCountX) |
| 1095 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(shotId) |
| 1095 | local-declaration | 지역 변수를 선언합니다: var rowKey = $"{point.CellNo}:{Normalize(shotId)}"; |
| 1095 | variable-initializer | 변수의 초기값을 지정합니다: rowKey = $"{point.CellNo}:{Normalize(shotId)}" |
| 1096 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: previousRows.GetValueOrDefault(rowKey) |
| 1096 | local-declaration | 지역 변수를 선언합니다: var existing = previousRows.GetValueOrDefault(rowKey); |
| 1096 | variable-initializer | 변수의 초기값을 지정합니다: existing = previousRows.GetValueOrDefault(rowKey) |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(point.CellNo) |
| 1099 | if | 조건에 따라 분기합니다: if (existing is null && initialized && !initializeAllReviewRows && !cells.Contains(point.CellNo) && !source.InitializationOffsetKeys.Contains(point.OffsetKey)) |
| 1100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InitializationOffsetKeys.Contains(point.OffsetKey) |
| 1100 | continue | 다음 반복으로 진행합니다: continue; |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(point.CellNo) |
| 1101 | local-declaration | 지역 변수를 선언합니다: var renewInitialization = initialized && (initializeAllReviewRows &#124;&#124; cells.Contains(point.CellNo) &#124;&#124; source.InitializationOffsetKeys.Contains(point.OffsetKey) &#124;&#124; existing?.IsMeasurementOffsetInitialized != true); |
| 1101 | variable-initializer | 변수의 초기값을 지정합니다: renewInitialization = initialized && (initializeAllReviewRows &#124;&#124; cells.Contains(point.CellNo) &#124;&#124; source.InitializationOffsetKeys.Contains(point.OffsetKey) &#124;&#124; existing?.IsMeasurementOffsetInitialized != true) |
| 1102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InitializationOffsetKeys.Contains(point.OffsetKey) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(point.CellNo) |
| 1104 | if | 조건에 따라 분기합니다: if (existing is not null && !initializeAllReviewRows && !cells.Contains(point.CellNo) && !renewInitialization && _baseline.TryGetValue(point.OffsetKey, out var previous) && previous == final && (existing?.IsMeasurementOffset…) |
| 1105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _baseline.TryGetValue(point.OffsetKey, out var previous) |
| 1106 | continue | 다음 반복으로 진행합니다: continue; |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.ToFile(point, target.PixelCountX, final) |
| 1107 | local-declaration | 지역 변수를 선언합니다: var row = CManualInspectionCoordinateBridge.ToFile(point, target.PixelCountX, final) with { IsMeasurementOffsetInitialized = initialized, MeasurementInitializedAt = initialized && !renewInitialization ? existing?.MeasurementInitia |
| 1107 | variable-initializer | 변수의 초기값을 지정합니다: row = CManualInspectionCoordinateBridge.ToFile(point, target.PixelCountX, final) with { IsMeasurementOffsetInitialized = initialized, MeasurementInitializedAt = initialized && !renewInitialization ? existing?.MeasurementInitialize |
| 1109 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = initialized |
| 1110 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt = initialized && !renewInitialization ? existing?.MeasurementInitializedAt : null |
| 1110 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized && !renewInitialization ? existing?.MeasurementInitializedAt : null |
| 1112 | assignment | 값을 대상에 대입합니다: rows[rowKey] = row |
| 1114 | return | 호출자에게 값 또는 제어를 반환합니다: return rows; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildWorkingRows"]
 N0["L1083 foreach"]
 M -->|포함| N0
 N1["L1086 if"]
 N0 -->|포함| N1
 N2["L1088 if"]
 N0 -->|포함| N2
 N3["L1091 if"]
 N0 -->|포함| N3
 N4["L1099 if"]
 N0 -->|포함| N4
 N5["L1104 if"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SourceWithSaveState` · L1117–1152

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1117–1152](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1117-L1152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource Drilling.UI.Menu.Menus.CManualInspectionBackend.SourceWithSaveState(Drilling.UI.Menu.Menus.CManualInspectionSource, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| identity | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1120 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 1136 | ReadKeys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1137 | ReadKeys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1139 | root.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 1141 | cellList.EnumerateArray().Any | resolved | bool System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Any<System.Text.Json.JsonElement>(System.Func<System.Text.Json.JsonElement, bool>) |
| 1141 | cellList.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 1141 | v.TryGetInt32 | resolved | bool System.Text.Json.JsonElement.TryGetInt32(out int) |
| 1142 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1143 | cellList.EnumerateArray().Select(v=>v.GetInt32()).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 1143 | cellList.EnumerateArray().Select(v=>v.GetInt32()).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1143 | cellList.EnumerateArray().Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Select<System.Text.Json.JsonElement, int>(System.Func<System.Text.Json.JsonElement, int>) |
| 1143 | cellList.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 1143 | v.GetInt32 | resolved | int System.Text.Json.JsonElement.GetInt32() |
| 1147 | source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1147 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1147 | desired.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1119 | local-declaration | 지역 변수를 선언합니다: JsonDocument document; |
| 1120 | assignment | 값을 대상에 대입합니다: document=JsonDocument.Parse(identity) |
| 1120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(identity) |
| 1120 | try | 예외 처리 범위입니다: try |
| 1121 | catch | 지정 예외를 처리합니다: catch (JsonException) |
| 1121 | return | 호출자에게 값 또는 제어를 반환합니다: return source; |
| 1122 | using | 자원 사용과 정리 범위를 지정합니다: using (document) |
| 1124 | local-declaration | 지역 변수를 선언합니다: var root=document.RootElement; |
| 1124 | variable-initializer | 변수의 초기값을 지정합니다: root=document.RootElement |
| 1125 | if | 조건에 따라 분기합니다: if (root.ValueKind!=JsonValueKind.Object) |
| 1125 | return | 호출자에게 값 또는 제어를 반환합니다: return source; |
| 1136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadKeys("InitializedOffsetKeys") |
| 1136 | local-declaration | 지역 변수를 선언합니다: var desired=ReadKeys("InitializedOffsetKeys"); |
| 1136 | variable-initializer | 변수의 초기값을 지정합니다: desired=ReadKeys("InitializedOffsetKeys") |
| 1137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadKeys("InitializationOffsetKeys") |
| 1137 | local-declaration | 지역 변수를 선언합니다: var actual=ReadKeys("InitializationOffsetKeys"); |
| 1137 | variable-initializer | 변수의 초기값을 지정합니다: actual=ReadKeys("InitializationOffsetKeys") |
| 1138 | local-declaration | 지역 변수를 선언합니다: var cells=source.InitializationCellNos; |
| 1138 | variable-initializer | 변수의 초기값을 지정합니다: cells=source.InitializationCellNos |
| 1139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.TryGetProperty("InitializationCellNos",out var cellList) |
| 1139 | if | 조건에 따라 분기합니다: if (root.TryGetProperty("InitializationCellNos",out var cellList)) |
| 1141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray().Any(v=>!v.TryGetInt32(out var n)&#124;&#124;n<=0) |
| 1141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray() |
| 1141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: v.TryGetInt32(out var n) |
| 1141 | if | 조건에 따라 분기합니다: if (cellList.ValueKind!=JsonValueKind.Array &#124;&#124; cellList.EnumerateArray().Any(v=>!v.TryGetInt32(out var n)&#124;&#124;n<=0)) |
| 1142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("초기화 Cell 범위가 올바르지 않습니다.") |
| 1142 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("초기화 Cell 범위가 올바르지 않습니다."); |
| 1143 | assignment | 값을 대상에 대입합니다: cells=cellList.EnumerateArray().Select(v=>v.GetInt32()).Distinct().ToArray() |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray().Select(v=>v.GetInt32()).Distinct().ToArray() |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray().Select(v=>v.GetInt32()).Distinct() |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray().Select(v=>v.GetInt32()) |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray() |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: v.GetInt32() |
| 1145 | return | 호출자에게 값 또는 제어를 반환합니다: return source with { Points=desired is null ? source.Points : source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }).ToArray(), InitializationOffsetKeys=actual ?? source.InitializationOffs |
| 1147 | assignment | 값을 대상에 대입합니다: Points=desired is null ? source.Points : source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }).ToArray() |
| 1147 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) |
| 1147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }).ToArray() |
| 1147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }) |
| 1147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: desired.Contains(p.OffsetKey) |
| 1147 | conditional-expression | 조건에 따라 결과식을 선택합니다: desired is null ? source.Points : source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }).ToArray() |
| 1148 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=actual ?? source.InitializationOffsetKeys |
| 1148 | assignment | 값을 대상에 대입합니다: InitializationCellNos=cells |
| 1149 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=desired is not null &#124;&#124; source.HasExplicitMeasurementState |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SourceWithSaveState"]
 N0["L1120 try"]
 M -->|포함| N0
 N1["L1121 catch"]
 N0 -->|포함| N1
 N2["L1122 using"]
 M -->|포함| N2
 N3["L1125 if"]
 N2 -->|포함| N3
 N4["L1139 if"]
 N2 -->|포함| N4
 N5["L1141 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ReadKeys` · L1126–1135

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1126–1135](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1126-L1135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string>? ReadKeys(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.Generic.HashSet<string>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1128 | root.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 1129 | value.EnumerateArray().Any | resolved | bool System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Any<System.Text.Json.JsonElement>(System.Func<System.Text.Json.JsonElement, bool>) |
| 1129 | value.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 1129 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1129 | v.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 1130 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1131 | value.EnumerateArray().Select(v=>v.GetString()!).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1131 | value.EnumerateArray().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Select<System.Text.Json.JsonElement, string>(System.Func<System.Text.Json.JsonElement, string>) |
| 1131 | value.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 1131 | v.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 1132 | keys.Except(source.Points.Select(p=>p.OffsetKey),StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 1132 | keys.Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1132 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1133 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.TryGetProperty(name,out var value) |
| 1128 | if | 조건에 따라 분기합니다: if (!root.TryGetProperty(name,out var value)) |
| 1128 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray().Any(v=>v.ValueKind!=JsonValueKind.String &#124;&#124; string.IsNullOrWhiteSpace(v.GetString())) |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray() |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(v.GetString()) |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: v.GetString() |
| 1129 | if | 조건에 따라 분기합니다: if (value.ValueKind!=JsonValueKind.Array &#124;&#124; value.EnumerateArray().Any(v=>v.ValueKind!=JsonValueKind.String &#124;&#124; string.IsNullOrWhiteSpace(v.GetString()))) |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{name}: 측정 Offset 키 목록이 올바르지 않습니다.") |
| 1130 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{name}: 측정 Offset 키 목록이 올바르지 않습니다."); |
| 1131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray().Select(v=>v.GetString()!).ToHashSet(StringComparer.Ordinal) |
| 1131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray().Select(v=>v.GetString()!) |
| 1131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray() |
| 1131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: v.GetString() |
| 1131 | local-declaration | 지역 변수를 선언합니다: var keys=value.EnumerateArray().Select(v=>v.GetString()!).ToHashSet(StringComparer.Ordinal); |
| 1131 | variable-initializer | 변수의 초기값을 지정합니다: keys=value.EnumerateArray().Select(v=>v.GetString()!).ToHashSet(StringComparer.Ordinal) |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Except(source.Points.Select(p=>p.OffsetKey),StringComparer.Ordinal).Any() |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Except(source.Points.Select(p=>p.OffsetKey),StringComparer.Ordinal) |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p.OffsetKey) |
| 1132 | if | 조건에 따라 분기합니다: if (keys.Except(source.Points.Select(p=>p.OffsetKey),StringComparer.Ordinal).Any()) |
| 1133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{name}: 현재 Recipe에 없는 측정 Offset 키입니다.") |
| 1133 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{name}: 현재 Recipe에 없는 측정 Offset 키입니다."); |
| 1134 | return | 호출자에게 값 또는 제어를 반환합니다: return keys; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadKeys"]
 N0["L1128 if"]
 M -->|포함| N0
 N1["L1129 if"]
 M -->|포함| N1
 N2["L1132 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportOffsetBundleAsync` · L1159–1223

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1159–1223](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1159-L1223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// A single portable snapshot of the absolute accumulated Review map and its combined current
    /// scanner-coordinate result. Export is not a second active store and does not alter the Recipe.
    /// Protected parameters are explicitly reference-only and are never written by the importer.
    /// </summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| path | string | None | False /  |
| isDraft | bool | None | False /  |
| initializeAllReviewRows | bool | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1163 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1164 | ValidateWorkingValues | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1165 | RequireBundlePath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1170 | _latest!.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1170 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1173 | source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}")?.IsMeasurementOffsetInitialized==true }).ToArray | unresolved | None |
| 1173 | source.Points.Select | candidate | OverloadResolutionFailure |
| 1175 | .Contains | unresolved | None |
| 1176 | activeRows.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(string) |
| 1176 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1176 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1178 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 1181 | BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select(WrittenRow).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 1181 | BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>) |
| 1181 | BuildWorkingRows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1182 | workingRows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1182 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1183 | source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select(p=> new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))).ToArray | unresolved | None |
| 1183 | source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select | candidate | OverloadResolutionFailure |
| 1183 | source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ThenBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 1183 | source.Points.OrderBy(p=>p.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ThenBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 1183 | source.Points.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.OrderBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 1184 | new ST_MANUAL_OFFSET_BUNDLE_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT.ST_MANUAL_OFFSET_BUNDLE_POINT(string, int, int, int, int, double, double, bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:38 |
| 1185 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1186 | source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}"); return new ST_MANUAL_OFFSET_BUNDLE_ROW(row.CellId,row.ShotId,row.ReviewOffsetX,row.ReviewO… | unresolved | None |
| 1186 | source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}"); return new ST_MANUAL_OFFSET_BUNDLE_ROW(row.CellId,row.ShotId,row.ReviewOffsetX,row.ReviewO… | unresolved | None |
| 1186 | source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}"); return new ST_MANUAL_OFFSET_BUNDLE_ROW(row.CellId,row.ShotId,row.ReviewOffsetX,row.ReviewO… | unresolved | None |
| 1186 | source.Points.GroupBy(p=>p.OffsetKey).Select | candidate | OverloadResolutionFailure |
| 1186 | source.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1188 | g.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1188 | WrittenRow | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1188 | CManualInspectionCoordinateBridge.ToFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Review.CManualInspectionCoordinateBridge.ToFile(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:45 |
| 1189 | workingLookup.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(string) |
| 1189 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1190 | new ST_MANUAL_OFFSET_BUNDLE_ROW | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.ST_MANUAL_OFFSET_BUNDLE_ROW(int, string, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:42 |
| 1194 | known.Select(r=>$"{r.CellNo}:{Normalize(r.ShotId)}").ToHashSet | unresolved | None |
| 1194 | known.Select | unresolved | None |
| 1194 | Normalize | candidate | OverloadResolutionFailure |
| 1195 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IDictionary<string, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1196 | CReviewOffsetData.ApplyToParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.ApplyToParameters(System.Collections.Generic.IDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1193 |
| 1197 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN> System.Threading.Tasks.Task.Run<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>(System.Func<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>, System.Threading.CancellationToken) |
| 1197 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 1198 | new ST_MANUAL_OFFSET_BUNDLE | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ST_MANUAL_OFFSET_BUNDLE() · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:15 |
| 1206 | workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) .Select(r=>new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(r.CellId,r.ShotId,r.ReviewOffsetX,r.ReviewOffsetY,r.IsDesignCoordinate) { IsMeasurementOffsetInitialized=r.IsMeasurementOffsetInitialized,MeasurementInitia… | unresolved | None |
| 1206 | workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) .Select | candidate | OverloadResolutionFailure |
| 1206 | workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ThenBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IComparer<string>?) |
| 1206 | workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.OrderBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>) |
| 1206 | workingRows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Where<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 1206 | knownKeys.Contains | unresolved | None |
| 1206 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1208 | new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW | candidate | OverloadResolutionFailure |
| 1210 | parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) .OrderBy(p=>p.Key,StringComparer.Ordinal).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, string>, string, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1210 | parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.OrderBy<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>, System.Collections.Generic.IComparer<string>?) |
| 1210 | parameters.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Where<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |
| 1210 | CManualInspectionOffsetBundle.IsProtectedParameter | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.IsProtectedParameter(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:93 |
| 1212 | plan.Shots.Select(s=>new ST_MANUAL_OFFSET_BUNDLE_SHOT(s.CellNo,s.HeadNo,s.CellShotNo, s.DesignX,s.DesignY,s.ScannerGx,s.ScannerGy,s.StageX,s.StageY,s.RecipeOffsetX,s.RecipeOffsetY, s.HeadDefaultOffsetX,s.HeadDefaultOffsetY,s.FirstBeamOffsetX,s.FirstBeamOffsetY, s.AlignOffsetX,s.AlignOffsetY,s.AlignScannerOffsetX,s.AlignScannerOffsetY,s.ReviewOffset… | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>() |
| 1212 | plan.Shots.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.Select<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>) |
| 1212 | new ST_MANUAL_OFFSET_BUNDLE_SHOT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT.ST_MANUAL_OFFSET_BUNDLE_SHOT(int, int, int, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:62 |
| 1219 | CManualInspectionOffsetBundle.Serialize | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Serialize(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:102 |
| 1220 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1221 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1222 | AtomicText | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1163 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 1163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateWorkingValues(source,values) |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireBundlePath(path) |
| 1165 | local-declaration | 지역 변수를 선언합니다: var destination=RequireBundlePath(path); |
| 1165 | variable-initializer | 변수의 초기값을 지정합니다: destination=RequireBundlePath(path) |
| 1166 | if | 조건에 따라 분기합니다: if (!isDraft && !initializeAllReviewRows) |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _latest!.Rows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1170 | local-declaration | 지역 변수를 선언합니다: var activeRows=_latest!.Rows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase); |
| 1170 | variable-initializer | 변수의 초기값을 지정합니다: activeRows=_latest!.Rows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1171 | assignment | 값을 대상에 대입합니다: source=source with { Points=source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFor |
| 1173 | assignment | 값을 대상에 대입합니다: Points=source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p |
| 1173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixNam… |
| 1173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixNam… |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Contains(p.OffsetKey) |
| 1175 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}") |
| 1176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}") |
| 1176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX)) |
| 1176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX) |
| 1178 | assignment | 값을 대상에 대입합니다: InitializationCellNos=[] |
| 1178 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=new HashSet<string>(StringComparer.Ordinal) |
| 1178 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=true |
| 1178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 1181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select(WrittenRow).ToArray() |
| 1181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select(WrittenRow) |
| 1181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildWorkingRows(source,values,initializeAllReviewRows) |
| 1181 | local-declaration | 지역 변수를 선언합니다: var workingRows=BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select(WrittenRow).ToArray(); |
| 1181 | variable-initializer | 변수의 초기값을 지정합니다: workingRows=BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select(WrittenRow).ToArray() |
| 1182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1182 | local-declaration | 지역 변수를 선언합니다: var workingLookup=workingRows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase); |
| 1182 | variable-initializer | 변수의 초기값을 지정합니다: workingLookup=workingRows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo) |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo) |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.OrderBy(p=>p.CellNo) |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select(p=> new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatrixNam… |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select(p=> new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatrixNam… |
| 1183 | local-declaration | 지역 변수를 선언합니다: var pointRows=source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select(p=> new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatri |
| 1183 | variable-initializer | 변수의 초기값을 지정합니다: pointRows=source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select(p=> new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatrixNam |
| 1184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX)) |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX) |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey) |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"… |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"… |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"… |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"… |
| 1186 | local-declaration | 지역 변수를 선언합니다: var known=source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($" |
| 1186 | variable-initializer | 변수의 초기값을 지정합니다: known=source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"{row |
| 1188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |
| 1188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])) |
| 1188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key]) |
| 1188 | local-declaration | 지역 변수를 선언합니다: var p=g.First(); |
| 1188 | local-declaration | 지역 변수를 선언합니다: var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); |
| 1188 | variable-initializer | 변수의 초기값을 지정합니다: p=g.First() |
| 1188 | variable-initializer | 변수의 초기값을 지정합니다: row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])) |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}") |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotId) |
| 1189 | local-declaration | 지역 변수를 선언합니다: var stored=workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}"); |
| 1189 | variable-initializer | 변수의 초기값을 지정합니다: stored=workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}") |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE_ROW(row.CellId,row.ShotId,row.ReviewOffsetX,row.ReviewOffsetY) { IsMeasurementOffsetInitialized=stored?.IsMeasurementOffsetInitialized ?? p.IsMeasurementOffsetInitialized, MeasurementInitializ… |
| 1190 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MANUAL_OFFSET_BUNDLE_ROW(row.CellId,row.ShotId,row.ReviewOffsetX,row.ReviewOffsetY) { IsMeasurementOffsetInitialized=stored?.IsMeasurementOffsetInitialized ?? p.IsMeasurementOffsetInitialized, MeasurementInitializedA |
| 1191 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=stored?.IsMeasurementOffsetInitialized ?? p.IsMeasurementOffsetInitialized |
| 1192 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=stored?.MeasurementInitializedAt |
| 1194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: known.Select(r=>$"{r.CellNo}:{Normalize(r.ShotId)}").ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 1194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: known.Select(r=>$"{r.CellNo}:{Normalize(r.ShotId)}") |
| 1194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1194 | local-declaration | 지역 변수를 선언합니다: var knownKeys=known.Select(r=>$"{r.CellNo}:{Normalize(r.ShotId)}").ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 1194 | variable-initializer | 변수의 초기값을 지정합니다: knownKeys=known.Select(r=>$"{r.CellNo}:{Normalize(r.ShotId)}").ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 1195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>(_parameters,StringComparer.OrdinalIgnoreCase) |
| 1195 | local-declaration | 지역 변수를 선언합니다: var parameters=new Dictionary<string,string>(_parameters,StringComparer.OrdinalIgnoreCase); |
| 1195 | variable-initializer | 변수의 초기값을 지정합니다: parameters=new Dictionary<string,string>(_parameters,StringComparer.OrdinalIgnoreCase) |
| 1196 | assignment | 값을 대상에 대입합니다: Rows=workingRows |
| 1196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(parameters,_latest! with { Rows=workingRows }) |
| 1197 | await | 비동기 완료를 기다립니다: await Task.Run(()=>CShotCoordinatePlanBuilder.Build(parameters),token) |
| 1197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>CShotCoordinatePlanBuilder.Build(parameters),token) |
| 1197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(parameters) |
| 1197 | local-declaration | 지역 변수를 선언합니다: var plan=await Task.Run(()=>CShotCoordinatePlanBuilder.Build(parameters),token); |
| 1197 | variable-initializer | 변수의 초기값을 지정합니다: plan=await Task.Run(()=>CShotCoordinatePlanBuilder.Build(parameters),token) |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE { SchemaVersion=CManualInspectionOffsetBundle.Schema,ProgramVersion=CManualInspectionOffsetBundle.ProgramVersion, RecipeId=source.Context.RecipeId,CoordinateSignature=source.Context.Coordinate… |
| 1198 | local-declaration | 지역 변수를 선언합니다: var bundle=new ST_MANUAL_OFFSET_BUNDLE { SchemaVersion=CManualInspectionOffsetBundle.Schema,ProgramVersion=CManualInspectionOffsetBundle.ProgramVersion, RecipeId=source.Context.RecipeId,CoordinateSignature=source.Context.Coordinat |
| 1198 | variable-initializer | 변수의 초기값을 지정합니다: bundle=new ST_MANUAL_OFFSET_BUNDLE { SchemaVersion=CManualInspectionOffsetBundle.Schema,ProgramVersion=CManualInspectionOffsetBundle.ProgramVersion, RecipeId=source.Context.RecipeId,CoordinateSignature=source.Context.CoordinateSig |
| 1200 | assignment | 값을 대상에 대입합니다: SchemaVersion=CManualInspectionOffsetBundle.Schema |
| 1200 | assignment | 값을 대상에 대입합니다: ProgramVersion=CManualInspectionOffsetBundle.ProgramVersion |
| 1201 | assignment | 값을 대상에 대입합니다: RecipeId=source.Context.RecipeId |
| 1201 | assignment | 값을 대상에 대입합니다: CoordinateSignature=source.Context.CoordinateSignature |
| 1202 | assignment | 값을 대상에 대입합니다: ActiveOffsetFileName=_latest!.FileName |
| 1202 | assignment | 값을 대상에 대입합니다: ActiveOffsetContentSha256=_latest.ContentSha256 |
| 1203 | assignment | 값을 대상에 대입합니다: ExportedAt=DateTimeOffset.Now |
| 1203 | assignment | 값을 대상에 대입합니다: IsDraft=isDraft |
| 1203 | assignment | 값을 대상에 대입합니다: InitializeAllReviewRows=initializeAllReviewRows |
| 1204 | assignment | 값을 대상에 대입합니다: ReviewCoordinateSpace="DESIGN" |
| 1204 | assignment | 값을 대상에 대입합니다: ReviewUnit="mm" |
| 1204 | assignment | 값을 대상에 대입합니다: FinalCoordinateSpace="SCANNER" |
| 1204 | assignment | 값을 대상에 대입합니다: FinalCoordinateUnit="mm" |
| 1205 | assignment | 값을 대상에 대입합니다: ProtectedSnapshotPolicy=CManualInspectionOffsetBundle.ReferenceOnly |
| 1205 | assignment | 값을 대상에 대입합니다: Points=pointRows |
| 1205 | assignment | 값을 대상에 대입합니다: ReviewRows=known |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}") |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId) |
| 1206 | assignment | 값을 대상에 대입합니다: RetainedHistoricalRows=workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) .Select(r=>new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(r.CellId,r.S |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) .Select(r=>new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(r.CellId,r.ShotId,r.Revie… |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) .Select(r=>new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(r.CellId,r.ShotId,r.Revie… |
| 1208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(r.CellId,r.ShotId,r.ReviewOffsetX,r.ReviewOffsetY,r.IsDesignCoordinate) { IsMeasurementOffsetInitialized=r.IsMeasurementOffsetInitialized,MeasurementInitializedAt=r.MeasurementInit… |
| 1209 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=r.IsMeasurementOffsetInitialized |
| 1209 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=r.MeasurementInitializedAt |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.IsProtectedParameter(p.Key) |
| 1210 | assignment | 값을 대상에 대입합니다: ProtectedParameters=parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) .OrderBy(p=>p.Key,StringComparer.Ordinal).ToDictionary(p=>p.Key,p=>p.Value,StringComparer.Ordinal) |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) .OrderBy(p=>p.Key,StringComparer.Ordinal).ToDictionary(p=>p.Key,p=>p.Value,StringComparer.Ordinal) |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) .OrderBy(p=>p.Key,StringComparer.Ordinal) |
| 1212 | assignment | 값을 대상에 대입합니다: FinalCoordinates=plan.Shots.Select(s=>new ST_MANUAL_OFFSET_BUNDLE_SHOT(s.CellNo,s.HeadNo,s.CellShotNo, s.DesignX,s.DesignY,s.ScannerGx,s.ScannerGy,s.StageX,s.StageY,s.RecipeOffsetX,s.RecipeOffsetY, s.HeadDefaultOffsetX,s.HeadDefau |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Shots.Select(s=>new ST_MANUAL_OFFSET_BUNDLE_SHOT(s.CellNo,s.HeadNo,s.CellShotNo, s.DesignX,s.DesignY,s.ScannerGx,s.ScannerGy,s.StageX,s.StageY,s.RecipeOffsetX,s.RecipeOffsetY, s.HeadDefaultOffsetX,s.HeadDefaultOffse… |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Shots.Select(s=>new ST_MANUAL_OFFSET_BUNDLE_SHOT(s.CellNo,s.HeadNo,s.CellShotNo, s.DesignX,s.DesignY,s.ScannerGx,s.ScannerGy,s.StageX,s.StageY,s.RecipeOffsetX,s.RecipeOffsetY, s.HeadDefaultOffsetX,s.HeadDefaultOffse… |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE_SHOT(s.CellNo,s.HeadNo,s.CellShotNo, s.DesignX,s.DesignY,s.ScannerGx,s.ScannerGy,s.StageX,s.StageY,s.RecipeOffsetX,s.RecipeOffsetY, s.HeadDefaultOffsetX,s.HeadDefaultOffsetY,s.FirstBeamOffsetX… |
| 1219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Serialize(bundle) |
| 1219 | local-declaration | 지역 변수를 선언합니다: var text=CManualInspectionOffsetBundle.Serialize(bundle); |
| 1219 | variable-initializer | 변수의 초기값을 지정합니다: text=CManualInspectionOffsetBundle.Serialize(bundle) |
| 1220 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtomicText(destination,text) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportOffsetBundleAsync"]
 N0["L1166 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportOffsetBundleAsync` · L1229–1285

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1229–1285](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1229-L1285)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// Returns absolute final values for a replacement draft. The caller must not add these values
    /// to current B. Neither the protected snapshot nor exported scanner commands are applied.
    /// </summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1232 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 1234 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1235 | Path.GetExtension(path).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1235 | Path.GetExtension | resolved | string? System.IO.Path.GetExtension(string?) |
| 1236 | ImportOffsetCsvAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1237 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 1237 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 1238 | bundle.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1240 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1241 | bundle.ReviewRows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1241 | CManualInspectionOffsetBundle.RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 1242 | source.Points.Select(p=>CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))).ToHashSet | unresolved | None |
| 1242 | source.Points.Select | candidate | OverloadResolutionFailure |
| 1242 | CManualInspectionOffsetBundle.RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 1243 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1244 | currentRows.SetEquals | unresolved | None |
| 1245 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1249 | Int | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1250 | bundle.Points.Select(p=>p.BeamNo).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 1250 | bundle.Points.Select(p=>p.BeamNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1250 | bundle.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, int>) |
| 1251 | beams.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1252 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1254 | Task.Run | resolved | System.Threading.Tasks.Task<System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>> System.Threading.Tasks.Task.Run<System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>>(System.Func<System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>>, System.Threading.CancellationToken) |
| 1254 | beams.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>(System.Func<int, int>, System.Func<int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>) |
| 1255 | review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToDictionary<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, int ShotNo)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, int ShotNo)>) |
| 1255 | review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1258 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1259 | plans[imported.BeamNo].TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.TryGetValue((int CellNo, int ShotNo), out Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 1260 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1263 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1265 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1265 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1266 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1268 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 1271 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1272 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1273 | CManualInspectionOffsetBundle.RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 1274 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 1275 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1276 | values.Add | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Add(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 1278 | ValidateWorkingValues | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1279 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1280 | source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) .Select(p=>p.OffsetKey).ToHashSet | unresolved | None |
| 1280 | source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) .Select | unresolved | None |
| 1280 | source.Points.Where | candidate | OverloadResolutionFailure |
| 1280 | CManualInspectionOffsetBundle.RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 1281 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1232 | assignment | 값을 대상에 대입합니다: ImportedInitializedOffsetKeys=new HashSet<string>(StringComparer.Ordinal) |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 1233 | assignment | 값을 대상에 대입합니다: ImportedOffsetDescription="" |
| 1234 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(path).Equals(".csv",StringComparison.OrdinalIgnoreCase) |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(path) |
| 1235 | if | 조건에 따라 분기합니다: if (Path.GetExtension(path).Equals(".csv",StringComparison.OrdinalIgnoreCase)) |
| 1236 | await | 비동기 완료를 기다립니다: await ImportOffsetCsvAsync(source,path,token) |
| 1236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ImportOffsetCsvAsync(source,path,token) |
| 1236 | return | 호출자에게 값 또는 제어를 반환합니다: return await ImportOffsetCsvAsync(source,path,token); |
| 1237 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path,token) |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path,token)) |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path,token) |
| 1237 | local-declaration | 지역 변수를 선언합니다: var bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path,token)); |
| 1237 | variable-initializer | 변수의 초기값을 지정합니다: bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path,token)) |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.RecipeId.Equals(source.Context.RecipeId,StringComparison.OrdinalIgnoreCase) |
| 1238 | if | 조건에 따라 분기합니다: if (!bundle.RecipeId.Equals(source.Context.RecipeId,StringComparison.OrdinalIgnoreCase) &#124;&#124; bundle.CoordinateSignature!=source.Context.CoordinateSignature) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset의 Recipe·좌표/Setting·Shift 기준이 현재 작업과 다릅니다. 보호 설정을 자동 변경하지 않습니다.") |
| 1240 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset의 Recipe·좌표/Setting·Shift 기준이 현재 작업과 다릅니다. 보호 설정을 자동 변경하지 않습니다."); |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.ReviewRows.ToDictionary(r=>CManualInspectionOffsetBundle.RowKey(r.CellNo,r.ShotId),StringComparer.Ordinal) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.RowKey(r.CellNo,r.ShotId) |
| 1241 | local-declaration | 지역 변수를 선언합니다: var rows=bundle.ReviewRows.ToDictionary(r=>CManualInspectionOffsetBundle.RowKey(r.CellNo,r.ShotId),StringComparer.Ordinal); |
| 1241 | variable-initializer | 변수의 초기값을 지정합니다: rows=bundle.ReviewRows.ToDictionary(r=>CManualInspectionOffsetBundle.RowKey(r.CellNo,r.ShotId),StringComparer.Ordinal) |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))).ToHashSet(StringComparer.Ordinal) |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))) |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX)) |
| 1242 | local-declaration | 지역 변수를 선언합니다: var currentRows=source.Points.Select(p=>CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))).ToHashSet(StringComparer.Ordinal); |
| 1242 | variable-initializer | 변수의 초기값을 지정합니다: currentRows=source.Points.Select(p=>CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))).ToHashSet(StringComparer.Ordinal) |
| 1243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX) |
| 1244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: currentRows.SetEquals(rows.Keys) |
| 1244 | if | 조건에 따라 분기합니다: if (!currentRows.SetEquals(rows.Keys)) |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset의 전체 Cell/Shot 맵이 현재 모델과 다릅니다. 일부 Shot만 골라 적용하지 않습니다.") |
| 1245 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset의 전체 Cell/Shot 맵이 현재 모델과 다릅니다. 일부 Shot만 골라 적용하지 않습니다."); |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Int(_parameters,"SPLITED_BEAM_COUNT") |
| 1249 | local-declaration | 지역 변수를 선언합니다: var split=Int(_parameters,"SPLITED_BEAM_COUNT"); |
| 1249 | variable-initializer | 변수의 초기값을 지정합니다: split=Int(_parameters,"SPLITED_BEAM_COUNT") |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Points.Select(p=>p.BeamNo).Distinct().ToArray() |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Points.Select(p=>p.BeamNo).Distinct() |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Points.Select(p=>p.BeamNo) |
| 1250 | local-declaration | 지역 변수를 선언합니다: var beams=bundle.Points.Select(p=>p.BeamNo).Distinct().ToArray(); |
| 1250 | variable-initializer | 변수의 초기값을 지정합니다: beams=bundle.Points.Select(p=>p.BeamNo).Distinct().ToArray() |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beams.Any(b=>b<1 &#124;&#124; b>checked(split*split)) |
| 1251 | if | 조건에 따라 분기합니다: if (split<1 &#124;&#124; beams.Any(b=>b<1 &#124;&#124; b>checked(split*split))) |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset의 Beam 번호가 현재 모델 범위를 벗어납니다.") |
| 1252 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset의 Beam 번호가 현재 모델 범위를 벗어납니다."); |
| 1253 | local-declaration | 지역 변수를 선언합니다: var recipe=_recipe!; |
| 1253 | local-declaration | 지역 변수를 선언합니다: var shiftX=_shiftX; |
| 1253 | local-declaration | 지역 변수를 선언합니다: var shiftY=_shiftY; |
| 1253 | variable-initializer | 변수의 초기값을 지정합니다: recipe=_recipe! |
| 1253 | variable-initializer | 변수의 초기값을 지정합니다: shiftX=_shiftX |
| 1253 | variable-initializer | 변수의 초기값을 지정합니다: shiftY=_shiftY |
| 1254 | await | 비동기 완료를 기다립니다: await Task.Run(()=>beams.ToDictionary(b=>b, b=>review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo))),token) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>beams.ToDictionary(b=>b, b=>review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo))),token) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beams.ToDictionary(b=>b, b=>review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo))) |
| 1254 | local-declaration | 지역 변수를 선언합니다: var plans=await Task.Run(()=>beams.ToDictionary(b=>b, b=>review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo))),token); |
| 1254 | variable-initializer | 변수의 초기값을 지정합니다: plans=await Task.Run(()=>beams.ToDictionary(b=>b, b=>review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo))),token) |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo)) |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.CreateAllPlan(recipe,b,shiftX,shiftY) |
| 1256 | foreach | 컬렉션 요소를 순회합니다: foreach (var imported in bundle.Points) |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plans[imported.BeamNo].TryGetValue((imported.CellNo,imported.ShotNo),out var expected) |
| 1259 | if | 조건에 따라 분기합니다: if (!plans[imported.BeamNo].TryGetValue((imported.CellNo,imported.ShotNo),out var expected)) |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{imported.Key}: 현재 모델에 없는 Cell/Shot입니다.") |
| 1260 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{imported.Key}: 현재 모델에 없는 Cell/Shot입니다."); |
| 1261 | local-declaration | 지역 변수를 선언합니다: var expectedKey=$"C{expected.CellNo}/H{expected.HeadNo}/S{expected.ShotNo}/B{imported.BeamNo}"; |
| 1261 | variable-initializer | 변수의 초기값을 지정합니다: expectedKey=$"C{expected.CellNo}/H{expected.HeadNo}/S{expected.ShotNo}/B{imported.BeamNo}" |
| 1262 | local-declaration | 지역 변수를 선언합니다: var masked=!expected.Use &#124;&#124; expected.HeadNo<=0 &#124;&#124; expected.ExclusionReason.Length>0; |
| 1262 | variable-initializer | 변수의 초기값을 지정합니다: masked=!expected.Use &#124;&#124; expected.HeadNo<=0 &#124;&#124; expected.ExclusionReason.Length>0 |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(expected.ShotNo,expected.PixelCountX) |
| 1263 | local-declaration | 지역 변수를 선언합니다: var shot=CReviewShotNameFormatter.ToMatrixName(expected.ShotNo,expected.PixelCountX); |
| 1263 | variable-initializer | 변수의 초기값을 지정합니다: shot=CReviewShotNameFormatter.ToMatrixName(expected.ShotNo,expected.PixelCountX) |
| 1264 | if | 조건에 따라 분기합니다: if (imported.Key!=expectedKey &#124;&#124; imported.HeadNo!=expected.HeadNo &#124;&#124; imported.Masked!=masked &#124;&#124; imported.ShotId!=shot &#124;&#124; Math.Abs(imported.XMm-expected.DesignX)>.000001 &#124;&#124; Math.Abs(imported.YMm-expected.DesignY)>.000001) |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(imported.XMm-expected.DesignX) |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(imported.YMm-expected.DesignY) |
| 1266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{imported.Key}: 통합 Offset 위치·Head·Shot·Beam·Masking이 현재 Recipe와 다릅니다.") |
| 1266 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{imported.Key}: 통합 Offset 위치·Head·Shot·Beam·Masking이 현재 Recipe와 다릅니다."); |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 1268 | local-declaration | 지역 변수를 선언합니다: var values=new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal); |
| 1268 | variable-initializer | 변수의 초기값을 지정합니다: values=new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 1269 | foreach | 컬렉션 요소를 순회합니다: foreach (var current in source.Points) |
| 1271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(current.ShotNo,_targets[current.Key].PixelCountX) |
| 1272 | local-declaration | 지역 변수를 선언합니다: var shot=CReviewShotNameFormatter.ToMatrixName(current.ShotNo,_targets[current.Key].PixelCountX); |
| 1272 | variable-initializer | 변수의 초기값을 지정합니다: shot=CReviewShotNameFormatter.ToMatrixName(current.ShotNo,_targets[current.Key].PixelCountX) |
| 1273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.RowKey(current.CellNo,shot) |
| 1273 | local-declaration | 지역 변수를 선언합니다: var row=rows[CManualInspectionOffsetBundle.RowKey(current.CellNo,shot)]; |
| 1273 | variable-initializer | 변수의 초기값을 지정합니다: row=rows[CManualInspectionOffsetBundle.RowKey(current.CellNo,shot)] |
| 1274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(row.XMm*1000,row.YMm*1000) |
| 1274 | local-declaration | 지역 변수를 선언합니다: var value=new ST_MANUAL_OFFSET(row.XMm*1000,row.YMm*1000); |
| 1274 | variable-initializer | 변수의 초기값을 지정합니다: value=new ST_MANUAL_OFFSET(row.XMm*1000,row.YMm*1000) |
| 1275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset의 단위 변환이 표현 범위를 초과했습니다.") |
| 1275 | if | 조건에 따라 분기합니다: if (!value.IsFinite) |
| 1275 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset의 단위 변환이 표현 범위를 초과했습니다."); |
| 1276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Add(current.Key,value) |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateWorkingValues(source,values) |
| 1279 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 1279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX)) |
| 1280 | assignment | 값을 대상에 대입합니다: ImportedInitializedOffsetKeys=source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) .Select(p=>p.Of |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) .Select(p=>p.OffsetKey).ToHashSet(S… |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) .Select(p=>p.OffsetKey) |
| 1281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX) |
| 1283 | assignment | 값을 대상에 대입합니다: ImportedOffsetDescription=$"JSON 통합 Offset 초안 · 모델 {source.Context.RecipeId} · 좌표 기준 확인 완료 · 아직 모델 파일에 저장하지 않음" |
| 1284 | return | 호출자에게 값 또는 제어를 반환합니다: return values; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ImportOffsetBundleAsync"]
 N0["L1235 if"]
 M -->|포함| N0
 N1["L1238 if"]
 M -->|포함| N1
 N2["L1244 if"]
 M -->|포함| N2
 N3["L1251 if"]
 M -->|포함| N3
 N4["L1256 foreach"]
 M -->|포함| N4
 N5["L1259 if"]
 N4 -->|포함| N5
 N6["L1264 if"]
 N4 -->|포함| N6
 N7["L1269 foreach"]
 M -->|포함| N7
 N8["L1275 if"]
 N7 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportOffsetCsvAsync` · L1287–1335

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1287–1335](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1287-L1335)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportOffsetCsvAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1290 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1291 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 1292 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1293 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1293 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1294 | Path.Combine | candidate | OverloadResolutionFailure |
| 1295 | FindRecipeOffsetDirectory | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1296 | IsInsidePath | candidate | OverloadResolutionFailure |
| 1296 | IsInsidePath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1297 | Path.GetFileName(claimedModelDirectory) .Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1297 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 1298 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 1299 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1300 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>, System.Threading.CancellationToken) |
| 1300 | Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:933 |
| 1301 | new Dictionary<string,ST_REVIEW_OFFSET_ROW> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 1303 | rows.TryAdd | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryAdd(string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 1303 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1304 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1305 | source.Points.Select(p=>$"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}").ToHashSet | unresolved | None |
| 1305 | source.Points.Select | candidate | OverloadResolutionFailure |
| 1305 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1305 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1306 | latest.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1306 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1307 | file.ContentSha256.Equals | unresolved | None |
| 1308 | rows.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>>.Where<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, bool>) |
| 1308 | known.Contains | unresolved | None |
| 1309 | retained.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 1311 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1312 | rows.Keys.Any | candidate | OverloadResolutionFailure |
| 1313 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1314 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 1315 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 1318 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1319 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1320 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 1320 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1322 | retained.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(string) |
| 1322 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1324 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1325 | CManualInspectionCoordinateBridge.FromFile | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37 |
| 1325 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1326 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1327 | values.Add | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Add(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 1328 | initialized.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 1330 | ValidateWorkingValues | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1331 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1333 | rows.Keys.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 1333 | known.Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 모델 Offset을 먼저 불러오세요.") |
| 1290 | local-declaration | 지역 변수를 선언합니다: var latest = _latest ?? throw new InvalidOperationException("현재 모델 Offset을 먼저 불러오세요."); |
| 1290 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 모델 Offset을 먼저 불러오세요.") |
| 1290 | variable-initializer | 변수의 초기값을 지정합니다: latest = _latest ?? throw new InvalidOperationException("현재 모델 Offset을 먼저 불러오세요.") |
| 1291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 1291 | local-declaration | 지역 변수를 선언합니다: var full = Path.GetFullPath(path); |
| 1291 | variable-initializer | 변수의 초기값을 지정합니다: full = Path.GetFullPath(path) |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(full) |
| 1292 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(full)!; |
| 1292 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(full)! |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latest.FilePath) |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(latest.FilePath) |
| 1293 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(latest.FilePath) ? Path.GetDirectoryName(latest.FilePath)! : Path.Combine(offsets.RootPath,source.Context.RecipeId+"_reviewoffset") |
| 1293 | local-declaration | 지역 변수를 선언합니다: var ownDirectory = !string.IsNullOrWhiteSpace(latest.FilePath) ? Path.GetDirectoryName(latest.FilePath)! : Path.Combine(offsets.RootPath,source.Context.RecipeId+"_reviewoffset"); |
| 1293 | variable-initializer | 변수의 초기값을 지정합니다: ownDirectory = !string.IsNullOrWhiteSpace(latest.FilePath) ? Path.GetDirectoryName(latest.FilePath)! : Path.Combine(offsets.RootPath,source.Context.RecipeId+"_reviewoffset") |
| 1294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(offsets.RootPath,source.Context.RecipeId+"_reviewoffset") |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindRecipeOffsetDirectory(directory) |
| 1295 | local-declaration | 지역 변수를 선언합니다: var claimedModelDirectory = FindRecipeOffsetDirectory(directory); |
| 1295 | variable-initializer | 변수의 초기값을 지정합니다: claimedModelDirectory = FindRecipeOffsetDirectory(directory) |
| 1296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsInsidePath(full,offsets.RootPath) |
| 1296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsInsidePath(full,ownDirectory) |
| 1296 | if | 조건에 따라 분기합니다: if (IsInsidePath(full,offsets.RootPath) && !IsInsidePath(full,ownDirectory) &#124;&#124; claimedModelDirectory is not null && !Path.GetFileName(claimedModelDirectory) .Equals(Path.GetFileName(ownDirectory),StringComparison.OrdinalIgno…) |
| 1297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(claimedModelDirectory) |
| 1297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(claimedModelDirectory) .Equals(Path.GetFileName(ownDirectory),StringComparison.OrdinalIgnoreCase) |
| 1298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(ownDirectory) |
| 1299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("다른 모델의 Recipe 보정 폴더에서 가져오지 않습니다. 현재 모델과 파일 출처를 확인하세요.") |
| 1299 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("다른 모델의 Recipe 보정 폴더에서 가져오지 않습니다. 현재 모델과 파일 출처를 확인하세요."); |
| 1300 | await | 비동기 완료를 기다립니다: await Task.Run(()=>Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(source.Context.RecipeId,full,token),token) |
| 1300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(source.Context.RecipeId,full,token),token) |
| 1300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(source.Context.RecipeId,full,token) |
| 1300 | local-declaration | 지역 변수를 선언합니다: var file = await Task.Run(()=>Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(source.Context.RecipeId,full,token),token); |
| 1300 | variable-initializer | 변수의 초기값을 지정합니다: file = await Task.Run(()=>Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(source.Context.RecipeId,full,token),token) |
| 1301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_REVIEW_OFFSET_ROW>(StringComparer.Ordinal) |
| 1301 | local-declaration | 지역 변수를 선언합니다: var rows = new Dictionary<string,ST_REVIEW_OFFSET_ROW>(StringComparer.Ordinal); |
| 1301 | variable-initializer | 변수의 초기값을 지정합니다: rows = new Dictionary<string,ST_REVIEW_OFFSET_ROW>(StringComparer.Ordinal) |
| 1302 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in file.Rows) |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryAdd($"{row.CellId}:{Normalize(row.ShotId)}",row) |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotId) |
| 1303 | if | 조건에 따라 분기합니다: if (!rows.TryAdd($"{row.CellId}:{Normalize(row.ShotId)}",row)) |
| 1304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 CSV에 같은 Cell/Shot 이름을 가리키는 중복 행이 있습니다.") |
| 1304 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 CSV에 같은 Cell/Shot 이름을 가리키는 중복 행이 있습니다."); |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>$"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}").ToHashSet(StringComparer.Ordinal) |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>$"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}") |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX)) |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX) |
| 1305 | local-declaration | 지역 변수를 선언합니다: var known = source.Points.Select(p=>$"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}").ToHashSet(StringComparer.Ordinal); |
| 1305 | variable-initializer | 변수의 초기값을 지정합니다: known = source.Points.Select(p=>$"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}").ToHashSet(StringComparer.Ordinal) |
| 1306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.Ordinal) |
| 1306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotId) |
| 1306 | local-declaration | 지역 변수를 선언합니다: var retained = latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.Ordinal); |
| 1306 | variable-initializer | 변수의 초기값을 지정합니다: retained = latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.Ordinal) |
| 1307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.ContentSha256.Equals(latest.ContentSha256,StringComparison.OrdinalIgnoreCase) |
| 1307 | local-declaration | 지역 변수를 선언합니다: var identicalActiveBytes = file.ContentSha256.Equals(latest.ContentSha256,StringComparison.OrdinalIgnoreCase); |
| 1307 | variable-initializer | 변수의 초기값을 지정합니다: identicalActiveBytes = file.ContentSha256.Equals(latest.ContentSha256,StringComparison.OrdinalIgnoreCase) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Where(pair=>!known.Contains(pair.Key)) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: known.Contains(pair.Key) |
| 1308 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in rows.Where(pair=>!known.Contains(pair.Key))) |
| 1309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: retained.TryGetValue(pair.Key,out var existing) |
| 1309 | if | 조건에 따라 분기합니다: if (!retained.TryGetValue(pair.Key,out var existing) &#124;&#124; pair.Value!=existing && !(identicalActiveBytes && !file.HasMeasurementStateMetadata)) |
| 1311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{pair.Key}: 현재 모델에 없는 새 행 또는 변경된 숨은 행입니다. 현재 모델의 전체 CSV를 확인하세요.") |
| 1311 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{pair.Key}: 현재 모델에 없는 새 행 또는 변경된 숨은 행입니다. 현재 모델의 전체 CSV를 확인하세요."); |
| 1312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Keys.Any(known.Contains) |
| 1312 | if | 조건에 따라 분기합니다: if (rows.Count>0 && !rows.Keys.Any(known.Contains) && !identicalActiveBytes) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("CSV에 현재 모델의 Cell/Shot이 없습니다. 다른 모델 파일인지 확인하세요.") |
| 1313 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("CSV에 현재 모델의 Cell/Shot이 없습니다. 다른 모델 파일인지 확인하세요."); |
| 1314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 1314 | local-declaration | 지역 변수를 선언합니다: var values = new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal); |
| 1314 | variable-initializer | 변수의 초기값을 지정합니다: values = new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 1315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 1315 | local-declaration | 지역 변수를 선언합니다: var initialized = new HashSet<string>(StringComparer.Ordinal); |
| 1315 | variable-initializer | 변수의 초기값을 지정합니다: initialized = new HashSet<string>(StringComparer.Ordinal) |
| 1316 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in source.Points) |
| 1318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo,_targets[point.Key].PixelCountX) |
| 1319 | local-declaration | 지역 변수를 선언합니다: var shot = CReviewShotNameFormatter.ToMatrixName(point.ShotNo,_targets[point.Key].PixelCountX); |
| 1319 | variable-initializer | 변수의 초기값을 지정합니다: shot = CReviewShotNameFormatter.ToMatrixName(point.ShotNo,_targets[point.Key].PixelCountX) |
| 1320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue($"{point.CellNo}:{Normalize(shot)}",out var row) |
| 1320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(shot) |
| 1321 | if | 조건에 따라 분기합니다: if (identicalActiveBytes && !file.HasMeasurementStateMetadata && row is not null) |
| 1322 | assignment | 값을 대상에 대입합니다: row = retained.GetValueOrDefault($"{point.CellNo}:{Normalize(shot)}") ?? row |
| 1322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: retained.GetValueOrDefault($"{point.CellNo}:{Normalize(shot)}") |
| 1322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(shot) |
| 1323 | if | 조건에 따라 분기합니다: if (row is { IsDesignCoordinate:false,IsMeasurementOffsetInitialized:false } && point.HeadNo is <1 or >8) |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{point.Key}: Head 미배정 상태에서 SCANNER CSV를 DESIGN으로 추정 변환하지 않습니다.") |
| 1324 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{point.Key}: Head 미배정 상태에서 SCANNER CSV를 DESIGN으로 추정 변환하지 않습니다."); |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(row,_parameters,Math.Max(1,point.HeadNo)) |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1,point.HeadNo) |
| 1325 | conditional-expression | 조건에 따라 결과식을 선택합니다: row is null ? ST_MANUAL_OFFSET.Zero : CManualInspectionCoordinateBridge.FromFile(row,_parameters,Math.Max(1,point.HeadNo)) |
| 1325 | local-declaration | 지역 변수를 선언합니다: var value = row is null ? ST_MANUAL_OFFSET.Zero : CManualInspectionCoordinateBridge.FromFile(row,_parameters,Math.Max(1,point.HeadNo)); |
| 1325 | variable-initializer | 변수의 초기값을 지정합니다: value = row is null ? ST_MANUAL_OFFSET.Zero : CManualInspectionCoordinateBridge.FromFile(row,_parameters,Math.Max(1,point.HeadNo)) |
| 1326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("CSV Offset의 µm 단위 변환이 유효 범위를 넘었습니다.") |
| 1326 | if | 조건에 따라 분기합니다: if (!value.IsFinite) |
| 1326 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("CSV Offset의 µm 단위 변환이 유효 범위를 넘었습니다."); |
| 1327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Add(point.Key,value) |
| 1328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Add(point.OffsetKey) |
| 1328 | if | 조건에 따라 분기합니다: if (row is null &#124;&#124; row.IsMeasurementOffsetInitialized) |
| 1330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateWorkingValues(source,values) |
| 1331 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 1331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 1332 | assignment | 값을 대상에 대입합니다: ImportedInitializedOffsetKeys=initialized |
| 1333 | assignment | 값을 대상에 대입합니다: ImportedOffsetDescription=$"CSV 통합 Offset 초안 · CSV에는 모델 정보 없음 · 현재 모델 {source.Context.RecipeId}의 Cell/Shot 확인 · 숨은행 {rows.Keys.Count(key=>!known.Contains(key))}개는 현재값 보존 · 아직 모델 파일에 저장하지 않음" |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Keys.Count(key=>!known.Contains(key)) |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: known.Contains(key) |
| 1334 | return | 호출자에게 값 또는 제어를 반환합니다: return values; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ImportOffsetCsvAsync"]
 N0["L1296 if"]
 M -->|포함| N0
 N1["L1302 foreach"]
 M -->|포함| N1
 N2["L1303 if"]
 N1 -->|포함| N2
 N3["L1308 foreach"]
 M -->|포함| N3
 N4["L1309 if"]
 N3 -->|포함| N4
 N5["L1312 if"]
 M -->|포함| N5
 N6["L1316 foreach"]
 M -->|포함| N6
 N7["L1321 if"]
 N6 -->|포함| N7
 N8["L1323 if"]
 N6 -->|포함| N8
 N9["L1326 if"]
 N6 -->|포함| N9
 N10["L1328 if"]
 N6 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateWorkingValues` · L1337–1346

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1337–1346](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1337-L1346)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.ValidateWorkingValues(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1339 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 1340 | source.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1340 | values.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 1341 | source.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1341 | _targets.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ContainsKey(string) |
| 1342 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1343 | source.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1344 | group.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1344 | group.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1345 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(values) |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Any(p=>!values.TryGetValue(p.Key,out var value)&#124;&#124;!value.IsFinite) |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.TryGetValue(p.Key,out var value) |
| 1340 | if | 조건에 따라 분기합니다: if (values.Count!=source.Points.Count &#124;&#124; source.Points.Any(p=>!values.TryGetValue(p.Key,out var value)&#124;&#124;!value.IsFinite) &#124;&#124; source.Points.Any(p=>!_targets.ContainsKey(p.Key))) |
| 1341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Any(p=>!_targets.ContainsKey(p.Key)) |
| 1341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _targets.ContainsKey(p.Key) |
| 1342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset에 현재 Recipe의 모든 위치와 유효한 최종값이 필요합니다.") |
| 1342 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset에 현재 Recipe의 모든 위치와 유효한 최종값이 필요합니다."); |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey) |
| 1343 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in source.Points.GroupBy(p=>p.OffsetKey)) |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Any(p=>values[p.Key]!=values[group.First().Key]) |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 1344 | if | 조건에 따라 분기합니다: if (group.Any(p=>values[p.Key]!=values[group.First().Key])) |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{group.Key}: 같은 Shot의 Beam별 최종 Offset이 충돌합니다.") |
| 1345 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{group.Key}: 같은 Shot의 Beam별 최종 Offset이 충돌합니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateWorkingValues"]
 N0["L1340 if"]
 M -->|포함| N0
 N1["L1343 foreach"]
 M -->|포함| N1
 N2["L1344 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WrittenRow` · L1348–1352

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1348–1352](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1348-L1352)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.UI.Menu.Menus.CManualInspectionBackend.WrittenRow(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1351 | Written | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1351 | Written | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1351 | assignment | 값을 대상에 대입합니다: ReviewOffsetX=Written(row.ReviewOffsetX) |
| 1351 | assignment | 값을 대상에 대입합니다: ReviewOffsetY=Written(row.ReviewOffsetY) |
| 1351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Written(row.ReviewOffsetX) |
| 1351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Written(row.ReviewOffsetY) |
| 1351 | return | 호출자에게 값 또는 제어를 반환합니다: return row with { ReviewOffsetX=Written(row.ReviewOffsetX),ReviewOffsetY=Written(row.ReviewOffsetY) }; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Written` · L1350–1350

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1350–1350](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1350-L1350)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Written(double) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1350 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 1350 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(value.ToString("0.000000",CultureInfo.InvariantCulture),CultureInfo.InvariantCulture) |
| 1350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.000000",CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireBundlePath` · L1354–1366

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1354–1366](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1354-L1366)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.RequireBundlePath(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1356 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 1357 | Path.GetExtension(full).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1357 | Path.GetExtension | resolved | string? System.IO.Path.GetExtension(string?) |
| 1358 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1361 | Path.GetFullPath(root).TrimEnd | resolved | string string.TrimEnd(params System.ReadOnlySpan<char>) |
| 1361 | Path.GetFullPath | candidate | OverloadResolutionFailure |
| 1362 | full.StartsWith | candidate | OverloadResolutionFailure |
| 1363 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 1356 | local-declaration | 지역 변수를 선언합니다: var full=Path.GetFullPath(path); |
| 1356 | variable-initializer | 변수의 초기값을 지정합니다: full=Path.GetFullPath(path) |
| 1357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(full).Equals(".json",StringComparison.OrdinalIgnoreCase) |
| 1357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(full) |
| 1357 | if | 조건에 따라 분기합니다: if (!Path.GetExtension(full).Equals(".json",StringComparison.OrdinalIgnoreCase)) |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset은 .json 파일로 저장하세요.") |
| 1358 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset은 .json 파일로 저장하세요."); |
| 1359 | foreach | 컬렉션 요소를 순회합니다: foreach (var root in new[]{results.RootPath,offsets.RootPath,StateDirectory}) |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar) |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(root) |
| 1361 | local-declaration | 지역 변수를 선언합니다: var prefix=Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar)+Path.DirectorySeparatorChar; |
| 1361 | variable-initializer | 변수의 초기값을 지정합니다: prefix=Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar)+Path.DirectorySeparatorChar |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: full.StartsWith(prefix,StringComparison.OrdinalIgnoreCase) |
| 1362 | if | 조건에 따라 분기합니다: if (full.StartsWith(prefix,StringComparison.OrdinalIgnoreCase)) |
| 1363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset 휴대 파일은 기존 Recipe·측정·자동보관 폴더 밖에 저장하세요. 기존 파일을 덮어쓰지 않습니다.") |
| 1363 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset 휴대 파일은 기존 Recipe·측정·자동보관 폴더 밖에 저장하세요. 기존 파일을 덮어쓰지 않습니다."); |
| 1365 | return | 호출자에게 값 또는 제어를 반환합니다: return full; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireBundlePath"]
 N0["L1357 if"]
 M -->|포함| N0
 N1["L1359 foreach"]
 M -->|포함| N1
 N2["L1362 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L1368–1368

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1368–1368](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1368-L1368)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1368 | review.Stop | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.Stop() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Field` · L1369–1372

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1369–1372](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1369-L1372)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.UI.Menu.Menus.CManualInspectionBackend.Field(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| p | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |
| f | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |
| limits | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1370 | _shots.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.TryGetValue(string, out Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 1371 | CManualInspectionCoordinateBridge.EvaluateField | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:58 |
| 1372 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _shots.TryGetValue(p.OffsetKey, out var shot) |
| 1370 | conditional-expression | 조건에 따라 결과식을 선택합니다: _shots.TryGetValue(p.OffsetKey, out var shot) ? CManualInspectionCoordinateBridge.EvaluateField(shot, _baseline[p.OffsetKey], f, _parameters, limits) : new(false, "현재 가공 좌표에 없는 Shot입니다.") |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.EvaluateField(shot, _baseline[p.OffsetKey], f, _parameters, limits) |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false, "현재 가공 좌표에 없는 Shot입니다.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Parameters` · L1373–1380

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1373–1380](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1373-L1380)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CManualInspectionBackend.Parameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1375 | recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy(p => p.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>>.ToDictionary<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>, string, string>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>, string>, System.Func<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1375 | recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.GroupBy<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1375 | recipe.Parameters.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Where<Drilling.Common.Managers.ST_RECIPE_PARAMETER>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, bool>) |
| 1375 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1376 | g.Last | resolved | Drilling.Common.Managers.ST_RECIPE_PARAMETER System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Last<Drilling.Common.Managers.ST_RECIPE_PARAMETER>() |
| 1377 | settings.LoadSection(EN_SETTING_TAB.Option).Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.Concat<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>(System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| 1377 | settings.LoadSection | candidate | OverloadResolutionFailure |
| 1377 | settings.LoadSection | candidate | OverloadResolutionFailure |
| 1378 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy(p => p.Key, StringComparer.OrdinalIgnoreCase) |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)) |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(p.Key) |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy(p => p.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(g => g.Key, g => g.Last().Value, StringComparer.OrdinalIgnoreCase) |
| 1375 | local-declaration | 지역 변수를 선언합니다: var map = recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy(p => p.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(g => g.Key, g => g.Last().Value, StringComparer.OrdinalIgnoreCase); |
| 1375 | variable-initializer | 변수의 초기값을 지정합니다: map = recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy(p => p.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(g => g.Key, g => g.Last().Value, StringComparer.OrdinalIgnoreCase) |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Last() |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.LoadSection(EN_SETTING_TAB.Option).Concat(settings.LoadSection(EN_SETTING_TAB.Motor)) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.LoadSection(EN_SETTING_TAB.Option) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.LoadSection(EN_SETTING_TAB.Motor) |
| 1377 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in settings.LoadSection(EN_SETTING_TAB.Option).Concat(settings.LoadSection(EN_SETTING_TAB.Motor))) |
| 1378 | assignment | 값을 대상에 대입합니다: map[item.Key] = item.Value |
| 1378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(item.Key) |
| 1378 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(item.Key)) |
| 1379 | return | 호출자에게 값 또는 제어를 반환합니다: return map; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Parameters"]
 N0["L1377 foreach"]
 M -->|포함| N0
 N1["L1378 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunIdentity` · L1381–1386

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1381–1386](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1381-L1386)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.RunIdentity() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1383 | .Product | resolved | Drilling.Common.Product.CProductManager Drilling.Common.Managers.CManager.Product() · Drilling.Common/Managers/CManager.cs:341 |
| 1383 | .Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:326 |
| 1384 | CreateRunIdentity | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Product() |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station() |
| 1383 | local-declaration | 지역 변수를 선언합니다: var p = manager?.Product().Current; |
| 1383 | local-declaration | 지역 변수를 선언합니다: var c = manager?.Station().LastCompletedManualMof; |
| 1383 | variable-initializer | 변수의 초기값을 지정합니다: p = manager?.Product().Current |
| 1383 | variable-initializer | 변수의 초기값을 지정합니다: c = manager?.Station().LastCompletedManualMof |
| 1384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRunIdentity(_recipe!.Id, p?.ProductId, p?.GlassId, p?.RecipeId, p?.CreatedAt, c?.CompletedAt, c?.ShiftOffsetX, c?.ShiftOffsetY) |
| 1384 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateRunIdentity(_recipe!.Id, p?.ProductId, p?.GlassId, p?.RecipeId, p?.CreatedAt, c?.CompletedAt, c?.ShiftOffsetX, c?.ShiftOffsetY); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveCompletion` · L1387–1396

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1387–1396](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1387-L1396)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION? Completion, bool Ambiguous) Drilling.UI.Menu.Menus.CManualInspectionBackend.ResolveCompletion(string, string?, System.DateTimeOffset?, Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION? Completion, bool Ambiguous) |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| selectedRecipeId | string | None | False /  |
| productRecipeId | string? | None | False /  |
| createdAt | System.DateTimeOffset? | None | False /  |
| completion | Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1391 | productRecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1390 | if | 조건에 따라 분기합니다: if (completion is null &#124;&#124; createdAt is not null && completion.CompletedAt < createdAt) |
| 1390 | return | 호출자에게 값 또는 제어를 반환합니다: return (null, false); |
| 1391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: productRecipeId.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase) |
| 1391 | if | 조건에 따라 분기합니다: if (productRecipeId is not null && !productRecipeId.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase)) |
| 1394 | return | 호출자에게 값 또는 제어를 반환합니다: return (null, completion.ShiftOffsetX != 0 &#124;&#124; completion.ShiftOffsetY != 0); |
| 1395 | return | 호출자에게 값 또는 제어를 반환합니다: return (completion, false); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveCompletion"]
 N0["L1390 if"]
 M -->|포함| N0
 N1["L1391 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LegacyRunIdentity` · L1397–1401

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1397–1401](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1397-L1401)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.LegacyRunIdentity() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1399 | .Product | resolved | Drilling.Common.Product.CProductManager Drilling.Common.Managers.CManager.Product() · Drilling.Common/Managers/CManager.cs:341 |
| 1399 | .Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:326 |
| 1400 | Digest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Product() |
| 1399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station() |
| 1399 | local-declaration | 지역 변수를 선언합니다: var p = manager?.Product().Current; |
| 1399 | local-declaration | 지역 변수를 선언합니다: var c = manager?.Station().LastCompletedManualMof; |
| 1399 | variable-initializer | 변수의 초기값을 지정합니다: p = manager?.Product().Current |
| 1399 | variable-initializer | 변수의 초기값을 지정합니다: c = manager?.Station().LastCompletedManualMof |
| 1400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest($"{_recipe!.Id}&#124;{p?.ProductId}&#124;{p?.GlassId}&#124;{c?.CompletedAt:O}") |
| 1400 | return | 호출자에게 값 또는 제어를 반환합니다: return "NATIVE:" + Digest($"{_recipe!.Id}&#124;{p?.ProductId}&#124;{p?.GlassId}&#124;{c?.CompletedAt:O}"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateRunIdentity` · L1402–1409

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1402–1409](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1402-L1409)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.CreateRunIdentity(string, string?, string?, string?, System.DateTimeOffset?, System.DateTimeOffset?, double?, double?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | string | None | False /  |
| product | string? | None | False /  |
| glass | string? | None | False /  |
| productRecipe | string? | None | False /  |
| createdAt | System.DateTimeOffset? | None | False /  |
| completedAt | System.DateTimeOffset? | None | False /  |
| shiftX | double? | None | False /  |
| shiftY | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1407 | Digest | candidate | OverloadResolutionFailure |
| 1407 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string recipe, string? product, string? glass, string? productRecipe, string? CreatedAt, string? CompletedAt, double? shiftX, double? shiftY>>(<anonymous type: string recipe, string? product, string? glass, string? productRecipe, string? CreatedAt, string? CompletedAt, double? shiftX, double? shiftY>, System.Text.Json.JsonSerializerOptions?) |
| 1408 | .ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 1409 | .ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(JsonSerializer.Serialize(new { recipe, product, glass, productRecipe, CreatedAt = createdAt?.ToString("O", CultureInfo.InvariantCulture), CompletedAt = completedAt?.ToString("O", CultureInfo.InvariantCulture), shi… |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { recipe, product, glass, productRecipe, CreatedAt = createdAt?.ToString("O", CultureInfo.InvariantCulture), CompletedAt = completedAt?.ToString("O", CultureInfo.InvariantCulture), shiftX, sh… |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("O", CultureInfo.InvariantCulture) |
| 1409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("O", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Measurement` · L1410–1417

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1410–1417](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1410-L1417)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT Drilling.UI.Menu.Menus.CManualInspectionBackend.Measurement(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string, int, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, double, double, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| key | string | None | False /  |
| head | int | None | False /  |
| judge | string | None | False /  |
| design | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |
| stageX | double | None | False /  |
| stageY | double | None | False /  |
| stableRaw | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1413 | CScannerAxisTransform.Read(_parameters, Math.Max(1, head)).Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1256 |
| 1413 | CScannerAxisTransform.Read | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1285 |
| 1413 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1414 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 1414 | Digest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(_parameters, Math.Max(1, head)).Apply(stageX, stageY) |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(_parameters, Math.Max(1, head)) |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, head) |
| 1413 | local-declaration | 지역 변수를 선언합니다: var scanner = CScannerAxisTransform.Read(_parameters, Math.Max(1, head)).Apply(stageX, stageY); |
| 1413 | variable-initializer | 변수의 초기값을 지정합니다: scanner = CScannerAxisTransform.Read(_parameters, Math.Max(1, head)).Apply(stageX, stageY) |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(context.RunId + key + stableRaw) |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(judge, design.XUm, design.YUm, Digest(context.RunId + key + stableRaw), context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = stableRaw, ScannerErrorXUm = head > 0 ? scanner.X * 1000 : null, Scann… |
| 1414 | return | 호출자에게 값 또는 제어를 반환합니다: return new(judge, design.XUm, design.YUm, Digest(context.RunId + key + stableRaw), context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = stableRaw, ScannerErrorXUm = head > 0 ? scanner.X * 1000 : null, ScannerE |
| 1416 | assignment | 값을 대상에 대입합니다: RawData = stableRaw |
| 1416 | assignment | 값을 대상에 대입합니다: ScannerErrorXUm = head > 0 ? scanner.X * 1000 : null |
| 1416 | assignment | 값을 대상에 대입합니다: ScannerErrorYUm = head > 0 ? scanner.Y * 1000 : null |
| 1416 | conditional-expression | 조건에 따라 결과식을 선택합니다: head > 0 ? scanner.X * 1000 : null |
| 1416 | conditional-expression | 조건에 따라 결과식을 선택합니다: head > 0 ? scanner.Y * 1000 : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Signature` · L1418–1422

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1418–1422](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1418-L1422)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Signature(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1418 | Digest | candidate | OverloadResolutionFailure |
| 1418 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1419 | values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) && !p.Key.Contains("SECRET", StringComparison.OrdinalIgnoreCase) && !p.Key.Contains("TOKEN", StringComparison.OrdinalIgnoreCase)) .OrderBy(p =… | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Select<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>) |
| 1419 | values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) && !p.Key.Contains("SECRET", StringComparison.OrdinalIgnoreCase) && !p.Key.Contains("TOKEN", StringComparison.OrdinalIgnoreCase)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.OrderBy<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>, System.Collections.Generic.IComparer<string>?) |
| 1419 | values.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Where<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |
| 1419 | CReviewOffsetData.IsParameterKey | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.IsParameterKey(string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1139 |
| 1420 | p.Key.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1420 | p.Key.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1421 | p.Key.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(string.Join("\n", values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.Ordina… |
| 1418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnore… |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.IsParameterKey(p.Key) |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) && !p.Key.Co… |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) && !p.Key.Co… |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) && !p.Key.Co… |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Key.Contains("SECRET", StringComparison.OrdinalIgnoreCase) |
| 1421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Key.Contains("TOKEN", StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShiftSignature` · L1423–1423

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1423–1423](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1423-L1423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ShiftSignature() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1423 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"&#124;SHIFT:{_shiftX:R},{_shiftY:R}") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CoordinateSignature` · L1424–1424

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1424–1424](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1424-L1424)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.CoordinateSignature() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1424 | Signature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1424 | ShiftSignature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Signature(_parameters) |
| 1424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShiftSignature() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Digest` · L1425–1425

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1425–1425](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1425-L1425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Digest(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1425 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 1425 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(byte[]) |
| 1425 | Encoding.UTF8.GetBytes | resolved · 동적 구현 선택 가능 | byte[] System.Text.Encoding.GetBytes(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(text))) |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(Encoding.UTF8.GetBytes(text)) |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Encoding.UTF8.GetBytes(text) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DigestFile` · L1426–1426

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1426–1426](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1426-L1426)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.DigestFile(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1426 | System.IO.File.OpenRead | resolved | System.IO.FileStream System.IO.File.OpenRead(string) |
| 1426 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 1426 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(System.IO.Stream) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.OpenRead(path) |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(stream)) |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(stream) |
| 1426 | return | 호출자에게 값 또는 제어를 반환합니다: return Convert.ToHexString(SHA256.HashData(stream)); |
| 1426 | using-declaration | 정리할 자원을 선언합니다: using var stream = System.IO.File.OpenRead(path); |
| 1426 | variable-initializer | 변수의 초기값을 지정합니다: stream = System.IO.File.OpenRead(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Revision` · L1427–1428

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1427–1428](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1427-L1428)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Revision(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1427 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 1428 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(value.FilePath) |
| 1427 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrEmpty(value.FilePath) ? "INITIAL_ZERO" : Path.GetFullPath(value.FilePath) + (value.ContentSha256.Length > 0 ? "&#124;SHA256:" + value.ContentSha256 : "") |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(value.FilePath) |
| 1428 | conditional-expression | 조건에 따라 결과식을 선택합니다: value.ContentSha256.Length > 0 ? "&#124;SHA256:" + value.ContentSha256 : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Normalize` · L1429–1429

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1429–1429](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1429-L1429)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Normalize(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1429 | new | resolved | string.String(char[]?) |
| 1429 | value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant).ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 1429 | value.Where(char.IsLetterOrDigit).Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 1429 | value.Where | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Where<char>(System.Func<char, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant).ToArray()) |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant).ToArray() |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant) |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Where(char.IsLetterOrDigit) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SamePath` · L1430–1435

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1430–1435](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1430-L1435)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.SamePath(string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| left | string | None | False /  |
| right | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1432 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1432 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1433 | Path.GetFullPath(left).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1433 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 1433 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(left) |
| 1432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(right) |
| 1432 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(left)&#124;&#124;string.IsNullOrWhiteSpace(right)) |
| 1432 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(left).Equals(Path.GetFullPath(right),StringComparison.OrdinalIgnoreCase) |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(left) |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(right) |
| 1433 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.GetFullPath(left).Equals(Path.GetFullPath(right),StringComparison.OrdinalIgnoreCase); |
| 1433 | try | 예외 처리 범위입니다: try |
| 1434 | catch | 지정 예외를 처리합니다: catch (Exception error) when(error is ArgumentException or NotSupportedException or PathTooLongException) |
| 1434 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SamePath"]
 N0["L1432 if"]
 M -->|포함| N0
 N1["L1433 try"]
 M -->|포함| N1
 N2["L1434 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InferResultType` · L1436–1446

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1436–1446](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1436-L1446)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.InferResultType(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| file | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1438 | string.Join(" ",file.Rule,file.Origin,file.RunType,file.FilePath).ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1438 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1439 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1440 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1441 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1442 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1442 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1443 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1443 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1444 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1444 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" ",file.Rule,file.Origin,file.RunType,file.FilePath).ToUpperInvariant() |
| 1438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" ",file.Rule,file.Origin,file.RunType,file.FilePath) |
| 1438 | local-declaration | 지역 변수를 선언합니다: var evidence=string.Join(" ",file.Rule,file.Origin,file.RunType,file.FilePath).ToUpperInvariant(); |
| 1438 | variable-initializer | 변수의 초기값을 지정합니다: evidence=string.Join(" ",file.Rule,file.Origin,file.RunType,file.FilePath).ToUpperInvariant() |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("AUTO",StringComparison.Ordinal) |
| 1439 | if | 조건에 따라 분기합니다: if (evidence.Contains("AUTO",StringComparison.Ordinal)) |
| 1439 | return | 호출자에게 값 또는 제어를 반환합니다: return "AUTO"; |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("FINE",StringComparison.Ordinal) |
| 1440 | if | 조건에 따라 분기합니다: if (evidence.Contains("FINE",StringComparison.Ordinal)) |
| 1440 | return | 호출자에게 값 또는 제어를 반환합니다: return "FINE"; |
| 1441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ROUGH",StringComparison.Ordinal) |
| 1441 | if | 조건에 따라 분기합니다: if (evidence.Contains("ROUGH",StringComparison.Ordinal)) |
| 1441 | return | 호출자에게 값 또는 제어를 반환합니다: return "ROUGH"; |
| 1442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ONE_LINE",StringComparison.Ordinal) |
| 1442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ONE LINE",StringComparison.Ordinal) |
| 1442 | if | 조건에 따라 분기합니다: if (evidence.Contains("ONE_LINE",StringComparison.Ordinal)&#124;&#124;evidence.Contains("ONE LINE",StringComparison.Ordinal)) |
| 1442 | return | 호출자에게 값 또는 제어를 반환합니다: return "ONE_LINE"; |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ONE_SHOT",StringComparison.Ordinal) |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ONE SHOT",StringComparison.Ordinal) |
| 1443 | if | 조건에 따라 분기합니다: if (evidence.Contains("ONE_SHOT",StringComparison.Ordinal)&#124;&#124;evidence.Contains("ONE SHOT",StringComparison.Ordinal)) |
| 1443 | return | 호출자에게 값 또는 제어를 반환합니다: return "ONE_SHOT"; |
| 1444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ALL_SHOT",StringComparison.Ordinal) |
| 1444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ALL SHOT",StringComparison.Ordinal) |
| 1444 | if | 조건에 따라 분기합니다: if (evidence.Contains("ALL_SHOT",StringComparison.Ordinal)&#124;&#124;evidence.Contains("ALL SHOT",StringComparison.Ordinal)) |
| 1444 | return | 호출자에게 값 또는 제어를 반환합니다: return "ALL_SHOT"; |
| 1445 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InferResultType"]
 N0["L1439 if"]
 M -->|포함| N0
 N1["L1440 if"]
 M -->|포함| N1
 N2["L1441 if"]
 M -->|포함| N2
 N3["L1442 if"]
 M -->|포함| N3
 N4["L1443 if"]
 M -->|포함| N4
 N5["L1444 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetKey` · L1447–1447

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1447–1447](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1447-L1447)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.OffsetKey(int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int | None | False /  |
| shot | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Int` · L1448–1448

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1448–1448](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1448-L1448)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionBackend.Int(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| p | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1448 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(p[key], CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Number` · L1449–1450

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1449–1450](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1449-L1450)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionBackend.Number(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| p | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |
| fallback | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1450 | p.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1450 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1450 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.TryGetValue(key, out var value) |
| 1450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var n) |
| 1450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(n) |
| 1450 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.TryGetValue(key, out var value) && double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var n) && double.IsFinite(n) ? n : fallback |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AtomicText` · L1451–1456

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1451–1456](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1451-L1456)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.AtomicText(string, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| text | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1453 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1453 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1453 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 1453 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 1454 | System.IO.File.WriteAllText | resolved | void System.IO.File.WriteAllText(string, string?, System.Text.Encoding) |
| 1454 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |
| 1454 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 1455 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1455 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(path)!) |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 1453 | local-declaration | 지역 변수를 선언합니다: var tmp = path + "." + Guid.NewGuid().ToString("N") + ".tmp"; |
| 1453 | variable-initializer | 변수의 초기값을 지정합니다: tmp = path + "." + Guid.NewGuid().ToString("N") + ".tmp" |
| 1454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllText(tmp, text, new UTF8Encoding(false)) |
| 1454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(false) |
| 1454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(tmp, path, true) |
| 1454 | try | 예외 처리 범위입니다: try |
| 1455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(tmp) |
| 1455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(tmp) |
| 1455 | finally | 종료 정리 구간입니다: finally |
| 1455 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(tmp)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AtomicText"]
 N0["L1454 try"]
 M -->|포함| N0
 N1["L1455 finally"]
 N0 -->|포함| N1
 N2["L1455 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
