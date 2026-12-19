# Drilling.UI/Menu/Menus/CManualInspectionBackend.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 2f3dc364dd89a330589100ca3351d4e9b7a681845d8749cc9d7c963b64617cbc |
| 파일 분류 | code |
| 원본 크기/행 | 113,954 bytes / 1,497 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs) |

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
| CManualInspectionBackend | ClassDeclaration | 134–1497 | CManualInspectionBackend: IManualInspectionBackend |
| CachedResult | RecordDeclaration | 618–618 | CachedResult |
| SavedRead | RecordDeclaration | 767–767 | SavedRead |
| Reservation | RecordDeclaration | 1496–1496 | Reservation |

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
| LoadAsync | MethodDeclaration | L208–451 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Drilling.UI.Menu.Menus.CManualInspectionBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| BuildCellLayouts | MethodDeclaration | L458–486 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Menu.Menus.CManualInspectionBackend.BuildCellLayouts(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| RestoreLegacyInitializationMetadata | MethodDeclaration | L493–538 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.UI.Menu.Menus.CManualInspectionBackend.RestoreLegacyInitializationMetadata(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.CancellationToken) |
| LegacyStateReason | MethodDeclaration | L540–583 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.LegacyStateReason(string, System.DateTimeOffset?, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Threading.CancellationToken) |
| ReadResult | MethodDeclaration | L585–600 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadResult(string, System.Threading.CancellationToken) |
| ObservationFingerprint | MethodDeclaration | L602–611 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ObservationFingerprint(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA?, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, string) |
| FileStamp | MethodDeclaration | L613–617 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.FileStamp(string) |
| EnsureCurrentAsync | MethodDeclaration | L620–644 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ReadRecipesOffUiAsync | MethodDeclaration | L646–647 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadRecipesOffUiAsync(System.Threading.CancellationToken) |
| ReadLatestOffsetOffUiAsync | MethodDeclaration | L649–650 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadLatestOffsetOffUiAsync(string, System.Threading.CancellationToken) |
| ReadSavedOffsetSnapshotAsync | MethodDeclaration | L652–654 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ExportFinalOffsetBundleAsync | MethodDeclaration | L656–664 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.CManualInspectionBackend.ExportFinalOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| ExportCurrentOffsetCsvAsync | MethodDeclaration | L668–703 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Drilling.UI.Menu.Menus.CManualInspectionBackend.ExportCurrentOffsetCsvAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken, bool) |
| RequireOffsetCsvExportPath | MethodDeclaration | L705–730 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.RequireOffsetCsvExportPath(string, string, bool) |
| IsInsidePath | MethodDeclaration | L732–737 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsInsidePath(string, string) |
| FindGitAncestor | MethodDeclaration | L738–743 | string? Drilling.UI.Menu.Menus.CManualInspectionBackend.FindGitAncestor(string) |
| IsRecipeConfigurationPath | MethodDeclaration | L744–750 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsRecipeConfigurationPath(string) |
| FindRecipeOffsetDirectory | MethodDeclaration | L751–757 | string? Drilling.UI.Menu.Menus.CManualInspectionBackend.FindRecipeOffsetDirectory(string) |
| AssertNoLinkedCsvPath | MethodDeclaration | L758–765 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.AssertNoLinkedCsvPath(string) |
| ReadSavedState | MethodDeclaration | L769–860 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionBackend.SavedRead> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadSavedState(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken, bool) |
| SavedSnapshot | MethodDeclaration | L862–867 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot Drilling.UI.Menu.Menus.CManualInspectionBackend.SavedSnapshot(Drilling.UI.Menu.Menus.CManualInspectionSource, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| ReadCurrentPositionAsync | MethodDeclaration | L869–889 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadCurrentPositionAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| FindPositionTargets | MethodDeclaration | L891–896 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.FindPositionTargets(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double, double) |
| ExecutePointAsync | MethodDeclaration | L898–928 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L930–932 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L934–937 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L939–986 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| CreateSingleFlyingRequest | MethodDeclaration | L988–998 | Drilling.Common.Review.ST_FINE_REVIEW_REQUEST Drilling.UI.Menu.Menus.CManualInspectionBackend.CreateSingleFlyingRequest(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_FINE_REVIEW_LINE, Drilling.Common.Review.ST_FINE_REVIEW_CONTEXT) |
| SaveAsync | MethodDeclaration | L1000–1003 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| SaveCumulativeAsync | MethodDeclaration | L1005–1008 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.SaveCumulativeAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| SaveCoreAsync | MethodDeclaration | L1010–1099 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.SaveCoreAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| BuildWorkingRows | MethodDeclaration | L1101–1143 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.UI.Menu.Menus.CManualInspectionBackend.BuildWorkingRows(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool) |
| SourceWithSaveState | MethodDeclaration | L1145–1180 | Drilling.UI.Menu.Menus.CManualInspectionSource Drilling.UI.Menu.Menus.CManualInspectionBackend.SourceWithSaveState(Drilling.UI.Menu.Menus.CManualInspectionSource, string) |
| ReadKeys | LocalFunctionStatement | L1154–1163 | System.Collections.Generic.HashSet<string>? ReadKeys(string) |
| ExportOffsetBundleAsync | MethodDeclaration | L1187–1251 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionBackend.ExportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, bool, System.Threading.CancellationToken) |
| ImportOffsetBundleAsync | MethodDeclaration | L1257–1313 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| ImportOffsetCsvAsync | MethodDeclaration | L1315–1363 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportOffsetCsvAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| ValidateWorkingValues | MethodDeclaration | L1365–1374 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.ValidateWorkingValues(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| WrittenRow | MethodDeclaration | L1376–1380 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.UI.Menu.Menus.CManualInspectionBackend.WrittenRow(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| Written | LocalFunctionStatement | L1378–1378 | double Written(double) |
| RequireBundlePath | MethodDeclaration | L1382–1394 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.RequireBundlePath(string) |
| Stop | MethodDeclaration | L1396–1396 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.Stop() |
| Field | MethodDeclaration | L1397–1400 | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.UI.Menu.Menus.CManualInspectionBackend.Field(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) |
| Parameters | MethodDeclaration | L1401–1408 | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CManualInspectionBackend.Parameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) |
| RunIdentity | MethodDeclaration | L1409–1414 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.RunIdentity() |
| ResolveCompletion | MethodDeclaration | L1415–1428 | (Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION? Completion, bool Ambiguous) Drilling.UI.Menu.Menus.CManualInspectionBackend.ResolveCompletion(string, string?, System.DateTimeOffset?, Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION?) |
| LegacyRunIdentity | MethodDeclaration | L1429–1433 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.LegacyRunIdentity() |
| CreateRunIdentity | MethodDeclaration | L1434–1441 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.CreateRunIdentity(string, string?, string?, string?, System.DateTimeOffset?, System.DateTimeOffset?, double?, double?) |
| Measurement | MethodDeclaration | L1442–1449 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT Drilling.UI.Menu.Menus.CManualInspectionBackend.Measurement(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string, int, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, double, double, string) |
| Signature | MethodDeclaration | L1450–1454 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Signature(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ShiftSignature | MethodDeclaration | L1455–1455 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ShiftSignature() |
| CoordinateSignature | MethodDeclaration | L1456–1456 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.CoordinateSignature() |
| Digest | MethodDeclaration | L1457–1457 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Digest(string) |
| DigestFile | MethodDeclaration | L1458–1458 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.DigestFile(string) |
| Revision | MethodDeclaration | L1459–1460 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Revision(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| Normalize | MethodDeclaration | L1461–1468 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.Normalize(string) |
| SamePath | MethodDeclaration | L1469–1474 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.SamePath(string, string) |
| InferResultType | MethodDeclaration | L1475–1485 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.InferResultType(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) |
| OffsetKey | MethodDeclaration | L1486–1486 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.OffsetKey(int, int) |
| Int | MethodDeclaration | L1487–1487 | int Drilling.UI.Menu.Menus.CManualInspectionBackend.Int(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| Number | MethodDeclaration | L1488–1489 | double Drilling.UI.Menu.Menus.CManualInspectionBackend.Number(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, double) |
| AtomicText | MethodDeclaration | L1490–1495 | void Drilling.UI.Menu.Menus.CManualInspectionBackend.AtomicText(string, string) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `IsSimulation` · L24–24

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.IManualInspectionBackend.IsSimulation |
| 접근/수식자 | Public /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSimulation` · L24–24

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.IManualInspectionBackend.IsSimulation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L25–25

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.IManualInspectionBackend.StateDirectory |
| 접근/수식자 | Public /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StateDirectory` · L25–25

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.IManualInspectionBackend.StateDirectory.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSavedValues` · L26–26

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L26-L26)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Drilling.UI.Menu.Menus.IManualInspectionBackend.ConsumedMeasurements |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WatchRoots` · L28–28

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Menu.Menus.IManualInspectionBackend.WatchRoots |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedInitializedOffsetKeys` · L29–29

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L29-L29)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L30-L30)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:31–32](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L31-L32)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:33–34](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L33-L34)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:35–36](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L35-L36)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.IManualInspectionBackend.ImportedOffsetDescription |
| 접근/수식자 | Public /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L38–38

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L38-L38)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:39–40](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L39-L40)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.IManualInspectionBackend.GuardOperation() |
| 접근/수식자 | Public /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L42–43

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:42–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L42-L43)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:44–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L44-L45)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:46–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L46-L52)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:53–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L53-L60)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:61–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L61-L63)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:64–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L64-L69)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:70–72](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L70-L72)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:73–75](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L73-L75)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.IManualInspectionBackend.Stop() |
| 접근/수식자 | Public /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:687:InterfaceDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReadOnly` · L85–85

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.ReadOnly |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReadOnly` · L85–85

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.ReadOnly.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReadOnly` · L85–85

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L85-L85)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L87-L87)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionSource.AppliedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AppliedOffsetKeys` · L87–87

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L87-L87)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:88–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L88-L89)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> Drilling.UI.Menu.Menus.CManualInspectionSource.ImportedResults.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ImportedResults` · L88–88

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L88-L88)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Drilling.UI.Menu.Menus.CManualInspectionSource.RecentResults |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RecentResults` · L90–90

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Drilling.UI.Menu.Menus.CManualInspectionSource.RecentResults.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RecentResults` · L90–90

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L90-L90)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ObservationFingerprint |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ObservationFingerprint` · L91–91

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ObservationFingerprint.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ObservationFingerprint` · L91–91

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L91-L91)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Menu.Menus.CManualInspectionSource.CellLayouts |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellLayouts` · L92–92

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> Drilling.UI.Menu.Menus.CManualInspectionSource.CellLayouts.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CellLayouts` · L92–92

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L92-L92)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassWidthMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_GlassWidthMm` · L93–93

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassWidthMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_GlassWidthMm` · L93–93

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L93-L93)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassHeightMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_GlassHeightMm` · L94–94

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.GlassHeightMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_GlassHeightMm` · L94–94

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L94-L94)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L96-L96)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationCellNos.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializationCellNos` · L96–96

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L96-L96)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L98-L98)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionSource.InitializationOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializationOffsetKeys` · L98–98

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L98-L98)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L100-L100)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionSource.HasExplicitMeasurementState.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_HasExplicitMeasurementState` · L100–100

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L100-L100)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L102-L102)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string>? Drilling.UI.Menu.Menus.CManualInspectionSource.StoredInitializedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_StoredInitializedOffsetKeys` · L102–102

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L102-L102)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetXmm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShiftOffsetXmm` · L103–103

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetXmm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ShiftOffsetXmm` · L103–103

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L103-L103)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetYmm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShiftOffsetYmm` · L104–104

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionSource.ShiftOffsetYmm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ShiftOffsetYmm` · L104–104

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L104-L104)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionSource.SavedOffsets |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SavedOffsets` · L105–105

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Drilling.UI.Menu.Menus.CManualInspectionSource.SavedOffsets.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SavedOffsets` · L105–105

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L105-L105)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L107-L107)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionSource.ResultType.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ResultType` · L107–107

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L107-L107)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionSource.ResultLineCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultLineCount` · L108–108

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionSource.ResultLineCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:5069:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ResultLineCount` · L108–108

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L108-L108)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L140-L140)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_RECIPE_DEFINITION? Drilling.UI.Menu.Menus.CManualInspectionBackend._recipe |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Managers.ST_RECIPE_DEFINITION? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_latest` · L141–141

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L141-L141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? Drilling.UI.Menu.Menus.CManualInspectionBackend._latest |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_parameters` · L142–142

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L142-L142)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L143-L143)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L144-L144)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L145-L145)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L146-L146)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L147-L147)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L148-L148)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L149-L149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceSimulation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sourceStageSimulation` · L150–150

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L150-L150)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceStageSimulation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sourceVisionSimulation` · L151–151

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L151-L151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._sourceVisionSimulation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_shiftX` · L152–152

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L152-L152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionBackend._shiftX |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_shiftY` · L152–152

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L152-L152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CManualInspectionBackend._shiftY |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_legacyInitializationRevision` · L153–153

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L153-L153)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L154-L154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend._legacyInitializationConfirmed |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSavedValues` · L155–155

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L155-L155)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L155-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionBackend.LastSavedValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LastSavedValues` · L155–155

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L155-L155)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L156-L156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ConsumedMeasurements |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ConsumedMeasurements` · L156–156

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L156-L156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Drilling.UI.Menu.Menus.CManualInspectionBackend.ConsumedMeasurements.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ConsumedMeasurements` · L156–156

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L156-L156)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:157–164](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L157-L164)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionBackend.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSimulation` · L159–163

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:159–163](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L159-L163)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L165-L165)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:166–167](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L166-L167)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L168-L168)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L168-L168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedInitializedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ImportedInitializedOffsetKeys` · L168–168

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L168-L168)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L169-L169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedOffsetDescription |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ImportedOffsetDescription` · L169–169

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L169-L169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionBackend.ImportedOffsetDescription.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ImportedOffsetDescription` · L169–169

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L169-L169)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:171–186](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L171-L186)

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
| 178 | interfaces.GetInterfaceList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_DATA> Drilling.Common.Interface.CInterfaceManager.GetInterfaceList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:496 |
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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:180–184](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L180-L184)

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
| 182 | interfaces.GetInterfaceCommunicationList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS> Drilling.Common.Interface.CInterfaceManager.GetInterfaceCommunicationList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:526 |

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:188–193](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L188-L193)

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

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:195–206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L195-L206)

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

### MethodDeclaration `LoadAsync` · L208–451

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:208–451](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L208-L451)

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
| 229 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>(System.Func<System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>?>, System.Threading.CancellationToken) |
| 229 | RestoreLegacyInitializationMetadata | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 230 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 232 | CReviewOffsetData.RemoveFromParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.RemoveFromParameters(System.Collections.Generic.IDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1207 |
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
| 249 | results.ListCorrectionResults | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> Drilling.Common.Review.CReviewResultFileBase.ListCorrectionResults(System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4382 |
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
| 299 | Task.Run | candidate | OverloadResolutionFailure |
| 301 | beamNos.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, Drilling.Common.Review.ST_REVIEW_PLAN>(System.Func<int, int>, System.Func<int, Drilling.Common.Review.ST_REVIEW_PLAN>) |
| 301 | review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 302 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 302 | CReviewOffsetData.WithOffsets | resolved | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.WithOffsets(System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1232 |
| 303 | process.Shots.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ToDictionary<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 303 | OffsetKey | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 304 | _latest.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 304 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 305 | new Dictionary<string, ST_REVIEW_RESULT_FILE_ROW> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 306 | new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 312 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 313 | fileRows.TryAdd | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryAdd(string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 313 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 314 | new | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION.ST_MANUAL_IMPORTED_OBSERVATION(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, string, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:21 |
| 319 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 319 | plans.Values.SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN>.SelectMany<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>) |
| 321 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>>, System.Collections.Generic.IEqualityComparer<string>?) |
| 330 | new ST_MANUAL_CONTEXT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.ST_MANUAL_CONTEXT(string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13 |
| 330 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 330 | CoordinateSignature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 333 | new List<ST_MANUAL_POINT> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.List(int) |
| 334 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(int, System.Collections.Generic.IEqualityComparer<string>?) |
| 335 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 336 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 337 | new Dictionary<string, CManualInspectionImportedResult> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 338 | new Dictionary<string, ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Dictionary(int, System.Collections.Generic.IEqualityComparer<string>?) |
| 339 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(int, System.Collections.Generic.IEqualityComparer<string>?) |
| 340 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 345 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 347 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 348 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 350 | fileRows.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>(string) |
| 354 | Math.Abs | resolved | double System.Math.Abs(double) |
| 355 | Math.Abs | resolved | double System.Math.Abs(double) |
| 356 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 357 | matched.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 360 | requestedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 361 | baselineByRow.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 362 | new ST_MANUAL_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 363 | Math.Max | resolved | int System.Math.Max(int, int) |
| 363 | Math.Max | resolved | int System.Math.Max(int, int) |
| 368 | CManualInspectionCoordinateBridge.FromFile | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37 |
| 368 | Math.Max | resolved | int System.Math.Max(int, int) |
| 369 | appliedKeys.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 371 | emptyOffsetKeys.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 372 | observations.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.TryGetValue(string, out Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION) |
| 373 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 376 | CManualInspectionCoordinateBridge.FromStage | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromStage(double, double, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:27 |
| 376 | Math.Max | resolved | int System.Math.Max(int, int) |
| 377 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 378 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 391 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 403 | points.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Add(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 407 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 408 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 411 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 414 | Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where(x => x > 0).ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 414 | Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Where<double>(System.Func<double, bool>) |
| 414 | Enumerable.Range(1, 8).Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<int>.Select<int, double>(System.Func<int, double>) |
| 414 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 414 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 415 | new ST_MANUAL_LIMITS | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 415 | widths.DefaultIfEmpty(110).Min | resolved | double System.Collections.Generic.IEnumerable<double>.Min() |
| 415 | widths.DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 417 | new List<KeyValuePair<string, string>> | resolved | System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>>.List() |
| 418 | new Dictionary<string, bool> | resolved | System.Collections.Generic.Dictionary<string, bool>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 419 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 419 | Digest | candidate | OverloadResolutionFailure |
| 420 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 420 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string) |
| 422 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 423 | JsonSerializer.Deserialize<Reservation> | resolved | Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation>(string, System.Text.Json.JsonSerializerOptions?) |
| 423 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 424 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 426 | appliedSources.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, bool>.TryGetValue(string, out bool) |
| 427 | offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 428 | consumed.Add | resolved | void System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>>.Add(System.Collections.Generic.KeyValuePair<string, string>) |
| 428 | new | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 430 | consumed.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>>.AsReadOnly() |
| 431 | LegacyStateReason | candidate | OverloadResolutionFailure |
| 432 | new CManualInspectionSource | candidate | OverloadResolutionFailure |
| 432 | new ReadOnlyDictionary<string, ST_MANUAL_OFFSET> | candidate | OverloadResolutionFailure |
| 436 | Mode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 436 | Mode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 436 | Mode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 436 | Mode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 442 | BuildCellLayouts | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 442 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 442 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 443 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 443 | ObservationFingerprint | candidate | OverloadResolutionFailure |
| 445 | Math.Max | resolved | int System.Math.Max(int, int) |
| 446 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot> System.Threading.Tasks.Task.Run<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot>(System.Func<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot>, System.Threading.CancellationToken) |
| 446 | SavedSnapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 449 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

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
| 229 | assignment | 값을 대상에 대입합니다: _latest = await Task.Run(() => RestoreLegacyInitializationMetadata(_latest, token), token) |
| 229 | await | 비동기 완료를 기다립니다: await Task.Run(() => RestoreLegacyInitializationMetadata(_latest, token), token) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => RestoreLegacyInitializationMetadata(_latest, token), token) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreLegacyInitializationMetadata(_latest, token) |
| 230 | assignment | 값을 대상에 대입합니다: ImportedInitializedOffsetKeys = new HashSet<string>(StringComparer.Ordinal) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 231 | assignment | 값을 대상에 대입합니다: ImportedOffsetDescription = "" |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.RemoveFromParameters(_parameters) |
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
| 299 | await | 비동기 완료를 기다립니다: await Task.Run(() => { var plans = beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)); var process = CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(_parameters, _latest)); var sho |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { var plans = beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)); var process = CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(_parameters, _latest)); var… |
| 299 | local-declaration | 지역 변수를 선언합니다: var loaded = await Task.Run(() => { var plans = beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)); var process = CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(_parameters, _late |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: loaded = await Task.Run(() => { var plans = beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)); var process = CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(_parameters, _latest)) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.CreateAllPlan(_recipe, b, _shiftX, _shiftY) |
| 301 | local-declaration | 지역 변수를 선언합니다: var plans = beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)); |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: plans = beamNos.ToDictionary(b => b, b => review.CreateAllPlan(_recipe, b, _shiftX, _shiftY)) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(_parameters, _latest)) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.WithOffsets(_parameters, _latest) |
| 302 | local-declaration | 지역 변수를 선언합니다: var process = CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(_parameters, _latest)); |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: process = CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(_parameters, _latest)) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: process.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetKey(s.CellNo, s.CellShotNo) |
| 303 | local-declaration | 지역 변수를 선언합니다: var shots = process.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal); |
| 303 | variable-initializer | 변수의 초기값을 지정합니다: shots = process.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _latest.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}", StringComparer.OrdinalIgnoreCase) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 304 | local-declaration | 지역 변수를 선언합니다: var baselineByRow = _latest.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}", StringComparer.OrdinalIgnoreCase); |
| 304 | variable-initializer | 변수의 초기값을 지정합니다: baselineByRow = _latest.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}", StringComparer.OrdinalIgnoreCase) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_REVIEW_RESULT_FILE_ROW>(StringComparer.OrdinalIgnoreCase) |
| 305 | local-declaration | 지역 변수를 선언합니다: var fileRows = new Dictionary<string, ST_REVIEW_RESULT_FILE_ROW>(StringComparer.OrdinalIgnoreCase); |
| 305 | variable-initializer | 변수의 초기값을 지정합니다: fileRows = new Dictionary<string, ST_REVIEW_RESULT_FILE_ROW>(StringComparer.OrdinalIgnoreCase) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(StringComparer.OrdinalIgnoreCase) |
| 306 | local-declaration | 지역 변수를 선언합니다: var observations = new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(StringComparer.OrdinalIgnoreCase); |
| 306 | variable-initializer | 변수의 초기값을 지정합니다: observations = new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(StringComparer.OrdinalIgnoreCase) |
| 307 | if | 조건에 따라 분기합니다: if (file is not null) |
| 309 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in file.Rows) |
| 311 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.BeamNo > 0 ? row.BeamNo : file.BeamNo |
| 311 | local-declaration | 지역 변수를 선언합니다: var beam = row.BeamNo > 0 ? row.BeamNo : file.BeamNo; |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: beam = row.BeamNo > 0 ? row.BeamNo : file.BeamNo |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotName) |
| 312 | local-declaration | 지역 변수를 선언합니다: var key = $"{row.CellNo}:{Normalize(row.ShotName)}:B{beam}"; |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: key = $"{row.CellNo}:{Normalize(row.ShotName)}:B{beam}" |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fileRows.TryAdd(key, row) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"동일 Cell/Shot/Beam 결과가 중복됐습니다: {key}") |
| 313 | if | 조건에 따라 분기합니다: if (!fileRows.TryAdd(key, row)) |
| 313 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"동일 Cell/Shot/Beam 결과가 중복됐습니다: {key}"); |
| 314 | assignment | 값을 대상에 대입합니다: observations[key] = new(row, file.FilePath, file.RunType.Length > 0 ? file.RunType : "직접 연 결과") |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(row, file.FilePath, file.RunType.Length > 0 ? file.RunType : "직접 연 결과") |
| 314 | conditional-expression | 조건에 따라 결과식을 선택합니다: file.RunType.Length > 0 ? file.RunType : "직접 연 결과" |
| 317 | else | 앞 조건이 거짓인 경로입니다: else |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(currentFrame, external, plans.Values.SelectMany(p => p.Points)) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plans.Values.SelectMany(p => p.Points) |
| 319 | local-declaration | 지역 변수를 선언합니다: var projection = CManualInspectionResultProjection.Merge(currentFrame, external, plans.Values.SelectMany(p => p.Points)); |
| 319 | variable-initializer | 변수의 초기값을 지정합니다: projection = CManualInspectionResultProjection.Merge(currentFrame, external, plans.Values.SelectMany(p => p.Points)) |
| 320 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: rejectedFiles += projection.RejectedFileCount |
| 321 | assignment | 값을 대상에 대입합니다: observations = new(projection.Rows, StringComparer.OrdinalIgnoreCase) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(projection.Rows, StringComparer.OrdinalIgnoreCase) |
| 322 | assignment | 값을 대상에 대입합니다: fileRows[pair.Key] = pair.Value.Row |
| 322 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in observations) |
| 323 | assignment | 값을 대상에 대입합니다: rejectedRows = projection.RejectedRowCount |
| 329 | local-declaration | 지역 변수를 선언합니다: var lineage = true; |
| 329 | variable-initializer | 변수의 초기값을 지정합니다: lineage = true |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(_latest) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CoordinateSignature() |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_CONTEXT(_recipe.Id, capturedRun, Revision(_latest), CoordinateSignature()) { LineageValid = lineage, SourceResultPath = file?.FilePath ?? "" } |
| 330 | local-declaration | 지역 변수를 선언합니다: var context = new ST_MANUAL_CONTEXT(_recipe.Id, capturedRun, Revision(_latest), CoordinateSignature()) { LineageValid = lineage, SourceResultPath = file?.FilePath ?? "" }; |
| 330 | variable-initializer | 변수의 초기값을 지정합니다: context = new ST_MANUAL_CONTEXT(_recipe.Id, capturedRun, Revision(_latest), CoordinateSignature()) { LineageValid = lineage, SourceResultPath = file?.FilePath ?? "" } |
| 331 | assignment | 값을 대상에 대입합니다: LineageValid = lineage |
| 331 | assignment | 값을 대상에 대입합니다: SourceResultPath = file?.FilePath ?? "" |
| 332 | local-declaration | 지역 변수를 선언합니다: var capacity = requestedKeys?.Count ?? plans[defaultBeam].Points.Count; |
| 332 | variable-initializer | 변수의 초기값을 지정합니다: capacity = requestedKeys?.Count ?? plans[defaultBeam].Points.Count |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_MANUAL_POINT>(capacity) |
| 333 | local-declaration | 지역 변수를 선언합니다: var points = new List<ST_MANUAL_POINT>(capacity); |
| 333 | variable-initializer | 변수의 초기값을 지정합니다: points = new List<ST_MANUAL_POINT>(capacity) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET>(capacity, StringComparer.Ordinal) |
| 334 | local-declaration | 지역 변수를 선언합니다: var bases = new Dictionary<string, ST_MANUAL_OFFSET>(capacity, StringComparer.Ordinal); |
| 334 | variable-initializer | 변수의 초기값을 지정합니다: bases = new Dictionary<string, ST_MANUAL_OFFSET>(capacity, StringComparer.Ordinal) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 335 | local-declaration | 지역 변수를 선언합니다: var appliedKeys = new HashSet<string>(StringComparer.Ordinal); |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: appliedKeys = new HashSet<string>(StringComparer.Ordinal) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 336 | local-declaration | 지역 변수를 선언합니다: var emptyOffsetKeys = new HashSet<string>(StringComparer.Ordinal); |
| 336 | variable-initializer | 변수의 초기값을 지정합니다: emptyOffsetKeys = new HashSet<string>(StringComparer.Ordinal) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |
| 337 | local-declaration | 지역 변수를 선언합니다: var imported = new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal); |
| 337 | variable-initializer | 변수의 초기값을 지정합니다: imported = new Dictionary<string, CManualInspectionImportedResult>(StringComparer.Ordinal) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_REVIEW_PLAN_POINT>(capacity, StringComparer.Ordinal) |
| 338 | local-declaration | 지역 변수를 선언합니다: var targets = new Dictionary<string, ST_REVIEW_PLAN_POINT>(capacity, StringComparer.Ordinal); |
| 338 | variable-initializer | 변수의 초기값을 지정합니다: targets = new Dictionary<string, ST_REVIEW_PLAN_POINT>(capacity, StringComparer.Ordinal) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET>(capacity, StringComparer.Ordinal) |
| 339 | local-declaration | 지역 변수를 선언합니다: var baseline = new Dictionary<string, ST_MANUAL_OFFSET>(capacity, StringComparer.Ordinal); |
| 339 | variable-initializer | 변수의 초기값을 지정합니다: baseline = new Dictionary<string, ST_MANUAL_OFFSET>(capacity, StringComparer.Ordinal) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 340 | local-declaration | 지역 변수를 선언합니다: var matched = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 340 | variable-initializer | 변수의 초기값을 지정합니다: matched = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 341 | foreach | 컬렉션 요소를 순회합니다: foreach (var beam in beamNos) |
| 343 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in plans[beam].Points) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(target.ShotNo, target.PixelCountX) |
| 347 | local-declaration | 지역 변수를 선언합니다: var matrix = CReviewShotNameFormatter.ToMatrixName(target.ShotNo, target.PixelCountX); |
| 347 | variable-initializer | 변수의 초기값을 지정합니다: matrix = CReviewShotNameFormatter.ToMatrixName(target.ShotNo, target.PixelCountX) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(matrix) |
| 348 | local-declaration | 지역 변수를 선언합니다: var matrixKey = $"{target.CellNo}:{Normalize(matrix)}"; |
| 348 | variable-initializer | 변수의 초기값을 지정합니다: matrixKey = $"{target.CellNo}:{Normalize(matrix)}" |
| 349 | conditional-expression | 조건에 따라 결과식을 선택합니다: fileRows.Count == 0 ? "" : $"{matrixKey}:B{beam}" |
| 349 | local-declaration | 지역 변수를 선언합니다: var rowKey = fileRows.Count == 0 ? "" : $"{matrixKey}:B{beam}"; |
| 349 | variable-initializer | 변수의 초기값을 지정합니다: rowKey = fileRows.Count == 0 ? "" : $"{matrixKey}:B{beam}" |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fileRows.GetValueOrDefault(rowKey) |
| 350 | conditional-expression | 조건에 따라 결과식을 선택합니다: fileRows.Count == 0 ? null : fileRows.GetValueOrDefault(rowKey) |
| 350 | local-declaration | 지역 변수를 선언합니다: var row = fileRows.Count == 0 ? null : fileRows.GetValueOrDefault(rowKey); |
| 350 | variable-initializer | 변수의 초기값을 지정합니다: row = fileRows.Count == 0 ? null : fileRows.GetValueOrDefault(rowKey) |
| 351 | continue | 다음 반복으로 진행합니다: continue; |
| 351 | if | 조건에 따라 분기합니다: if (beam != defaultBeam && row is null && requestedKeys is null) |
| 352 | if | 조건에 따라 분기합니다: if (row is not null) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(row.DesignX.Value - target.DesignX) |
| 354 | if | 조건에 따라 분기합니다: if (row.HeadNo != target.HeadNo &#124;&#124; (row.DesignX.HasValue && Math.Abs(row.DesignX.Value - target.DesignX) > .000001) &#124;&#124; (row.DesignY.HasValue && Math.Abs(row.DesignY.Value - target.DesignY) > .000001)) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(row.DesignY.Value - target.DesignY) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{rowKey}: 결과의 Head/설계 좌표와 현재 Recipe가 다릅니다.") |
| 356 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{rowKey}: 결과의 Head/설계 좌표와 현재 Recipe가 다릅니다."); |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: matched.Add(rowKey) |
| 359 | local-declaration | 지역 변수를 선언합니다: var key = $"C{target.CellNo}/H{target.HeadNo}/S{target.ShotNo}/B{beam}"; |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: key = $"C{target.CellNo}/H{target.HeadNo}/S{target.ShotNo}/B{beam}" |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedKeys.Contains(key) |
| 360 | continue | 다음 반복으로 진행합니다: continue; |
| 360 | if | 조건에 따라 분기합니다: if (requestedKeys is not null && !requestedKeys.Contains(key)) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: baselineByRow.TryGetValue(matrixKey, out var offset) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_POINT(key, target.CellNo, target.HeadNo, target.ShotNo, beam, target.DesignX, target.DesignY) { Row = (target.ShotNo - 1) / Math.Max(1, target.PixelCountX), Column = (target.ShotNo - 1) % Math.Max(1, target… |
| 362 | local-declaration | 지역 변수를 선언합니다: var p = new ST_MANUAL_POINT(key, target.CellNo, target.HeadNo, target.ShotNo, beam, target.DesignX, target.DesignY) { Row = (target.ShotNo - 1) / Math.Max(1, target.PixelCountX), Column = (target.ShotNo - 1) % Math.Max(1, target.P |
| 362 | variable-initializer | 변수의 초기값을 지정합니다: p = new ST_MANUAL_POINT(key, target.CellNo, target.HeadNo, target.ShotNo, beam, target.DesignX, target.DesignY) { Row = (target.ShotNo - 1) / Math.Max(1, target.PixelCountX), Column = (target.ShotNo - 1) % Math.Max(1, target.Pixel |
| 363 | assignment | 값을 대상에 대입합니다: Row = (target.ShotNo - 1) / Math.Max(1, target.PixelCountX) |
| 363 | assignment | 값을 대상에 대입합니다: Column = (target.ShotNo - 1) % Math.Max(1, target.PixelCountX) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, target.PixelCountX) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, target.PixelCountX) |
| 364 | assignment | 값을 대상에 대입합니다: Masked = !target.Use &#124;&#124; target.HeadNo <= 0 &#124;&#124; target.ExclusionReason.Length > 0 |
| 365 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence = offset is { IsMeasurementOffsetInitialized: false } && (offset.IsDesignCoordinate &#124;&#124; target.HeadNo is >= 1 and <= 8) |
| 367 | conditional-expression | 조건에 따라 결과식을 선택합니다: offset is not null ? CManualInspectionCoordinateBridge.FromFile(offset, _parameters, Math.Max(1, target.HeadNo)) : ST_MANUAL_OFFSET.Zero |
| 367 | local-declaration | 지역 변수를 선언합니다: var basis = offset is not null ? CManualInspectionCoordinateBridge.FromFile(offset, _parameters, Math.Max(1, target.HeadNo)) : ST_MANUAL_OFFSET.Zero; |
| 367 | variable-initializer | 변수의 초기값을 지정합니다: basis = offset is not null ? CManualInspectionCoordinateBridge.FromFile(offset, _parameters, Math.Max(1, target.HeadNo)) : ST_MANUAL_OFFSET.Zero |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(offset, _parameters, Math.Max(1, target.HeadNo)) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, target.HeadNo) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: appliedKeys.Add(key) |
| 369 | if | 조건에 따라 분기합니다: if (offset is not null) |
| 370 | local-declaration | 지역 변수를 선언합니다: var offsetKey = p.OffsetKey; |
| 370 | variable-initializer | 변수의 초기값을 지정합니다: offsetKey = p.OffsetKey |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: emptyOffsetKeys.Add(offsetKey) |
| 371 | if | 조건에 따라 분기합니다: if (offset is null &#124;&#124; offset.IsMeasurementOffsetInitialized) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.TryGetValue(rowKey, out var observation) |
| 372 | if | 조건에 따라 분기합니다: if (observations.Count != 0 && observations.TryGetValue(rowKey, out var observation)) |
| 373 | assignment | 값을 대상에 대입합니다: imported[key] = new(observation.FilePath, observation.Row.SavedAt, observation.Origin) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(observation.FilePath, observation.Row.SavedAt, observation.Origin) |
| 374 | if | 조건에 따라 분기합니다: if (row is not null && row.Judge is "OK" or "NG") |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, _parameters, Math.Max(1, target.HeadNo)) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, target.HeadNo) |
| 376 | local-declaration | 지역 변수를 선언합니다: var design = CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, _parameters, Math.Max(1, target.HeadNo)); |
| 376 | variable-initializer | 변수의 초기값을 지정합니다: design = CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, _parameters, Math.Max(1, target.HeadNo)) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(context, key, target.HeadNo, row.Judge, design, row.ErrorX, row.ErrorY, FormattableString.Invariant($"Stage-mm:{row.ErrorX:R},{row.ErrorY:R};Judge:{row.Judge}")) |
| 377 | local-declaration | 지역 변수를 선언합니다: var measurement = Measurement(context, key, target.HeadNo, row.Judge, design, row.ErrorX, row.ErrorY, FormattableString.Invariant($"Stage-mm:{row.ErrorX:R},{row.ErrorY:R};Judge:{row.Judge}")) with { MeasuredAt = row.SavedAt }; |
| 377 | variable-initializer | 변수의 초기값을 지정합니다: measurement = Measurement(context, key, target.HeadNo, row.Judge, design, row.ErrorX, row.ErrorY, FormattableString.Invariant($"Stage-mm:{row.ErrorX:R},{row.ErrorY:R};Judge:{row.Judge}")) with { MeasuredAt = row.SavedAt } |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"Stage-mm:{row.ErrorX:R},{row.ErrorY:R};Judge:{row.Judge}") |
| 379 | assignment | 값을 대상에 대입합니다: MeasuredAt = row.SavedAt |
| 380 | assignment | 값을 대상에 대입합니다: Judge = row.Judge |
| 380 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 380 | assignment | 값을 대상에 대입합니다: ErrorXUm = design.XUm |
| 380 | assignment | 값을 대상에 대입합니다: ErrorYUm = design.YUm |
| 380 | assignment | 값을 대상에 대입합니다: p = p with { Judge = row.Judge, Source = "IMPORTED", ErrorXUm = design.XUm, ErrorYUm = design.YUm, // An EDITED/MANUAL legacy row has a known working value, but its missing // original raw must not be invented from that value. Ori |
| 383 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = row.ResultSource is "MEASURED" or "RETAINED" ? measurement : null |
| 383 | assignment | 값을 대상에 대입합니다: MeasurementVersion = 0 |
| 383 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.ResultSource is "MEASURED" or "RETAINED" ? measurement : null |
| 384 | if | 조건에 따라 분기합니다: if (file is not null && fileMeasurementModeMatches) |
| 385 | assignment | 값을 대상에 대입합니다: p = p with { AdoptedFileMeasurement = measurement with { RawData = $"FILE RESULT · source={row.ResultSource} · glass={file.GlassId} · {measurement.RawData}" } } |
| 385 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement = measurement with { RawData = $"FILE RESULT · source={row.ResultSource} · glass={file.GlassId} · {measurement.RawData}" } |
| 387 | assignment | 값을 대상에 대입합니다: RawData = $"FILE RESULT · source={row.ResultSource} · glass={file.GlassId} · {measurement.RawData}" |
| 390 | assignment | 값을 대상에 대입합니다: Judge = "ERROR" |
| 390 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 390 | assignment | 값을 대상에 대입합니다: p = p with { Judge = "ERROR", Source = "IMPORTED", OriginalMeasurement = new("ERROR", null, null, "", context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = "IMPORTED ERROR · 원본 수신 실패, 숫자 편차 없음", MeasuredAt = ro |
| 390 | else | 앞 조건이 거짓인 경로입니다: else |
| 390 | if | 조건에 따라 분기합니다: if (row is not null && row.Judge == "ERROR") |
| 391 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = new("ERROR", null, null, "", context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = "IMPORTED ERROR · 원본 수신 실패, 숫자 편차 없음", MeasuredAt = row.SavedAt } |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("ERROR", null, null, "", context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = "IMPORTED ERROR · 원본 수신 실패, 숫자 편차 없음", MeasuredAt = row.SavedAt } |
| 392 | assignment | 값을 대상에 대입합니다: RawData = "IMPORTED ERROR · 원본 수신 실패, 숫자 편차 없음" |
| 392 | assignment | 값을 대상에 대입합니다: MeasuredAt = row.SavedAt |
| 393 | assignment | 값을 대상에 대입합니다: p = p with { ExternalObservedAt = row.SavedAt } |
| 393 | assignment | 값을 대상에 대입합니다: ExternalObservedAt = row.SavedAt |
| 393 | if | 조건에 따라 분기합니다: if (row is not null && p.Source == "IMPORTED") |
| 397 | if | 조건에 따라 분기합니다: if (file is null && offset?.IsMeasurementOffsetInitialized == true && (row is null &#124;&#124; row.SavedAt <= (offset.MeasurementInitializedAt ?? _latest.SavedAt))) |
| 399 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = true |
| 399 | assignment | 값을 대상에 대입합니다: Judge = "UNMEASURED" |
| 399 | assignment | 값을 대상에 대입합니다: Source = "OFFSET_INIT" |
| 399 | assignment | 값을 대상에 대입합니다: p = p with { IsMeasurementOffsetInitialized = true, Judge = "UNMEASURED", Source = "OFFSET_INIT", ErrorXUm = null, ErrorYUm = null, AdoptedFileMeasurement = null } |
| 400 | assignment | 값을 대상에 대입합니다: ErrorXUm = null |
| 400 | assignment | 값을 대상에 대입합니다: ErrorYUm = null |
| 400 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement = null |
| 401 | else | 앞 조건이 거짓인 경로입니다: else |
| 401 | if | 조건에 따라 분기합니다: if (offset is null && p.Judge is not ("OK" or "NG")) |
| 402 | assignment | 값을 대상에 대입합니다: p=p with { IsMeasurementOffsetInitialized=true } |
| 402 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 403 | assignment | 값을 대상에 대입합니다: bases[key] = basis |
| 403 | assignment | 값을 대상에 대입합니다: targets[key] = target |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Add(p) |
| 404 | assignment | 값을 대상에 대입합니다: baseline[offsetKey] = basis |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 Recipe에서 찾을 수 없는 결과 위치가 있습니다. 행을 생략해 적용하지 않습니다.") |
| 407 | if | 조건에 따라 분기합니다: if (matched.Count != fileRows.Count) |
| 407 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 Recipe에서 찾을 수 없는 결과 위치가 있습니다. 행을 생략해 적용하지 않습니다."); |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("세션 위치를 실제 Recipe에서 전부 확인하지 못했습니다.") |
| 408 | if | 조건에 따라 분기합니다: if (requestedKeys is not null && requestedKeys.Count != points.Count) |
| 408 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("세션 위치를 실제 Recipe에서 전부 확인하지 못했습니다."); |
| 409 | return | 호출자에게 값 또는 제어를 반환합니다: return (plans, shots, targets, baseline, context, points, bases, appliedKeys, emptyOffsetKeys, imported); |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 412 | assignment | 값을 대상에 대입합니다: _sourceRun = capturedRun |
| 413 | assignment | 값을 대상에 대입합니다: (_plans, _shots, _targets, _baseline) = (loaded.plans, loaded.shots, loaded.targets, loaded.baseline) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where(x => x > 0).ToArray() |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where(x => x > 0) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110) |
| 414 | local-declaration | 지역 변수를 선언합니다: var widths = Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where(x => x > 0).ToArray(); |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: widths = Enumerable.Range(1, 8).Select(h => Number(_parameters, $"H{h:00}_SCAN_FIELD_WIDTH_X", 110)).Where(x => x > 0).ToArray() |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_LIMITS(30, 200, widths.DefaultIfEmpty(110).Min()) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: widths.DefaultIfEmpty(110).Min() |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: widths.DefaultIfEmpty(110) |
| 415 | local-declaration | 지역 변수를 선언합니다: var limits = new ST_MANUAL_LIMITS(30, 200, widths.DefaultIfEmpty(110).Min()); |
| 415 | variable-initializer | 변수의 초기값을 지정합니다: limits = new ST_MANUAL_LIMITS(30, 200, widths.DefaultIfEmpty(110).Min()) |
| 416 | local-declaration | 지역 변수를 선언합니다: var plan = _plans[defaultBeam]; |
| 416 | variable-initializer | 변수의 초기값을 지정합니다: plan = _plans[defaultBeam] |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<KeyValuePair<string, string>>() |
| 417 | local-declaration | 지역 변수를 선언합니다: var consumed = new List<KeyValuePair<string, string>>(); |
| 417 | variable-initializer | 변수의 초기값을 지정합니다: consumed = new List<KeyValuePair<string, string>>() |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, bool>(StringComparer.OrdinalIgnoreCase) |
| 418 | local-declaration | 지역 변수를 선언합니다: var appliedSources = new Dictionary<string, bool>(StringComparer.OrdinalIgnoreCase); |
| 418 | variable-initializer | 변수의 초기값을 지정합니다: appliedSources = new Dictionary<string, bool>(StringComparer.OrdinalIgnoreCase) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "ApplySources", Digest(loaded.context.RunId)) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(loaded.context.RunId) |
| 419 | local-declaration | 지역 변수를 선언합니다: var receipts = Path.Combine(StateDirectory, "ApplySources", Digest(loaded.context.RunId)); |
| 419 | variable-initializer | 변수의 초기값을 지정합니다: receipts = Path.Combine(StateDirectory, "ApplySources", Digest(loaded.context.RunId)) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(receipts) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(receipts, "point-*.json") |
| 420 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in Directory.EnumerateFiles(receipts, "point-*.json")) |
| 420 | if | 조건에 따라 분기합니다: if (Directory.Exists(receipts)) |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 423 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path, token) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path, token) |
| 423 | local-declaration | 지역 변수를 선언합니다: var reservation = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)) ?? throw new InvalidDataException("보정 소비 기록이 비었습니다."); |
| 423 | variable-initializer | 변수의 초기값을 지정합니다: reservation = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)) ?? throw new InvalidDataException("보정 소비 기록이 비었습니다.") |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("보정 소비 기록이 비었습니다.") |
| 424 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("보정 소비 기록이 비었습니다.") |
| 425 | continue | 다음 반복으로 진행합니다: continue; |
| 425 | if | 조건에 따라 분기합니다: if (reservation.RunId != loaded.context.RunId) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: appliedSources.TryGetValue(reservation.SourcePath, out var applied) |
| 426 | if | 조건에 따라 분기합니다: if (!appliedSources.TryGetValue(reservation.SourcePath, out var applied)) |
| 427 | assignment | 값을 대상에 대입합니다: appliedSources[reservation.SourcePath] = applied = await offsets.FindCommittedSourceApplication(loaded.context.RecipeId, reservation.SourcePath, token) is not null |
| 427 | assignment | 값을 대상에 대입합니다: applied = await offsets.FindCommittedSourceApplication(loaded.context.RecipeId, reservation.SourcePath, token) is not null |
| 427 | await | 비동기 완료를 기다립니다: await offsets.FindCommittedSourceApplication(loaded.context.RecipeId, reservation.SourcePath, token) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.FindCommittedSourceApplication(loaded.context.RecipeId, reservation.SourcePath, token) |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: consumed.Add(new(reservation.PointKey, reservation.MeasurementToken)) |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(reservation.PointKey, reservation.MeasurementToken) |
| 428 | if | 조건에 따라 분기합니다: if (applied) |
| 430 | assignment | 값을 대상에 대입합니다: ConsumedMeasurements = consumed.AsReadOnly() |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: consumed.AsReadOnly() |
| 431 | await | 비동기 완료를 기다립니다: await LegacyStateReason(legacyRun, product?.CreatedAt, loaded.context, token) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LegacyStateReason(legacyRun, product?.CreatedAt, loaded.context, token) |
| 431 | local-declaration | 지역 변수를 선언합니다: var legacyReason = await LegacyStateReason(legacyRun, product?.CreatedAt, loaded.context, token); |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: legacyReason = await LegacyStateReason(legacyRun, product?.CreatedAt, loaded.context, token) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string, ST_MANUAL_OFFSET>(loaded.bases) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSource(loaded.context, loaded.points, new ReadOnlyDictionary<string, ST_MANUAL_OFFSET>(loaded.bases), limits, Field, plan.ToleranceX * 1000, plan.ToleranceY * 1000, file?.FilePath ?? "", $"Beam {defa… |
| 432 | local-declaration | 지역 변수를 선언합니다: var source = new CManualInspectionSource(loaded.context, loaded.points, new ReadOnlyDictionary<string, ST_MANUAL_OFFSET>(loaded.bases), limits, Field, plan.ToleranceX * 1000, plan.ToleranceY * 1000, file?.FilePath ?? "", $"Beam {d |
| 432 | variable-initializer | 변수의 초기값을 지정합니다: source = new CManualInspectionSource(loaded.context, loaded.points, new ReadOnlyDictionary<string, ST_MANUAL_OFFSET>(loaded.bases), limits, Field, plan.ToleranceX * 1000, plan.ToleranceY * 1000, file?.FilePath ?? "", $"Beam {defau |
| 434 | conditional-expression | 조건에 따라 결과식을 선택합니다: loaded.imported.Count == 0 ? "" : $" · 다른 경로 결과 {loaded.imported.Count:N0}점 연결 · IMPORTED" |
| 435 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is null ? "" : " · 불러온 값을 현재 Recipe 작업에 사용 · 이동/측정/검증 후 보정 가능" |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Mode(file?.IsStageSimulation) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Mode(file?.IsVisionSimulation) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Mode(_sourceStageSimulation) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Mode(_sourceVisionSimulation) |
| 436 | conditional-expression | 조건에 따라 결과식을 선택합니다: fileMeasurementModeMatches ? "" : $" · 장치 모드 불일치: 파일 Stage {Mode(file?.IsStageSimulation)}/Vision {Mode(file?.IsVisionSimulation)}, 현재 Stage {Mode(_sourceStageSimulation)}/Vision {Mode(_sourceVisionSimulation)} · 표시와 이동은 가능하지만 이 파 |
| 437 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is null && !currentFrame.IsLinked ? " · 현재 기판/회차 미확인: 결과는 목록에서 선택 조회" : "" |
| 438 | conditional-expression | 조건에 따라 결과식을 선택합니다: rejectedFiles == 0 && rejectedRows == 0 ? "" : $" · 불일치/읽기 실패 {rejectedFiles:N0}파일/{rejectedRows:N0}행 자동 제외" |
| 439 | conditional-expression | 조건에 따라 결과식을 선택합니다: legacyReason.Length > 0 ? " · 이전 작업 이력은 보존합니다. 현재 Recipe 기준으로 새 측정·보정을 진행할 수 있습니다." : "" |
| 440 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is null && resolvedCompletion.Ambiguous ? " · 최근 가공 Shift의 Recipe/Product 출처가 달라 현재 Recipe의 Shift 0 기준을 사용합니다. 현재 위치를 확인하고 새로 측정하세요." : "" |
| 441 | assignment | 값을 대상에 대입합니다: ReadOnly = false |
| 441 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys = loaded.appliedKeys |
| 441 | assignment | 값을 대상에 대입합니다: ImportedResults = loaded.imported |
| 441 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=loaded.emptyOffsetKeys |
| 442 | assignment | 값을 대상에 대입합니다: CellLayouts = BuildCellLayouts(_parameters) |
| 442 | assignment | 값을 대상에 대입합니다: GlassWidthMm = Number(_parameters,"GLASS_SIZE_X",0) |
| 442 | assignment | 값을 대상에 대입합니다: GlassHeightMm = Number(_parameters,"GLASS_SIZE_Y",0) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCellLayouts(_parameters) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(_parameters,"GLASS_SIZE_X",0) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(_parameters,"GLASS_SIZE_Y",0) |
| 443 | assignment | 값을 대상에 대입합니다: RecentResults = catalog |
| 443 | assignment | 값을 대상에 대입합니다: ObservationFingerprint = await Task.Run(() => ObservationFingerprint(external, file, _latest, loaded.context.CoordinateSignature), token) |
| 443 | await | 비동기 완료를 기다립니다: await Task.Run(() => ObservationFingerprint(external, file, _latest, loaded.context.CoordinateSignature), token) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => ObservationFingerprint(external, file, _latest, loaded.context.CoordinateSignature), token) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ObservationFingerprint(external, file, _latest, loaded.context.CoordinateSignature) |
| 444 | assignment | 값을 대상에 대입합니다: ShiftOffsetXmm=_shiftX |
| 444 | assignment | 값을 대상에 대입합니다: ShiftOffsetYmm=_shiftY |
| 444 | assignment | 값을 대상에 대입합니다: ResultType=selectedResultType |
| 445 | assignment | 값을 대상에 대입합니다: ResultLineCount=file is null?0:Math.Max(file.LineCount,file.FineLineCount) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(file.LineCount,file.FineLineCount) |
| 445 | conditional-expression | 조건에 따라 결과식을 선택합니다: file is null?0:Math.Max(file.LineCount,file.FineLineCount) |
| 446 | assignment | 값을 대상에 대입합니다: source=source with { SavedOffsets=await Task.Run(() => SavedSnapshot(source,_latest), token) } |
| 446 | assignment | 값을 대상에 대입합니다: SavedOffsets=await Task.Run(() => SavedSnapshot(source,_latest), token) |
| 446 | await | 비동기 완료를 기다립니다: await Task.Run(() => SavedSnapshot(source,_latest), token) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => SavedSnapshot(source,_latest), token) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedSnapshot(source,_latest) |
| 449 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 450 | return | 호출자에게 값 또는 제어를 반환합니다: return source; |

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
 N13["L307 if"]
 M -->|포함| N13
 N14["L309 foreach"]
 N13 -->|포함| N14
 N15["L313 if"]
 N14 -->|포함| N15
 N16["L317 else"]
 N13 -->|포함| N16
 N17["L322 foreach"]
 N16 -->|포함| N17
 N18["L341 foreach"]
 M -->|포함| N18
 N19["L343 foreach"]
 N18 -->|포함| N19
 N20["L351 if"]
 N19 -->|포함| N20
 N21["L352 if"]
 N19 -->|포함| N21
 N22["L354 if"]
 N21 -->|포함| N22
 N23["L360 if"]
 N19 -->|포함| N23
 N24["L369 if"]
 N19 -->|포함| N24
 N25["L371 if"]
 N19 -->|포함| N25
 N26["L372 if"]
 N19 -->|포함| N26
 N27["L374 if"]
 N19 -->|포함| N27
 N28["L384 if"]
 N27 -->|포함| N28
 N29["L390 else"]
 N27 -->|포함| N29
 N30["L390 if"]
 N27 -->|포함| N30
 N31["L393 if"]
 N19 -->|포함| N31
 N32["L397 if"]
 N19 -->|포함| N32
 N33["L401 else"]
 N32 -->|포함| N33
 N34["L401 if"]
 N32 -->|포함| N34
 N35["L407 if"]
 M -->|포함| N35
 N36["L408 if"]
 M -->|포함| N36
 N37["L420 foreach"]
 M -->|포함| N37
 N38["L420 if"]
 M -->|포함| N38
 N39["L425 if"]
 N37 -->|포함| N39
 N40["L426 if"]
 N37 -->|포함| N40
 N41["L428 if"]
 N37 -->|포함| N41
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCellLayouts` · L458–486

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:458–486](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L458-L486)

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
| 460 | CCellPatternCalculator.TryParseCellCount | resolved | bool Drilling.Common.Recipe.CCellPatternCalculator.TryParseCellCount(string?, out int, out string) · Drilling.Common/Recipe/CCellPatternCalculator.cs:30 |
| 460 | parameters.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<string, string>.GetValueOrDefault<string, string>(string) |
| 461 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 462 | CAlignKeyMarginSettings.Read | resolved | Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS Drilling.Common.Managers.CAlignKeyMarginSettings.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Managers/CAlignKeyMarginSettings.cs:21 |
| 463 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 464 | CRecipeModelPixelCountReader.ReadModelTypeCount | resolved | int Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadModelTypeCount(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CCellPatternCalculator.cs:428 |
| 465 | new List<Views.CManualInspectionUiCellLayout> | resolved | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionUiCellLayout>.List() |
| 468 | CRecipeModelPixelCountReader.ReadCellModelType | resolved | int Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadCellModelType(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:433 |
| 469 | CRecipeModelPixelCountReader.ReadPatternForModel | resolved | Drilling.Common.Recipe.ST_RECIPE_MODEL_PATTERN Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadPatternForModel(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:455 |
| 470 | new ST_CELL_PATTERN_DEFINITION | resolved | Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION.ST_CELL_PATTERN_DEFINITION(int, double, double, double, double, int, int, int, int, double, double) · Drilling.Common/Recipe/CCellPatternCalculator.cs:277 |
| 471 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 471 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 472 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 473 | Int | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 474 | CCellPatternCalculator.Calculate | resolved | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT Drilling.Common.Recipe.CCellPatternCalculator.Calculate(Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION, bool) · Drilling.Common/Recipe/CCellPatternCalculator.cs:66 |
| 475 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 476 | Math.Cos | resolved | double System.Math.Cos(double) |
| 476 | Math.Sin | resolved | double System.Math.Sin(double) |
| 479 | local.Select(p => new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.ToArray<Drilling.UI.Views.CManualInspectionUiLayoutVertex>() |
| 479 | local.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex> System.Collections.Generic.IEnumerable<(double, double)>.Select<(double, double), Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<(double, double), Drilling.UI.Views.CManualInspectionUiLayoutVertex>) |
| 479 | new Views.CManualInspectionUiLayoutVertex | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:33 |
| 482 | boundary.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Any<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, bool>) |
| 482 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 482 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 482 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 483 | cells.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionUiCellLayout>.Add(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 483 | new | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout.CManualInspectionUiCellLayout() · Drilling.UI/Views/CManualInspectionUiContract.cs:34 |
| 483 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.UI.Views.CManualInspectionUiLayoutVertex> System.Array.AsReadOnly<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(Drilling.UI.Views.CManualInspectionUiLayoutVertex[]) |
| 485 | cells.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionUiCellLayout>.AsReadOnly() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPatternCalculator.TryParseCellCount(parameters.GetValueOrDefault("MAX_CELL_NUMBER"),out var count,out var reason) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.GetValueOrDefault("MAX_CELL_NUMBER") |
| 460 | if | 조건에 따라 분기합니다: if (!CCellPatternCalculator.TryParseCellCount(parameters.GetValueOrDefault("MAX_CELL_NUMBER"),out var count,out var reason)) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException(reason) |
| 461 | throw | 예외를 발생/전달합니다: throw new InvalidDataException(reason); |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignKeyMarginSettings.Read(parameters) |
| 462 | local-declaration | 지역 변수를 선언합니다: var margins = CAlignKeyMarginSettings.Read(parameters); |
| 462 | variable-initializer | 변수의 초기값을 지정합니다: margins = CAlignKeyMarginSettings.Read(parameters) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(parameters,"PIXEL_SIZE",.09) |
| 463 | local-declaration | 지역 변수를 선언합니다: var pixel = Number(parameters,"PIXEL_SIZE",.09); |
| 463 | variable-initializer | 변수의 초기값을 지정합니다: pixel = Number(parameters,"PIXEL_SIZE",.09) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadModelTypeCount(parameters) |
| 464 | local-declaration | 지역 변수를 선언합니다: var modelCount = CRecipeModelPixelCountReader.ReadModelTypeCount(parameters); |
| 464 | variable-initializer | 변수의 초기값을 지정합니다: modelCount = CRecipeModelPixelCountReader.ReadModelTypeCount(parameters) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Views.CManualInspectionUiCellLayout>() |
| 465 | local-declaration | 지역 변수를 선언합니다: var cells = new List<Views.CManualInspectionUiCellLayout>(); |
| 465 | variable-initializer | 변수의 초기값을 지정합니다: cells = new List<Views.CManualInspectionUiCellLayout>() |
| 466 | variable-initializer | 변수의 초기값을 지정합니다: cell = 1 |
| 466 | for | 초기화·조건·증감이 있는 반복입니다: for (var cell = 1; cell <= count; cell++) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadCellModelType(parameters,cell,modelCount) |
| 468 | local-declaration | 지역 변수를 선언합니다: var model = CRecipeModelPixelCountReader.ReadCellModelType(parameters,cell,modelCount); |
| 468 | variable-initializer | 변수의 초기값을 지정합니다: model = CRecipeModelPixelCountReader.ReadCellModelType(parameters,cell,modelCount) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadPatternForModel(parameters,model) |
| 469 | local-declaration | 지역 변수를 선언합니다: var pattern = CRecipeModelPixelCountReader.ReadPatternForModel(parameters,model); |
| 469 | variable-initializer | 변수의 초기값을 지정합니다: pattern = CRecipeModelPixelCountReader.ReadPatternForModel(parameters,model) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CELL_PATTERN_DEFINITION(cell, Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_X",0),Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_Y",0), Number(parameters,$"CELL{cell}_ROTATION",0),pixel,pattern.PixelCountX,… |
| 470 | local-declaration | 지역 변수를 선언합니다: var definition = new ST_CELL_PATTERN_DEFINITION(cell, Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_X",0),Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_Y",0), Number(parameters,$"CELL{cell}_ROTATION",0),pixel,pattern.Pixel |
| 470 | variable-initializer | 변수의 초기값을 지정합니다: definition = new ST_CELL_PATTERN_DEFINITION(cell, Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_X",0),Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_Y",0), Number(parameters,$"CELL{cell}_ROTATION",0),pixel,pattern.PixelCoun |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_X",0) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(parameters,$"CELL{cell}_ALIGN_TO_1ST_PIXEL_Y",0) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(parameters,$"CELL{cell}_ROTATION",0) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Int(parameters,"SPLITED_BEAM_COUNT") |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPatternCalculator.Calculate(definition,includeShotCenters:false) |
| 474 | local-declaration | 지역 변수를 선언합니다: var layout = CCellPatternCalculator.Calculate(definition,includeShotCenters:false); |
| 474 | variable-initializer | 변수의 초기값을 지정합니다: layout = CCellPatternCalculator.Calculate(definition,includeShotCenters:false) |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException(layout.ValidationMessage) |
| 475 | if | 조건에 따라 분기합니다: if (!layout.IsValid) |
| 475 | throw | 예외를 발생/전달합니다: throw new InvalidDataException(layout.ValidationMessage); |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Cos(angle) |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sin(angle) |
| 476 | local-declaration | 지역 변수를 선언합니다: var angle = definition.RotationDegrees * Math.PI / 180; |
| 476 | local-declaration | 지역 변수를 선언합니다: var cos = Math.Cos(angle); |
| 476 | local-declaration | 지역 변수를 선언합니다: var sin = Math.Sin(angle); |
| 476 | variable-initializer | 변수의 초기값을 지정합니다: angle = definition.RotationDegrees * Math.PI / 180 |
| 476 | variable-initializer | 변수의 초기값을 지정합니다: cos = Math.Cos(angle) |
| 476 | variable-initializer | 변수의 초기값을 지정합니다: sin = Math.Sin(angle) |
| 477 | local-declaration | 지역 변수를 선언합니다: var half = pixel / 2; |
| 477 | local-declaration | 지역 변수를 선언합니다: var width = (pattern.PixelCountX - .5) * pixel; |
| 477 | local-declaration | 지역 변수를 선언합니다: var height = (pattern.PixelCountY - .5) * pixel; |
| 477 | variable-initializer | 변수의 초기값을 지정합니다: half = pixel / 2 |
| 477 | variable-initializer | 변수의 초기값을 지정합니다: width = (pattern.PixelCountX - .5) * pixel |
| 477 | variable-initializer | 변수의 초기값을 지정합니다: height = (pattern.PixelCountY - .5) * pixel |
| 478 | local-declaration | 지역 변수를 선언합니다: var local = new[] { (-half,-half),(width,-half),(width,height),(-half,height) }; |
| 478 | variable-initializer | 변수의 초기값을 지정합니다: local = new[] { (-half,-half),(width,-half),(width,height),(-half,height) } |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: local.Select(p => new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos)).ToArray() |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: local.Select(p => new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos)) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos) |
| 479 | local-declaration | 지역 변수를 선언합니다: var boundary = local.Select(p => new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos)).ToArray(); |
| 479 | variable-initializer | 변수의 초기값을 지정합니다: boundary = local.Select(p => new Views.CManualInspectionUiLayoutVertex( margins.X+definition.FirstTargetX+p.Item1*cos-p.Item2*sin, margins.Y+definition.FirstTargetY+p.Item1*sin+p.Item2*cos)).ToArray() |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: boundary.Any(p=> !double.IsFinite(p.Xmm) &#124;&#124; !double.IsFinite(p.Ymm)) |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(p.Xmm) |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(p.Ymm) |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Cell 배치 좌표가 유한하지 않습니다.") |
| 482 | if | 조건에 따라 분기합니다: if (boundary.Any(p=> !double.IsFinite(p.Xmm) &#124;&#124; !double.IsFinite(p.Ymm))) |
| 482 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Cell 배치 좌표가 유한하지 않습니다."); |
| 483 | assignment | 값을 대상에 대입합니다: CellNo=cell |
| 483 | assignment | 값을 대상에 대입합니다: ModelType=model |
| 483 | assignment | 값을 대상에 대입합니다: BoundaryMm=Array.AsReadOnly(boundary) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Add(new() { CellNo=cell,ModelType=model,BoundaryMm=Array.AsReadOnly(boundary) }) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { CellNo=cell,ModelType=model,BoundaryMm=Array.AsReadOnly(boundary) } |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(boundary) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.AsReadOnly() |
| 485 | return | 호출자에게 값 또는 제어를 반환합니다: return cells.AsReadOnly(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCellLayouts"]
 N0["L460 if"]
 M -->|포함| N0
 N1["L466 for"]
 M -->|포함| N1
 N2["L475 if"]
 N1 -->|포함| N2
 N3["L482 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreLegacyInitializationMetadata` · L493–538

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:493–538](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L493-L538)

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
| 496 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 497 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 501 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 502 | latest.Rows.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.All<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 503 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 504 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 506 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 507 | Path.GetFileName(path).StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 507 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 510 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 510 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 512 | root.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 512 | kind.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 513 | root.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 514 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 514 | recipe.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 515 | offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 517 | string.Equals | candidate | OverloadResolutionFailure |
| 517 | Path.GetFileName | candidate | OverloadResolutionFailure |
| 519 | committed.AppliedAt.ToUnixTimeMilliseconds | unresolved | None |
| 519 | latest.SavedAt.ToUnixTimeMilliseconds | resolved | long System.DateTimeOffset.ToUnixTimeMilliseconds() |
| 535 | latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }).ToArray | unresolved | None |
| 535 | latest.Rows.Select | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latest.FilePath) |
| 496 | if | 조건에 따라 분기합니다: if (latest.HasMeasurementStateMetadata &#124;&#124; string.IsNullOrWhiteSpace(latest.FilePath)) |
| 496 | return | 호출자에게 값 또는 제어를 반환합니다: return latest; |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(latest) |
| 497 | local-declaration | 지역 변수를 선언합니다: var revision = latest.RecipeId + "&#124;" + Revision(latest); |
| 497 | variable-initializer | 변수의 초기값을 지정합니다: revision = latest.RecipeId + "&#124;" + Revision(latest) |
| 498 | if | 조건에 따라 분기합니다: if (_legacyInitializationRevision != revision) |
| 500 | assignment | 값을 대상에 대입합니다: _legacyInitializationConfirmed = false |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "ApplySources") |
| 501 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(StateDirectory, "ApplySources"); |
| 501 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(StateDirectory, "ApplySources") |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.Rows.All(r => r.ReviewOffsetX == 0 && r.ReviewOffsetY == 0) |
| 502 | if | 조건에 따라 분기합니다: if (latest.Rows.Count > 0 && latest.Rows.All(r => r.ReviewOffsetX == 0 && r.ReviewOffsetY == 0) && Directory.Exists(directory)) |
| 503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, "*.json", SearchOption.AllDirectories) |
| 504 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in Directory.EnumerateFiles(directory, "*.json", SearchOption.AllDirectories)) |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path).StartsWith("point-", StringComparison.OrdinalIgnoreCase) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path) |
| 507 | continue | 다음 반복으로 진행합니다: continue; |
| 507 | if | 조건에 따라 분기합니다: if (Path.GetFileName(path).StartsWith("point-", StringComparison.OrdinalIgnoreCase)) |
| 508 | try | 예외 처리 범위입니다: try |
| 510 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path, token) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(path, token)) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path, token) |
| 510 | using-declaration | 정리할 자원을 선언합니다: using var document = JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(path, token)); |
| 510 | variable-initializer | 변수의 초기값을 지정합니다: document = JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(path, token)) |
| 511 | local-declaration | 지역 변수를 선언합니다: var root = document.RootElement; |
| 511 | variable-initializer | 변수의 초기값을 지정합니다: root = document.RootElement |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.TryGetProperty("Kind", out var kind) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: kind.GetString() |
| 512 | if | 조건에 따라 분기합니다: if (!root.TryGetProperty("Kind", out var kind) &#124;&#124; kind.GetString() != "OFFSET_INIT" &#124;&#124; !root.TryGetProperty("RecipeId", out var recipe) &#124;&#124; !string.Equals(recipe.GetString(), latest.RecipeId, StringComparison.OrdinalIgnoreCas…) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.TryGetProperty("RecipeId", out var recipe) |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(recipe.GetString(), latest.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.GetString() |
| 514 | continue | 다음 반복으로 진행합니다: continue; |
| 515 | await | 비동기 완료를 기다립니다: await offsets.FindCommittedSourceApplication(latest.RecipeId, path, token) |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.FindCommittedSourceApplication(latest.RecipeId, path, token) |
| 515 | local-declaration | 지역 변수를 선언합니다: var committed = await offsets.FindCommittedSourceApplication(latest.RecipeId, path, token); |
| 515 | variable-initializer | 변수의 초기값을 지정합니다: committed = await offsets.FindCommittedSourceApplication(latest.RecipeId, path, token) |
| 516 | if | 조건에 따라 분기합니다: if (committed is not null && string.Equals(Path.GetFileName(committed.OffsetFile), latest.FileName, StringComparison.OrdinalIgnoreCase) // File names retain milliseconds; the ledger's O timestamp can keep finer ticks. && com…) |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(Path.GetFileName(committed.OffsetFile), latest.FileName, StringComparison.OrdinalIgnoreCase) |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(committed.OffsetFile) |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: committed.AppliedAt.ToUnixTimeMilliseconds() |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.SavedAt.ToUnixTimeMilliseconds() |
| 521 | assignment | 값을 대상에 대입합니다: _legacyInitializationConfirmed = true |
| 522 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 525 | catch | 지정 예외를 처리합니다: catch (Exception error) when (error is IOException or UnauthorizedAccessException or JsonException or InvalidOperationException or ArgumentException) |
| 531 | assignment | 값을 대상에 대입합니다: _legacyInitializationRevision = revision |
| 533 | conditional-expression | 조건에 따라 결과식을 선택합니다: !_legacyInitializationConfirmed ? latest : latest with { Rows = latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }).ToArray() } |
| 533 | return | 호출자에게 값 또는 제어를 반환합니다: return !_legacyInitializationConfirmed ? latest : latest with { Rows = latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }).ToArray() }; |
| 535 | assignment | 값을 대상에 대입합니다: Rows = latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }).ToArray() |
| 535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }).ToArray() |
| 535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.Rows.Select(r => r with { IsMeasurementOffsetInitialized = true, MeasurementInitializedAt = latest.SavedAt }) |
| 536 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = true |
| 536 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt = latest.SavedAt |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreLegacyInitializationMetadata"]
 N0["L496 if"]
 M -->|포함| N0
 N1["L498 if"]
 M -->|포함| N1
 N2["L502 if"]
 N1 -->|포함| N2
 N3["L504 foreach"]
 N2 -->|포함| N3
 N4["L507 if"]
 N3 -->|포함| N4
 N5["L508 try"]
 N3 -->|포함| N5
 N6["L512 if"]
 N5 -->|포함| N6
 N7["L516 if"]
 N5 -->|포함| N7
 N8["L525 catch"]
 N5 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LegacyStateReason` · L540–583

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:540–583](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L540-L583)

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
| 544 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 544 | Digest | candidate | OverloadResolutionFailure |
| 545 | new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION?> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 546 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 546 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string) |
| 548 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 551 | JsonSerializer.Deserialize<Reservation> | resolved | Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation>(string, System.Text.Json.JsonSerializerOptions?) |
| 551 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 554 | checkedSources.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?) |
| 555 | offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 563 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 563 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 564 | Path.Combine | candidate | OverloadResolutionFailure |
| 564 | Digest | candidate | OverloadResolutionFailure |
| 566 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 570 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 570 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 571 | document.RootElement.GetProperty("Session").Deserialize<ST_MANUAL_SESSION> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? System.Text.Json.JsonElement.Deserialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(System.Text.Json.JsonSerializerOptions?) |
| 571 | document.RootElement.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 574 | session.Audit.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 543 | local-declaration | 지역 변수를 선언합니다: const string message = "이전 버전의 회차 이력은 보존합니다. 현재 모델에서 새 측정할 수 있으며 옛 측정값을 새 원측정으로 자동 승격하지 않습니다."; |
| 543 | variable-initializer | 변수의 초기값을 지정합니다: message = "이전 버전의 회차 이력은 보존합니다. 현재 모델에서 새 측정할 수 있으며 옛 측정값을 새 원측정으로 자동 승격하지 않습니다." |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "ApplySources", Digest(legacyRun)) |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(legacyRun) |
| 544 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(StateDirectory, "ApplySources", Digest(legacyRun)); |
| 544 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(StateDirectory, "ApplySources", Digest(legacyRun)) |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION?>(StringComparer.OrdinalIgnoreCase) |
| 545 | local-declaration | 지역 변수를 선언합니다: var checkedSources = new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION?>(StringComparer.OrdinalIgnoreCase); |
| 545 | variable-initializer | 변수의 초기값을 지정합니다: checkedSources = new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION?>(StringComparer.OrdinalIgnoreCase) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, "point-*.json") |
| 546 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in Directory.EnumerateFiles(directory, "point-*.json")) |
| 546 | if | 조건에 따라 분기합니다: if (Directory.Exists(directory)) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 549 | try | 예외 처리 범위입니다: try |
| 551 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path, token) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path, token) |
| 551 | local-declaration | 지역 변수를 선언합니다: var marker = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)); |
| 551 | variable-initializer | 변수의 초기값을 지정합니다: marker = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(path, token)) |
| 552 | if | 조건에 따라 분기합니다: if (marker is null) |
| 552 | return | 호출자에게 값 또는 제어를 반환합니다: return message; |
| 553 | continue | 다음 반복으로 진행합니다: continue; |
| 553 | if | 조건에 따라 분기합니다: if (marker.RunId != legacyRun) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checkedSources.TryGetValue(marker.SourcePath, out var application) |
| 554 | if | 조건에 따라 분기합니다: if (!checkedSources.TryGetValue(marker.SourcePath, out var application)) |
| 555 | assignment | 값을 대상에 대입합니다: checkedSources[marker.SourcePath] = application = await offsets.FindCommittedSourceApplication(context.RecipeId, marker.SourcePath, token) |
| 555 | assignment | 값을 대상에 대입합니다: application = await offsets.FindCommittedSourceApplication(context.RecipeId, marker.SourcePath, token) |
| 555 | await | 비동기 완료를 기다립니다: await offsets.FindCommittedSourceApplication(context.RecipeId, marker.SourcePath, token) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.FindCommittedSourceApplication(context.RecipeId, marker.SourcePath, token) |
| 556 | if | 조건에 따라 분기합니다: if (application is not null && (productCreatedAt is null &#124;&#124; application.AppliedAt >= productCreatedAt)) |
| 556 | return | 호출자에게 값 또는 제어를 반환합니다: return message; |
| 558 | catch | 지정 예외를 처리합니다: catch (Exception error) when (error is JsonException or IOException or UnauthorizedAccessException or ArgumentException) |
| 559 | return | 호출자에게 값 또는 제어를 반환합니다: return message + " 기록 확인 필요: " + error.Message; |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_latest!.FilePath) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(_latest.FilePath) |
| 563 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(_latest!.FilePath) ? "INITIAL_ZERO" : Path.GetFullPath(_latest.FilePath) |
| 563 | local-declaration | 지역 변수를 선언합니다: var oldRevision = string.IsNullOrWhiteSpace(_latest!.FilePath) ? "INITIAL_ZERO" : Path.GetFullPath(_latest.FilePath); |
| 563 | variable-initializer | 변수의 초기값을 지정합니다: oldRevision = string.IsNullOrWhiteSpace(_latest!.FilePath) ? "INITIAL_ZERO" : Path.GetFullPath(_latest.FilePath) |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "Sessions", Digest(context.RecipeId + "&#124;" + legacyRun + "&#124;" + context.CoordinateSignature + "&#124;" + oldRevision) + ".json") |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(context.RecipeId + "&#124;" + legacyRun + "&#124;" + context.CoordinateSignature + "&#124;" + oldRevision) |
| 564 | local-declaration | 지역 변수를 선언합니다: var sessionPath = Path.Combine(StateDirectory, "Sessions", Digest(context.RecipeId + "&#124;" + legacyRun + "&#124;" + context.CoordinateSignature + "&#124;" + oldRevision) + ".json"); |
| 564 | variable-initializer | 변수의 초기값을 지정합니다: sessionPath = Path.Combine(StateDirectory, "Sessions", Digest(context.RecipeId + "&#124;" + legacyRun + "&#124;" + context.CoordinateSignature + "&#124;" + oldRevision) + ".json") |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(sessionPath) |
| 566 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(sessionPath)) |
| 568 | try | 예외 처리 범위입니다: try |
| 570 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(sessionPath, token) |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(sessionPath, token)) |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(sessionPath, token) |
| 570 | using-declaration | 정리할 자원을 선언합니다: using var document = JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(sessionPath, token)); |
| 570 | variable-initializer | 변수의 초기값을 지정합니다: document = JsonDocument.Parse(await System.IO.File.ReadAllTextAsync(sessionPath, token)) |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: document.RootElement.GetProperty("Session").Deserialize<ST_MANUAL_SESSION>() |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: document.RootElement.GetProperty("Session") |
| 571 | local-declaration | 지역 변수를 선언합니다: var session = document.RootElement.GetProperty("Session").Deserialize<ST_MANUAL_SESSION>(); |
| 571 | variable-initializer | 변수의 초기값을 지정합니다: session = document.RootElement.GetProperty("Session").Deserialize<ST_MANUAL_SESSION>() |
| 572 | if | 조건에 따라 분기합니다: if (session is null) |
| 572 | return | 호출자에게 값 또는 제어를 반환합니다: return message; |
| 573 | if | 조건에 따라 분기합니다: if (session.Context.RecipeId == context.RecipeId && session.Context.RunId == legacyRun && (productCreatedAt is null &#124;&#124; session.Audit.Any(a => a.At >= productCreatedAt)) && (session.ConsumedMeasurementHistory.Count > 0 &#124;&#124; ses…) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Audit.Any(a => a.At >= productCreatedAt) |
| 577 | return | 호출자에게 값 또는 제어를 반환합니다: return message; |
| 579 | catch | 지정 예외를 처리합니다: catch (Exception error) when (error is JsonException or IOException or UnauthorizedAccessException or KeyNotFoundException or InvalidOperationException) |
| 580 | return | 호출자에게 값 또는 제어를 반환합니다: return message + " 기록 확인 필요: " + error.Message; |
| 582 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LegacyStateReason"]
 N0["L546 foreach"]
 M -->|포함| N0
 N1["L546 if"]
 M -->|포함| N1
 N2["L549 try"]
 N0 -->|포함| N2
 N3["L552 if"]
 N2 -->|포함| N3
 N4["L553 if"]
 N2 -->|포함| N4
 N5["L554 if"]
 N2 -->|포함| N5
 N6["L556 if"]
 N2 -->|포함| N6
 N7["L558 catch"]
 N2 -->|포함| N7
 N8["L566 if"]
 M -->|포함| N8
 N9["L568 try"]
 N8 -->|포함| N9
 N10["L572 if"]
 N9 -->|포함| N10
 N11["L573 if"]
 N9 -->|포함| N11
 N12["L579 catch"]
 N9 -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadResult` · L585–600

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:585–600](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L585-L600)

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
| 587 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 590 | Task.Run | resolved | System.Threading.Tasks.Task<(string, string)> System.Threading.Tasks.Task.Run<(string, string)>(System.Func<(string, string)>, System.Threading.CancellationToken) |
| 590 | FileStamp | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 590 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 590 | DigestFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 591 | _resultCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult) |
| 593 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>(System.Func<System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>?>, System.Threading.CancellationToken) |
| 593 | results.Load | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.Common.Review.CReviewResultFileBase.Load(string, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4385 |
| 594 | Task.Run | candidate | OverloadResolutionFailure |
| 594 | FileStamp | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 594 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 595 | DigestFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 595 | Digest | candidate | OverloadResolutionFailure |
| 595 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Text.Json.JsonSerializerOptions?) |
| 596 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 597 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 598 | new | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 587 | local-declaration | 지역 변수를 선언합니다: var fullPath = Path.GetFullPath(path); |
| 587 | variable-initializer | 변수의 초기값을 지정합니다: fullPath = Path.GetFullPath(path) |
| 590 | assignment | 값을 대상에 대입합니다: var (stamp, beforeDigest) = await Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : ""), token) |
| 590 | await | 비동기 완료를 기다립니다: await Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : ""), token) |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : ""), token) |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileStamp(fullPath) |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(fullPath) |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DigestFile(fullPath) |
| 590 | conditional-expression | 조건에 따라 결과식을 선택합니다: System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : "" |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _resultCache.TryGetValue(fullPath, out var cached) |
| 591 | if | 조건에 따라 분기합니다: if (_resultCache.TryGetValue(fullPath, out var cached) && stamp.Length > 0 && cached.Stamp == stamp && cached.Sha256 == beforeDigest) |
| 592 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.File; |
| 593 | await | 비동기 완료를 기다립니다: await Task.Run(() => results.Load(fullPath, token), token) |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => results.Load(fullPath, token), token) |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Load(fullPath, token) |
| 593 | local-declaration | 지역 변수를 선언합니다: var loaded = await Task.Run(() => results.Load(fullPath, token), token); |
| 593 | variable-initializer | 변수의 초기값을 지정합니다: loaded = await Task.Run(() => results.Load(fullPath, token), token) |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileStamp(fullPath) |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(fullPath) |
| 594 | assignment | 값을 대상에 대입합니다: var (after, digest) = await Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : Digest(JsonSerializer.Serialize(loaded))), token) |
| 594 | await | 비동기 완료를 기다립니다: await Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : Digest(JsonSerializer.Serialize(loaded))), token) |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => (FileStamp(fullPath), System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : Digest(JsonSerializer.Serialize(loaded))), token) |
| 594 | conditional-expression | 조건에 따라 결과식을 선택합니다: System.IO.File.Exists(fullPath) ? DigestFile(fullPath) : Digest(JsonSerializer.Serialize(loaded)) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DigestFile(fullPath) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(JsonSerializer.Serialize(loaded)) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(loaded) |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("측정 결과가 저장 중입니다. 저장 완료 후 다시 연결합니다.") |
| 596 | if | 조건에 따라 분기합니다: if (stamp != after) |
| 596 | throw | 예외를 발생/전달합니다: throw new IOException("측정 결과가 저장 중입니다. 저장 완료 후 다시 연결합니다."); |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("측정 결과 내용이 변경 중입니다. 저장 완료 후 다시 연결합니다.") |
| 597 | if | 조건에 따라 분기합니다: if (beforeDigest.Length > 0 && digest != beforeDigest) |
| 597 | throw | 예외를 발생/전달합니다: throw new IOException("측정 결과 내용이 변경 중입니다. 저장 완료 후 다시 연결합니다."); |
| 598 | assignment | 값을 대상에 대입합니다: _resultCache[fullPath] = new(stamp, loaded, digest) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(stamp, loaded, digest) |
| 598 | if | 조건에 따라 분기합니다: if (stamp.Length > 0) |
| 599 | return | 호출자에게 값 또는 제어를 반환합니다: return loaded; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadResult"]
 N0["L591 if"]
 M -->|포함| N0
 N1["L596 if"]
 M -->|포함| N1
 N2["L597 if"]
 M -->|포함| N2
 N3["L598 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ObservationFingerprint` · L602–611

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:602–611](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L602-L611)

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
| 605 | external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgnoreCase) .OrderBy | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderBy<string, string>(System.Func<string, string>, System.Collections.Generic.IComparer<string>?) |
| 605 | external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 605 | external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 605 | external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Append<string>(string) |
| 605 | external.Select(item => item.File.FilePath).Concat | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Concat<string>(System.Collections.Generic.IEnumerable<string>) |
| 605 | external.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>.Select<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT, string>(System.Func<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT, string>) |
| 606 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 608 | Digest | candidate | OverloadResolutionFailure |
| 608 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 608 | paths.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 608 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 609 | FileStamp | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 609 | _resultCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionBackend.CachedResult) |
| 609 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 610 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 610 | DigestFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath) |
| 605 | conditional-expression | 조건에 따라 결과식을 선택합니다: explicitFile is null ? [] : new[] { explicitFile.FilePath } |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgno… |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)) |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath) |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgno… |
| 605 | local-declaration | 지역 변수를 선언합니다: var paths = external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIg |
| 605 | variable-initializer | 변수의 초기값을 지정합니다: paths = external.Select(item => item.File.FilePath).Concat(explicitFile is null ? [] : new[] { explicitFile.FilePath }) .Append(latest.FilePath).Where(path => !string.IsNullOrWhiteSpace(path)).Distinct(StringComparer.OrdinalIgnore |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(coordinateSignature + "\n" + string.Join("\n", paths.Select(path => Path.GetFullPath(path) + "&#124;" + FileStamp(path) + "&#124;" + (_resultCache.TryGetValue(Path.GetFullPath(path), out var cached) ? cached.Sha256 : System… |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", paths.Select(path => Path.GetFullPath(path) + "&#124;" + FileStamp(path) + "&#124;" + (_resultCache.TryGetValue(Path.GetFullPath(path), out var cached) ? cached.Sha256 : System.IO.File.Exists(path) ? DigestFile(p… |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: paths.Select(path => Path.GetFullPath(path) + "&#124;" + FileStamp(path) + "&#124;" + (_resultCache.TryGetValue(Path.GetFullPath(path), out var cached) ? cached.Sha256 : System.IO.File.Exists(path) ? DigestFile(path) : "")) |
| 608 | return | 호출자에게 값 또는 제어를 반환합니다: return Digest(coordinateSignature + "\n" + string.Join("\n", paths.Select(path => Path.GetFullPath(path) + "&#124;" + FileStamp(path) + "&#124;" + (_resultCache.TryGetValue(Path.GetFullPath(path), out var cached) ? cached.Sha256 : System.IO |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileStamp(path) |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _resultCache.TryGetValue(Path.GetFullPath(path), out var cached) |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 609 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultCache.TryGetValue(Path.GetFullPath(path), out var cached) ? cached.Sha256 : System.IO.File.Exists(path) ? DigestFile(path) : "" |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DigestFile(path) |
| 610 | conditional-expression | 조건에 따라 결과식을 선택합니다: System.IO.File.Exists(path) ? DigestFile(path) : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FileStamp` · L613–617

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:613–617](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L613-L617)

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
| 615 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 616 | info.Length.ToString | resolved | string long.ToString(System.IFormatProvider?) |
| 616 | info.LastWriteTimeUtc.Ticks.ToString | resolved | string long.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(path) |
| 615 | local-declaration | 지역 변수를 선언합니다: var info = new FileInfo(path); |
| 615 | variable-initializer | 변수의 초기값을 지정합니다: info = new FileInfo(path) |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.Length.ToString(CultureInfo.InvariantCulture) |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.LastWriteTimeUtc.Ticks.ToString(CultureInfo.InvariantCulture) |
| 616 | conditional-expression | 조건에 따라 결과식을 선택합니다: info.Exists ? info.Length.ToString(CultureInfo.InvariantCulture) + ":" + info.LastWriteTimeUtc.Ticks.ToString(CultureInfo.InvariantCulture) : "" |
| 616 | return | 호출자에게 값 또는 제어를 반환합니다: return info.Exists ? info.Length.ToString(CultureInfo.InvariantCulture) + ":" + info.LastWriteTimeUtc.Ticks.ToString(CultureInfo.InvariantCulture) : ""; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L620–644

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:620–644](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L620-L644)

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
| 622 | selectedRecipe().Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 622 | selectedRecipe | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 623 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 628 | ReadRecipesOffUiAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 629 | ReadLatestOffsetOffUiAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 630 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 631 | selectedRecipe().Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 631 | selectedRecipe | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 632 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 633 | (await recipes.LoadRecipes(token)).SingleOrDefault | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_DEFINITION>.SingleOrDefault<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(System.Func<Drilling.Common.Managers.ST_RECIPE_DEFINITION, bool>) |
| 633 | recipes.LoadRecipes | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Drilling.Common.Managers.CRecipeManager.LoadRecipes(System.Threading.CancellationToken) · Drilling.Common/Managers/CRecipeManager.cs:40 |
| 634 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 635 | Signature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 635 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 635 | ShiftSignature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 636 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 637 | RunIdentity | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 638 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 639 | CurrentSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 641 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 642 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 642 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 642 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 643 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe().Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe() |
| 622 | if | 조건에 따라 분기합니다: if (_recipe is null &#124;&#124; !selectedRecipe().Equals(_recipe.Id, StringComparison.OrdinalIgnoreCase)) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("선택 Recipe가 바뀌었습니다. 현재 Recipe를 다시 불러오세요.") |
| 623 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("선택 Recipe가 바뀌었습니다. 현재 Recipe를 다시 불러오세요."); |
| 624 | local-declaration | 지역 변수를 선언합니다: var recipeId = _recipe.Id; |
| 624 | variable-initializer | 변수의 초기값을 지정합니다: recipeId = _recipe.Id |
| 628 | await | 비동기 완료를 기다립니다: await ReadRecipesOffUiAsync(token) |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRecipesOffUiAsync(token) |
| 629 | await | 비동기 완료를 기다립니다: await ReadLatestOffsetOffUiAsync(recipeId, token) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadLatestOffsetOffUiAsync(recipeId, token) |
| 629 | local-declaration | 지역 변수를 선언합니다: var current = await ReadLatestOffsetOffUiAsync(recipeId, token); |
| 629 | variable-initializer | 변수의 초기값을 지정합니다: current = await ReadLatestOffsetOffUiAsync(recipeId, token) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe().Equals(recipeId, StringComparison.OrdinalIgnoreCase) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe() |
| 631 | if | 조건에 따라 분기합니다: if (!selectedRecipe().Equals(recipeId, StringComparison.OrdinalIgnoreCase)) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("선택 Recipe가 바뀌었습니다. 현재 Recipe를 다시 불러오세요.") |
| 632 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("선택 Recipe가 바뀌었습니다. 현재 Recipe를 다시 불러오세요."); |
| 633 | await | 비동기 완료를 기다립니다: await recipes.LoadRecipes(token) |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await recipes.LoadRecipes(token)).SingleOrDefault(r => r.Id == recipeId) |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipes.LoadRecipes(token) |
| 633 | local-declaration | 지역 변수를 선언합니다: var recipe = (await recipes.LoadRecipes(token)).SingleOrDefault(r => r.Id == recipeId) ?? throw new InvalidOperationException("현재 Recipe가 없습니다."); |
| 633 | variable-initializer | 변수의 초기값을 지정합니다: recipe = (await recipes.LoadRecipes(token)).SingleOrDefault(r => r.Id == recipeId) ?? throw new InvalidOperationException("현재 Recipe가 없습니다.") |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe가 없습니다.") |
| 634 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe가 없습니다.") |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Signature(Parameters(recipe)) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters(recipe) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShiftSignature() |
| 635 | if | 조건에 따라 분기합니다: if (Signature(Parameters(recipe)) + ShiftSignature() != source.Context.CoordinateSignature) |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Recipe 또는 좌표 Setting이 바뀌었습니다. 다시 불러오세요.") |
| 636 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Recipe 또는 좌표 Setting이 바뀌었습니다. 다시 불러오세요."); |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunIdentity() |
| 637 | if | 조건에 따라 분기합니다: if (RunIdentity() != source.Context.RunId) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("기판/가공 완료 회차가 바뀌었습니다. 새 작업공간을 불러오세요.") |
| 638 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("기판/가공 완료 회차가 바뀌었습니다. 새 작업공간을 불러오세요."); |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSimulationModes() |
| 639 | local-declaration | 지역 변수를 선언합니다: var currentModes = CurrentSimulationModes(); |
| 639 | variable-initializer | 변수의 초기값을 지정합니다: currentModes = CurrentSimulationModes() |
| 640 | if | 조건에 따라 분기합니다: if (currentModes.Stage != _sourceStageSimulation &#124;&#124; currentModes.Vision != _sourceVisionSimulation) |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("설비/시뮬레이션 모드가 바뀌었습니다. 현재 모드에서 다시 불러오세요.") |
| 641 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("설비/시뮬레이션 모드가 바뀌었습니다. 현재 모드에서 다시 불러오세요."); |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(current) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(_latest) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(current) |
| 642 | if | 조건에 따라 분기합니다: if (_latest is null &#124;&#124; Revision(current) != Revision(_latest) &#124;&#124; Revision(current) != source.Context.RevisionId) |
| 643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("다른 작업에서 활성 보정이 바뀌었습니다. 현재 보정을 다시 불러오세요.") |
| 643 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("다른 작업에서 활성 보정이 바뀌었습니다. 현재 보정을 다시 불러오세요."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureCurrentAsync"]
 N0["L622 if"]
 M -->|포함| N0
 N1["L631 if"]
 M -->|포함| N1
 N2["L635 if"]
 M -->|포함| N2
 N3["L637 if"]
 M -->|포함| N3
 N4["L640 if"]
 M -->|포함| N4
 N5["L642 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadRecipesOffUiAsync` · L646–647

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:646–647](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L646-L647)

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
| 647 | Task.Run | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> System.Threading.Tasks.Task.Run<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>>(System.Func<System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>>?>, System.Threading.CancellationToken) |
| 647 | recipes.LoadRecipes | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Drilling.Common.Managers.CRecipeManager.LoadRecipes(System.Threading.CancellationToken) · Drilling.Common/Managers/CRecipeManager.cs:40 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => recipes.LoadRecipes(token), token) |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipes.LoadRecipes(token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadLatestOffsetOffUiAsync` · L649–650

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:649–650](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L649-L650)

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
| 650 | Task.Run | candidate | OverloadResolutionFailure |
| 650 | offsets.LoadLatest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => offsets.LoadLatest(recipeId, token), token) |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.LoadLatest(recipeId, token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedOffsetSnapshotAsync` · L652–654

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:652–654](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L652-L654)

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
| 654 | ReadSavedState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 654 | await | 비동기 완료를 기다립니다: await ReadSavedState(source,token, snapshotOnly:true) |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSavedState(source,token, snapshotOnly:true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportFinalOffsetBundleAsync` · L656–664

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:656–664](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L656-L664)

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
| 661 | ReadSavedState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 662 | saved.Adapter.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 661 | await | 비동기 완료를 기다립니다: await ReadSavedState(source,token) |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSavedState(source,token) |
| 661 | local-declaration | 지역 변수를 선언합니다: var saved=await ReadSavedState(source,token); |
| 661 | variable-initializer | 변수의 초기값을 지정합니다: saved=await ReadSavedState(source,token) |
| 662 | await | 비동기 완료를 기다립니다: await saved.Adapter.ExportOffsetBundleAsync(saved.Source,saved.Source.Values,path,false,false,token) |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Adapter.ExportOffsetBundleAsync(saved.Source,saved.Source.Values,path,false,false,token) |
| 663 | return | 호출자에게 값 또는 제어를 반환합니다: return saved.Source.SavedOffsets; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportCurrentOffsetCsvAsync` · L668–703

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:668–703](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L668-L703)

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
| 671 | ReadSavedState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 673 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 674 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 675 | Path.GetFullPath | candidate | OverloadResolutionFailure |
| 676 | RequireOffsetCsvExportPath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 677 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 678 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 678 | SHA256.HashDataAsync | resolved | System.Threading.Tasks.ValueTask<byte[]> System.Security.Cryptography.SHA256.HashDataAsync(System.IO.Stream, System.Threading.CancellationToken) |
| 679 | actualSha.Equals | candidate | OverloadResolutionFailure |
| 680 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 682 | saved.Adapter.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 683 | destination.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 684 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 685 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 686 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 686 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 686 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 689 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 691 | input.CopyToAsync | resolved | System.Threading.Tasks.Task System.IO.Stream.CopyToAsync(System.IO.Stream, System.Threading.CancellationToken) |
| 692 | output.FlushAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.IO.FileStream.FlushAsync(System.Threading.CancellationToken) |
| 692 | output.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |
| 694 | DigestFile(temporary).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 694 | DigestFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 695 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 696 | saved.Adapter.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 697 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 698 | RequireOffsetCsvExportPath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 699 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 702 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 702 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 671 | await | 비동기 완료를 기다립니다: await ReadSavedState(source,token) |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSavedState(source,token) |
| 671 | local-declaration | 지역 변수를 선언합니다: var saved = await ReadSavedState(source,token); |
| 671 | variable-initializer | 변수의 초기값을 지정합니다: saved = await ReadSavedState(source,token) |
| 672 | local-declaration | 지역 변수를 선언합니다: var snapshot = saved.Source.SavedOffsets!; |
| 672 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = saved.Source.SavedOffsets! |
| 673 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(snapshot.FilePath) |
| 673 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(snapshot.FilePath)) |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("저장된 최종 Review Offset CSV가 없습니다. 모델 Offset을 먼저 저장하세요.") |
| 674 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("저장된 최종 Review Offset CSV가 없습니다. 모델 Offset을 먼저 저장하세요."); |
| 675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(snapshot.FilePath) |
| 675 | local-declaration | 지역 변수를 선언합니다: var origin = Path.GetFullPath(snapshot.FilePath); |
| 675 | variable-initializer | 변수의 초기값을 지정합니다: origin = Path.GetFullPath(snapshot.FilePath) |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireOffsetCsvExportPath(origin,path,overwriteConfirmed) |
| 676 | local-declaration | 지역 변수를 선언합니다: var destination = RequireOffsetCsvExportPath(origin,path,overwriteConfirmed); |
| 676 | variable-initializer | 변수의 초기값을 지정합니다: destination = RequireOffsetCsvExportPath(origin,path,overwriteConfirmed) |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(origin,FileMode.Open,FileAccess.Read,FileShare.Read) |
| 677 | using-declaration | 정리할 자원을 선언합니다: await using var input = new FileStream(origin,FileMode.Open,FileAccess.Read,FileShare.Read); |
| 677 | variable-initializer | 변수의 초기값을 지정합니다: input = new FileStream(origin,FileMode.Open,FileAccess.Read,FileShare.Read) |
| 678 | await | 비동기 완료를 기다립니다: await SHA256.HashDataAsync(input,token) |
| 678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(await SHA256.HashDataAsync(input,token)) |
| 678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashDataAsync(input,token) |
| 678 | local-declaration | 지역 변수를 선언합니다: var actualSha = Convert.ToHexString(await SHA256.HashDataAsync(input,token)); |
| 678 | variable-initializer | 변수의 초기값을 지정합니다: actualSha = Convert.ToHexString(await SHA256.HashDataAsync(input,token)) |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actualSha.Equals(snapshot.ContentSha256,StringComparison.OrdinalIgnoreCase) |
| 679 | if | 조건에 따라 분기합니다: if (!actualSha.Equals(snapshot.ContentSha256,StringComparison.OrdinalIgnoreCase)) |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("내보낼 최종 CSV가 변경됐습니다. 현재 파일을 다시 확인하세요.") |
| 680 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("내보낼 최종 CSV가 변경됐습니다. 현재 파일을 다시 확인하세요."); |
| 681 | assignment | 값을 대상에 대입합니다: input.Position = 0 |
| 682 | await | 비동기 완료를 기다립니다: await saved.Adapter.EnsureCurrentAsync(saved.Source,token) |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Adapter.EnsureCurrentAsync(saved.Source,token) |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: destination.Equals(origin,StringComparison.OrdinalIgnoreCase) |
| 683 | if | 조건에 따라 분기합니다: if (destination.Equals(origin,StringComparison.OrdinalIgnoreCase)) |
| 683 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot; |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(destination) |
| 684 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(destination)!; |
| 684 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(destination)! |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,"."+Guid.NewGuid().ToString("N")+".tmp") |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 686 | local-declaration | 지역 변수를 선언합니다: var temporary = Path.Combine(directory,"."+Guid.NewGuid().ToString("N")+".tmp"); |
| 686 | variable-initializer | 변수의 초기값을 지정합니다: temporary = Path.Combine(directory,"."+Guid.NewGuid().ToString("N")+".tmp") |
| 687 | try | 예외 처리 범위입니다: try |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(temporary,FileMode.CreateNew,FileAccess.Write,FileShare.None) |
| 689 | variable-initializer | 변수의 초기값을 지정합니다: output = new FileStream(temporary,FileMode.CreateNew,FileAccess.Write,FileShare.None) |
| 689 | using | 자원 사용과 정리 범위를 지정합니다: using (var output = new FileStream(temporary,FileMode.CreateNew,FileAccess.Write,FileShare.None)) |
| 691 | await | 비동기 완료를 기다립니다: await input.CopyToAsync(output,token) |
| 691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: input.CopyToAsync(output,token) |
| 692 | await | 비동기 완료를 기다립니다: await output.FlushAsync(token) |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.FlushAsync(token) |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Flush(true) |
| 694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DigestFile(temporary).Equals(actualSha,StringComparison.OrdinalIgnoreCase) |
| 694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DigestFile(temporary) |
| 694 | if | 조건에 따라 분기합니다: if (!DigestFile(temporary).Equals(actualSha,StringComparison.OrdinalIgnoreCase)) |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("내보낸 CSV의 원문 SHA를 확인하지 못했습니다. 최종 파일은 만들지 않았습니다.") |
| 695 | throw | 예외를 발생/전달합니다: throw new IOException("내보낸 CSV의 원문 SHA를 확인하지 못했습니다. 최종 파일은 만들지 않았습니다."); |
| 696 | await | 비동기 완료를 기다립니다: await saved.Adapter.EnsureCurrentAsync(saved.Source,token) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Adapter.EnsureCurrentAsync(saved.Source,token) |
| 697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireOffsetCsvExportPath(origin,destination,overwriteConfirmed) |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporary,destination,overwrite:overwriteConfirmed) |
| 700 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot; |
| 702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporary) |
| 702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporary) |
| 702 | finally | 종료 정리 구간입니다: finally |
| 702 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporary)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportCurrentOffsetCsvAsync"]
 N0["L673 if"]
 M -->|포함| N0
 N1["L679 if"]
 M -->|포함| N1
 N2["L683 if"]
 M -->|포함| N2
 N3["L687 try"]
 M -->|포함| N3
 N4["L689 using"]
 N3 -->|포함| N4
 N5["L694 if"]
 N3 -->|포함| N5
 N6["L702 finally"]
 N3 -->|포함| N6
 N7["L702 if"]
 N3 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireOffsetCsvExportPath` · L705–730

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:705–730](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L705-L730)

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
| 707 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 708 | Path.GetExtension(destination).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 708 | Path.GetExtension | resolved | string? System.IO.Path.GetExtension(string?) |
| 709 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 710 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 711 | Regex.IsMatch | resolved | bool System.Text.RegularExpressions.Regex.IsMatch(string, string, System.Text.RegularExpressions.RegexOptions) |
| 712 | name.EndsWith | resolved | bool string.EndsWith(char) |
| 712 | name.EndsWith | resolved | bool string.EndsWith(char) |
| 713 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 714 | AssertNoLinkedCsvPath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 715 | destination.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 716 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 717 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 718 | directory.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 719 | name.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 720 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 721 | Directory.GetParent | candidate | OverloadResolutionFailure |
| 722 | Directory.GetParent | resolved | System.IO.DirectoryInfo? System.IO.Directory.GetParent(string) |
| 723 | IsInsidePath | candidate | OverloadResolutionFailure |
| 724 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 725 | FindGitAncestor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 725 | IsRecipeConfigurationPath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 726 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 727 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 727 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 728 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 707 | local-declaration | 지역 변수를 선언합니다: var destination = Path.GetFullPath(path); |
| 707 | variable-initializer | 변수의 초기값을 지정합니다: destination = Path.GetFullPath(path) |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(destination).Equals(".csv",StringComparison.OrdinalIgnoreCase) |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(destination) |
| 708 | if | 조건에 따라 분기합니다: if (!Path.GetExtension(destination).Equals(".csv",StringComparison.OrdinalIgnoreCase)) |
| 709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 Offset은 .csv 파일로 내보내세요.") |
| 709 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 Offset은 .csv 파일로 내보내세요."); |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(destination) |
| 710 | local-declaration | 지역 변수를 선언합니다: var name = Path.GetFileName(destination); |
| 710 | variable-initializer | 변수의 초기값을 지정합니다: name = Path.GetFileName(destination) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.IsMatch(name,@"^(CON&#124;PRN&#124;AUX&#124;NUL&#124;COM[1-9]&#124;LPT[1-9])(?:\.&#124;$)",RegexOptions.IgnoreCase&#124;RegexOptions.CultureInvariant) |
| 711 | if | 조건에 따라 분기합니다: if (Regex.IsMatch(name,@"^(CON&#124;PRN&#124;AUX&#124;NUL&#124;COM[1-9]&#124;LPT[1-9])(?:\.&#124;$)",RegexOptions.IgnoreCase&#124;RegexOptions.CultureInvariant) &#124;&#124; name.EndsWith('.') &#124;&#124; name.EndsWith(' ')) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.EndsWith('.') |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.EndsWith(' ') |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("일반 CSV 파일 이름을 사용하세요.") |
| 713 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("일반 CSV 파일 이름을 사용하세요."); |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertNoLinkedCsvPath(destination) |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: destination.Equals(origin,StringComparison.OrdinalIgnoreCase) |
| 715 | if | 조건에 따라 분기합니다: if (destination.Equals(origin,StringComparison.OrdinalIgnoreCase)) |
| 715 | return | 호출자에게 값 또는 제어를 반환합니다: return destination; |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(origin) |
| 716 | local-declaration | 지역 변수를 선언합니다: var live = Path.GetDirectoryName(origin)!; |
| 716 | variable-initializer | 변수의 초기값을 지정합니다: live = Path.GetDirectoryName(origin)! |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(destination) |
| 717 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(destination)!; |
| 717 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(destination)! |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: directory.Equals(live,StringComparison.OrdinalIgnoreCase) |
| 718 | local-declaration | 지역 변수를 선언합니다: var inLiveDirectory = directory.Equals(live,StringComparison.OrdinalIgnoreCase); |
| 718 | variable-initializer | 변수의 초기값을 지정합니다: inLiveDirectory = directory.Equals(live,StringComparison.OrdinalIgnoreCase) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.EndsWith("_reviewoffset.csv",StringComparison.OrdinalIgnoreCase) |
| 719 | if | 조건에 따라 분기합니다: if (inLiveDirectory && name.EndsWith("_reviewoffset.csv",StringComparison.OrdinalIgnoreCase)) |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("이 폴더의 *_reviewoffset.csv 이름은 활성 보정 이력용입니다. 예: 비교용_export.csv로 내보내세요. 기존 활성 파일은 바꾸지 않습니다.") |
| 720 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("이 폴더의 *_reviewoffset.csv 이름은 활성 보정 이력용입니다. 예: 비교용_export.csv로 내보내세요. 기존 활성 파일은 바꾸지 않습니다."); |
| 721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(offsets.RootPath) |
| 721 | foreach | 컬렉션 요소를 순회합니다: foreach (var root in new[]{Directory.GetParent(offsets.RootPath)?.FullName ?? offsets.RootPath, Directory.GetParent(results.RootPath)?.FullName ?? results.RootPath,StateDirectory}) |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(results.RootPath) |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsInsidePath(destination,root) |
| 723 | if | 조건에 따라 분기합니다: if (!inLiveDirectory && IsInsidePath(destination,root)) |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("다른 모델·설정·측정·자동보관 폴더에는 내보내지 않습니다. 현재 CSV 폴더 또는 일반 사용자 폴더를 선택하세요.") |
| 724 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("다른 모델·설정·측정·자동보관 폴더에는 내보내지 않습니다. 현재 CSV 폴더 또는 일반 사용자 폴더를 선택하세요."); |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindGitAncestor(directory) |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsRecipeConfigurationPath(directory) |
| 725 | if | 조건에 따라 분기합니다: if (!inLiveDirectory && (FindGitAncestor(directory) is not null &#124;&#124; IsRecipeConfigurationPath(directory))) |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("다른 프로젝트 또는 Recipe 설정 폴더에는 내보내지 않습니다. 일반 사용자 폴더를 선택하세요.") |
| 726 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("다른 프로젝트 또는 Recipe 설정 폴더에는 내보내지 않습니다. 일반 사용자 폴더를 선택하세요."); |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(destination) |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(destination) |
| 727 | if | 조건에 따라 분기합니다: if (Directory.Exists(destination) &#124;&#124; System.IO.File.Exists(destination) && !overwriteConfirmed) |
| 728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("동일한 이름의 파일이 이미 있습니다. 저장창에서 덮어쓰기를 직접 확인하거나 다른 이름을 선택하세요.") |
| 728 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("동일한 이름의 파일이 이미 있습니다. 저장창에서 덮어쓰기를 직접 확인하거나 다른 이름을 선택하세요."); |
| 729 | return | 호출자에게 값 또는 제어를 반환합니다: return destination; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireOffsetCsvExportPath"]
 N0["L708 if"]
 M -->|포함| N0
 N1["L711 if"]
 M -->|포함| N1
 N2["L715 if"]
 M -->|포함| N2
 N3["L719 if"]
 M -->|포함| N3
 N4["L721 foreach"]
 M -->|포함| N4
 N5["L723 if"]
 N4 -->|포함| N5
 N6["L725 if"]
 M -->|포함| N6
 N7["L727 if"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsInsidePath` · L732–737

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:732–737](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L732-L737)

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
| 734 | Path.GetFullPath(root).TrimEnd | resolved | string string.TrimEnd(params System.ReadOnlySpan<char>) |
| 734 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 735 | path.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 736 | path.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(root) |
| 734 | local-declaration | 지역 변수를 선언합니다: var prefix = Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar); |
| 734 | variable-initializer | 변수의 초기값을 지정합니다: prefix = Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: path.Equals(prefix,StringComparison.OrdinalIgnoreCase) |
| 735 | return | 호출자에게 값 또는 제어를 반환합니다: return path.Equals(prefix,StringComparison.OrdinalIgnoreCase) &#124;&#124; path.StartsWith(prefix+Path.DirectorySeparatorChar,StringComparison.OrdinalIgnoreCase); |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: path.StartsWith(prefix+Path.DirectorySeparatorChar,StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindGitAncestor` · L738–743

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:738–743](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L738-L743)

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
| 740 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 741 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 741 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 741 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 741 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 740 | assignment | 값을 대상에 대입합니다: current=current.Parent |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(directory) |
| 740 | variable-initializer | 변수의 초기값을 지정합니다: current = new DirectoryInfo(directory) |
| 740 | for | 초기화·조건·증감이 있는 반복입니다: for (var current = new DirectoryInfo(directory); current is not null; current=current.Parent) |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(Path.Combine(current.FullName,".git")) |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(current.FullName,".git") |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(Path.Combine(current.FullName,".git")) |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(current.FullName,".git") |
| 741 | if | 조건에 따라 분기합니다: if (Directory.Exists(Path.Combine(current.FullName,".git")) &#124;&#124; System.IO.File.Exists(Path.Combine(current.FullName,".git"))) |
| 741 | return | 호출자에게 값 또는 제어를 반환합니다: return current.FullName; |
| 742 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindGitAncestor"]
 N0["L740 for"]
 M -->|포함| N0
 N1["L741 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsRecipeConfigurationPath` · L744–750

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:744–750](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L744-L750)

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
| 746 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 747 | current.Name.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 748 | .Name.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 746 | assignment | 값을 대상에 대입합니다: current=current.Parent |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(directory) |
| 746 | variable-initializer | 변수의 초기값을 지정합니다: current = new DirectoryInfo(directory) |
| 746 | for | 초기화·조건·증감이 있는 반복입니다: for (var current = new DirectoryInfo(directory); current is not null; current=current.Parent) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Name.Equals("RECIPE",StringComparison.OrdinalIgnoreCase) |
| 747 | if | 조건에 따라 분기합니다: if (current.Name.Equals("RECIPE",StringComparison.OrdinalIgnoreCase) && current.Parent?.Name.Equals("Config",StringComparison.OrdinalIgnoreCase)==true) |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Name.Equals("Config",StringComparison.OrdinalIgnoreCase) |
| 748 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 749 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsRecipeConfigurationPath"]
 N0["L746 for"]
 M -->|포함| N0
 N1["L747 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindRecipeOffsetDirectory` · L751–757

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:751–757](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L751-L757)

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
| 753 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 754 | current.Name.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 755 | .Name.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 753 | assignment | 값을 대상에 대입합니다: current=current.Parent |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(directory) |
| 753 | variable-initializer | 변수의 초기값을 지정합니다: current = new DirectoryInfo(directory) |
| 753 | for | 초기화·조건·증감이 있는 반복입니다: for (var current = new DirectoryInfo(directory); current is not null; current=current.Parent) |
| 754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Name.EndsWith("_reviewoffset",StringComparison.OrdinalIgnoreCase) |
| 754 | if | 조건에 따라 분기합니다: if (current.Name.EndsWith("_reviewoffset",StringComparison.OrdinalIgnoreCase) && current.Parent?.Name.Equals("RECIPE",StringComparison.OrdinalIgnoreCase)==true) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Name.Equals("RECIPE",StringComparison.OrdinalIgnoreCase) |
| 755 | return | 호출자에게 값 또는 제어를 반환합니다: return current.FullName; |
| 756 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindRecipeOffsetDirectory"]
 N0["L753 for"]
 M -->|포함| N0
 N1["L754 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AssertNoLinkedCsvPath` · L758–765

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:758–765](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L758-L765)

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
| 760 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 760 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 762 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 763 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 763 | System.IO.File.GetAttributes | resolved | System.IO.FileAttributes System.IO.File.GetAttributes(string) |
| 764 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 760 | assignment | 값을 대상에 대입합니다: current=current.Parent |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(Path.GetDirectoryName(path)!) |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 760 | variable-initializer | 변수의 초기값을 지정합니다: current = new DirectoryInfo(Path.GetDirectoryName(path)!) |
| 760 | for | 초기화·조건·증감이 있는 반복입니다: for (var current = new DirectoryInfo(Path.GetDirectoryName(path)!); current is not null; current=current.Parent) |
| 761 | if | 조건에 따라 분기합니다: if (current.Exists && (current.Attributes & FileAttributes.ReparsePoint)!=0) |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("연결된 경로에는 CSV를 내보내지 않습니다. 실제 폴더를 선택하세요.") |
| 762 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("연결된 경로에는 CSV를 내보내지 않습니다. 실제 폴더를 선택하세요."); |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.GetAttributes(path) |
| 763 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(path) && (System.IO.File.GetAttributes(path)&FileAttributes.ReparsePoint)!=0) |
| 764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("연결된 CSV 파일은 자동으로 바꾸지 않습니다.") |
| 764 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("연결된 CSV 파일은 자동으로 바꾸지 않습니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AssertNoLinkedCsvPath"]
 N0["L760 for"]
 M -->|포함| N0
 N1["L761 if"]
 N0 -->|포함| N1
 N2["L763 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedState` · L769–860

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:769–860](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L769-L860)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionBackend.SavedRead> Drilling.UI.Menu.Menus.CManualInspectionBackend.ReadSavedState(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken, bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionBackend.SavedRead> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:8790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| snapshotOnly | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 773 | new CManualInspectionBackend | candidate | NotCreatable |
| 774 | selectedRecipe | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 775 | selected.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 776 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 777 | (await reader.ReadRecipesOffUiAsync(token)).SingleOrDefault | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_DEFINITION>.SingleOrDefault<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(System.Func<Drilling.Common.Managers.ST_RECIPE_DEFINITION, bool>) |
| 777 | reader.ReadRecipesOffUiAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 777 | recipe.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 778 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 779 | CurrentSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 783 | reader.RunIdentity | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 785 | reader.Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 786 | reader.CoordinateSignature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 787 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 788 | Task.Run | candidate | OverloadResolutionFailure |
| 788 | offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 789 | reader._latest.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 790 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 791 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>(System.Func<System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>?>, System.Threading.CancellationToken) |
| 791 | reader.RestoreLegacyInitializationMetadata | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 792 | CReviewOffsetData.RemoveFromParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.RemoveFromParameters(System.Collections.Generic.IDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1207 |
| 793 | reader._shiftX.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 794 | reader._shiftY.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 795 | Int | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 796 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 797 | Task.Run | candidate | OverloadResolutionFailure |
| 799 | source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 799 | source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 799 | source.Points.Select(point=>point.BeamNo).Append | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Append<int>(int) |
| 799 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 799 | Math.Min | resolved | int System.Math.Min(int, int) |
| 800 | beams.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 800 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 801 | beams.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, Drilling.Common.Review.ST_REVIEW_PLAN>(System.Func<int, int>, System.Func<int, Drilling.Common.Review.ST_REVIEW_PLAN>) |
| 802 | review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 805 | CReviewOffsetData.WithOffsets | resolved | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.WithOffsets(System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1232 |
| 808 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 809 | process.Shots.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ToDictionary<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 809 | OffsetKey | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 811 | reader._latest.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 811 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 812 | reader._plans.Values.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN>.Sum<Drilling.Common.Review.ST_REVIEW_PLAN>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN, int>) |
| 813 | new List<ST_MANUAL_POINT> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.List(int) |
| 814 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(int, System.Collections.Generic.IEqualityComparer<string>?) |
| 815 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 816 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 817 | reader._plans.Values.SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN>.SelectMany<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>) |
| 819 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 821 | new ST_MANUAL_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 823 | Math.Max | resolved | int System.Math.Max(int, int) |
| 823 | Math.Max | resolved | int System.Math.Max(int, int) |
| 826 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 827 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 827 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 829 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 830 | CManualInspectionCoordinateBridge.FromFile | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37 |
| 830 | Math.Max | resolved | int System.Math.Max(int, int) |
| 831 | applied.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 833 | empty.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 834 | empty.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 836 | points.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Add(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 836 | values.Add | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Add(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 839 | reader._targets.Add | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Add(string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 843 | points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 845 | geometry.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 848 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 851 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 852 | points.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.AsReadOnly() |
| 852 | new ReadOnlyDictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 852 | applied.ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 853 | empty.ToFrozenSet | resolved | System.Collections.Frozen.FrozenSet<string> System.Collections.Generic.IEnumerable<string>.ToFrozenSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 854 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 856 | SavedSnapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 858 | reader.EnsureCurrentAsync | candidate | OverloadResolutionFailure |
| 859 | new | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionBackend(review,recipes,settings,results,offsets,selectedRecipe,manager,guard,simulationModes) |
| 773 | local-declaration | 지역 변수를 선언합니다: var reader=new CManualInspectionBackend(review,recipes,settings,results,offsets,selectedRecipe,manager,guard,simulationModes); |
| 773 | variable-initializer | 변수의 초기값을 지정합니다: reader=new CManualInspectionBackend(review,recipes,settings,results,offsets,selectedRecipe,manager,guard,simulationModes) |
| 774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipe() |
| 774 | local-declaration | 지역 변수를 선언합니다: var selected=selectedRecipe(); |
| 774 | variable-initializer | 변수의 초기값을 지정합니다: selected=selectedRecipe() |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Equals(source.Context.RecipeId,StringComparison.OrdinalIgnoreCase) |
| 775 | if | 조건에 따라 분기합니다: if (!selected.Equals(source.Context.RecipeId,StringComparison.OrdinalIgnoreCase)) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("선택 모델이 달라 최종 저장 보정을 연결하지 않았습니다.") |
| 776 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("선택 모델이 달라 최종 저장 보정을 연결하지 않았습니다."); |
| 777 | await | 비동기 완료를 기다립니다: await reader.ReadRecipesOffUiAsync(token) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await reader.ReadRecipesOffUiAsync(token)).SingleOrDefault(recipe=>recipe.Id.Equals(selected,StringComparison.OrdinalIgnoreCase)) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.ReadRecipesOffUiAsync(token) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Id.Equals(selected,StringComparison.OrdinalIgnoreCase) |
| 777 | assignment | 값을 대상에 대입합니다: reader._recipe=(await reader.ReadRecipesOffUiAsync(token)).SingleOrDefault(recipe=>recipe.Id.Equals(selected,StringComparison.OrdinalIgnoreCase)) ?? throw new InvalidOperationException("현재 모델이 없습니다.") |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 모델이 없습니다.") |
| 778 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 모델이 없습니다.") |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSimulationModes() |
| 779 | local-declaration | 지역 변수를 선언합니다: var currentModes=CurrentSimulationModes(); |
| 779 | variable-initializer | 변수의 초기값을 지정합니다: currentModes=CurrentSimulationModes() |
| 780 | assignment | 값을 대상에 대입합니다: reader._sourceStageSimulation=currentModes.Stage |
| 781 | assignment | 값을 대상에 대입합니다: reader._sourceVisionSimulation=currentModes.Vision |
| 782 | assignment | 값을 대상에 대입합니다: reader._sourceSimulation=currentModes.Stage&&currentModes.Vision |
| 783 | assignment | 값을 대상에 대입합니다: reader._sourceRun=reader.RunIdentity() |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.RunIdentity() |
| 784 | assignment | 값을 대상에 대입합니다: reader._shiftX=source.ShiftOffsetXmm |
| 784 | assignment | 값을 대상에 대입합니다: reader._shiftY=source.ShiftOffsetYmm |
| 785 | assignment | 값을 대상에 대입합니다: reader._parameters=reader.Parameters(reader._recipe) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.Parameters(reader._recipe) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.CoordinateSignature() |
| 786 | if | 조건에 따라 분기합니다: if (reader._sourceRun!=source.Context.RunId &#124;&#124; reader.CoordinateSignature()!=source.Context.CoordinateSignature) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("모델·기판 회차·좌표 기준이 달라 최종 저장 보정을 연결하지 않았습니다.") |
| 787 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("모델·기판 회차·좌표 기준이 달라 최종 저장 보정을 연결하지 않았습니다."); |
| 788 | assignment | 값을 대상에 대입합니다: reader._latest=await Task.Run(()=>offsets.LoadLatest(selected,token),token) |
| 788 | await | 비동기 완료를 기다립니다: await Task.Run(()=>offsets.LoadLatest(selected,token),token) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>offsets.LoadLatest(selected,token),token) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.LoadLatest(selected,token) |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._latest.RecipeId.Equals(selected,StringComparison.OrdinalIgnoreCase) |
| 789 | if | 조건에 따라 분기합니다: if (!reader._latest.RecipeId.Equals(selected,StringComparison.OrdinalIgnoreCase)) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("최종 보정 파일의 모델이 다릅니다.") |
| 790 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("최종 보정 파일의 모델이 다릅니다."); |
| 791 | assignment | 값을 대상에 대입합니다: reader._latest=await Task.Run(()=>reader.RestoreLegacyInitializationMetadata(reader._latest,token),token) |
| 791 | await | 비동기 완료를 기다립니다: await Task.Run(()=>reader.RestoreLegacyInitializationMetadata(reader._latest,token),token) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>reader.RestoreLegacyInitializationMetadata(reader._latest,token),token) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.RestoreLegacyInitializationMetadata(reader._latest,token) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.RemoveFromParameters(reader._parameters) |
| 793 | assignment | 값을 대상에 대입합니다: reader._parameters["SHIFT_OFFSET_X"]=reader._shiftX.ToString("R",CultureInfo.InvariantCulture) |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._shiftX.ToString("R",CultureInfo.InvariantCulture) |
| 794 | assignment | 값을 대상에 대입합니다: reader._parameters["SHIFT_OFFSET_Y"]=reader._shiftY.ToString("R",CultureInfo.InvariantCulture) |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._shiftY.ToString("R",CultureInfo.InvariantCulture) |
| 795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Int(reader._parameters,"SPLITED_BEAM_COUNT") |
| 795 | local-declaration | 지역 변수를 선언합니다: var split=Int(reader._parameters,"SPLITED_BEAM_COUNT"); |
| 795 | variable-initializer | 변수의 초기값을 지정합니다: split=Int(reader._parameters,"SPLITED_BEAM_COUNT") |
| 796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("최종 보정의 Beam 구성을 확인하세요.") |
| 796 | if | 조건에 따라 분기합니다: if (split<1) |
| 796 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("최종 보정의 Beam 구성을 확인하세요."); |
| 797 | await | 비동기 완료를 기다립니다: await Task.Run(()=> { var beams=source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray(); if(beams.Any(beam=>beam<1 &#124;&#124; beam>checked(split*split))) throw new InvalidDataException("최종  |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=> { var beams=source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray(); if(beams.Any(beam=>beam<1 &#124;&#124; beam>checked(split*split))) throw new InvalidDataException(… |
| 797 | local-declaration | 지역 변수를 선언합니다: var current=await Task.Run(()=> { var beams=source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray(); if(beams.Any(beam=>beam<1 &#124;&#124; beam>checked(split*split))) throw new InvalidDataEx |
| 797 | variable-initializer | 변수의 초기값을 지정합니다: current=await Task.Run(()=> { var beams=source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray(); if(beams.Any(beam=>beam<1 &#124;&#124; beam>checked(split*split))) throw new InvalidDataExcept |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray() |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct() |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.BeamNo) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(11,checked(split*split)) |
| 799 | local-declaration | 지역 변수를 선언합니다: var beams=source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray(); |
| 799 | variable-initializer | 변수의 초기값을 지정합니다: beams=source.Points.Select(point=>point.BeamNo).Append(Math.Min(11,checked(split*split))).Distinct().ToArray() |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beams.Any(beam=>beam<1 &#124;&#124; beam>checked(split*split)) |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("최종 보정의 Beam 범위가 다릅니다.") |
| 800 | if | 조건에 따라 분기합니다: if (beams.Any(beam=>beam<1 &#124;&#124; beam>checked(split*split))) |
| 800 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("최종 보정의 Beam 범위가 다릅니다."); |
| 801 | assignment | 값을 대상에 대입합니다: reader._plans=beams.ToDictionary(beam=>beam, beam=>review.CreateAllPlan(reader._recipe,beam,reader._shiftX,reader._shiftY)) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beams.ToDictionary(beam=>beam, beam=>review.CreateAllPlan(reader._recipe,beam,reader._shiftX,reader._shiftY)) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.CreateAllPlan(reader._recipe,beam,reader._shiftX,reader._shiftY) |
| 805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.WithOffsets(reader._parameters, reader._latest) |
| 805 | local-declaration | 지역 변수를 선언합니다: var parameters=CReviewOffsetData.WithOffsets(reader._parameters, reader._latest); |
| 805 | variable-initializer | 변수의 초기값을 지정합니다: parameters=CReviewOffsetData.WithOffsets(reader._parameters, reader._latest) |
| 806 | if | 조건에 따라 분기합니다: if (!snapshotOnly) |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(parameters) |
| 808 | local-declaration | 지역 변수를 선언합니다: var process=CShotCoordinatePlanBuilder.Build(parameters); |
| 808 | variable-initializer | 변수의 초기값을 지정합니다: process=CShotCoordinatePlanBuilder.Build(parameters) |
| 809 | assignment | 값을 대상에 대입합니다: reader._shots=process.Shots.ToDictionary(shot=>OffsetKey(shot.CellNo,shot.CellShotNo),StringComparer.Ordinal) |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: process.Shots.ToDictionary(shot=>OffsetKey(shot.CellNo,shot.CellShotNo),StringComparer.Ordinal) |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetKey(shot.CellNo,shot.CellShotNo) |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotId) |
| 811 | local-declaration | 지역 변수를 선언합니다: var rows=reader._latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.OrdinalIgnoreCase); |
| 811 | variable-initializer | 변수의 초기값을 지정합니다: rows=reader._latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._plans.Values.Sum(plan=>plan.Points.Count) |
| 812 | local-declaration | 지역 변수를 선언합니다: var capacity=reader._plans.Values.Sum(plan=>plan.Points.Count); |
| 812 | variable-initializer | 변수의 초기값을 지정합니다: capacity=reader._plans.Values.Sum(plan=>plan.Points.Count) |
| 813 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_MANUAL_POINT>(capacity) |
| 813 | local-declaration | 지역 변수를 선언합니다: var points=new List<ST_MANUAL_POINT>(capacity); |
| 813 | variable-initializer | 변수의 초기값을 지정합니다: points=new List<ST_MANUAL_POINT>(capacity) |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>(capacity,StringComparer.Ordinal) |
| 814 | local-declaration | 지역 변수를 선언합니다: var values=new Dictionary<string,ST_MANUAL_OFFSET>(capacity,StringComparer.Ordinal); |
| 814 | variable-initializer | 변수의 초기값을 지정합니다: values=new Dictionary<string,ST_MANUAL_OFFSET>(capacity,StringComparer.Ordinal) |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 815 | local-declaration | 지역 변수를 선언합니다: var applied=new HashSet<string>(StringComparer.Ordinal); |
| 815 | variable-initializer | 변수의 초기값을 지정합니다: applied=new HashSet<string>(StringComparer.Ordinal) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 816 | local-declaration | 지역 변수를 선언합니다: var empty=new HashSet<string>(StringComparer.Ordinal); |
| 816 | variable-initializer | 변수의 초기값을 지정합니다: empty=new HashSet<string>(StringComparer.Ordinal) |
| 817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._plans.Values.SelectMany(plan=>plan.Points) |
| 817 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in reader._plans.Values.SelectMany(plan=>plan.Points)) |
| 819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 820 | local-declaration | 지역 변수를 선언합니다: var key=$"C{target.CellNo}/H{target.HeadNo}/S{target.ShotNo}/B{target.BeamNo}"; |
| 820 | variable-initializer | 변수의 초기값을 지정합니다: key=$"C{target.CellNo}/H{target.HeadNo}/S{target.ShotNo}/B{target.BeamNo}" |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_POINT(key,target.CellNo,target.HeadNo,target.ShotNo,target.BeamNo,target.DesignX,target.DesignY) { Row=(target.ShotNo-1)/Math.Max(1,target.PixelCountX),Column=(target.ShotNo-1)%Math.Max(1,target.PixelCountX… |
| 821 | local-declaration | 지역 변수를 선언합니다: var point=new ST_MANUAL_POINT(key,target.CellNo,target.HeadNo,target.ShotNo,target.BeamNo,target.DesignX,target.DesignY) { Row=(target.ShotNo-1)/Math.Max(1,target.PixelCountX),Column=(target.ShotNo-1)%Math.Max(1,target.PixelCountX |
| 821 | variable-initializer | 변수의 초기값을 지정합니다: point=new ST_MANUAL_POINT(key,target.CellNo,target.HeadNo,target.ShotNo,target.BeamNo,target.DesignX,target.DesignY) { Row=(target.ShotNo-1)/Math.Max(1,target.PixelCountX),Column=(target.ShotNo-1)%Math.Max(1,target.PixelCountX), M |
| 823 | assignment | 값을 대상에 대입합니다: Row=(target.ShotNo-1)/Math.Max(1,target.PixelCountX) |
| 823 | assignment | 값을 대상에 대입합니다: Column=(target.ShotNo-1)%Math.Max(1,target.PixelCountX) |
| 823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1,target.PixelCountX) |
| 823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1,target.PixelCountX) |
| 824 | assignment | 값을 대상에 대입합니다: Masked=!target.Use &#124;&#124; target.HeadNo<=0 &#124;&#124; target.ExclusionReason.Length>0 |
| 826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 826 | local-declaration | 지역 변수를 선언합니다: var matrix=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX); |
| 826 | variable-initializer | 변수의 초기값을 지정합니다: matrix=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue($"{target.CellNo}:{Normalize(matrix)}",out var row) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(matrix) |
| 828 | if | 조건에 따라 분기합니다: if (row is { IsDesignCoordinate:false,IsMeasurementOffsetInitialized:false } && target.HeadNo is <1 or >8) |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"최종 보정의 Head가 미배정되어 SCANNER→DESIGN 변환을 확정할 수 없습니다. 파일: {reader._latest.FilePath} · Cell {target.CellNo} / Shot {matrix}. 실제 Head 배정 또는 원본 좌표계를 확인하세요.") |
| 829 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"최종 보정의 Head가 미배정되어 SCANNER→DESIGN 변환을 확정할 수 없습니다. 파일: {reader._latest.FilePath} · Cell {target.CellNo} / Shot {matrix}. 실제 Head 배정 또는 원본 좌표계를 확인하세요."); |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(row,reader._parameters,Math.Max(1,target.HeadNo)) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1,target.HeadNo) |
| 830 | conditional-expression | 조건에 따라 결과식을 선택합니다: row is null?ST_MANUAL_OFFSET.Zero:CManualInspectionCoordinateBridge.FromFile(row,reader._parameters,Math.Max(1,target.HeadNo)) |
| 830 | local-declaration | 지역 변수를 선언합니다: var basis=row is null?ST_MANUAL_OFFSET.Zero:CManualInspectionCoordinateBridge.FromFile(row,reader._parameters,Math.Max(1,target.HeadNo)); |
| 830 | variable-initializer | 변수의 초기값을 지정합니다: basis=row is null?ST_MANUAL_OFFSET.Zero:CManualInspectionCoordinateBridge.FromFile(row,reader._parameters,Math.Max(1,target.HeadNo)) |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: applied.Add(key) |
| 831 | if | 조건에 따라 분기합니다: if (row is not null) |
| 832 | local-declaration | 지역 변수를 선언합니다: var offsetKey=point.OffsetKey; |
| 832 | variable-initializer | 변수의 초기값을 지정합니다: offsetKey=point.OffsetKey |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: empty.Add(offsetKey) |
| 833 | if | 조건에 따라 분기합니다: if (row is null &#124;&#124; row.IsMeasurementOffsetInitialized) |
| 834 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=empty.Contains(offsetKey) |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: empty.Contains(offsetKey) |
| 834 | assignment | 값을 대상에 대입합니다: point=point with { IsMeasurementOffsetInitialized=empty.Contains(offsetKey),HasAppliedOffsetEvidence=row is { IsMeasurementOffsetInitialized:false } && (row.IsDesignCoordinate &#124;&#124; target.HeadNo is >=1 and <=8) } |
| 834 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=row is { IsMeasurementOffsetInitialized:false } && (row.IsDesignCoordinate &#124;&#124; target.HeadNo is >=1 and <=8) |
| 836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Add(point) |
| 836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Add(key,basis) |
| 837 | if | 조건에 따라 분기합니다: if (!snapshotOnly) |
| 839 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader._targets.Add(key,target) |
| 840 | assignment | 값을 대상에 대입합니다: reader._baseline[offsetKey]=basis |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToDictionary(point=>point.Key,StringComparer.Ordinal) |
| 843 | local-declaration | 지역 변수를 선언합니다: var geometry=points.ToDictionary(point=>point.Key,StringComparer.Ordinal); |
| 843 | variable-initializer | 변수의 초기값을 지정합니다: geometry=points.ToDictionary(point=>point.Key,StringComparer.Ordinal) |
| 844 | foreach | 컬렉션 요소를 순회합니다: foreach (var original in source.Points) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.TryGetValue(original.Key,out var actual) |
| 845 | if | 조건에 따라 분기합니다: if (!geometry.TryGetValue(original.Key,out var actual) &#124;&#124; original.CellNo!=actual.CellNo &#124;&#124; original.HeadNo!=actual.HeadNo &#124;&#124; original.ShotNo!=actual.ShotNo &#124;&#124; original.BeamNo!=actual.BeamNo &#124;&#124; original.Masked!=actual.Masked…) |
| 848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("작업 화면과 현재 모델의 실제 위치가 달라 최종 저장 보정을 연결하지 않았습니다.") |
| 848 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("작업 화면과 현재 모델의 실제 위치가 달라 최종 저장 보정을 연결하지 않았습니다."); |
| 849 | local-declaration | 지역 변수를 선언합니다: var result=source with { Context=source.Context with { RevisionId=Revision(reader._latest),SourceResultPath="" }, Points=points.AsReadOnly(),Values=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(values),AppliedOffsetKeys=applied. |
| 849 | variable-initializer | 변수의 초기값을 지정합니다: result=source with { Context=source.Context with { RevisionId=Revision(reader._latest),SourceResultPath="" }, Points=points.AsReadOnly(),Values=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(values),AppliedOffsetKeys=applied.ToFr |
| 851 | assignment | 값을 대상에 대입합니다: Context=source.Context with { RevisionId=Revision(reader._latest),SourceResultPath="" } |
| 851 | assignment | 값을 대상에 대입합니다: RevisionId=Revision(reader._latest) |
| 851 | assignment | 값을 대상에 대입합니다: SourceResultPath="" |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(reader._latest) |
| 852 | assignment | 값을 대상에 대입합니다: Points=points.AsReadOnly() |
| 852 | assignment | 값을 대상에 대입합니다: Values=new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(values) |
| 852 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys=applied.ToFrozenSet(StringComparer.Ordinal) |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.AsReadOnly() |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string,ST_MANUAL_OFFSET>(values) |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: applied.ToFrozenSet(StringComparer.Ordinal) |
| 853 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=empty.ToFrozenSet(StringComparer.Ordinal) |
| 853 | assignment | 값을 대상에 대입합니다: SourcePath="" |
| 853 | assignment | 값을 대상에 대입합니다: SavedOffsets=null |
| 853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: empty.ToFrozenSet(StringComparer.Ordinal) |
| 854 | assignment | 값을 대상에 대입합니다: InitializationCellNos=[] |
| 854 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=new HashSet<string>(StringComparer.Ordinal) |
| 854 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=true |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 856 | assignment | 값을 대상에 대입합니다: SavedOffsets=SavedSnapshot(result,reader._latest) |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedSnapshot(result,reader._latest) |
| 856 | return | 호출자에게 값 또는 제어를 반환합니다: return result with { SavedOffsets=SavedSnapshot(result,reader._latest) }; |
| 858 | await | 비동기 완료를 기다립니다: await reader.EnsureCurrentAsync(current,token) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.EnsureCurrentAsync(current,token) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(reader,current) |
| 859 | return | 호출자에게 값 또는 제어를 반환합니다: return new(reader,current); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadSavedState"]
 N0["L775 if"]
 M -->|포함| N0
 N1["L786 if"]
 M -->|포함| N1
 N2["L789 if"]
 M -->|포함| N2
 N3["L796 if"]
 M -->|포함| N3
 N4["L800 if"]
 M -->|포함| N4
 N5["L806 if"]
 M -->|포함| N5
 N6["L817 foreach"]
 M -->|포함| N6
 N7["L828 if"]
 N6 -->|포함| N7
 N8["L831 if"]
 N6 -->|포함| N8
 N9["L833 if"]
 N6 -->|포함| N9
 N10["L837 if"]
 N6 -->|포함| N10
 N11["L844 foreach"]
 M -->|포함| N11
 N12["L845 if"]
 N11 -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SavedSnapshot` · L862–867

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:862–867](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L862-L867)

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
| 863 | new | candidate | OverloadResolutionFailure |
| 863 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 864 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 864 | file.Rows.Count | candidate | OverloadResolutionFailure |
| 866 | (source.StoredInitializedOffsetKeys??source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select(point=>point.OffsetKey).ToHashSet(StringComparer.Ordinal)).ToFrozenSet | unresolved | None |
| 866 | source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select(point=>point.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 866 | source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 866 | source.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 867 | source.AppliedOffsetKeys.ToFrozenSet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(file) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature,Revision(file),file.FilePath,file.FileName, string.IsNullOrWhiteSpace(file.FilePath)?null:file.SavedAt,file.ContentSha256,file.Rows.Coun… |
| 864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(file.FilePath) |
| 864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Count(row=>row.IsMeasurementOffsetInitialized) |
| 864 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(file.FilePath)?null:file.SavedAt |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (source.StoredInitializedOffsetKeys??source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select(point=>point.OffsetKey).ToHashSet(StringComparer.Ordinal)).ToFrozenSet(StringComparer.Ordinal) |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select(point=>point.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(point=>point.IsMeasurementOffsetInitialized).Select(point=>point.OffsetKey) |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(point=>point.IsMeasurementOffsetInitialized) |
| 867 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.AppliedOffsetKeys.ToFrozenSet(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCurrentPositionAsync` · L869–889

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:869–889](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L869-L889)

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
| 871 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 871 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 872 | manager!.Interface | resolved | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Managers.CManager.Interface() · Drilling.Common/Managers/CManager.cs:351 |
| 873 | interfaces.Melsec.Map.FirstOrDefault | resolved | Drilling.Common.Interface.ST_MELSEC_MAP_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>(System.Func<Drilling.Common.Interface.ST_MELSEC_MAP_DATA, bool>) |
| 874 | interfaces.StageReviewSequences.Open | resolved | Drilling.Common.Station.CStageReviewSequences.Session Drilling.Common.Station.CStageReviewSequences.Open(int, System.Func<bool>?, bool, bool) · Drilling.Common/Station/CStageReviewSequences.cs:176 |
| 875 | lease.ReadStationaryPosition | resolved | System.Threading.Tasks.Task<double> Drilling.Common.Station.CStageReviewSequences.Session.ReadStationaryPosition(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, System.Threading.CancellationToken) · Drilling.Common/Station/CStageReviewSequences.cs:528 |
| 876 | lease.ReadStationaryPosition | resolved | System.Threading.Tasks.Task<double> Drilling.Common.Station.CStageReviewSequences.Session.ReadStationaryPosition(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, System.Threading.CancellationToken) · Drilling.Common/Station/CStageReviewSequences.cs:528 |
| 877 | FindPositionTargets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 878 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 879 | matches.SingleOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.SingleOrDefault<string>() |
| 882 | ST_REVIEW_MOTION_PARAMETERS.Read | resolved | Drilling.Common.Review.ST_REVIEW_MOTION_PARAMETERS Drilling.Common.Review.ST_REVIEW_MOTION_PARAMETERS.Read(Drilling.Common.Managers.CSettingManager) · Drilling.Common/Review/CReviewManager.cs:4590 |
| 884 | lease.VerifyCurrentTarget | resolved | System.Threading.Tasks.Task Drilling.Common.Station.CStageReviewSequences.Session.VerifyCurrentTarget(Drilling.Common.Station.ST_STAGE_MOVE_TARGET, System.Threading.CancellationToken) · Drilling.Common/Station/CStageReviewSequences.cs:660 |
| 884 | new | resolved | Drilling.Common.Station.ST_STAGE_MOVE_TARGET.ST_STAGE_MOVE_TARGET(double, double, double, double, double, Drilling.Common.Station.EN_STAGE_MOVE_MODE) · Drilling.Common/Station/CStageReviewSequences.cs:948 |
| 887 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 888 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 871 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager!.Interface() |
| 872 | local-declaration | 지역 변수를 선언합니다: var interfaces=manager!.Interface(); |
| 872 | variable-initializer | 변수의 초기값을 지정합니다: interfaces=manager!.Interface() |
| 873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.Melsec.Map.FirstOrDefault(row=>row.Id=="MOTOR_STAGE_Y_CUR_POS") |
| 873 | local-declaration | 지역 변수를 선언합니다: var device=interfaces.Melsec.Map.FirstOrDefault(row=>row.Id=="MOTOR_STAGE_Y_CUR_POS")?.DeviceNo??0; |
| 873 | variable-initializer | 변수의 초기값을 지정합니다: device=interfaces.Melsec.Map.FirstOrDefault(row=>row.Id=="MOTOR_STAGE_Y_CUR_POS")?.DeviceNo??0 |
| 874 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.StageReviewSequences.Open(device,()=>token.IsCancellationRequested) |
| 874 | using-declaration | 정리할 자원을 선언합니다: using var lease=interfaces.StageReviewSequences.Open(device,()=>token.IsCancellationRequested); |
| 874 | variable-initializer | 변수의 초기값을 지정합니다: lease=interfaces.StageReviewSequences.Open(device,()=>token.IsCancellationRequested) |
| 875 | await | 비동기 완료를 기다립니다: await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.ReviewX,token) |
| 875 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.ReviewX,token) |
| 875 | local-declaration | 지역 변수를 선언합니다: var x=await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.ReviewX,token); |
| 875 | variable-initializer | 변수의 초기값을 지정합니다: x=await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.ReviewX,token) |
| 876 | await | 비동기 완료를 기다립니다: await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.StageY,token) |
| 876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.StageY,token) |
| 876 | local-declaration | 지역 변수를 선언합니다: var y=await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.StageY,token); |
| 876 | variable-initializer | 변수의 초기값을 지정합니다: y=await lease.ReadStationaryPosition(EN_MANUAL_STAGE_AXIS.StageY,token) |
| 877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindPositionTargets(_targets,x,y) |
| 877 | local-declaration | 지역 변수를 선언합니다: var matches=FindPositionTargets(_targets,x,y); |
| 877 | variable-initializer | 변수의 초기값을 지정합니다: matches=FindPositionTargets(_targets,x,y) |
| 878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 위치에 여러 측정 좌표가 겹칩니다. 포인트를 임의로 선택하지 않았습니다.") |
| 878 | if | 조건에 따라 분기합니다: if (matches.Count>1) |
| 878 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 위치에 여러 측정 좌표가 겹칩니다. 포인트를 임의로 선택하지 않았습니다."); |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: matches.SingleOrDefault() |
| 879 | local-declaration | 지역 변수를 선언합니다: var key=matches.SingleOrDefault(); |
| 879 | variable-initializer | 변수의 초기값을 지정합니다: key=matches.SingleOrDefault() |
| 880 | if | 조건에 따라 분기합니다: if (key is not null) |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_MOTION_PARAMETERS.Read(settings) |
| 882 | local-declaration | 지역 변수를 선언합니다: var point=_targets[key]; |
| 882 | local-declaration | 지역 변수를 선언합니다: var motion=ST_REVIEW_MOTION_PARAMETERS.Read(settings); |
| 882 | variable-initializer | 변수의 초기값을 지정합니다: point=_targets[key] |
| 882 | variable-initializer | 변수의 초기값을 지정합니다: motion=ST_REVIEW_MOTION_PARAMETERS.Read(settings) |
| 884 | await | 비동기 완료를 기다립니다: await lease.VerifyCurrentTarget(new(point.ReviewTargetX,point.ReviewTargetY,motion.Speed, _plans[point.BeamNo].StageSpeed??motion.Speed,motion.Acceleration),token) |
| 884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lease.VerifyCurrentTarget(new(point.ReviewTargetX,point.ReviewTargetY,motion.Speed, _plans[point.BeamNo].StageSpeed??motion.Speed,motion.Acceleration),token) |
| 884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.ReviewTargetX,point.ReviewTargetY,motion.Speed, _plans[point.BeamNo].StageSpeed??motion.Speed,motion.Acceleration) |
| 887 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 888 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(key,x,y) |
| 888 | return | 호출자에게 값 또는 제어를 반환합니다: return new(key,x,y); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadCurrentPositionAsync"]
 N0["L878 if"]
 M -->|포함| N0
 N1["L880 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindPositionTargets` · L891–896

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:891–896](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L891-L896)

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
| 893 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 893 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 894 | targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005).Select(pair=>pair.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 894 | targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Select<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, string>) |
| 894 | targets.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Where<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, bool>) |
| 894 | Math.Abs | resolved | double System.Math.Abs(double) |
| 895 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 893 | if | 조건에 따라 분기합니다: if (!double.IsFinite(x)&#124;&#124;!double.IsFinite(y)) |
| 893 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(pair.Value.ReviewTargetX-x) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005).Select(pair=>pair.Key).ToArray() |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005).Select(pair=>pair.Key) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005) |
| 894 | return | 호출자에게 값 또는 제어를 반환합니다: return targets.Where(pair=>pair.Value.Use&&Math.Abs(pair.Value.ReviewTargetX-x)<=.0005 &&Math.Abs(pair.Value.ReviewTargetY-y)<=.0005).Select(pair=>pair.Key).ToArray(); |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(pair.Value.ReviewTargetY-y) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindPositionTargets"]
 N0["L893 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L898–928

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:898–928](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L898-L928)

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
| 901 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 901 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 909 | manager!.Interface | resolved | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Managers.CManager.Interface() · Drilling.Common/Managers/CManager.cs:351 |
| 910 | interfaces.Melsec.Map.FirstOrDefault | resolved | Drilling.Common.Interface.ST_MELSEC_MAP_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>(System.Func<Drilling.Common.Interface.ST_MELSEC_MAP_DATA, bool>) |
| 911 | interfaces.StageReviewSequences.Open | resolved | Drilling.Common.Station.CStageReviewSequences.Session Drilling.Common.Station.CStageReviewSequences.Open(int, System.Func<bool>?, bool, bool) · Drilling.Common/Station/CStageReviewSequences.cs:176 |
| 912 | ST_REVIEW_MOTION_PARAMETERS.Read | resolved | Drilling.Common.Review.ST_REVIEW_MOTION_PARAMETERS Drilling.Common.Review.ST_REVIEW_MOTION_PARAMETERS.Read(Drilling.Common.Managers.CSettingManager) · Drilling.Common/Review/CReviewManager.cs:4590 |
| 913 | positionLease.VerifyCurrentTarget | resolved | System.Threading.Tasks.Task Drilling.Common.Station.CStageReviewSequences.Session.VerifyCurrentTarget(Drilling.Common.Station.ST_STAGE_MOVE_TARGET, System.Threading.CancellationToken) · Drilling.Common/Station/CStageReviewSequences.cs:660 |
| 913 | new | resolved | Drilling.Common.Station.ST_STAGE_MOVE_TARGET.ST_STAGE_MOVE_TARGET(double, double, double, double, double, Drilling.Common.Station.EN_STAGE_MOVE_MODE) · Drilling.Common/Station/CStageReviewSequences.cs:948 |
| 918 | review.ExecuteOneShot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 919 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 919 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 920 | CManualInspectionCoordinateBridge.FromVision | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15 |
| 922 | CReviewManager.VisionErrorToStageOffset | candidate | OverloadResolutionFailure |
| 923 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 924 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 924 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 927 | .Dispose | resolved | void Drilling.Common.Station.CStageReviewSequences.Session.Dispose() · Drilling.Common/Station/CStageReviewSequences.cs:502 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 901 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 902 | local-declaration | 지역 변수를 선언합니다: var point = _targets[key]; |
| 902 | local-declaration | 지역 변수를 선언합니다: var plan = _plans[point.BeamNo]; |
| 902 | variable-initializer | 변수의 초기값을 지정합니다: point = _targets[key] |
| 902 | variable-initializer | 변수의 초기값을 지정합니다: plan = _plans[point.BeamNo] |
| 903 | local-declaration | 지역 변수를 선언합니다: CStageReviewSequences.Session? positionLease = null; |
| 903 | variable-initializer | 변수의 초기값을 지정합니다: positionLease = null |
| 904 | try | 예외 처리 범위입니다: try |
| 906 | if | 조건에 따라 분기합니다: if (kind == EN_MANUAL_OPERATION_KIND.Measure) |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager!.Interface() |
| 909 | local-declaration | 지역 변수를 선언합니다: var interfaces = manager!.Interface(); |
| 909 | variable-initializer | 변수의 초기값을 지정합니다: interfaces = manager!.Interface() |
| 910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.Melsec.Map.FirstOrDefault(r => r.Id == "MOTOR_STAGE_Y_CUR_POS") |
| 910 | local-declaration | 지역 변수를 선언합니다: var number = interfaces.Melsec.Map.FirstOrDefault(r => r.Id == "MOTOR_STAGE_Y_CUR_POS")?.DeviceNo ?? 0; |
| 910 | variable-initializer | 변수의 초기값을 지정합니다: number = interfaces.Melsec.Map.FirstOrDefault(r => r.Id == "MOTOR_STAGE_Y_CUR_POS")?.DeviceNo ?? 0 |
| 911 | assignment | 값을 대상에 대입합니다: positionLease = interfaces.StageReviewSequences.Open(number, () => token.IsCancellationRequested) |
| 911 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaces.StageReviewSequences.Open(number, () => token.IsCancellationRequested) |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_MOTION_PARAMETERS.Read(settings) |
| 912 | local-declaration | 지역 변수를 선언합니다: var motion = ST_REVIEW_MOTION_PARAMETERS.Read(settings); |
| 912 | variable-initializer | 변수의 초기값을 지정합니다: motion = ST_REVIEW_MOTION_PARAMETERS.Read(settings) |
| 913 | await | 비동기 완료를 기다립니다: await positionLease.VerifyCurrentTarget(new(point.ReviewTargetX, point.ReviewTargetY, motion.Speed, plan.StageSpeed ?? motion.Speed, motion.Acceleration), token) |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: positionLease.VerifyCurrentTarget(new(point.ReviewTargetX, point.ReviewTargetY, motion.Speed, plan.StageSpeed ?? motion.Speed, motion.Acceleration), token) |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.ReviewTargetX, point.ReviewTargetY, motion.Speed, plan.StageSpeed ?? motion.Speed, motion.Acceleration) |
| 916 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind == EN_MANUAL_OPERATION_KIND.Move ? EN_ONE_SHOT_ACTION.Move : kind == EN_MANUAL_OPERATION_KIND.Measure ? EN_ONE_SHOT_ACTION.Inspection : EN_ONE_SHOT_ACTION.MoveAndInspection |
| 916 | local-declaration | 지역 변수를 선언합니다: var action = kind == EN_MANUAL_OPERATION_KIND.Move ? EN_ONE_SHOT_ACTION.Move : kind == EN_MANUAL_OPERATION_KIND.Measure ? EN_ONE_SHOT_ACTION.Inspection : EN_ONE_SHOT_ACTION.MoveAndInspection; |
| 916 | variable-initializer | 변수의 초기값을 지정합니다: action = kind == EN_MANUAL_OPERATION_KIND.Move ? EN_ONE_SHOT_ACTION.Move : kind == EN_MANUAL_OPERATION_KIND.Measure ? EN_ONE_SHOT_ACTION.Inspection : EN_ONE_SHOT_ACTION.MoveAndInspection |
| 917 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind == EN_MANUAL_OPERATION_KIND.Measure ? EN_ONE_SHOT_ACTION.Inspection : EN_ONE_SHOT_ACTION.MoveAndInspection |
| 918 | await | 비동기 완료를 기다립니다: await review.ExecuteOneShot(plan, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, progress, token) |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.ExecuteOneShot(plan, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, progress, token) |
| 918 | local-declaration | 지역 변수를 선언합니다: var measured = await review.ExecuteOneShot(plan, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, progress, token); |
| 918 | variable-initializer | 변수의 초기값을 지정합니다: measured = await review.ExecuteOneShot(plan, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, progress, token) |
| 919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(measured.ResultSaveError) |
| 919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("측정 결과 저장 실패: " + measured.ResultSaveError) |
| 919 | if | 조건에 따라 분기합니다: if (!string.IsNullOrEmpty(measured.ResultSaveError)) |
| 919 | throw | 예외를 발생/전달합니다: throw new IOException("측정 결과 저장 실패: " + measured.ResultSaveError); |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType, _parameters, point.HeadNo) |
| 920 | local-declaration | 지역 변수를 선언합니다: var converted = CManualInspectionCoordinateBridge.FromVision(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType, _parameters, point.HeadNo); |
| 920 | variable-initializer | 변수의 초기값을 지정합니다: converted = CManualInspectionCoordinateBridge.FromVision(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType, _parameters, point.HeadNo) |
| 922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.VisionErrorToStageOffset(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType) |
| 922 | local-declaration | 지역 변수를 선언합니다: var stage = CReviewManager.VisionErrorToStageOffset(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType); |
| 922 | variable-initializer | 변수의 초기값을 지정합니다: stage = CReviewManager.VisionErrorToStageOffset(measured.Point.ErrorX, measured.Point.ErrorY, plan.VisionFlipType) |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{measured.Point.Judge}") |
| 923 | local-declaration | 지역 변수를 선언합니다: var packet = FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{measured.Point.Judge}"); |
| 923 | variable-initializer | 변수의 초기값을 지정합니다: packet = FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{measured.Point.Judge}") |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(source.Context, key, point.HeadNo, measured.Point.Judge, converted, stage.X, stage.Y, packet) |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(key, Measurement(source.Context, key, point.HeadNo, measured.Point.Judge, converted, stage.X, stage.Y, packet), point.ReviewTargetX, point.ReviewTargetY) |
| 924 | return | 호출자에게 값 또는 제어를 반환합니다: return new(key, Measurement(source.Context, key, point.HeadNo, measured.Point.Judge, converted, stage.X, stage.Y, packet), point.ReviewTargetX, point.ReviewTargetY); |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 927 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePointAsync"]
 N0["L904 try"]
 M -->|포함| N0
 N1["L906 if"]
 N0 -->|포함| N1
 N2["L919 if"]
 N0 -->|포함| N2
 N3["L927 finally"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L930–932

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:930–932](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L930-L932)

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
| 932 | ExecuteFlyingAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFlyingAsync(source,keys,measured,progress,_=>{},token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L934–937

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:934–937](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L934-L937)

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
| 937 | ExecuteFlyingAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFlyingAsync(source,keys,measured,progress,activeTargets,_=>Task.CompletedTask,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L939–986

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:939–986](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L939-L986)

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
| 943 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 943 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 944 | keys.Select(k => (Key: k, Target: _targets[k])).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>> System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>.GroupBy<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), int>(System.Func<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), int>) |
| 944 | keys.Select | resolved | System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)> System.Collections.Generic.IEnumerable<string>.Select<string, (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>(System.Func<string, (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>) |
| 946 | beamGroup.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>.ToDictionary<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), string, string>(System.Func<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), string>, System.Func<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 946 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 948 | beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select((g, i) => new ST_FINE_REVIEW_LINE($"MANUAL_{i + 1}", i + 1, 1, g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, … | resolved | Drilling.Common.Review.ST_FINE_REVIEW_LINE[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_FINE_REVIEW_LINE>.ToArray<Drilling.Common.Review.ST_FINE_REVIEW_LINE>() |
| 948 | beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_FINE_REVIEW_LINE> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, Drilling.Common.Review.ST_FINE_REVIEW_LINE>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int, Drilling.Common.Review.ST_FINE_REVIEW_LINE>) |
| 948 | beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>) |
| 948 | beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>) |
| 948 | beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>>.OrderBy<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>, int>) |
| 948 | beamGroup.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row), (string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>> System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>.GroupBy<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), (int CellNo, int HeadNo, int Row)>(System.Func<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), (int CellNo, int HeadNo, int Row)>) |
| 948 | Math.Max | resolved | int System.Math.Max(int, int) |
| 950 | new ST_FINE_REVIEW_LINE | resolved | Drilling.Common.Review.ST_FINE_REVIEW_LINE.ST_FINE_REVIEW_LINE(string, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_FINE_REVIEW_LINE_STATE) · Drilling.Common/Review/CReviewManager.cs:4519 |
| 951 | g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }).OrderBy(p => p.ReviewTargetX).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 951 | g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.OrderBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double>) |
| 951 | g.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>.Select<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) |
| 952 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 955 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 955 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 956 | CreateSingleFlyingRequest | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 957 | new | resolved | Drilling.Common.Review.ST_FINE_REVIEW_CONTEXT.ST_FINE_REVIEW_CONTEXT(string, string, string, int, System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Review/CAutoFineReviewCoordinator.cs:361 |
| 957 | .Product | resolved | Drilling.Common.Product.CProductManager Drilling.Common.Managers.CManager.Product() · Drilling.Common/Managers/CManager.cs:341 |
| 958 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IDictionary<string, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 961 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 961 | line.Points.Select(p=>lookup[Normalize(p.ShotKey)]).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 961 | line.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>) |
| 961 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 964 | review.StartFineCorrection | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 965 | progress | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 966 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 966 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 967 | finished.Lines.SelectMany(l => l.Points).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 967 | finished.Lines.SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_FINE_REVIEW_LINE>.SelectMany<Drilling.Common.Review.ST_FINE_REVIEW_LINE, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_FINE_REVIEW_LINE, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>) |
| 969 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 969 | received.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 970 | CManualInspectionCoordinateBridge.FromVision | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15 |
| 971 | CReviewManager.VisionErrorToStageOffset | candidate | OverloadResolutionFailure |
| 972 | measured | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>.Invoke(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| 972 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 972 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 973 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 975 | line.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Any<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 975 | received.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 975 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 976 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 979 | afterLine | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |
| 981 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 983 | beamGroup.Count | resolved | int System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>.Count<(string Key, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target)>() |
| 984 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 943 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(k => (Key: k, Target: _targets[k])).GroupBy(x => x.Target.BeamNo) |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Select(k => (Key: k, Target: _targets[k])) |
| 944 | foreach | 컬렉션 요소를 순회합니다: foreach (var beamGroup in keys.Select(k => (Key: k, Target: _targets[k])).GroupBy(x => x.Target.BeamNo)) |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.ToDictionary(x => Normalize(x.Target.ShotKey), x => x.Key, StringComparer.OrdinalIgnoreCase) |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(x.Target.ShotKey) |
| 946 | local-declaration | 지역 변수를 선언합니다: var lookup = beamGroup.ToDictionary(x => Normalize(x.Target.ShotKey), x => x.Key, StringComparer.OrdinalIgnoreCase); |
| 946 | variable-initializer | 변수의 초기값을 지정합니다: lookup = beamGroup.ToDictionary(x => Normalize(x.Target.ShotKey), x => x.Key, StringComparer.OrdinalIgnoreCase) |
| 947 | local-declaration | 지역 변수를 선언합니다: var plan = _plans[beamGroup.Key]; |
| 947 | variable-initializer | 변수의 초기값을 지정합니다: plan = _plans[beamGroup.Key] |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, x.Target.PixelCountX) |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo) |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo) |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select((g, i) => ne… |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select((g, i) => ne… |
| 948 | local-declaration | 지역 변수를 선언합니다: var lines = beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select((g, i) =>  |
| 948 | variable-initializer | 변수의 초기값을 지정합니다: lines = beamGroup.GroupBy(x => (x.Target.CellNo, x.Target.HeadNo, Row: (x.Target.ShotNo - 1) / Math.Max(1, x.Target.PixelCountX))) .OrderBy(g => g.Key.CellNo).ThenBy(g => g.Key.HeadNo).ThenBy(g => g.Key.Row) .Select((g, i) => new  |
| 950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_FINE_REVIEW_LINE($"MANUAL_{i + 1}", i + 1, 1, g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }).OrderBy(p => p.ReviewTargetX).ToArray()) |
| 951 | assignment | 값을 대상에 대입합니다: Use = true |
| 951 | assignment | 값을 대상에 대입합니다: State = EN_REVIEW_POINT_STATE.Ready |
| 951 | assignment | 값을 대상에 대입합니다: Judge = "WAIT" |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }).OrderBy(p => p.ReviewTargetX).ToArray() |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }).OrderBy(p => p.ReviewTargetX) |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(x => x.Target with { Use = true, State = EN_REVIEW_POINT_STATE.Ready, Judge = "WAIT" }) |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 952 | local-declaration | 지역 변수를 선언합니다: var received = new HashSet<string>(StringComparer.Ordinal); |
| 952 | variable-initializer | 변수의 초기값을 지정합니다: received = new HashSet<string>(StringComparer.Ordinal) |
| 953 | foreach | 컬렉션 요소를 순회합니다: foreach (var line in lines) |
| 955 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 955 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 955 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSingleFlyingRequest(plan, line, new(_recipe!.Name, manager?.Product().Current?.GlassId ?? "", "MANUAL_INSPECTION", 1, new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase))) |
| 956 | local-declaration | 지역 변수를 선언합니다: var request = CreateSingleFlyingRequest(plan, line, new(_recipe!.Name, manager?.Product().Current?.GlassId ?? "", "MANUAL_INSPECTION", 1, new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase))); |
| 956 | variable-initializer | 변수의 초기값을 지정합니다: request = CreateSingleFlyingRequest(plan, line, new(_recipe!.Name, manager?.Product().Current?.GlassId ?? "", "MANUAL_INSPECTION", 1, new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase))) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Product() |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_recipe!.Name, manager?.Product().Current?.GlassId ?? "", "MANUAL_INSPECTION", 1, new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase)) |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase) |
| 959 | try | 예외 처리 범위입니다: try |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets(line.Points.Select(p=>lookup[Normalize(p.ShotKey)]).ToArray()) |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Points.Select(p=>lookup[Normalize(p.ShotKey)]).ToArray() |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Points.Select(p=>lookup[Normalize(p.ShotKey)]) |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(p.ShotKey) |
| 964 | await | 비동기 완료를 기다립니다: await review.StartFineCorrection(request, snapshot => progress($"Flying {line.Number}/{lines.Length} · {snapshot.Message}"), token) |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.StartFineCorrection(request, snapshot => progress($"Flying {line.Number}/{lines.Length} · {snapshot.Message}"), token) |
| 964 | local-declaration | 지역 변수를 선언합니다: var finished = await review.StartFineCorrection(request, snapshot => progress($"Flying {line.Number}/{lines.Length} · {snapshot.Message}"), token); |
| 964 | variable-initializer | 변수의 초기값을 지정합니다: finished = await review.StartFineCorrection(request, snapshot => progress($"Flying {line.Number}/{lines.Length} · {snapshot.Message}"), token) |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: progress($"Flying {line.Number}/{lines.Length} · {snapshot.Message}") |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(finished.ResultSaveError) |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Flying 결과 저장 실패: " + finished.ResultSaveError) |
| 966 | if | 조건에 따라 분기합니다: if (!string.IsNullOrEmpty(finished.ResultSaveError)) |
| 966 | throw | 예외를 발생/전달합니다: throw new IOException("Flying 결과 저장 실패: " + finished.ResultSaveError); |
| 967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: finished.Lines.SelectMany(l => l.Points).Where(p => p.State is EN_REVIEW_POINT_STATE.Ok or EN_REVIEW_POINT_STATE.Ng) |
| 967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: finished.Lines.SelectMany(l => l.Points) |
| 967 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in finished.Lines.SelectMany(l => l.Points).Where(p => p.State is EN_REVIEW_POINT_STATE.Ok or EN_REVIEW_POINT_STATE.Ng)) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(p.ShotKey) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: received.Add(key) |
| 969 | continue | 다음 반복으로 진행합니다: continue; |
| 969 | if | 조건에 따라 분기합니다: if (!received.Add(key)) |
| 969 | local-declaration | 지역 변수를 선언합니다: var key = lookup[Normalize(p.ShotKey)]; |
| 969 | variable-initializer | 변수의 초기값을 지정합니다: key = lookup[Normalize(p.ShotKey)] |
| 970 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision(p.ErrorX, p.ErrorY, plan.VisionFlipType, _parameters, p.HeadNo) |
| 970 | local-declaration | 지역 변수를 선언합니다: var value = CManualInspectionCoordinateBridge.FromVision(p.ErrorX, p.ErrorY, plan.VisionFlipType, _parameters, p.HeadNo); |
| 970 | variable-initializer | 변수의 초기값을 지정합니다: value = CManualInspectionCoordinateBridge.FromVision(p.ErrorX, p.ErrorY, plan.VisionFlipType, _parameters, p.HeadNo) |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.VisionErrorToStageOffset(p.ErrorX, p.ErrorY, plan.VisionFlipType) |
| 971 | local-declaration | 지역 변수를 선언합니다: var stage = CReviewManager.VisionErrorToStageOffset(p.ErrorX, p.ErrorY, plan.VisionFlipType); |
| 971 | variable-initializer | 변수의 초기값을 지정합니다: stage = CReviewManager.VisionErrorToStageOffset(p.ErrorX, p.ErrorY, plan.VisionFlipType) |
| 972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured(new(key, Measurement(source.Context, key, p.HeadNo, p.Judge, value, stage.X, stage.Y, FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{p.Judge}")), p.ReviewTargetX, p.ReviewTargetY)) |
| 972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(key, Measurement(source.Context, key, p.HeadNo, p.Judge, value, stage.X, stage.Y, FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{p.Judge}")), p.ReviewTargetX, p.ReviewTargetY) |
| 972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(source.Context, key, p.HeadNo, p.Judge, value, stage.X, stage.Y, FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{p.Judge}")) |
| 973 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"Stage-mm:{stage.X:R},{stage.Y:R};Judge:{p.Judge}") |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Points.Any(p => !received.Contains(lookup[Normalize(p.ShotKey)])) |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: received.Contains(lookup[Normalize(p.ShotKey)]) |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(p.ShotKey) |
| 975 | if | 조건에 따라 분기합니다: if (finished.State != EN_REVIEW_SEQUENCE_STATE.Completed &#124;&#124; line.Points.Any(p => !received.Contains(lookup[Normalize(p.ShotKey)]))) |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Flying 행이 전수 완료되지 않았습니다. 저장된 정상 응답은 보존하고 잔여 위치를 다시 측정하세요.") |
| 976 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Flying 행이 전수 완료되지 않았습니다. 저장된 정상 응답은 보존하고 잔여 위치를 다시 측정하세요."); |
| 979 | await | 비동기 완료를 기다립니다: await afterLine(token) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: afterLine(token) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets([]) |
| 981 | finally | 종료 정리 구간입니다: finally |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamGroup.Count() |
| 983 | if | 조건에 따라 분기합니다: if (received.Count != beamGroup.Count()) |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Flying 결과가 전수 완료되지 않았습니다. 미측정 위치를 다시 측정하세요.") |
| 984 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Flying 결과가 전수 완료되지 않았습니다. 미측정 위치를 다시 측정하세요."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteFlyingAsync"]
 N0["L944 foreach"]
 M -->|포함| N0
 N1["L953 foreach"]
 N0 -->|포함| N1
 N2["L959 try"]
 N1 -->|포함| N2
 N3["L966 if"]
 N2 -->|포함| N3
 N4["L967 foreach"]
 N2 -->|포함| N4
 N5["L969 if"]
 N4 -->|포함| N5
 N6["L975 if"]
 N2 -->|포함| N6
 N7["L981 finally"]
 N2 -->|포함| N7
 N8["L983 if"]
 N0 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateSingleFlyingRequest` · L988–998

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:988–998](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L988-L998)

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
| 996 | new | resolved | Drilling.Common.Review.ST_FINE_REVIEW_REQUEST.ST_FINE_REVIEW_REQUEST(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_FINE_REVIEW_LINE>, Drilling.Common.Review.EN_FINE_INSPECTION_METHOD, int, bool) · Drilling.Common/Review/CReviewManager.cs:4520 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 994 | assignment | 값을 대상에 대입합니다: Number = 1 |
| 994 | local-declaration | 지역 변수를 선언합니다: var localLine = line with { Number = 1 }; |
| 994 | variable-initializer | 변수의 초기값을 지정합니다: localLine = line with { Number = 1 } |
| 995 | assignment | 값을 대상에 대입합니다: Points = localLine.Points |
| 995 | assignment | 값을 대상에 대입합니다: ResultType = "ONE_LINE" |
| 995 | assignment | 값을 대상에 대입합니다: InspectionMethod = "Flying" |
| 995 | local-declaration | 지역 변수를 선언합니다: var executionPlan = plan with { Points = localLine.Points, ResultType = "ONE_LINE", InspectionMethod = "Flying" }; |
| 995 | variable-initializer | 변수의 초기값을 지정합니다: executionPlan = plan with { Points = localLine.Points, ResultType = "ONE_LINE", InspectionMethod = "Flying" } |
| 996 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(executionPlan, [localLine], EN_FINE_INSPECTION_METHOD.Flying, StartLineNo: 1) { StopOnNgLine = false, Context = context } |
| 996 | return | 호출자에게 값 또는 제어를 반환합니다: return new(executionPlan, [localLine], EN_FINE_INSPECTION_METHOD.Flying, StartLineNo: 1) { StopOnNgLine = false, Context = context }; |
| 997 | assignment | 값을 대상에 대입합니다: StopOnNgLine = false |
| 997 | assignment | 값을 대상에 대입합니다: Context = context |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L1000–1003

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1000–1003](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1000-L1003)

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
| 1003 | SaveCoreAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveCoreAsync(source,values,sourceIdentity,measuredRows,false,token,consumedMeasurements) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveCumulativeAsync` · L1005–1008

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1005–1008](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1005-L1008)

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
| 1008 | SaveCoreAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveCoreAsync(source,values,sourceIdentity,measuredRows,initializeAllReviewRows,token,consumedMeasurements) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveCoreAsync` · L1010–1099

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1010–1099](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1010-L1099)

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
| 1014 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1014 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1015 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1016 | ValidateWorkingValues | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1017 | BuildWorkingRows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1017 | SourceWithSaveState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1018 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 1018 | Digest | candidate | OverloadResolutionFailure |
| 1019 | Path.Combine | candidate | OverloadResolutionFailure |
| 1019 | Digest | candidate | OverloadResolutionFailure |
| 1022 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 1026 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 1027 | saveIdentity.RootElement.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 1030 | source.Points.ToLookup | resolved | System.Linq.ILookup<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToLookup<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1031 | measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany(row=>isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementToken)) :new[]{new KeyValuePair<string,string>(row.Key,row.MeasurementToken)}).ToHashSet | resolved | System.Collections.Generic.HashSet<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.ToHashSet<System.Collections.Generic.KeyValuePair<string, string>>() |
| 1031 | measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.SelectMany<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, System.Collections.Generic.KeyValuePair<string, string>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>>) |
| 1031 | measuredRows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 1032 | pointsByOffset[row.OffsetKey].Select | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, System.Collections.Generic.KeyValuePair<string, string>>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, System.Collections.Generic.KeyValuePair<string, string>>) |
| 1032 | new KeyValuePair<string,string> | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 1033 | new KeyValuePair<string,string> | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 1035 | (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct().ToArray | resolved | System.Collections.Generic.KeyValuePair<string, string>[] System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.ToArray<System.Collections.Generic.KeyValuePair<string, string>>() |
| 1035 | (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Distinct<System.Collections.Generic.KeyValuePair<string, string>>() |
| 1035 | (consumedMeasurements ?? new Dictionary<string, string>()).Concat | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Concat<System.Collections.Generic.KeyValuePair<string, string>>(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) |
| 1035 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 1036 | Revision | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1037 | Task.Run | candidate | OverloadResolutionFailure |
| 1039 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1040 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1040 | AtomicText | candidate | OverloadResolutionFailure |
| 1043 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1044 | Path.Combine | candidate | OverloadResolutionFailure |
| 1044 | Digest | candidate | OverloadResolutionFailure |
| 1045 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1047 | JsonSerializer.Deserialize<Reservation> | resolved | Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation? System.Text.Json.JsonSerializer.Deserialize<Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation>(string, System.Text.Json.JsonSerializerOptions?) |
| 1047 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 1048 | offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 1050 | driving.Contains | resolved | bool System.Collections.Generic.HashSet<System.Collections.Generic.KeyValuePair<string, string>>.Contains(System.Collections.Generic.KeyValuePair<string, string>) |
| 1051 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1054 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1056 | AtomicText | candidate | OverloadResolutionFailure |
| 1056 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation>(Drilling.UI.Menu.Menus.CManualInspectionBackend.Reservation, System.Text.Json.JsonSerializerOptions?) |
| 1056 | new Reservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1057 | reservations.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1063 | rows.Values.Select(WrittenRow).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 1063 | rows.Values.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>) |
| 1064 | nextRows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1064 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1065 | source.Points.ToDictionary | candidate | OverloadResolutionFailure |
| 1066 | nextLookup.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 1066 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1066 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1067 | CManualInspectionCoordinateBridge.FromFile | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37 |
| 1067 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1068 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IDictionary<string, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1069 | CReviewOffsetData.RemoveFromParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.RemoveFromParameters(System.Collections.Generic.IDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1207 |
| 1070 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN> System.Threading.Tasks.Task.Run<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>(System.Func<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>, System.Threading.CancellationToken) |
| 1070 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 1070 | CReviewOffsetData.WithOffsets | resolved | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.WithOffsets(System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1232 |
| 1071 | rebuilt.Shots.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ToDictionary<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1071 | OffsetKey | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1072 | .Station().InvalidatePreparedReviewOffset | resolved | void Drilling.Common.Station.CStationManager.InvalidatePreparedReviewOffset() · Drilling.Common/Station/CStationManager.cs:117 |
| 1072 | .Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:326 |
| 1077 | GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1077 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1079 | Task.Run | candidate | OverloadResolutionFailure |
| 1079 | offsets.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 1080 | nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 1080 | nextRows.OrderBy(r => r.CellId).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ThenBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IComparer<string>?) |
| 1080 | nextRows.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.OrderBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>) |
| 1087 | Revision | candidate | OverloadResolutionFailure |
| 1092 | Task.Run | candidate | OverloadResolutionFailure |
| 1094 | offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 1095 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1014 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 1014 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 1014 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 1015 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("작업 기준을 다시 확인한 후 새 측정·보정을 진행하세요.") |
| 1015 | if | 조건에 따라 분기합니다: if (source.ReadOnly &#124;&#124; !source.Context.LineageValid) |
| 1015 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("작업 기준을 다시 확인한 후 새 측정·보정을 진행하세요."); |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateWorkingValues(source,values) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildWorkingRows(SourceWithSaveState(source,sourceIdentity),values,initializeAllReviewRows) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SourceWithSaveState(source,sourceIdentity) |
| 1017 | local-declaration | 지역 변수를 선언합니다: var rows = BuildWorkingRows(SourceWithSaveState(source,sourceIdentity),values,initializeAllReviewRows); |
| 1017 | variable-initializer | 변수의 초기값을 지정합니다: rows = BuildWorkingRows(SourceWithSaveState(source,sourceIdentity),values,initializeAllReviewRows) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "ApplySources", Digest(source.Context.RunId)) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(source.Context.RunId) |
| 1018 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(StateDirectory, "ApplySources", Digest(source.Context.RunId)); |
| 1018 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(StateDirectory, "ApplySources", Digest(source.Context.RunId)) |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, Digest(sourceIdentity) + ".json") |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(sourceIdentity) |
| 1019 | local-declaration | 지역 변수를 선언합니다: var sourcePath = Path.Combine(directory, Digest(sourceIdentity) + ".json"); |
| 1019 | variable-initializer | 변수의 초기값을 지정합니다: sourcePath = Path.Combine(directory, Digest(sourceIdentity) + ".json") |
| 1022 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 1022 | local-declaration | 지역 변수를 선언합니다: var reservations = new List<string>(); |
| 1022 | variable-initializer | 변수의 초기값을 지정합니다: reservations = new List<string>() |
| 1023 | local-declaration | 지역 변수를 선언합니다: var isMeasurementIncrement=false; |
| 1023 | variable-initializer | 변수의 초기값을 지정합니다: isMeasurementIncrement=false |
| 1024 | try | 예외 처리 범위입니다: try |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(sourceIdentity) |
| 1026 | using-declaration | 정리할 자원을 선언합니다: using var saveIdentity=JsonDocument.Parse(sourceIdentity); |
| 1026 | variable-initializer | 변수의 초기값을 지정합니다: saveIdentity=JsonDocument.Parse(sourceIdentity) |
| 1027 | assignment | 값을 대상에 대입합니다: isMeasurementIncrement=saveIdentity.RootElement.ValueKind==JsonValueKind.Object&&saveIdentity.RootElement.TryGetProperty("IsMeasurementReplacement",out var mode)&&mode.ValueKind==JsonValueKind.True |
| 1027 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saveIdentity.RootElement.TryGetProperty("IsMeasurementReplacement",out var mode) |
| 1029 | catch | 지정 예외를 처리합니다: catch (JsonException) |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.ToLookup(point=>point.OffsetKey,StringComparer.Ordinal) |
| 1030 | local-declaration | 지역 변수를 선언합니다: var pointsByOffset=source.Points.ToLookup(point=>point.OffsetKey,StringComparer.Ordinal); |
| 1030 | variable-initializer | 변수의 초기값을 지정합니다: pointsByOffset=source.Points.ToLookup(point=>point.OffsetKey,StringComparer.Ordinal) |
| 1031 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measuredRows.Where(r => r.MeasurementToken.Length > 0) |
| 1031 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany(row=>isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementTo… |
| 1031 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany(row=>isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementTo… |
| 1031 | conditional-expression | 조건에 따라 결과식을 선택합니다: isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementToken)) :new[]{new KeyValuePair<string,string>(row.Key,row.MeasurementToken)} |
| 1031 | local-declaration | 지역 변수를 선언합니다: var driving = measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany(row=>isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.Measureme |
| 1031 | variable-initializer | 변수의 초기값을 지정합니다: driving = measuredRows.Where(r => r.MeasurementToken.Length > 0).SelectMany(row=>isMeasurementIncrement&&row.Source=="MANUAL" ?pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementTo |
| 1032 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pointsByOffset[row.OffsetKey].Select(point=>new KeyValuePair<string,string>(point.Key,row.MeasurementToken)) |
| 1032 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyValuePair<string,string>(point.Key,row.MeasurementToken) |
| 1033 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyValuePair<string,string>(row.Key,row.MeasurementToken) |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct().ToArray() |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct() |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving) |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>() |
| 1035 | local-declaration | 지역 변수를 선언합니다: var consumed = (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct().ToArray(); |
| 1035 | variable-initializer | 변수의 초기값을 지정합니다: consumed = (consumedMeasurements ?? new Dictionary<string, string>()).Concat(driving).Distinct().ToArray() |
| 1036 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(_latest!) |
| 1036 | local-declaration | 지역 변수를 선언합니다: var reservationRevision = Revision(_latest!); |
| 1036 | variable-initializer | 변수의 초기값을 지정합니다: reservationRevision = Revision(_latest!) |
| 1037 | await | 비동기 완료를 기다립니다: await Task.Run(async () => { Directory.CreateDirectory(directory); if (!System.IO.File.Exists(sourcePath)) AtomicText(sourcePath, sourceIdentity); foreach (var pair in consumed) { token.ThrowIfCancellationRequested(); var marker = |
| 1037 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { Directory.CreateDirectory(directory); if (!System.IO.File.Exists(sourcePath)) AtomicText(sourcePath, sourceIdentity); foreach (var pair in consumed) { token.ThrowIfCancellationRequested(); var mark… |
| 1039 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(sourcePath) |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtomicText(sourcePath, sourceIdentity) |
| 1040 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(sourcePath)) |
| 1041 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in consumed) |
| 1043 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "point-" + Digest(source.Context.RunId + pair.Key + pair.Value) + ".json") |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(source.Context.RunId + pair.Key + pair.Value) |
| 1044 | local-declaration | 지역 변수를 선언합니다: var marker = Path.Combine(directory, "point-" + Digest(source.Context.RunId + pair.Key + pair.Value) + ".json"); |
| 1044 | variable-initializer | 변수의 초기값을 지정합니다: marker = Path.Combine(directory, "point-" + Digest(source.Context.RunId + pair.Key + pair.Value) + ".json") |
| 1045 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(marker) |
| 1045 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(marker)) |
| 1047 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(marker, token) |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(marker, token)) |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(marker, token) |
| 1047 | local-declaration | 지역 변수를 선언합니다: var old = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(marker, token))!; |
| 1047 | variable-initializer | 변수의 초기값을 지정합니다: old = JsonSerializer.Deserialize<Reservation>(await System.IO.File.ReadAllTextAsync(marker, token))! |
| 1048 | await | 비동기 완료를 기다립니다: await offsets.FindCommittedSourceApplication(source.Context.RecipeId, old.SourcePath, token) |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.FindCommittedSourceApplication(source.Context.RecipeId, old.SourcePath, token) |
| 1048 | if | 조건에 따라 분기합니다: if (await offsets.FindCommittedSourceApplication(source.Context.RecipeId, old.SourcePath, token) is not null) |
| 1050 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: driving.Contains(pair) |
| 1050 | if | 조건에 따라 분기합니다: if (driving.Contains(pair)) |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{pair.Key}: 같은 Run의 측정 원본이 이미 적용됐습니다. 새 가공 후 재측정하세요.") |
| 1051 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{pair.Key}: 같은 Run의 측정 원본이 이미 적용됐습니다. 새 가공 후 재측정하세요."); |
| 1052 | continue | 다음 반복으로 진행합니다: continue; |
| 1054 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("미완료 보정 저장 기록과 활성 파일이 다릅니다. 이력을 확인하세요.") |
| 1054 | if | 조건에 따라 분기합니다: if (old.BaseRevision != reservationRevision) |
| 1054 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("미완료 보정 저장 기록과 활성 파일이 다릅니다. 이력을 확인하세요."); |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtomicText(marker, JsonSerializer.Serialize(new Reservation(sourcePath, reservationRevision, source.Context.RunId, pair.Key, pair.Value))) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new Reservation(sourcePath, reservationRevision, source.Context.RunId, pair.Key, pair.Value)) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Reservation(sourcePath, reservationRevision, source.Context.RunId, pair.Key, pair.Value) |
| 1057 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reservations.Add(marker) |
| 1063 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.Select(WrittenRow).ToArray() |
| 1063 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.Select(WrittenRow) |
| 1063 | local-declaration | 지역 변수를 선언합니다: var nextRows = rows.Values.Select(WrittenRow).ToArray(); |
| 1063 | variable-initializer | 변수의 초기값을 지정합니다: nextRows = rows.Values.Select(WrittenRow).ToArray() |
| 1064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextRows.ToDictionary(row => $"{row.CellId}:{Normalize(row.ShotId)}", StringComparer.OrdinalIgnoreCase) |
| 1064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotId) |
| 1064 | local-declaration | 지역 변수를 선언합니다: var nextLookup = nextRows.ToDictionary(row => $"{row.CellId}:{Normalize(row.ShotId)}", StringComparer.OrdinalIgnoreCase); |
| 1064 | variable-initializer | 변수의 초기값을 지정합니다: nextLookup = nextRows.ToDictionary(row => $"{row.CellId}:{Normalize(row.ShotId)}", StringComparer.OrdinalIgnoreCase) |
| 1065 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.ToDictionary(p => p.Key, p => nextLookup.TryGetValue($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX))}", out var row) ? CManualInspectionCoordinateBridge… |
| 1065 | local-declaration | 지역 변수를 선언합니다: var actualValues = source.Points.ToDictionary(p => p.Key, p => nextLookup.TryGetValue($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX))}", out var row) ? CManualInspectionCoordin |
| 1065 | variable-initializer | 변수의 초기값을 지정합니다: actualValues = source.Points.ToDictionary(p => p.Key, p => nextLookup.TryGetValue($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX))}", out var row) ? CManualInspectionCoordinateB |
| 1066 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextLookup.TryGetValue($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX))}", out var row) |
| 1066 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX)) |
| 1066 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX) |
| 1066 | conditional-expression | 조건에 따라 결과식을 선택합니다: nextLookup.TryGetValue($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo, _targets[p.Key].PixelCountX))}", out var row) ? CManualInspectionCoordinateBridge.FromFile(row, _parameters, Math.Max(1, p.HeadNo)) : S |
| 1067 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(row, _parameters, Math.Max(1, p.HeadNo)) |
| 1067 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, p.HeadNo) |
| 1068 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase) |
| 1068 | local-declaration | 지역 변수를 선언합니다: var nextParameters = new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase); |
| 1068 | variable-initializer | 변수의 초기값을 지정합니다: nextParameters = new Dictionary<string, string>(_parameters, StringComparer.OrdinalIgnoreCase) |
| 1069 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.RemoveFromParameters(nextParameters) |
| 1070 | assignment | 값을 대상에 대입합니다: Rows = nextRows |
| 1070 | await | 비동기 완료를 기다립니다: await Task.Run(() => CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(nextParameters, _latest! with { Rows = nextRows })), token) |
| 1070 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(nextParameters, _latest! with { Rows = nextRows })), token) |
| 1070 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(nextParameters, _latest! with { Rows = nextRows })) |
| 1070 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.WithOffsets(nextParameters, _latest! with { Rows = nextRows }) |
| 1070 | local-declaration | 지역 변수를 선언합니다: var rebuilt = await Task.Run(() => CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(nextParameters, _latest! with { Rows = nextRows })), token); |
| 1070 | variable-initializer | 변수의 초기값을 지정합니다: rebuilt = await Task.Run(() => CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(nextParameters, _latest! with { Rows = nextRows })), token) |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rebuilt.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal) |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetKey(s.CellNo, s.CellShotNo) |
| 1071 | local-declaration | 지역 변수를 선언합니다: var nextShots = rebuilt.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal); |
| 1071 | variable-initializer | 변수의 초기값을 지정합니다: nextShots = rebuilt.Shots.ToDictionary(s => OffsetKey(s.CellNo, s.CellShotNo), StringComparer.Ordinal) |
| 1072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station().InvalidatePreparedReviewOffset() |
| 1072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station() |
| 1073 | try | 예외 처리 범위입니다: try |
| 1077 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source, token) |
| 1077 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GuardOperation() |
| 1077 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source, token) |
| 1078 | local-declaration | 지역 변수를 선언합니다: var expected = _latest!; |
| 1078 | variable-initializer | 변수의 초기값을 지정합니다: expected = _latest! |
| 1079 | await | 비동기 완료를 기다립니다: await Task.Run(() => offsets.SaveNewIfUnchanged(source.Context.RecipeId, expected.FilePath, nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray(), sourcePath, token, expectedLatestConten |
| 1079 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => offsets.SaveNewIfUnchanged(source.Context.RecipeId, expected.FilePath, nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray(), sourcePath, token, expectedLatestCo… |
| 1079 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.SaveNewIfUnchanged(source.Context.RecipeId, expected.FilePath, nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray(), sourcePath, token, expectedLatestContentSha256: ex… |
| 1079 | local-declaration | 지역 변수를 선언합니다: var saved = await Task.Run(() => offsets.SaveNewIfUnchanged(source.Context.RecipeId, expected.FilePath, nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray(), sourcePath, token, expected |
| 1079 | variable-initializer | 변수의 초기값을 지정합니다: saved = await Task.Run(() => offsets.SaveNewIfUnchanged(source.Context.RecipeId, expected.FilePath, nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray(), sourcePath, token, expectedLate |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase).ToArray() |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextRows.OrderBy(r => r.CellId).ThenBy(r => r.ShotId, StringComparer.OrdinalIgnoreCase) |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextRows.OrderBy(r => r.CellId) |
| 1082 | assignment | 값을 대상에 대입합니다: _latest = saved |
| 1083 | assignment | 값을 대상에 대입합니다: LastSavedValues = actualValues |
| 1084 | assignment | 값을 대상에 대입합니다: _baseline[p.OffsetKey] = actualValues[p.Key] |
| 1084 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in source.Points) |
| 1085 | assignment | 값을 대상에 대입합니다: _parameters = nextParameters |
| 1086 | assignment | 값을 대상에 대입합니다: _shots = nextShots |
| 1087 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Revision(saved) |
| 1087 | return | 호출자에게 값 또는 제어를 반환합니다: return Revision(saved); |
| 1089 | catch | 지정 예외를 처리합니다: catch  |
| 1092 | await | 비동기 완료를 기다립니다: await Task.Run(async () => { if (await offsets.FindCommittedSourceApplication(source.Context.RecipeId, sourcePath, CancellationToken.None) is null) foreach (var path in reservations) System.IO.File.Delete(path); }) |
| 1092 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { if (await offsets.FindCommittedSourceApplication(source.Context.RecipeId, sourcePath, CancellationToken.None) is null) foreach (var path in reservations) System.IO.File.Delete(path); }) |
| 1094 | await | 비동기 완료를 기다립니다: await offsets.FindCommittedSourceApplication(source.Context.RecipeId, sourcePath, CancellationToken.None) |
| 1094 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsets.FindCommittedSourceApplication(source.Context.RecipeId, sourcePath, CancellationToken.None) |
| 1094 | if | 조건에 따라 분기합니다: if (await offsets.FindCommittedSourceApplication(source.Context.RecipeId, sourcePath, CancellationToken.None) is null) |
| 1095 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(path) |
| 1095 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in reservations) |
| 1097 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveCoreAsync"]
 N0["L1015 if"]
 M -->|포함| N0
 N1["L1024 try"]
 M -->|포함| N1
 N2["L1029 catch"]
 N1 -->|포함| N2
 N3["L1040 if"]
 M -->|포함| N3
 N4["L1041 foreach"]
 M -->|포함| N4
 N5["L1045 if"]
 N4 -->|포함| N5
 N6["L1048 if"]
 N5 -->|포함| N6
 N7["L1050 if"]
 N6 -->|포함| N7
 N8["L1054 if"]
 N5 -->|포함| N8
 N9["L1073 try"]
 M -->|포함| N9
 N10["L1084 foreach"]
 N9 -->|포함| N10
 N11["L1089 catch"]
 N9 -->|포함| N11
 N12["L1094 if"]
 N11 -->|포함| N12
 N13["L1095 foreach"]
 N12 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildWorkingRows` · L1101–1143

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1101–1143](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1101-L1143)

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
| 1106 | source.InitializationCellNos.ToHashSet | unresolved | None |
| 1107 | _latest!.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1107 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1108 | _latest.Rows.Select(r=>initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r) .ToDictionary | unresolved | None |
| 1108 | _latest.Rows.Select | candidate | OverloadResolutionFailure |
| 1108 | cells.Contains | unresolved | None |
| 1110 | Normalize | candidate | OverloadResolutionFailure |
| 1111 | source.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1113 | group.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1114 | group.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1114 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1117 | group.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1118 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1120 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1122 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1123 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1124 | previousRows.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(string) |
| 1127 | cells.Contains | unresolved | None |
| 1128 | source.InitializationOffsetKeys.Contains | unresolved | None |
| 1129 | cells.Contains | unresolved | None |
| 1130 | source.InitializationOffsetKeys.Contains | unresolved | None |
| 1132 | cells.Contains | unresolved | None |
| 1133 | _baseline.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 1135 | CManualInspectionCoordinateBridge.ToFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Review.CManualInspectionCoordinateBridge.ToFile(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:45 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InitializationCellNos.ToHashSet() |
| 1106 | local-declaration | 지역 변수를 선언합니다: var cells = source.InitializationCellNos.ToHashSet(); |
| 1106 | variable-initializer | 변수의 초기값을 지정합니다: cells = source.InitializationCellNos.ToHashSet() |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _latest!.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1107 | local-declaration | 지역 변수를 선언합니다: var previousRows = _latest!.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase); |
| 1107 | variable-initializer | 변수의 초기값을 지정합니다: previousRows = _latest!.Rows.ToDictionary(r => $"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(r.CellId) |
| 1108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _latest.Rows.Select(r=>initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r) |
| 1108 | conditional-expression | 조건에 따라 결과식을 선택합니다: initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r |
| 1108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _latest.Rows.Select(r=>initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r) .ToDictionary(r => $"{r.CellI… |
| 1108 | local-declaration | 지역 변수를 선언합니다: var rows = _latest.Rows.Select(r=>initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r) .ToDictionary(r => $"{r.Cell |
| 1108 | variable-initializer | 변수의 초기값을 지정합니다: rows = _latest.Rows.Select(r=>initializeAllReviewRows &#124;&#124; cells.Contains(r.CellId) ? r with { ReviewOffsetX=0,ReviewOffsetY=0,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=null } : r) .ToDictionary(r => $"{r.CellId}: |
| 1109 | assignment | 값을 대상에 대입합니다: ReviewOffsetX=0 |
| 1109 | assignment | 값을 대상에 대입합니다: ReviewOffsetY=0 |
| 1109 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 1109 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=null |
| 1110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p => p.OffsetKey) |
| 1111 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in source.Points.GroupBy(p => p.OffsetKey)) |
| 1113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 1113 | local-declaration | 지역 변수를 선언합니다: var point = group.First(); |
| 1113 | local-declaration | 지역 변수를 선언합니다: var final = values[point.Key]; |
| 1113 | variable-initializer | 변수의 초기값을 지정합니다: point = group.First() |
| 1113 | variable-initializer | 변수의 초기값을 지정합니다: final = values[point.Key] |
| 1114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Any(p => values[p.Key] != final) |
| 1114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{point.OffsetKey}: Beam별 보정값이 충돌합니다.") |
| 1114 | if | 조건에 따라 분기합니다: if (group.Any(p => values[p.Key] != final)) |
| 1114 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{point.OffsetKey}: Beam별 보정값이 충돌합니다."); |
| 1115 | local-declaration | 지역 변수를 선언합니다: var initialized = initializeAllReviewRows && !source.HasExplicitMeasurementState &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1115 | variable-initializer | 변수의 초기값을 지정합니다: initialized = initializeAllReviewRows && !source.HasExplicitMeasurementState &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1116 | if | 조건에 따라 분기합니다: if (!(initializeAllReviewRows && !source.HasExplicitMeasurementState) && group.Any(p => p.IsMeasurementOffsetInitialized != initialized)) |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Any(p => p.IsMeasurementOffsetInitialized != initialized) |
| 1118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{point.OffsetKey}: Beam별 측정 초기화 상태가 충돌합니다.") |
| 1118 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{point.OffsetKey}: Beam별 측정 초기화 상태가 충돌합니다."); |
| 1119 | if | 조건에 따라 분기합니다: if (initialized && final != ST_MANUAL_OFFSET.Zero) |
| 1120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{point.OffsetKey}: 초기화된 측정 Offset은 X/Y 모두 0이어야 합니다.") |
| 1120 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{point.OffsetKey}: 초기화된 측정 Offset은 X/Y 모두 0이어야 합니다."); |
| 1121 | local-declaration | 지역 변수를 선언합니다: var target = _targets[point.Key]; |
| 1121 | variable-initializer | 변수의 초기값을 지정합니다: target = _targets[point.Key] |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo,target.PixelCountX) |
| 1122 | local-declaration | 지역 변수를 선언합니다: var shotId = CReviewShotNameFormatter.ToMatrixName(point.ShotNo,target.PixelCountX); |
| 1122 | variable-initializer | 변수의 초기값을 지정합니다: shotId = CReviewShotNameFormatter.ToMatrixName(point.ShotNo,target.PixelCountX) |
| 1123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(shotId) |
| 1123 | local-declaration | 지역 변수를 선언합니다: var rowKey = $"{point.CellNo}:{Normalize(shotId)}"; |
| 1123 | variable-initializer | 변수의 초기값을 지정합니다: rowKey = $"{point.CellNo}:{Normalize(shotId)}" |
| 1124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: previousRows.GetValueOrDefault(rowKey) |
| 1124 | local-declaration | 지역 변수를 선언합니다: var existing = previousRows.GetValueOrDefault(rowKey); |
| 1124 | variable-initializer | 변수의 초기값을 지정합니다: existing = previousRows.GetValueOrDefault(rowKey) |
| 1127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(point.CellNo) |
| 1127 | if | 조건에 따라 분기합니다: if (existing is null && initialized && !initializeAllReviewRows && !cells.Contains(point.CellNo) && !source.InitializationOffsetKeys.Contains(point.OffsetKey)) |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InitializationOffsetKeys.Contains(point.OffsetKey) |
| 1128 | continue | 다음 반복으로 진행합니다: continue; |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(point.CellNo) |
| 1129 | local-declaration | 지역 변수를 선언합니다: var renewInitialization = initialized && (initializeAllReviewRows &#124;&#124; cells.Contains(point.CellNo) &#124;&#124; source.InitializationOffsetKeys.Contains(point.OffsetKey) &#124;&#124; existing?.IsMeasurementOffsetInitialized != true); |
| 1129 | variable-initializer | 변수의 초기값을 지정합니다: renewInitialization = initialized && (initializeAllReviewRows &#124;&#124; cells.Contains(point.CellNo) &#124;&#124; source.InitializationOffsetKeys.Contains(point.OffsetKey) &#124;&#124; existing?.IsMeasurementOffsetInitialized != true) |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InitializationOffsetKeys.Contains(point.OffsetKey) |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(point.CellNo) |
| 1132 | if | 조건에 따라 분기합니다: if (existing is not null && !initializeAllReviewRows && !cells.Contains(point.CellNo) && !renewInitialization && _baseline.TryGetValue(point.OffsetKey, out var previous) && previous == final && (existing?.IsMeasurementOffset…) |
| 1133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _baseline.TryGetValue(point.OffsetKey, out var previous) |
| 1134 | continue | 다음 반복으로 진행합니다: continue; |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.ToFile(point, target.PixelCountX, final) |
| 1135 | local-declaration | 지역 변수를 선언합니다: var row = CManualInspectionCoordinateBridge.ToFile(point, target.PixelCountX, final) with { IsMeasurementOffsetInitialized = initialized, MeasurementInitializedAt = initialized && !renewInitialization ? existing?.MeasurementInitia |
| 1135 | variable-initializer | 변수의 초기값을 지정합니다: row = CManualInspectionCoordinateBridge.ToFile(point, target.PixelCountX, final) with { IsMeasurementOffsetInitialized = initialized, MeasurementInitializedAt = initialized && !renewInitialization ? existing?.MeasurementInitialize |
| 1137 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = initialized |
| 1138 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt = initialized && !renewInitialization ? existing?.MeasurementInitializedAt : null |
| 1138 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized && !renewInitialization ? existing?.MeasurementInitializedAt : null |
| 1140 | assignment | 값을 대상에 대입합니다: rows[rowKey] = row |
| 1142 | return | 호출자에게 값 또는 제어를 반환합니다: return rows; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildWorkingRows"]
 N0["L1111 foreach"]
 M -->|포함| N0
 N1["L1114 if"]
 N0 -->|포함| N1
 N2["L1116 if"]
 N0 -->|포함| N2
 N3["L1119 if"]
 N0 -->|포함| N3
 N4["L1127 if"]
 N0 -->|포함| N4
 N5["L1132 if"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SourceWithSaveState` · L1145–1180

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1145–1180](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1145-L1180)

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
| 1148 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 1164 | ReadKeys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1165 | ReadKeys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1167 | root.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 1169 | cellList.EnumerateArray().Any | resolved | bool System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Any<System.Text.Json.JsonElement>(System.Func<System.Text.Json.JsonElement, bool>) |
| 1169 | cellList.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 1169 | v.TryGetInt32 | resolved | bool System.Text.Json.JsonElement.TryGetInt32(out int) |
| 1170 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1171 | cellList.EnumerateArray().Select(v=>v.GetInt32()).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 1171 | cellList.EnumerateArray().Select(v=>v.GetInt32()).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1171 | cellList.EnumerateArray().Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Select<System.Text.Json.JsonElement, int>(System.Func<System.Text.Json.JsonElement, int>) |
| 1171 | cellList.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 1171 | v.GetInt32 | resolved | int System.Text.Json.JsonElement.GetInt32() |
| 1175 | source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1175 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 1175 | desired.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1147 | local-declaration | 지역 변수를 선언합니다: JsonDocument document; |
| 1148 | assignment | 값을 대상에 대입합니다: document=JsonDocument.Parse(identity) |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(identity) |
| 1148 | try | 예외 처리 범위입니다: try |
| 1149 | catch | 지정 예외를 처리합니다: catch (JsonException) |
| 1149 | return | 호출자에게 값 또는 제어를 반환합니다: return source; |
| 1150 | using | 자원 사용과 정리 범위를 지정합니다: using (document) |
| 1152 | local-declaration | 지역 변수를 선언합니다: var root=document.RootElement; |
| 1152 | variable-initializer | 변수의 초기값을 지정합니다: root=document.RootElement |
| 1153 | if | 조건에 따라 분기합니다: if (root.ValueKind!=JsonValueKind.Object) |
| 1153 | return | 호출자에게 값 또는 제어를 반환합니다: return source; |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadKeys("InitializedOffsetKeys") |
| 1164 | local-declaration | 지역 변수를 선언합니다: var desired=ReadKeys("InitializedOffsetKeys"); |
| 1164 | variable-initializer | 변수의 초기값을 지정합니다: desired=ReadKeys("InitializedOffsetKeys") |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadKeys("InitializationOffsetKeys") |
| 1165 | local-declaration | 지역 변수를 선언합니다: var actual=ReadKeys("InitializationOffsetKeys"); |
| 1165 | variable-initializer | 변수의 초기값을 지정합니다: actual=ReadKeys("InitializationOffsetKeys") |
| 1166 | local-declaration | 지역 변수를 선언합니다: var cells=source.InitializationCellNos; |
| 1166 | variable-initializer | 변수의 초기값을 지정합니다: cells=source.InitializationCellNos |
| 1167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.TryGetProperty("InitializationCellNos",out var cellList) |
| 1167 | if | 조건에 따라 분기합니다: if (root.TryGetProperty("InitializationCellNos",out var cellList)) |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray().Any(v=>!v.TryGetInt32(out var n)&#124;&#124;n<=0) |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray() |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: v.TryGetInt32(out var n) |
| 1169 | if | 조건에 따라 분기합니다: if (cellList.ValueKind!=JsonValueKind.Array &#124;&#124; cellList.EnumerateArray().Any(v=>!v.TryGetInt32(out var n)&#124;&#124;n<=0)) |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("초기화 Cell 범위가 올바르지 않습니다.") |
| 1170 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("초기화 Cell 범위가 올바르지 않습니다."); |
| 1171 | assignment | 값을 대상에 대입합니다: cells=cellList.EnumerateArray().Select(v=>v.GetInt32()).Distinct().ToArray() |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray().Select(v=>v.GetInt32()).Distinct().ToArray() |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray().Select(v=>v.GetInt32()).Distinct() |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray().Select(v=>v.GetInt32()) |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellList.EnumerateArray() |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: v.GetInt32() |
| 1173 | return | 호출자에게 값 또는 제어를 반환합니다: return source with { Points=desired is null ? source.Points : source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }).ToArray(), InitializationOffsetKeys=actual ?? source.InitializationOffs |
| 1175 | assignment | 값을 대상에 대입합니다: Points=desired is null ? source.Points : source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }).ToArray() |
| 1175 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }).ToArray() |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: desired.Contains(p.OffsetKey) |
| 1175 | conditional-expression | 조건에 따라 결과식을 선택합니다: desired is null ? source.Points : source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=desired.Contains(p.OffsetKey) }).ToArray() |
| 1176 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=actual ?? source.InitializationOffsetKeys |
| 1176 | assignment | 값을 대상에 대입합니다: InitializationCellNos=cells |
| 1177 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=desired is not null &#124;&#124; source.HasExplicitMeasurementState |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SourceWithSaveState"]
 N0["L1148 try"]
 M -->|포함| N0
 N1["L1149 catch"]
 N0 -->|포함| N1
 N2["L1150 using"]
 M -->|포함| N2
 N3["L1153 if"]
 N2 -->|포함| N3
 N4["L1167 if"]
 N2 -->|포함| N4
 N5["L1169 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ReadKeys` · L1154–1163

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1154–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1154-L1163)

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
| 1156 | root.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 1157 | value.EnumerateArray().Any | resolved | bool System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Any<System.Text.Json.JsonElement>(System.Func<System.Text.Json.JsonElement, bool>) |
| 1157 | value.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 1157 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1157 | v.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 1158 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1159 | value.EnumerateArray().Select(v=>v.GetString()!).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1159 | value.EnumerateArray().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Select<System.Text.Json.JsonElement, string>(System.Func<System.Text.Json.JsonElement, string>) |
| 1159 | value.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 1159 | v.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 1160 | keys.Except(source.Points.Select(p=>p.OffsetKey),StringComparer.Ordinal).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 1160 | keys.Except | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Except<string>(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1160 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1161 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.TryGetProperty(name,out var value) |
| 1156 | if | 조건에 따라 분기합니다: if (!root.TryGetProperty(name,out var value)) |
| 1156 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray().Any(v=>v.ValueKind!=JsonValueKind.String &#124;&#124; string.IsNullOrWhiteSpace(v.GetString())) |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray() |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(v.GetString()) |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: v.GetString() |
| 1157 | if | 조건에 따라 분기합니다: if (value.ValueKind!=JsonValueKind.Array &#124;&#124; value.EnumerateArray().Any(v=>v.ValueKind!=JsonValueKind.String &#124;&#124; string.IsNullOrWhiteSpace(v.GetString()))) |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{name}: 측정 Offset 키 목록이 올바르지 않습니다.") |
| 1158 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{name}: 측정 Offset 키 목록이 올바르지 않습니다."); |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray().Select(v=>v.GetString()!).ToHashSet(StringComparer.Ordinal) |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray().Select(v=>v.GetString()!) |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray() |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: v.GetString() |
| 1159 | local-declaration | 지역 변수를 선언합니다: var keys=value.EnumerateArray().Select(v=>v.GetString()!).ToHashSet(StringComparer.Ordinal); |
| 1159 | variable-initializer | 변수의 초기값을 지정합니다: keys=value.EnumerateArray().Select(v=>v.GetString()!).ToHashSet(StringComparer.Ordinal) |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Except(source.Points.Select(p=>p.OffsetKey),StringComparer.Ordinal).Any() |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Except(source.Points.Select(p=>p.OffsetKey),StringComparer.Ordinal) |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p.OffsetKey) |
| 1160 | if | 조건에 따라 분기합니다: if (keys.Except(source.Points.Select(p=>p.OffsetKey),StringComparer.Ordinal).Any()) |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{name}: 현재 Recipe에 없는 측정 Offset 키입니다.") |
| 1161 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{name}: 현재 Recipe에 없는 측정 Offset 키입니다."); |
| 1162 | return | 호출자에게 값 또는 제어를 반환합니다: return keys; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadKeys"]
 N0["L1156 if"]
 M -->|포함| N0
 N1["L1157 if"]
 M -->|포함| N1
 N2["L1160 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportOffsetBundleAsync` · L1187–1251

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1187–1251](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1187-L1251)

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
| 1191 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1192 | ValidateWorkingValues | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1193 | RequireBundlePath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1198 | _latest!.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1198 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1201 | source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}")?.IsMeasurementOffsetInitialized==true }).ToArray | unresolved | None |
| 1201 | source.Points.Select | candidate | OverloadResolutionFailure |
| 1203 | .Contains | unresolved | None |
| 1204 | activeRows.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(string) |
| 1204 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1204 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1206 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 1209 | BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select(WrittenRow).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 1209 | BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>) |
| 1209 | BuildWorkingRows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1210 | workingRows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1210 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1211 | source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select(p=> new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))).ToArray | unresolved | None |
| 1211 | source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select | candidate | OverloadResolutionFailure |
| 1211 | source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ThenBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 1211 | source.Points.OrderBy(p=>p.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ThenBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 1211 | source.Points.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.OrderBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 1212 | new ST_MANUAL_OFFSET_BUNDLE_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT.ST_MANUAL_OFFSET_BUNDLE_POINT(string, int, int, int, int, double, double, bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:38 |
| 1213 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1214 | source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}"); return new ST_MANUAL_OFFSET_BUNDLE_ROW(row.CellId,row.ShotId,row.ReviewOffsetX,row.ReviewO… | unresolved | None |
| 1214 | source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}"); return new ST_MANUAL_OFFSET_BUNDLE_ROW(row.CellId,row.ShotId,row.ReviewOffsetX,row.ReviewO… | unresolved | None |
| 1214 | source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}"); return new ST_MANUAL_OFFSET_BUNDLE_ROW(row.CellId,row.ShotId,row.ReviewOffsetX,row.ReviewO… | unresolved | None |
| 1214 | source.Points.GroupBy(p=>p.OffsetKey).Select | candidate | OverloadResolutionFailure |
| 1214 | source.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1216 | g.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1216 | WrittenRow | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1216 | CManualInspectionCoordinateBridge.ToFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Review.CManualInspectionCoordinateBridge.ToFile(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:45 |
| 1217 | workingLookup.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(string) |
| 1217 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1218 | new ST_MANUAL_OFFSET_BUNDLE_ROW | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.ST_MANUAL_OFFSET_BUNDLE_ROW(int, string, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:42 |
| 1222 | known.Select(r=>$"{r.CellNo}:{Normalize(r.ShotId)}").ToHashSet | unresolved | None |
| 1222 | known.Select | unresolved | None |
| 1222 | Normalize | candidate | OverloadResolutionFailure |
| 1223 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IDictionary<string, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1224 | CReviewOffsetData.RemoveFromParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.RemoveFromParameters(System.Collections.Generic.IDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1207 |
| 1225 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN> System.Threading.Tasks.Task.Run<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>(System.Func<Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN>, System.Threading.CancellationToken) |
| 1225 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 1225 | CReviewOffsetData.WithOffsets | resolved | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.WithOffsets(System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1232 |
| 1226 | new ST_MANUAL_OFFSET_BUNDLE | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ST_MANUAL_OFFSET_BUNDLE() · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:15 |
| 1234 | workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) .Select(r=>new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(r.CellId,r.ShotId,r.ReviewOffsetX,r.ReviewOffsetY,r.IsDesignCoordinate) { IsMeasurementOffsetInitialized=r.IsMeasurementOffsetInitialized,MeasurementInitia… | unresolved | None |
| 1234 | workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) .Select | candidate | OverloadResolutionFailure |
| 1234 | workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ThenBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IComparer<string>?) |
| 1234 | workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.OrderBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>) |
| 1234 | workingRows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Where<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 1234 | knownKeys.Contains | unresolved | None |
| 1234 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1236 | new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW | candidate | OverloadResolutionFailure |
| 1238 | parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) .OrderBy(p=>p.Key,StringComparer.Ordinal).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, string>, string, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1238 | parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.OrderBy<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>, System.Collections.Generic.IComparer<string>?) |
| 1238 | parameters.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Where<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |
| 1238 | CManualInspectionOffsetBundle.IsProtectedParameter | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.IsProtectedParameter(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:93 |
| 1240 | plan.Shots.Select(s=>new ST_MANUAL_OFFSET_BUNDLE_SHOT(s.CellNo,s.HeadNo,s.CellShotNo, s.DesignX,s.DesignY,s.ScannerGx,s.ScannerGy,s.StageX,s.StageY,s.RecipeOffsetX,s.RecipeOffsetY, s.HeadDefaultOffsetX,s.HeadDefaultOffsetY,s.FirstBeamOffsetX,s.FirstBeamOffsetY, s.AlignOffsetX,s.AlignOffsetY,s.AlignScannerOffsetX,s.AlignScannerOffsetY,s.ReviewOffset… | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>() |
| 1240 | plan.Shots.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.Select<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>) |
| 1240 | new ST_MANUAL_OFFSET_BUNDLE_SHOT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT.ST_MANUAL_OFFSET_BUNDLE_SHOT(int, int, int, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:62 |
| 1247 | CManualInspectionOffsetBundle.Serialize | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Serialize(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:102 |
| 1248 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1249 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1250 | AtomicText | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1191 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 1191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 1192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateWorkingValues(source,values) |
| 1193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireBundlePath(path) |
| 1193 | local-declaration | 지역 변수를 선언합니다: var destination=RequireBundlePath(path); |
| 1193 | variable-initializer | 변수의 초기값을 지정합니다: destination=RequireBundlePath(path) |
| 1194 | if | 조건에 따라 분기합니다: if (!isDraft && !initializeAllReviewRows) |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _latest!.Rows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1198 | local-declaration | 지역 변수를 선언합니다: var activeRows=_latest!.Rows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase); |
| 1198 | variable-initializer | 변수의 초기값을 지정합니다: activeRows=_latest!.Rows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1199 | assignment | 값을 대상에 대입합니다: source=source with { Points=source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFor |
| 1201 | assignment | 값을 대상에 대입합니다: Points=source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p |
| 1201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixNam… |
| 1201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p with { IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixNam… |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Contains(p.OffsetKey) |
| 1203 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=source.StoredInitializedOffsetKeys?.Contains(p.OffsetKey)==true &#124;&#124; activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}") |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeRows.GetValueOrDefault($"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}") |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX)) |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX) |
| 1206 | assignment | 값을 대상에 대입합니다: InitializationCellNos=[] |
| 1206 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=new HashSet<string>(StringComparer.Ordinal) |
| 1206 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=true |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select(WrittenRow).ToArray() |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select(WrittenRow) |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildWorkingRows(source,values,initializeAllReviewRows) |
| 1209 | local-declaration | 지역 변수를 선언합니다: var workingRows=BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select(WrittenRow).ToArray(); |
| 1209 | variable-initializer | 변수의 초기값을 지정합니다: workingRows=BuildWorkingRows(source,values,initializeAllReviewRows).Values.Select(WrittenRow).ToArray() |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1210 | local-declaration | 지역 변수를 선언합니다: var workingLookup=workingRows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase); |
| 1210 | variable-initializer | 변수의 초기값을 지정합니다: workingLookup=workingRows.ToDictionary(r=>$"{r.CellId}:{Normalize(r.ShotId)}",StringComparer.OrdinalIgnoreCase) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.OrderBy(p=>p.CellNo) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select(p=> new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatrixNam… |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select(p=> new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatrixNam… |
| 1211 | local-declaration | 지역 변수를 선언합니다: var pointRows=source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select(p=> new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatri |
| 1211 | variable-initializer | 변수의 초기값을 지정합니다: pointRows=source.Points.OrderBy(p=>p.CellNo).ThenBy(p=>p.ShotNo).ThenBy(p=>p.BeamNo).Select(p=> new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatrixNam |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE_POINT(p.Key,p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX)) |
| 1213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX) |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey) |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"… |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"… |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"… |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"… |
| 1214 | local-declaration | 지역 변수를 선언합니다: var known=source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($" |
| 1214 | variable-initializer | 변수의 초기값을 지정합니다: known=source.Points.GroupBy(p=>p.OffsetKey).Select(g=> { var p=g.First(); var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); var stored=workingLookup.GetValueOrDefault($"{row |
| 1216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |
| 1216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])) |
| 1216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key]) |
| 1216 | local-declaration | 지역 변수를 선언합니다: var p=g.First(); |
| 1216 | local-declaration | 지역 변수를 선언합니다: var row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])); |
| 1216 | variable-initializer | 변수의 초기값을 지정합니다: p=g.First() |
| 1216 | variable-initializer | 변수의 초기값을 지정합니다: row=WrittenRow(CManualInspectionCoordinateBridge.ToFile(p,_targets[p.Key].PixelCountX,values[p.Key])) |
| 1217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}") |
| 1217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotId) |
| 1217 | local-declaration | 지역 변수를 선언합니다: var stored=workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}"); |
| 1217 | variable-initializer | 변수의 초기값을 지정합니다: stored=workingLookup.GetValueOrDefault($"{row.CellId}:{Normalize(row.ShotId)}") |
| 1218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE_ROW(row.CellId,row.ShotId,row.ReviewOffsetX,row.ReviewOffsetY) { IsMeasurementOffsetInitialized=stored?.IsMeasurementOffsetInitialized ?? p.IsMeasurementOffsetInitialized, MeasurementInitializ… |
| 1218 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MANUAL_OFFSET_BUNDLE_ROW(row.CellId,row.ShotId,row.ReviewOffsetX,row.ReviewOffsetY) { IsMeasurementOffsetInitialized=stored?.IsMeasurementOffsetInitialized ?? p.IsMeasurementOffsetInitialized, MeasurementInitializedA |
| 1219 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=stored?.IsMeasurementOffsetInitialized ?? p.IsMeasurementOffsetInitialized |
| 1220 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=stored?.MeasurementInitializedAt |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: known.Select(r=>$"{r.CellNo}:{Normalize(r.ShotId)}").ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: known.Select(r=>$"{r.CellNo}:{Normalize(r.ShotId)}") |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1222 | local-declaration | 지역 변수를 선언합니다: var knownKeys=known.Select(r=>$"{r.CellNo}:{Normalize(r.ShotId)}").ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 1222 | variable-initializer | 변수의 초기값을 지정합니다: knownKeys=known.Select(r=>$"{r.CellNo}:{Normalize(r.ShotId)}").ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 1223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>(_parameters,StringComparer.OrdinalIgnoreCase) |
| 1223 | local-declaration | 지역 변수를 선언합니다: var parameters=new Dictionary<string,string>(_parameters,StringComparer.OrdinalIgnoreCase); |
| 1223 | variable-initializer | 변수의 초기값을 지정합니다: parameters=new Dictionary<string,string>(_parameters,StringComparer.OrdinalIgnoreCase) |
| 1224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.RemoveFromParameters(parameters) |
| 1225 | assignment | 값을 대상에 대입합니다: Rows=workingRows |
| 1225 | await | 비동기 완료를 기다립니다: await Task.Run(()=>CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(parameters, _latest! with { Rows=workingRows })),token) |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(parameters, _latest! with { Rows=workingRows })),token) |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(parameters, _latest! with { Rows=workingRows })) |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.WithOffsets(parameters, _latest! with { Rows=workingRows }) |
| 1225 | local-declaration | 지역 변수를 선언합니다: var plan=await Task.Run(()=>CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(parameters, _latest! with { Rows=workingRows })),token); |
| 1225 | variable-initializer | 변수의 초기값을 지정합니다: plan=await Task.Run(()=>CShotCoordinatePlanBuilder.Build(CReviewOffsetData.WithOffsets(parameters, _latest! with { Rows=workingRows })),token) |
| 1226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE { SchemaVersion=CManualInspectionOffsetBundle.Schema,ProgramVersion=CManualInspectionOffsetBundle.ProgramVersion, RecipeId=source.Context.RecipeId,CoordinateSignature=source.Context.Coordinate… |
| 1226 | local-declaration | 지역 변수를 선언합니다: var bundle=new ST_MANUAL_OFFSET_BUNDLE { SchemaVersion=CManualInspectionOffsetBundle.Schema,ProgramVersion=CManualInspectionOffsetBundle.ProgramVersion, RecipeId=source.Context.RecipeId,CoordinateSignature=source.Context.Coordinat |
| 1226 | variable-initializer | 변수의 초기값을 지정합니다: bundle=new ST_MANUAL_OFFSET_BUNDLE { SchemaVersion=CManualInspectionOffsetBundle.Schema,ProgramVersion=CManualInspectionOffsetBundle.ProgramVersion, RecipeId=source.Context.RecipeId,CoordinateSignature=source.Context.CoordinateSig |
| 1228 | assignment | 값을 대상에 대입합니다: SchemaVersion=CManualInspectionOffsetBundle.Schema |
| 1228 | assignment | 값을 대상에 대입합니다: ProgramVersion=CManualInspectionOffsetBundle.ProgramVersion |
| 1229 | assignment | 값을 대상에 대입합니다: RecipeId=source.Context.RecipeId |
| 1229 | assignment | 값을 대상에 대입합니다: CoordinateSignature=source.Context.CoordinateSignature |
| 1230 | assignment | 값을 대상에 대입합니다: ActiveOffsetFileName=_latest!.FileName |
| 1230 | assignment | 값을 대상에 대입합니다: ActiveOffsetContentSha256=_latest.ContentSha256 |
| 1231 | assignment | 값을 대상에 대입합니다: ExportedAt=DateTimeOffset.Now |
| 1231 | assignment | 값을 대상에 대입합니다: IsDraft=isDraft |
| 1231 | assignment | 값을 대상에 대입합니다: InitializeAllReviewRows=initializeAllReviewRows |
| 1232 | assignment | 값을 대상에 대입합니다: ReviewCoordinateSpace="DESIGN" |
| 1232 | assignment | 값을 대상에 대입합니다: ReviewUnit="mm" |
| 1232 | assignment | 값을 대상에 대입합니다: FinalCoordinateSpace="SCANNER" |
| 1232 | assignment | 값을 대상에 대입합니다: FinalCoordinateUnit="mm" |
| 1233 | assignment | 값을 대상에 대입합니다: ProtectedSnapshotPolicy=CManualInspectionOffsetBundle.ReferenceOnly |
| 1233 | assignment | 값을 대상에 대입합니다: Points=pointRows |
| 1233 | assignment | 값을 대상에 대입합니다: ReviewRows=known |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}") |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(r.ShotId) |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId) |
| 1234 | assignment | 값을 대상에 대입합니다: RetainedHistoricalRows=workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) .Select(r=>new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(r.CellId,r.S |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) .Select(r=>new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(r.CellId,r.ShotId,r.Revie… |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: workingRows.Where(r=>!knownKeys.Contains($"{r.CellId}:{Normalize(r.ShotId)}")) .OrderBy(r=>r.CellId).ThenBy(r=>r.ShotId,StringComparer.Ordinal) .Select(r=>new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(r.CellId,r.ShotId,r.Revie… |
| 1236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(r.CellId,r.ShotId,r.ReviewOffsetX,r.ReviewOffsetY,r.IsDesignCoordinate) { IsMeasurementOffsetInitialized=r.IsMeasurementOffsetInitialized,MeasurementInitializedAt=r.MeasurementInit… |
| 1237 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=r.IsMeasurementOffsetInitialized |
| 1237 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=r.MeasurementInitializedAt |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.IsProtectedParameter(p.Key) |
| 1238 | assignment | 값을 대상에 대입합니다: ProtectedParameters=parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) .OrderBy(p=>p.Key,StringComparer.Ordinal).ToDictionary(p=>p.Key,p=>p.Value,StringComparer.Ordinal) |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) .OrderBy(p=>p.Key,StringComparer.Ordinal).ToDictionary(p=>p.Key,p=>p.Value,StringComparer.Ordinal) |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.Where(p=>CManualInspectionOffsetBundle.IsProtectedParameter(p.Key)) .OrderBy(p=>p.Key,StringComparer.Ordinal) |
| 1240 | assignment | 값을 대상에 대입합니다: FinalCoordinates=plan.Shots.Select(s=>new ST_MANUAL_OFFSET_BUNDLE_SHOT(s.CellNo,s.HeadNo,s.CellShotNo, s.DesignX,s.DesignY,s.ScannerGx,s.ScannerGy,s.StageX,s.StageY,s.RecipeOffsetX,s.RecipeOffsetY, s.HeadDefaultOffsetX,s.HeadDefau |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Shots.Select(s=>new ST_MANUAL_OFFSET_BUNDLE_SHOT(s.CellNo,s.HeadNo,s.CellShotNo, s.DesignX,s.DesignY,s.ScannerGx,s.ScannerGy,s.StageX,s.StageY,s.RecipeOffsetX,s.RecipeOffsetY, s.HeadDefaultOffsetX,s.HeadDefaultOffse… |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Shots.Select(s=>new ST_MANUAL_OFFSET_BUNDLE_SHOT(s.CellNo,s.HeadNo,s.CellShotNo, s.DesignX,s.DesignY,s.ScannerGx,s.ScannerGy,s.StageX,s.StageY,s.RecipeOffsetX,s.RecipeOffsetY, s.HeadDefaultOffsetX,s.HeadDefaultOffse… |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE_SHOT(s.CellNo,s.HeadNo,s.CellShotNo, s.DesignX,s.DesignY,s.ScannerGx,s.ScannerGy,s.StageX,s.StageY,s.RecipeOffsetX,s.RecipeOffsetY, s.HeadDefaultOffsetX,s.HeadDefaultOffsetY,s.FirstBeamOffsetX… |
| 1247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Serialize(bundle) |
| 1247 | local-declaration | 지역 변수를 선언합니다: var text=CManualInspectionOffsetBundle.Serialize(bundle); |
| 1247 | variable-initializer | 변수의 초기값을 지정합니다: text=CManualInspectionOffsetBundle.Serialize(bundle) |
| 1248 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 1248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtomicText(destination,text) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportOffsetBundleAsync"]
 N0["L1194 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportOffsetBundleAsync` · L1257–1313

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1257–1313](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1257-L1313)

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
| 1260 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 1262 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1263 | Path.GetExtension(path).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1263 | Path.GetExtension | resolved | string? System.IO.Path.GetExtension(string?) |
| 1264 | ImportOffsetCsvAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1265 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 1265 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 1266 | bundle.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1268 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1269 | bundle.ReviewRows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1269 | CManualInspectionOffsetBundle.RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 1270 | source.Points.Select(p=>CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))).ToHashSet | unresolved | None |
| 1270 | source.Points.Select | candidate | OverloadResolutionFailure |
| 1270 | CManualInspectionOffsetBundle.RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 1271 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1272 | currentRows.SetEquals | unresolved | None |
| 1273 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1277 | Int | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1278 | bundle.Points.Select(p=>p.BeamNo).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 1278 | bundle.Points.Select(p=>p.BeamNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1278 | bundle.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, int>) |
| 1279 | beams.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 1280 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1282 | Task.Run | resolved | System.Threading.Tasks.Task<System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>> System.Threading.Tasks.Task.Run<System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>>(System.Func<System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>>, System.Threading.CancellationToken) |
| 1282 | beams.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>(System.Func<int, int>, System.Func<int, System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>) |
| 1283 | review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToDictionary<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, int ShotNo)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, int ShotNo)>) |
| 1283 | review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1286 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1287 | plans[imported.BeamNo].TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int CellNo, int ShotNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.TryGetValue((int CellNo, int ShotNo), out Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 1288 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1291 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1293 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1293 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1294 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1296 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 1299 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1300 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1301 | CManualInspectionOffsetBundle.RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 1302 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 1303 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1304 | values.Add | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Add(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 1306 | ValidateWorkingValues | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1307 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1308 | source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) .Select(p=>p.OffsetKey).ToHashSet | unresolved | None |
| 1308 | source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) .Select | unresolved | None |
| 1308 | source.Points.Where | candidate | OverloadResolutionFailure |
| 1308 | CManualInspectionOffsetBundle.RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 1309 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1260 | assignment | 값을 대상에 대입합니다: ImportedInitializedOffsetKeys=new HashSet<string>(StringComparer.Ordinal) |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 1261 | assignment | 값을 대상에 대입합니다: ImportedOffsetDescription="" |
| 1262 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(path).Equals(".csv",StringComparison.OrdinalIgnoreCase) |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(path) |
| 1263 | if | 조건에 따라 분기합니다: if (Path.GetExtension(path).Equals(".csv",StringComparison.OrdinalIgnoreCase)) |
| 1264 | await | 비동기 완료를 기다립니다: await ImportOffsetCsvAsync(source,path,token) |
| 1264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ImportOffsetCsvAsync(source,path,token) |
| 1264 | return | 호출자에게 값 또는 제어를 반환합니다: return await ImportOffsetCsvAsync(source,path,token); |
| 1265 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path,token) |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path,token)) |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path,token) |
| 1265 | local-declaration | 지역 변수를 선언합니다: var bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path,token)); |
| 1265 | variable-initializer | 변수의 초기값을 지정합니다: bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path,token)) |
| 1266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.RecipeId.Equals(source.Context.RecipeId,StringComparison.OrdinalIgnoreCase) |
| 1266 | if | 조건에 따라 분기합니다: if (!bundle.RecipeId.Equals(source.Context.RecipeId,StringComparison.OrdinalIgnoreCase) &#124;&#124; bundle.CoordinateSignature!=source.Context.CoordinateSignature) |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset의 Recipe·좌표/Setting·Shift 기준이 현재 작업과 다릅니다. 보호 설정을 자동 변경하지 않습니다.") |
| 1268 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset의 Recipe·좌표/Setting·Shift 기준이 현재 작업과 다릅니다. 보호 설정을 자동 변경하지 않습니다."); |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.ReviewRows.ToDictionary(r=>CManualInspectionOffsetBundle.RowKey(r.CellNo,r.ShotId),StringComparer.Ordinal) |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.RowKey(r.CellNo,r.ShotId) |
| 1269 | local-declaration | 지역 변수를 선언합니다: var rows=bundle.ReviewRows.ToDictionary(r=>CManualInspectionOffsetBundle.RowKey(r.CellNo,r.ShotId),StringComparer.Ordinal); |
| 1269 | variable-initializer | 변수의 초기값을 지정합니다: rows=bundle.ReviewRows.ToDictionary(r=>CManualInspectionOffsetBundle.RowKey(r.CellNo,r.ShotId),StringComparer.Ordinal) |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))).ToHashSet(StringComparer.Ordinal) |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))) |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX)) |
| 1270 | local-declaration | 지역 변수를 선언합니다: var currentRows=source.Points.Select(p=>CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))).ToHashSet(StringComparer.Ordinal); |
| 1270 | variable-initializer | 변수의 초기값을 지정합니다: currentRows=source.Points.Select(p=>CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))).ToHashSet(StringComparer.Ordinal) |
| 1271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX) |
| 1272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: currentRows.SetEquals(rows.Keys) |
| 1272 | if | 조건에 따라 분기합니다: if (!currentRows.SetEquals(rows.Keys)) |
| 1273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset의 전체 Cell/Shot 맵이 현재 모델과 다릅니다. 일부 Shot만 골라 적용하지 않습니다.") |
| 1273 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset의 전체 Cell/Shot 맵이 현재 모델과 다릅니다. 일부 Shot만 골라 적용하지 않습니다."); |
| 1277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Int(_parameters,"SPLITED_BEAM_COUNT") |
| 1277 | local-declaration | 지역 변수를 선언합니다: var split=Int(_parameters,"SPLITED_BEAM_COUNT"); |
| 1277 | variable-initializer | 변수의 초기값을 지정합니다: split=Int(_parameters,"SPLITED_BEAM_COUNT") |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Points.Select(p=>p.BeamNo).Distinct().ToArray() |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Points.Select(p=>p.BeamNo).Distinct() |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.Points.Select(p=>p.BeamNo) |
| 1278 | local-declaration | 지역 변수를 선언합니다: var beams=bundle.Points.Select(p=>p.BeamNo).Distinct().ToArray(); |
| 1278 | variable-initializer | 변수의 초기값을 지정합니다: beams=bundle.Points.Select(p=>p.BeamNo).Distinct().ToArray() |
| 1279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beams.Any(b=>b<1 &#124;&#124; b>checked(split*split)) |
| 1279 | if | 조건에 따라 분기합니다: if (split<1 &#124;&#124; beams.Any(b=>b<1 &#124;&#124; b>checked(split*split))) |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset의 Beam 번호가 현재 모델 범위를 벗어납니다.") |
| 1280 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset의 Beam 번호가 현재 모델 범위를 벗어납니다."); |
| 1281 | local-declaration | 지역 변수를 선언합니다: var recipe=_recipe!; |
| 1281 | local-declaration | 지역 변수를 선언합니다: var shiftX=_shiftX; |
| 1281 | local-declaration | 지역 변수를 선언합니다: var shiftY=_shiftY; |
| 1281 | variable-initializer | 변수의 초기값을 지정합니다: recipe=_recipe! |
| 1281 | variable-initializer | 변수의 초기값을 지정합니다: shiftX=_shiftX |
| 1281 | variable-initializer | 변수의 초기값을 지정합니다: shiftY=_shiftY |
| 1282 | await | 비동기 완료를 기다립니다: await Task.Run(()=>beams.ToDictionary(b=>b, b=>review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo))),token) |
| 1282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>beams.ToDictionary(b=>b, b=>review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo))),token) |
| 1282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beams.ToDictionary(b=>b, b=>review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo))) |
| 1282 | local-declaration | 지역 변수를 선언합니다: var plans=await Task.Run(()=>beams.ToDictionary(b=>b, b=>review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo))),token); |
| 1282 | variable-initializer | 변수의 초기값을 지정합니다: plans=await Task.Run(()=>beams.ToDictionary(b=>b, b=>review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo))),token) |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.CreateAllPlan(recipe,b,shiftX,shiftY).Points.ToDictionary(p=>(p.CellNo,p.ShotNo)) |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.CreateAllPlan(recipe,b,shiftX,shiftY) |
| 1284 | foreach | 컬렉션 요소를 순회합니다: foreach (var imported in bundle.Points) |
| 1286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plans[imported.BeamNo].TryGetValue((imported.CellNo,imported.ShotNo),out var expected) |
| 1287 | if | 조건에 따라 분기합니다: if (!plans[imported.BeamNo].TryGetValue((imported.CellNo,imported.ShotNo),out var expected)) |
| 1288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{imported.Key}: 현재 모델에 없는 Cell/Shot입니다.") |
| 1288 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{imported.Key}: 현재 모델에 없는 Cell/Shot입니다."); |
| 1289 | local-declaration | 지역 변수를 선언합니다: var expectedKey=$"C{expected.CellNo}/H{expected.HeadNo}/S{expected.ShotNo}/B{imported.BeamNo}"; |
| 1289 | variable-initializer | 변수의 초기값을 지정합니다: expectedKey=$"C{expected.CellNo}/H{expected.HeadNo}/S{expected.ShotNo}/B{imported.BeamNo}" |
| 1290 | local-declaration | 지역 변수를 선언합니다: var masked=!expected.Use &#124;&#124; expected.HeadNo<=0 &#124;&#124; expected.ExclusionReason.Length>0; |
| 1290 | variable-initializer | 변수의 초기값을 지정합니다: masked=!expected.Use &#124;&#124; expected.HeadNo<=0 &#124;&#124; expected.ExclusionReason.Length>0 |
| 1291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(expected.ShotNo,expected.PixelCountX) |
| 1291 | local-declaration | 지역 변수를 선언합니다: var shot=CReviewShotNameFormatter.ToMatrixName(expected.ShotNo,expected.PixelCountX); |
| 1291 | variable-initializer | 변수의 초기값을 지정합니다: shot=CReviewShotNameFormatter.ToMatrixName(expected.ShotNo,expected.PixelCountX) |
| 1292 | if | 조건에 따라 분기합니다: if (imported.Key!=expectedKey &#124;&#124; imported.HeadNo!=expected.HeadNo &#124;&#124; imported.Masked!=masked &#124;&#124; imported.ShotId!=shot &#124;&#124; Math.Abs(imported.XMm-expected.DesignX)>.000001 &#124;&#124; Math.Abs(imported.YMm-expected.DesignY)>.000001) |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(imported.XMm-expected.DesignX) |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(imported.YMm-expected.DesignY) |
| 1294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{imported.Key}: 통합 Offset 위치·Head·Shot·Beam·Masking이 현재 Recipe와 다릅니다.") |
| 1294 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{imported.Key}: 통합 Offset 위치·Head·Shot·Beam·Masking이 현재 Recipe와 다릅니다."); |
| 1296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 1296 | local-declaration | 지역 변수를 선언합니다: var values=new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal); |
| 1296 | variable-initializer | 변수의 초기값을 지정합니다: values=new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 1297 | foreach | 컬렉션 요소를 순회합니다: foreach (var current in source.Points) |
| 1299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(current.ShotNo,_targets[current.Key].PixelCountX) |
| 1300 | local-declaration | 지역 변수를 선언합니다: var shot=CReviewShotNameFormatter.ToMatrixName(current.ShotNo,_targets[current.Key].PixelCountX); |
| 1300 | variable-initializer | 변수의 초기값을 지정합니다: shot=CReviewShotNameFormatter.ToMatrixName(current.ShotNo,_targets[current.Key].PixelCountX) |
| 1301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.RowKey(current.CellNo,shot) |
| 1301 | local-declaration | 지역 변수를 선언합니다: var row=rows[CManualInspectionOffsetBundle.RowKey(current.CellNo,shot)]; |
| 1301 | variable-initializer | 변수의 초기값을 지정합니다: row=rows[CManualInspectionOffsetBundle.RowKey(current.CellNo,shot)] |
| 1302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(row.XMm*1000,row.YMm*1000) |
| 1302 | local-declaration | 지역 변수를 선언합니다: var value=new ST_MANUAL_OFFSET(row.XMm*1000,row.YMm*1000); |
| 1302 | variable-initializer | 변수의 초기값을 지정합니다: value=new ST_MANUAL_OFFSET(row.XMm*1000,row.YMm*1000) |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset의 단위 변환이 표현 범위를 초과했습니다.") |
| 1303 | if | 조건에 따라 분기합니다: if (!value.IsFinite) |
| 1303 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset의 단위 변환이 표현 범위를 초과했습니다."); |
| 1304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Add(current.Key,value) |
| 1306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateWorkingValues(source,values) |
| 1307 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 1307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX)) |
| 1308 | assignment | 값을 대상에 대입합니다: ImportedInitializedOffsetKeys=source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) .Select(p=>p.Of |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) .Select(p=>p.OffsetKey).ToHashSet(S… |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>rows[CManualInspectionOffsetBundle.RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))].IsMeasurementOffsetInitialized) .Select(p=>p.OffsetKey) |
| 1309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX) |
| 1311 | assignment | 값을 대상에 대입합니다: ImportedOffsetDescription=$"JSON 통합 Offset 초안 · 모델 {source.Context.RecipeId} · 좌표 기준 확인 완료 · 아직 모델 파일에 저장하지 않음" |
| 1312 | return | 호출자에게 값 또는 제어를 반환합니다: return values; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ImportOffsetBundleAsync"]
 N0["L1263 if"]
 M -->|포함| N0
 N1["L1266 if"]
 M -->|포함| N1
 N2["L1272 if"]
 M -->|포함| N2
 N3["L1279 if"]
 M -->|포함| N3
 N4["L1284 foreach"]
 M -->|포함| N4
 N5["L1287 if"]
 N4 -->|포함| N5
 N6["L1292 if"]
 N4 -->|포함| N6
 N7["L1297 foreach"]
 M -->|포함| N7
 N8["L1303 if"]
 N7 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportOffsetCsvAsync` · L1315–1363

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1315–1363](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1315-L1363)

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
| 1318 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1319 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 1320 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1321 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1321 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1322 | Path.Combine | candidate | OverloadResolutionFailure |
| 1323 | FindRecipeOffsetDirectory | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1324 | IsInsidePath | candidate | OverloadResolutionFailure |
| 1324 | IsInsidePath | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1325 | Path.GetFileName(claimedModelDirectory) .Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1325 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 1326 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 1327 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1328 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>, System.Threading.CancellationToken) |
| 1328 | Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:933 |
| 1329 | new Dictionary<string,ST_REVIEW_OFFSET_ROW> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 1331 | rows.TryAdd | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryAdd(string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 1331 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1332 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1333 | source.Points.Select(p=>$"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}").ToHashSet | unresolved | None |
| 1333 | source.Points.Select | candidate | OverloadResolutionFailure |
| 1333 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1333 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1334 | latest.Rows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToDictionary<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1334 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1335 | file.ContentSha256.Equals | unresolved | None |
| 1336 | rows.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>>.Where<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, bool>) |
| 1336 | known.Contains | unresolved | None |
| 1337 | retained.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 1339 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1340 | rows.Keys.Any | candidate | OverloadResolutionFailure |
| 1341 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1342 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 1343 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 1346 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1347 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 1348 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 1348 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1350 | retained.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(string) |
| 1350 | Normalize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1352 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1353 | CManualInspectionCoordinateBridge.FromFile | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37 |
| 1353 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1354 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1355 | values.Add | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Add(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 1356 | initialized.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 1358 | ValidateWorkingValues | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1359 | EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1361 | rows.Keys.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 1361 | known.Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 모델 Offset을 먼저 불러오세요.") |
| 1318 | local-declaration | 지역 변수를 선언합니다: var latest = _latest ?? throw new InvalidOperationException("현재 모델 Offset을 먼저 불러오세요."); |
| 1318 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 모델 Offset을 먼저 불러오세요.") |
| 1318 | variable-initializer | 변수의 초기값을 지정합니다: latest = _latest ?? throw new InvalidOperationException("현재 모델 Offset을 먼저 불러오세요.") |
| 1319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 1319 | local-declaration | 지역 변수를 선언합니다: var full = Path.GetFullPath(path); |
| 1319 | variable-initializer | 변수의 초기값을 지정합니다: full = Path.GetFullPath(path) |
| 1320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(full) |
| 1320 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(full)!; |
| 1320 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(full)! |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latest.FilePath) |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(latest.FilePath) |
| 1321 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(latest.FilePath) ? Path.GetDirectoryName(latest.FilePath)! : Path.Combine(offsets.RootPath,source.Context.RecipeId+"_reviewoffset") |
| 1321 | local-declaration | 지역 변수를 선언합니다: var ownDirectory = !string.IsNullOrWhiteSpace(latest.FilePath) ? Path.GetDirectoryName(latest.FilePath)! : Path.Combine(offsets.RootPath,source.Context.RecipeId+"_reviewoffset"); |
| 1321 | variable-initializer | 변수의 초기값을 지정합니다: ownDirectory = !string.IsNullOrWhiteSpace(latest.FilePath) ? Path.GetDirectoryName(latest.FilePath)! : Path.Combine(offsets.RootPath,source.Context.RecipeId+"_reviewoffset") |
| 1322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(offsets.RootPath,source.Context.RecipeId+"_reviewoffset") |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindRecipeOffsetDirectory(directory) |
| 1323 | local-declaration | 지역 변수를 선언합니다: var claimedModelDirectory = FindRecipeOffsetDirectory(directory); |
| 1323 | variable-initializer | 변수의 초기값을 지정합니다: claimedModelDirectory = FindRecipeOffsetDirectory(directory) |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsInsidePath(full,offsets.RootPath) |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsInsidePath(full,ownDirectory) |
| 1324 | if | 조건에 따라 분기합니다: if (IsInsidePath(full,offsets.RootPath) && !IsInsidePath(full,ownDirectory) &#124;&#124; claimedModelDirectory is not null && !Path.GetFileName(claimedModelDirectory) .Equals(Path.GetFileName(ownDirectory),StringComparison.OrdinalIgno…) |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(claimedModelDirectory) |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(claimedModelDirectory) .Equals(Path.GetFileName(ownDirectory),StringComparison.OrdinalIgnoreCase) |
| 1326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(ownDirectory) |
| 1327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("다른 모델의 Recipe 보정 폴더에서 가져오지 않습니다. 현재 모델과 파일 출처를 확인하세요.") |
| 1327 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("다른 모델의 Recipe 보정 폴더에서 가져오지 않습니다. 현재 모델과 파일 출처를 확인하세요."); |
| 1328 | await | 비동기 완료를 기다립니다: await Task.Run(()=>Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(source.Context.RecipeId,full,token),token) |
| 1328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(source.Context.RecipeId,full,token),token) |
| 1328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(source.Context.RecipeId,full,token) |
| 1328 | local-declaration | 지역 변수를 선언합니다: var file = await Task.Run(()=>Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(source.Context.RecipeId,full,token),token); |
| 1328 | variable-initializer | 변수의 초기값을 지정합니다: file = await Task.Run(()=>Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(source.Context.RecipeId,full,token),token) |
| 1329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_REVIEW_OFFSET_ROW>(StringComparer.Ordinal) |
| 1329 | local-declaration | 지역 변수를 선언합니다: var rows = new Dictionary<string,ST_REVIEW_OFFSET_ROW>(StringComparer.Ordinal); |
| 1329 | variable-initializer | 변수의 초기값을 지정합니다: rows = new Dictionary<string,ST_REVIEW_OFFSET_ROW>(StringComparer.Ordinal) |
| 1330 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in file.Rows) |
| 1331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryAdd($"{row.CellId}:{Normalize(row.ShotId)}",row) |
| 1331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotId) |
| 1331 | if | 조건에 따라 분기합니다: if (!rows.TryAdd($"{row.CellId}:{Normalize(row.ShotId)}",row)) |
| 1332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 CSV에 같은 Cell/Shot 이름을 가리키는 중복 행이 있습니다.") |
| 1332 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 CSV에 같은 Cell/Shot 이름을 가리키는 중복 행이 있습니다."); |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>$"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}").ToHashSet(StringComparer.Ordinal) |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>$"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}") |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX)) |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX) |
| 1333 | local-declaration | 지역 변수를 선언합니다: var known = source.Points.Select(p=>$"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}").ToHashSet(StringComparer.Ordinal); |
| 1333 | variable-initializer | 변수의 초기값을 지정합니다: known = source.Points.Select(p=>$"{p.CellNo}:{Normalize(CReviewShotNameFormatter.ToMatrixName(p.ShotNo,_targets[p.Key].PixelCountX))}").ToHashSet(StringComparer.Ordinal) |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.Ordinal) |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(row.ShotId) |
| 1334 | local-declaration | 지역 변수를 선언합니다: var retained = latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.Ordinal); |
| 1334 | variable-initializer | 변수의 초기값을 지정합니다: retained = latest.Rows.ToDictionary(row=>$"{row.CellId}:{Normalize(row.ShotId)}",StringComparer.Ordinal) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.ContentSha256.Equals(latest.ContentSha256,StringComparison.OrdinalIgnoreCase) |
| 1335 | local-declaration | 지역 변수를 선언합니다: var identicalActiveBytes = file.ContentSha256.Equals(latest.ContentSha256,StringComparison.OrdinalIgnoreCase); |
| 1335 | variable-initializer | 변수의 초기값을 지정합니다: identicalActiveBytes = file.ContentSha256.Equals(latest.ContentSha256,StringComparison.OrdinalIgnoreCase) |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Where(pair=>!known.Contains(pair.Key)) |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: known.Contains(pair.Key) |
| 1336 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in rows.Where(pair=>!known.Contains(pair.Key))) |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: retained.TryGetValue(pair.Key,out var existing) |
| 1337 | if | 조건에 따라 분기합니다: if (!retained.TryGetValue(pair.Key,out var existing) &#124;&#124; pair.Value!=existing && !(identicalActiveBytes && !file.HasMeasurementStateMetadata)) |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{pair.Key}: 현재 모델에 없는 새 행 또는 변경된 숨은 행입니다. 현재 모델의 전체 CSV를 확인하세요.") |
| 1339 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{pair.Key}: 현재 모델에 없는 새 행 또는 변경된 숨은 행입니다. 현재 모델의 전체 CSV를 확인하세요."); |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Keys.Any(known.Contains) |
| 1340 | if | 조건에 따라 분기합니다: if (rows.Count>0 && !rows.Keys.Any(known.Contains) && !identicalActiveBytes) |
| 1341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("CSV에 현재 모델의 Cell/Shot이 없습니다. 다른 모델 파일인지 확인하세요.") |
| 1341 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("CSV에 현재 모델의 Cell/Shot이 없습니다. 다른 모델 파일인지 확인하세요."); |
| 1342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 1342 | local-declaration | 지역 변수를 선언합니다: var values = new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal); |
| 1342 | variable-initializer | 변수의 초기값을 지정합니다: values = new Dictionary<string,ST_MANUAL_OFFSET>(StringComparer.Ordinal) |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 1343 | local-declaration | 지역 변수를 선언합니다: var initialized = new HashSet<string>(StringComparer.Ordinal); |
| 1343 | variable-initializer | 변수의 초기값을 지정합니다: initialized = new HashSet<string>(StringComparer.Ordinal) |
| 1344 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in source.Points) |
| 1346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo,_targets[point.Key].PixelCountX) |
| 1347 | local-declaration | 지역 변수를 선언합니다: var shot = CReviewShotNameFormatter.ToMatrixName(point.ShotNo,_targets[point.Key].PixelCountX); |
| 1347 | variable-initializer | 변수의 초기값을 지정합니다: shot = CReviewShotNameFormatter.ToMatrixName(point.ShotNo,_targets[point.Key].PixelCountX) |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue($"{point.CellNo}:{Normalize(shot)}",out var row) |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(shot) |
| 1349 | if | 조건에 따라 분기합니다: if (identicalActiveBytes && !file.HasMeasurementStateMetadata && row is not null) |
| 1350 | assignment | 값을 대상에 대입합니다: row = retained.GetValueOrDefault($"{point.CellNo}:{Normalize(shot)}") ?? row |
| 1350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: retained.GetValueOrDefault($"{point.CellNo}:{Normalize(shot)}") |
| 1350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(shot) |
| 1351 | if | 조건에 따라 분기합니다: if (row is { IsDesignCoordinate:false,IsMeasurementOffsetInitialized:false } && point.HeadNo is <1 or >8) |
| 1352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{point.Key}: Head 미배정 상태에서 SCANNER CSV를 DESIGN으로 추정 변환하지 않습니다.") |
| 1352 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{point.Key}: Head 미배정 상태에서 SCANNER CSV를 DESIGN으로 추정 변환하지 않습니다."); |
| 1353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(row,_parameters,Math.Max(1,point.HeadNo)) |
| 1353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1,point.HeadNo) |
| 1353 | conditional-expression | 조건에 따라 결과식을 선택합니다: row is null ? ST_MANUAL_OFFSET.Zero : CManualInspectionCoordinateBridge.FromFile(row,_parameters,Math.Max(1,point.HeadNo)) |
| 1353 | local-declaration | 지역 변수를 선언합니다: var value = row is null ? ST_MANUAL_OFFSET.Zero : CManualInspectionCoordinateBridge.FromFile(row,_parameters,Math.Max(1,point.HeadNo)); |
| 1353 | variable-initializer | 변수의 초기값을 지정합니다: value = row is null ? ST_MANUAL_OFFSET.Zero : CManualInspectionCoordinateBridge.FromFile(row,_parameters,Math.Max(1,point.HeadNo)) |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("CSV Offset의 µm 단위 변환이 유효 범위를 넘었습니다.") |
| 1354 | if | 조건에 따라 분기합니다: if (!value.IsFinite) |
| 1354 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("CSV Offset의 µm 단위 변환이 유효 범위를 넘었습니다."); |
| 1355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Add(point.Key,value) |
| 1356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Add(point.OffsetKey) |
| 1356 | if | 조건에 따라 분기합니다: if (row is null &#124;&#124; row.IsMeasurementOffsetInitialized) |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateWorkingValues(source,values) |
| 1359 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 1359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 1360 | assignment | 값을 대상에 대입합니다: ImportedInitializedOffsetKeys=initialized |
| 1361 | assignment | 값을 대상에 대입합니다: ImportedOffsetDescription=$"CSV 통합 Offset 초안 · CSV에는 모델 정보 없음 · 현재 모델 {source.Context.RecipeId}의 Cell/Shot 확인 · 숨은행 {rows.Keys.Count(key=>!known.Contains(key))}개는 현재값 보존 · 아직 모델 파일에 저장하지 않음" |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Keys.Count(key=>!known.Contains(key)) |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: known.Contains(key) |
| 1362 | return | 호출자에게 값 또는 제어를 반환합니다: return values; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ImportOffsetCsvAsync"]
 N0["L1324 if"]
 M -->|포함| N0
 N1["L1330 foreach"]
 M -->|포함| N1
 N2["L1331 if"]
 N1 -->|포함| N2
 N3["L1336 foreach"]
 M -->|포함| N3
 N4["L1337 if"]
 N3 -->|포함| N4
 N5["L1340 if"]
 M -->|포함| N5
 N6["L1344 foreach"]
 M -->|포함| N6
 N7["L1349 if"]
 N6 -->|포함| N7
 N8["L1351 if"]
 N6 -->|포함| N8
 N9["L1354 if"]
 N6 -->|포함| N9
 N10["L1356 if"]
 N6 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateWorkingValues` · L1365–1374

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1365–1374](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1365-L1374)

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
| 1367 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 1368 | source.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1368 | values.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.TryGetValue(string, out Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 1369 | source.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1369 | _targets.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ContainsKey(string) |
| 1370 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1371 | source.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 1372 | group.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 1372 | group.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 1373 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(values) |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Any(p=>!values.TryGetValue(p.Key,out var value)&#124;&#124;!value.IsFinite) |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.TryGetValue(p.Key,out var value) |
| 1368 | if | 조건에 따라 분기합니다: if (values.Count!=source.Points.Count &#124;&#124; source.Points.Any(p=>!values.TryGetValue(p.Key,out var value)&#124;&#124;!value.IsFinite) &#124;&#124; source.Points.Any(p=>!_targets.ContainsKey(p.Key))) |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Any(p=>!_targets.ContainsKey(p.Key)) |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _targets.ContainsKey(p.Key) |
| 1370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset에 현재 Recipe의 모든 위치와 유효한 최종값이 필요합니다.") |
| 1370 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset에 현재 Recipe의 모든 위치와 유효한 최종값이 필요합니다."); |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.GroupBy(p=>p.OffsetKey) |
| 1371 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in source.Points.GroupBy(p=>p.OffsetKey)) |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Any(p=>values[p.Key]!=values[group.First().Key]) |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 1372 | if | 조건에 따라 분기합니다: if (group.Any(p=>values[p.Key]!=values[group.First().Key])) |
| 1373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{group.Key}: 같은 Shot의 Beam별 최종 Offset이 충돌합니다.") |
| 1373 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{group.Key}: 같은 Shot의 Beam별 최종 Offset이 충돌합니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateWorkingValues"]
 N0["L1368 if"]
 M -->|포함| N0
 N1["L1371 foreach"]
 M -->|포함| N1
 N2["L1372 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WrittenRow` · L1376–1380

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1376–1380](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1376-L1380)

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
| 1379 | Written | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1379 | Written | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1379 | assignment | 값을 대상에 대입합니다: ReviewOffsetX=Written(row.ReviewOffsetX) |
| 1379 | assignment | 값을 대상에 대입합니다: ReviewOffsetY=Written(row.ReviewOffsetY) |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Written(row.ReviewOffsetX) |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Written(row.ReviewOffsetY) |
| 1379 | return | 호출자에게 값 또는 제어를 반환합니다: return row with { ReviewOffsetX=Written(row.ReviewOffsetX),ReviewOffsetY=Written(row.ReviewOffsetY) }; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Written` · L1378–1378

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1378–1378](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1378-L1378)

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
| 1378 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 1378 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(value.ToString("0.000000",CultureInfo.InvariantCulture),CultureInfo.InvariantCulture) |
| 1378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.000000",CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireBundlePath` · L1382–1394

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1382–1394](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1382-L1394)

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
| 1384 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 1385 | Path.GetExtension(full).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1385 | Path.GetExtension | resolved | string? System.IO.Path.GetExtension(string?) |
| 1386 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1389 | Path.GetFullPath(root).TrimEnd | resolved | string string.TrimEnd(params System.ReadOnlySpan<char>) |
| 1389 | Path.GetFullPath | candidate | OverloadResolutionFailure |
| 1390 | full.StartsWith | candidate | OverloadResolutionFailure |
| 1391 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 1384 | local-declaration | 지역 변수를 선언합니다: var full=Path.GetFullPath(path); |
| 1384 | variable-initializer | 변수의 초기값을 지정합니다: full=Path.GetFullPath(path) |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(full).Equals(".json",StringComparison.OrdinalIgnoreCase) |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(full) |
| 1385 | if | 조건에 따라 분기합니다: if (!Path.GetExtension(full).Equals(".json",StringComparison.OrdinalIgnoreCase)) |
| 1386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset은 .json 파일로 저장하세요.") |
| 1386 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset은 .json 파일로 저장하세요."); |
| 1387 | foreach | 컬렉션 요소를 순회합니다: foreach (var root in new[]{results.RootPath,offsets.RootPath,StateDirectory}) |
| 1389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar) |
| 1389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(root) |
| 1389 | local-declaration | 지역 변수를 선언합니다: var prefix=Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar)+Path.DirectorySeparatorChar; |
| 1389 | variable-initializer | 변수의 초기값을 지정합니다: prefix=Path.GetFullPath(root).TrimEnd(Path.DirectorySeparatorChar,Path.AltDirectorySeparatorChar)+Path.DirectorySeparatorChar |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: full.StartsWith(prefix,StringComparison.OrdinalIgnoreCase) |
| 1390 | if | 조건에 따라 분기합니다: if (full.StartsWith(prefix,StringComparison.OrdinalIgnoreCase)) |
| 1391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset 휴대 파일은 기존 Recipe·측정·자동보관 폴더 밖에 저장하세요. 기존 파일을 덮어쓰지 않습니다.") |
| 1391 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset 휴대 파일은 기존 Recipe·측정·자동보관 폴더 밖에 저장하세요. 기존 파일을 덮어쓰지 않습니다."); |
| 1393 | return | 호출자에게 값 또는 제어를 반환합니다: return full; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireBundlePath"]
 N0["L1385 if"]
 M -->|포함| N0
 N1["L1387 foreach"]
 M -->|포함| N1
 N2["L1390 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L1396–1396

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1396–1396](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1396-L1396)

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
| 1396 | review.Stop | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.Stop() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Field` · L1397–1400

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1397–1400](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1397-L1400)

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
| 1398 | _shots.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.TryGetValue(string, out Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 1399 | CManualInspectionCoordinateBridge.EvaluateField | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:58 |
| 1400 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _shots.TryGetValue(p.OffsetKey, out var shot) |
| 1398 | conditional-expression | 조건에 따라 결과식을 선택합니다: _shots.TryGetValue(p.OffsetKey, out var shot) ? CManualInspectionCoordinateBridge.EvaluateField(shot, _baseline[p.OffsetKey], f, _parameters, limits) : new(false, "현재 가공 좌표에 없는 Shot입니다.") |
| 1399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.EvaluateField(shot, _baseline[p.OffsetKey], f, _parameters, limits) |
| 1400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false, "현재 가공 좌표에 없는 Shot입니다.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Parameters` · L1401–1408

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1401–1408](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1401-L1408)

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
| 1403 | recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy(p => p.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>>.ToDictionary<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>, string, string>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>, string>, System.Func<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1403 | recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.GroupBy<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1403 | recipe.Parameters.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Where<Drilling.Common.Managers.ST_RECIPE_PARAMETER>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, bool>) |
| 1403 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1404 | g.Last | resolved | Drilling.Common.Managers.ST_RECIPE_PARAMETER System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Last<Drilling.Common.Managers.ST_RECIPE_PARAMETER>() |
| 1405 | settings.LoadSection(EN_SETTING_TAB.Option).Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.Concat<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>(System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| 1405 | settings.LoadSection | candidate | OverloadResolutionFailure |
| 1405 | settings.LoadSection | candidate | OverloadResolutionFailure |
| 1406 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy(p => p.Key, StringComparer.OrdinalIgnoreCase) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(p.Key) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy(p => p.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(g => g.Key, g => g.Last().Value, StringComparer.OrdinalIgnoreCase) |
| 1403 | local-declaration | 지역 변수를 선언합니다: var map = recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy(p => p.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(g => g.Key, g => g.Last().Value, StringComparer.OrdinalIgnoreCase); |
| 1403 | variable-initializer | 변수의 초기값을 지정합니다: map = recipe.Parameters.Where(p => !string.IsNullOrWhiteSpace(p.Key)).GroupBy(p => p.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(g => g.Key, g => g.Last().Value, StringComparer.OrdinalIgnoreCase) |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Last() |
| 1405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.LoadSection(EN_SETTING_TAB.Option).Concat(settings.LoadSection(EN_SETTING_TAB.Motor)) |
| 1405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.LoadSection(EN_SETTING_TAB.Option) |
| 1405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.LoadSection(EN_SETTING_TAB.Motor) |
| 1405 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in settings.LoadSection(EN_SETTING_TAB.Option).Concat(settings.LoadSection(EN_SETTING_TAB.Motor))) |
| 1406 | assignment | 값을 대상에 대입합니다: map[item.Key] = item.Value |
| 1406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(item.Key) |
| 1406 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(item.Key)) |
| 1407 | return | 호출자에게 값 또는 제어를 반환합니다: return map; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Parameters"]
 N0["L1405 foreach"]
 M -->|포함| N0
 N1["L1406 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunIdentity` · L1409–1414

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1409–1414](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1409-L1414)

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
| 1411 | .Product | resolved | Drilling.Common.Product.CProductManager Drilling.Common.Managers.CManager.Product() · Drilling.Common/Managers/CManager.cs:341 |
| 1411 | .Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:326 |
| 1412 | CreateRunIdentity | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Product() |
| 1411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station() |
| 1411 | local-declaration | 지역 변수를 선언합니다: var p = manager?.Product().Current; |
| 1411 | local-declaration | 지역 변수를 선언합니다: var c = manager?.Station().LastCompletedManualMof; |
| 1411 | variable-initializer | 변수의 초기값을 지정합니다: p = manager?.Product().Current |
| 1411 | variable-initializer | 변수의 초기값을 지정합니다: c = manager?.Station().LastCompletedManualMof |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRunIdentity(_recipe!.Id, p?.ProductId, p?.GlassId, p?.RecipeId, p?.CreatedAt, c?.CompletedAt, c?.ShiftOffsetX, c?.ShiftOffsetY) |
| 1412 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateRunIdentity(_recipe!.Id, p?.ProductId, p?.GlassId, p?.RecipeId, p?.CreatedAt, c?.CompletedAt, c?.ShiftOffsetX, c?.ShiftOffsetY); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveCompletion` · L1415–1428

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1415–1428](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1415-L1428)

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
| 1419 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1420 | completion.RecipeId.Trim().Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1420 | completion.RecipeId.Trim | resolved | string string.Trim() |
| 1420 | selectedRecipeId.Trim | resolved | string string.Trim() |
| 1423 | productRecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1418 | if | 조건에 따라 분기합니다: if (completion is null) |
| 1418 | return | 호출자에게 값 또는 제어를 반환합니다: return (null, false); |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(completion.RecipeId) |
| 1419 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(completion.RecipeId) && !completion.RecipeId.Trim().Equals(selectedRecipeId.Trim(), StringComparison.OrdinalIgnoreCase)) |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completion.RecipeId.Trim().Equals(selectedRecipeId.Trim(), StringComparison.OrdinalIgnoreCase) |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completion.RecipeId.Trim() |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedRecipeId.Trim() |
| 1421 | return | 호출자에게 값 또는 제어를 반환합니다: return (null, true); |
| 1422 | if | 조건에 따라 분기합니다: if (createdAt is not null && completion.CompletedAt < createdAt) |
| 1422 | return | 호출자에게 값 또는 제어를 반환합니다: return (null, false); |
| 1423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: productRecipeId.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase) |
| 1423 | if | 조건에 따라 분기합니다: if (productRecipeId is not null && !productRecipeId.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase)) |
| 1426 | return | 호출자에게 값 또는 제어를 반환합니다: return (null, completion.ShiftOffsetX != 0 &#124;&#124; completion.ShiftOffsetY != 0); |
| 1427 | return | 호출자에게 값 또는 제어를 반환합니다: return (completion, false); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveCompletion"]
 N0["L1418 if"]
 M -->|포함| N0
 N1["L1419 if"]
 M -->|포함| N1
 N2["L1422 if"]
 M -->|포함| N2
 N3["L1423 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LegacyRunIdentity` · L1429–1433

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1429–1433](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1429-L1433)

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
| 1431 | .Product | resolved | Drilling.Common.Product.CProductManager Drilling.Common.Managers.CManager.Product() · Drilling.Common/Managers/CManager.cs:341 |
| 1431 | .Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:326 |
| 1432 | Digest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Product() |
| 1431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station() |
| 1431 | local-declaration | 지역 변수를 선언합니다: var p = manager?.Product().Current; |
| 1431 | local-declaration | 지역 변수를 선언합니다: var c = manager?.Station().LastCompletedManualMof; |
| 1431 | variable-initializer | 변수의 초기값을 지정합니다: p = manager?.Product().Current |
| 1431 | variable-initializer | 변수의 초기값을 지정합니다: c = manager?.Station().LastCompletedManualMof |
| 1432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest($"{_recipe!.Id}&#124;{p?.ProductId}&#124;{p?.GlassId}&#124;{c?.CompletedAt:O}") |
| 1432 | return | 호출자에게 값 또는 제어를 반환합니다: return "NATIVE:" + Digest($"{_recipe!.Id}&#124;{p?.ProductId}&#124;{p?.GlassId}&#124;{c?.CompletedAt:O}"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateRunIdentity` · L1434–1441

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1434–1441](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1434-L1441)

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
| 1439 | Digest | candidate | OverloadResolutionFailure |
| 1439 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string recipe, string? product, string? glass, string? productRecipe, string? CreatedAt, string? CompletedAt, double? shiftX, double? shiftY>>(<anonymous type: string recipe, string? product, string? glass, string? productRecipe, string? CreatedAt, string? CompletedAt, double? shiftX, double? shiftY>, System.Text.Json.JsonSerializerOptions?) |
| 1440 | .ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 1441 | .ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(JsonSerializer.Serialize(new { recipe, product, glass, productRecipe, CreatedAt = createdAt?.ToString("O", CultureInfo.InvariantCulture), CompletedAt = completedAt?.ToString("O", CultureInfo.InvariantCulture), shi… |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { recipe, product, glass, productRecipe, CreatedAt = createdAt?.ToString("O", CultureInfo.InvariantCulture), CompletedAt = completedAt?.ToString("O", CultureInfo.InvariantCulture), shiftX, sh… |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("O", CultureInfo.InvariantCulture) |
| 1441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("O", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Measurement` · L1442–1449

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1442–1449](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1442-L1449)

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
| 1445 | CScannerAxisTransform.Read(_parameters, Math.Max(1, head)).Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 1445 | CScannerAxisTransform.Read | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1360 |
| 1445 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1446 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 1446 | Digest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(_parameters, Math.Max(1, head)).Apply(stageX, stageY) |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(_parameters, Math.Max(1, head)) |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, head) |
| 1445 | local-declaration | 지역 변수를 선언합니다: var scanner = CScannerAxisTransform.Read(_parameters, Math.Max(1, head)).Apply(stageX, stageY); |
| 1445 | variable-initializer | 변수의 초기값을 지정합니다: scanner = CScannerAxisTransform.Read(_parameters, Math.Max(1, head)).Apply(stageX, stageY) |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(context.RunId + key + stableRaw) |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(judge, design.XUm, design.YUm, Digest(context.RunId + key + stableRaw), context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = stableRaw, ScannerErrorXUm = head > 0 ? scanner.X * 1000 : null, Scann… |
| 1446 | return | 호출자에게 값 또는 제어를 반환합니다: return new(judge, design.XUm, design.YUm, Digest(context.RunId + key + stableRaw), context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = stableRaw, ScannerErrorXUm = head > 0 ? scanner.X * 1000 : null, ScannerE |
| 1448 | assignment | 값을 대상에 대입합니다: RawData = stableRaw |
| 1448 | assignment | 값을 대상에 대입합니다: ScannerErrorXUm = head > 0 ? scanner.X * 1000 : null |
| 1448 | assignment | 값을 대상에 대입합니다: ScannerErrorYUm = head > 0 ? scanner.Y * 1000 : null |
| 1448 | conditional-expression | 조건에 따라 결과식을 선택합니다: head > 0 ? scanner.X * 1000 : null |
| 1448 | conditional-expression | 조건에 따라 결과식을 선택합니다: head > 0 ? scanner.Y * 1000 : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Signature` · L1450–1454

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1450–1454](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1450-L1454)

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
| 1450 | Digest | candidate | OverloadResolutionFailure |
| 1450 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1451 | values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) && !p.Key.Contains("SECRET", StringComparison.OrdinalIgnoreCase) && !p.Key.Contains("TOKEN", StringComparison.OrdinalIgnoreCase)) .OrderBy(p =… | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Select<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>) |
| 1451 | values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) && !p.Key.Contains("SECRET", StringComparison.OrdinalIgnoreCase) && !p.Key.Contains("TOKEN", StringComparison.OrdinalIgnoreCase)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.OrderBy<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>, System.Collections.Generic.IComparer<string>?) |
| 1451 | values.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Where<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |
| 1451 | CReviewOffsetData.IsParameterKey | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.IsParameterKey(string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1188 |
| 1452 | p.Key.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1452 | p.Key.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1453 | p.Key.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(string.Join("\n", values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.Ordina… |
| 1450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnore… |
| 1451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.IsParameterKey(p.Key) |
| 1451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) && !p.Key.Co… |
| 1451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) && !p.Key.Co… |
| 1451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Where(p => !CReviewOffsetData.IsParameterKey(p.Key) && p.Key is not ("CURRENT_PROCESS_COUNT" or "SHIFT_OFFSET_X" or "SHIFT_OFFSET_Y") && !p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) && !p.Key.Co… |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Key.Contains("PASSWORD", StringComparison.OrdinalIgnoreCase) |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Key.Contains("SECRET", StringComparison.OrdinalIgnoreCase) |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Key.Contains("TOKEN", StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShiftSignature` · L1455–1455

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1455–1455](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1455-L1455)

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
| 1455 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"&#124;SHIFT:{_shiftX:R},{_shiftY:R}") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CoordinateSignature` · L1456–1456

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1456–1456](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1456-L1456)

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
| 1456 | Signature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1456 | ShiftSignature | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Signature(_parameters) |
| 1456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShiftSignature() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Digest` · L1457–1457

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1457–1457](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1457-L1457)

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
| 1457 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 1457 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(byte[]) |
| 1457 | Encoding.UTF8.GetBytes | resolved · 동적 구현 선택 가능 | byte[] System.Text.Encoding.GetBytes(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(text))) |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(Encoding.UTF8.GetBytes(text)) |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Encoding.UTF8.GetBytes(text) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DigestFile` · L1458–1458

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1458–1458](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1458-L1458)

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
| 1458 | System.IO.File.OpenRead | resolved | System.IO.FileStream System.IO.File.OpenRead(string) |
| 1458 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 1458 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(System.IO.Stream) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.OpenRead(path) |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(stream)) |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(stream) |
| 1458 | return | 호출자에게 값 또는 제어를 반환합니다: return Convert.ToHexString(SHA256.HashData(stream)); |
| 1458 | using-declaration | 정리할 자원을 선언합니다: using var stream = System.IO.File.OpenRead(path); |
| 1458 | variable-initializer | 변수의 초기값을 지정합니다: stream = System.IO.File.OpenRead(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Revision` · L1459–1460

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1459–1460](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1459-L1460)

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
| 1459 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 1460 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(value.FilePath) |
| 1459 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrEmpty(value.FilePath) ? "INITIAL_ZERO" : Path.GetFullPath(value.FilePath) + (value.ContentSha256.Length > 0 ? "&#124;SHA256:" + value.ContentSha256 : "") |
| 1460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(value.FilePath) |
| 1460 | conditional-expression | 조건에 따라 결과식을 선택합니다: value.ContentSha256.Length > 0 ? "&#124;SHA256:" + value.ContentSha256 : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Normalize` · L1461–1468

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1461–1468](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1461-L1468)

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
| 1465 | char.IsLetterOrDigit | resolved | bool char.IsLetterOrDigit(char) |
| 1465 | char.ToUpperInvariant | resolved | char char.ToUpperInvariant(char) |
| 1466 | new | resolved | string.String(char[]?) |
| 1466 | value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant).ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 1466 | value.Where(char.IsLetterOrDigit).Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 1466 | value.Where | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Where<char>(System.Func<char, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1464 | foreach | 컬렉션 요소를 순회합니다: foreach (var c in value) |
| 1465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsLetterOrDigit(c) |
| 1465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.ToUpperInvariant(c) |
| 1465 | if | 조건에 따라 분기합니다: if (!char.IsLetterOrDigit(c) &#124;&#124; char.ToUpperInvariant(c) != c) |
| 1466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant).ToArray()) |
| 1466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant).ToArray() |
| 1466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant) |
| 1466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Where(char.IsLetterOrDigit) |
| 1466 | return | 호출자에게 값 또는 제어를 반환합니다: return new(value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant).ToArray()); |
| 1467 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Normalize"]
 N0["L1464 foreach"]
 M -->|포함| N0
 N1["L1465 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SamePath` · L1469–1474

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1469–1474](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1469-L1474)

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
| 1471 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1471 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1472 | Path.GetFullPath(left).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1472 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 1472 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(left) |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(right) |
| 1471 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(left)&#124;&#124;string.IsNullOrWhiteSpace(right)) |
| 1471 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(left).Equals(Path.GetFullPath(right),StringComparison.OrdinalIgnoreCase) |
| 1472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(left) |
| 1472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(right) |
| 1472 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.GetFullPath(left).Equals(Path.GetFullPath(right),StringComparison.OrdinalIgnoreCase); |
| 1472 | try | 예외 처리 범위입니다: try |
| 1473 | catch | 지정 예외를 처리합니다: catch (Exception error) when(error is ArgumentException or NotSupportedException or PathTooLongException) |
| 1473 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SamePath"]
 N0["L1471 if"]
 M -->|포함| N0
 N1["L1472 try"]
 M -->|포함| N1
 N2["L1473 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InferResultType` · L1475–1485

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1475–1485](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1475-L1485)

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
| 1477 | string.Join(" ",file.Rule,file.Origin,file.RunType,file.FilePath).ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1477 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1478 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1479 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1480 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1481 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1481 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1482 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1482 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1483 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1483 | evidence.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" ",file.Rule,file.Origin,file.RunType,file.FilePath).ToUpperInvariant() |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" ",file.Rule,file.Origin,file.RunType,file.FilePath) |
| 1477 | local-declaration | 지역 변수를 선언합니다: var evidence=string.Join(" ",file.Rule,file.Origin,file.RunType,file.FilePath).ToUpperInvariant(); |
| 1477 | variable-initializer | 변수의 초기값을 지정합니다: evidence=string.Join(" ",file.Rule,file.Origin,file.RunType,file.FilePath).ToUpperInvariant() |
| 1478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("AUTO",StringComparison.Ordinal) |
| 1478 | if | 조건에 따라 분기합니다: if (evidence.Contains("AUTO",StringComparison.Ordinal)) |
| 1478 | return | 호출자에게 값 또는 제어를 반환합니다: return "AUTO"; |
| 1479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("FINE",StringComparison.Ordinal) |
| 1479 | if | 조건에 따라 분기합니다: if (evidence.Contains("FINE",StringComparison.Ordinal)) |
| 1479 | return | 호출자에게 값 또는 제어를 반환합니다: return "FINE"; |
| 1480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ROUGH",StringComparison.Ordinal) |
| 1480 | if | 조건에 따라 분기합니다: if (evidence.Contains("ROUGH",StringComparison.Ordinal)) |
| 1480 | return | 호출자에게 값 또는 제어를 반환합니다: return "ROUGH"; |
| 1481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ONE_LINE",StringComparison.Ordinal) |
| 1481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ONE LINE",StringComparison.Ordinal) |
| 1481 | if | 조건에 따라 분기합니다: if (evidence.Contains("ONE_LINE",StringComparison.Ordinal)&#124;&#124;evidence.Contains("ONE LINE",StringComparison.Ordinal)) |
| 1481 | return | 호출자에게 값 또는 제어를 반환합니다: return "ONE_LINE"; |
| 1482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ONE_SHOT",StringComparison.Ordinal) |
| 1482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ONE SHOT",StringComparison.Ordinal) |
| 1482 | if | 조건에 따라 분기합니다: if (evidence.Contains("ONE_SHOT",StringComparison.Ordinal)&#124;&#124;evidence.Contains("ONE SHOT",StringComparison.Ordinal)) |
| 1482 | return | 호출자에게 값 또는 제어를 반환합니다: return "ONE_SHOT"; |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ALL_SHOT",StringComparison.Ordinal) |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Contains("ALL SHOT",StringComparison.Ordinal) |
| 1483 | if | 조건에 따라 분기합니다: if (evidence.Contains("ALL_SHOT",StringComparison.Ordinal)&#124;&#124;evidence.Contains("ALL SHOT",StringComparison.Ordinal)) |
| 1483 | return | 호출자에게 값 또는 제어를 반환합니다: return "ALL_SHOT"; |
| 1484 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InferResultType"]
 N0["L1478 if"]
 M -->|포함| N0
 N1["L1479 if"]
 M -->|포함| N1
 N2["L1480 if"]
 M -->|포함| N2
 N3["L1481 if"]
 M -->|포함| N3
 N4["L1482 if"]
 M -->|포함| N4
 N5["L1483 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetKey` · L1486–1486

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1486–1486](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1486-L1486)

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

### MethodDeclaration `Int` · L1487–1487

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1487–1487](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1487-L1487)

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
| 1487 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(p[key], CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Number` · L1488–1489

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1488–1489](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1488-L1489)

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
| 1489 | p.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1489 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1489 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.TryGetValue(key, out var value) |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var n) |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(n) |
| 1489 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.TryGetValue(key, out var value) && double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var n) && double.IsFinite(n) ? n : fallback |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AtomicText` · L1490–1495

[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1490–1495](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1490-L1495)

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
| 1492 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 1492 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 1492 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 1492 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 1493 | System.IO.File.WriteAllText | resolved | void System.IO.File.WriteAllText(string, string?, System.Text.Encoding) |
| 1493 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |
| 1493 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 1494 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 1494 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(path)!) |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 1492 | local-declaration | 지역 변수를 선언합니다: var tmp = path + "." + Guid.NewGuid().ToString("N") + ".tmp"; |
| 1492 | variable-initializer | 변수의 초기값을 지정합니다: tmp = path + "." + Guid.NewGuid().ToString("N") + ".tmp" |
| 1493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllText(tmp, text, new UTF8Encoding(false)) |
| 1493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(false) |
| 1493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(tmp, path, true) |
| 1493 | try | 예외 처리 범위입니다: try |
| 1494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(tmp) |
| 1494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(tmp) |
| 1494 | finally | 종료 정리 구간입니다: finally |
| 1494 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(tmp)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AtomicText"]
 N0["L1493 try"]
 M -->|포함| N0
 N1["L1494 finally"]
 N0 -->|포함| N1
 N2["L1494 if"]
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
