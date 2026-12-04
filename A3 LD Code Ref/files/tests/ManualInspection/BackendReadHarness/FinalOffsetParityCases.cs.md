# tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 96b0dca512045ea65c36759620a68449ea6a9573d861a5248c57c08115d48a5d |
| 파일 분류 | code |
| 원본 크기/행 | 13,279 bytes / 126 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/3223d49d601e7e8d1bbd.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 11–126 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunFinalOffsetParityChecks | MethodDeclaration | L13–124 | System.Threading.Tasks.Task Program.RunFinalOffsetParityChecks() |
| Close | LocalFunctionStatement | L15–15 | bool Close(double, double) |
| Parameters | LocalFunctionStatement | L16–17 | System.Collections.Generic.Dictionary<string, string> Parameters(Program.Fixture) |
| Save | LocalFunctionStatement | L101–101 | System.Threading.Tasks.Task<bool> Save(Drilling.File.ReviewOffset.CReviewOffsetFile, string, double) |
| RejectCas | MethodDeclaration | L125–125 | System.Threading.Tasks.Task Program.RejectCas(System.Func<System.Threading.Tasks.Task>) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunFinalOffsetParityChecks` · L13–124

[tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:13–124](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L13-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunFinalOffsetParityChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:284:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | Check | candidate | OverloadResolutionFailure |
| 21 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 21 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 23 | CReviewManager.CreateVisionFlipType | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 24 | direction.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 26 | new ST_REVIEW_PLAN_POINT | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT.ST_REVIEW_PLAN_POINT(int, string, int, int, int, int, int, bool, double, double, double, double, double, double, Drilling.Common.Review.EN_REVIEW_POINT_STATE, string) · Drilling.Common/Review/CReviewManager.cs:4038 |
| 27 | CReviewManager.CalculateFineOffsets([anchor],[anchor],flip).Single | resolved | Drilling.Common.Review.ST_FINE_OFFSET_DELTA System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_FINE_OFFSET_DELTA>.Single<Drilling.Common.Review.ST_FINE_OFFSET_DELTA>() |
| 27 | CReviewManager.CalculateFineOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | CReviewMeasurementOffset.StageToDesign | resolved | Drilling.Common.Review.ST_REVIEW_COORDINATE_OFFSET Drilling.Common.Review.CReviewMeasurementOffset.StageToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, double) · Drilling.Common/Review/CReviewMeasurementOffset.cs:12 |
| 29 | CManualInspectionCoordinateBridge.FromVision | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15 |
| 30 | True | candidate | OverloadResolutionFailure |
| 30 | Close | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Close | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | CReviewOffsetData.ToScanner | resolved | (double X, double Y) Drilling.Common.Recipe.CReviewOffsetData.ToScanner(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double, bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1238 |
| 32 | CReviewManager.VisionErrorToScannerOffset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | CScannerAxisTransform.Read | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1285 |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | Close | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Close | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | True | candidate | OverloadResolutionFailure |
| 37 | Check | candidate | OverloadResolutionFailure |
| 41 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 41 | direction.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 42 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | f.Review.CreateAllPlan(f.Recipe,11).Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 42 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 44 | CScannerAxisTransform.DesignOffsetToScanner | resolved | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.DesignOffsetToScanner(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1306 |
| 45 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 45 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | new ST_REVIEW_RESULT_FILE_DATA | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA.ST_REVIEW_RESULT_FILE_DATA(string, string, string, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>) · Drilling.Common/Review/CReviewManager.cs:4246 |
| 47 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW.ST_REVIEW_RESULT_FILE_ROW(System.DateTimeOffset, string, string, string, int, int, double, double, string) · Drilling.Common/Review/CReviewManager.cs:4233 |
| 48 | new ST_REVIEW_RESULT_CATALOG_ITEM | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | new CMenuCorrection.CReviewDataPanel | resolved | Drilling.UI.Menu.Menus.CMenuCorrection.CReviewDataPanel.CReviewDataPanel(Drilling.Common.Review.CReviewResultFileBase, Drilling.Common.Review.CReviewOffsetFileBase, Drilling.Common.Review.CReviewManager, Drilling.Common.Managers.CRecipeManager, Drilling.Common.Managers.CSettingManager, System.Func<string>, System.Action<string>, System.Func<System.Threading.Tasks.Task>, System.Func<string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>>, bool, System.Func<string>?, System.Func<string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>>?) · Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs:34 |
| 49 | new | resolved | Drilling.Common.Managers.CRecipeManager.CRecipeManager(Drilling.Common.Managers.CRecipeFileBase) · Drilling.Common/Managers/CRecipeManager.cs:11 |
| 49 | new RecipesFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |
| 50 | typeof(CMenuCorrection.CReviewDataPanel).GetMethod("BuildOffsetApplyPlan",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | candidate | OverloadResolutionFailure |
| 50 | typeof(CMenuCorrection.CReviewDataPanel).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 51 | apply.GetType().GetProperty("SavedRows")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 51 | apply.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 51 | apply.GetType | resolved | System.Type object.GetType() |
| 52 | rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 52 | CReviewMeasurementOffset.StageToDesign | resolved | Drilling.Common.Review.ST_REVIEW_COORDINATE_OFFSET Drilling.Common.Review.CReviewMeasurementOffset.StageToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, double) · Drilling.Common/Review/CReviewMeasurementOffset.cs:12 |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | Close | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | CAlignShotOffsetData.RoundValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:663 |
| 53 | Close | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | CAlignShotOffsetData.RoundValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:663 |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 54 | latest.Rows.Single | unresolved | None |
| 55 | apply.GetType().GetProperty("Rows")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 55 | apply.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 55 | apply.GetType | resolved | System.Type object.GetType() |
| 56 | display.Cast<object>().First | resolved | object System.Collections.Generic.IEnumerable<object>.First<object>(System.Func<object, bool>) |
| 56 | display.Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 56 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 56 | r.GetType().GetProperty("ShotName")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 56 | r.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 56 | r.GetType | resolved | System.Type object.GetType() |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | Close | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | targetDisplay.GetType().GetProperty("AddY")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 57 | targetDisplay.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 57 | targetDisplay.GetType | resolved | System.Type object.GetType() |
| 60 | Check | candidate | OverloadResolutionFailure |
| 62 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 64 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 64 | direction.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 64 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | f.Review.CreateAllPlan(f.Recipe,11).Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 65 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 66 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 66 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | CReviewManager.CreateVisionFlipType | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | new ST_REVIEW_PLAN | resolved | Drilling.Common.Review.ST_REVIEW_PLAN.ST_REVIEW_PLAN(string, int, double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CReviewManager.cs:4136 |
| 70 | new ST_FINE_REVIEW_LINE | resolved | Drilling.Common.Review.ST_FINE_REVIEW_LINE.ST_FINE_REVIEW_LINE(string, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_FINE_REVIEW_LINE_STATE) · Drilling.Common/Review/CReviewManager.cs:4474 |
| 71 | new ST_FINE_REVIEW_REQUEST | resolved | Drilling.Common.Review.ST_FINE_REVIEW_REQUEST.ST_FINE_REVIEW_REQUEST(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_FINE_REVIEW_LINE>, Drilling.Common.Review.EN_FINE_INSPECTION_METHOD, int, bool) · Drilling.Common/Review/CReviewManager.cs:4475 |
| 72 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 72 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 73 | new ST_FINE_REVIEW_SNAPSHOT | resolved | Drilling.Common.Review.ST_FINE_REVIEW_SNAPSHOT.ST_FINE_REVIEW_SNAPSHOT(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_FINE_REVIEW_LINE>, Drilling.Common.Review.EN_REVIEW_SEQUENCE_STATE, string, bool) · Drilling.Common/Review/CReviewManager.cs:4485 |
| 74 | new CAutoFineReviewCoordinator | resolved | Drilling.Common.Review.CAutoFineReviewCoordinator.CAutoFineReviewCoordinator(Drilling.Common.Review.CReviewManager, Drilling.Common.Review.CReviewOffsetFileBase, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task<Drilling.Common.Review.ST_AUTO_REVIEW_INPUT>>, System.Func<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, System.Threading.CancellationToken, System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.Vision.ST_VISION_MARK_FIND>>>?, System.Action<Drilling.Common.Review.CReviewOffsetDuplicateSourceException>?) · Drilling.Common/Review/CAutoFineReviewCoordinator.cs:10 |
| 74 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException(string?) |
| 75 | typeof(CAutoFineReviewCoordinator).GetField("_prepared",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 75 | typeof(CAutoFineReviewCoordinator).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 75 | new ST_AUTO_FINE_PLAN | resolved | Drilling.Common.Review.ST_AUTO_FINE_PLAN.ST_AUTO_FINE_PLAN(Drilling.Common.Review.ST_FINE_REVIEW_REQUEST, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Review/CAutoFineReviewCoordinator.cs:357 |
| 76 | typeof(CAutoFineReviewCoordinator).GetField("_result",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 76 | typeof(CAutoFineReviewCoordinator).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 77 | coordinator.Save | resolved | System.Threading.Tasks.Task Drilling.Common.Review.CAutoFineReviewCoordinator.Save(System.Threading.CancellationToken) · Drilling.Common/Review/CAutoFineReviewCoordinator.cs:79 |
| 77 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 77 | saved.Rows.Single | unresolved | None |
| 78 | CManualInspectionCoordinateBridge.FromVision | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15 |
| 79 | True | candidate | OverloadResolutionFailure |
| 79 | Close | candidate | OverloadResolutionFailure |
| 79 | CAlignShotOffsetData.RoundValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:663 |
| 79 | Close | candidate | OverloadResolutionFailure |
| 79 | CAlignShotOffsetData.RoundValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:663 |
| 80 | True | candidate | OverloadResolutionFailure |
| 80 | saved.Rows.Single | unresolved | None |
| 80 | coordinator.Save | resolved | System.Threading.Tasks.Task Drilling.Common.Review.CAutoFineReviewCoordinator.Save(System.Threading.CancellationToken) · Drilling.Common/Review/CAutoFineReviewCoordinator.cs:79 |
| 80 | True | candidate | OverloadResolutionFailure |
| 80 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 83 | Check | candidate | OverloadResolutionFailure |
| 85 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 85 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 85 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 86 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 86 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | RejectCas | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | f.Offsets.SaveNewIfLatestUnchanged | candidate | OverloadResolutionFailure |
| 87 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | RejectCas | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | f.Offsets.SaveNewFromSourceIfUnchanged | candidate | OverloadResolutionFailure |
| 88 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | True | candidate | OverloadResolutionFailure |
| 89 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 89 | f.Offsets.FindSourceApplication | candidate | OverloadResolutionFailure |
| 91 | Check | candidate | OverloadResolutionFailure |
| 93 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 93 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | System.IO.File.GetLastWriteTimeUtc | candidate | OverloadResolutionFailure |
| 93 | System.IO.File.ReadAllTextAsync | candidate | OverloadResolutionFailure |
| 94 | original.Replace | unresolved | None |
| 94 | True | candidate | OverloadResolutionFailure |
| 94 | System.IO.File.WriteAllTextAsync | candidate | OverloadResolutionFailure |
| 94 | System.IO.File.SetLastWriteTimeUtc | candidate | OverloadResolutionFailure |
| 95 | RejectCas | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | f.Offsets.SaveNewIfLatestUnchanged | candidate | OverloadResolutionFailure |
| 95 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | True | candidate | OverloadResolutionFailure |
| 95 | System.IO.File.ReadAllTextAsync | candidate | OverloadResolutionFailure |
| 97 | Check | candidate | OverloadResolutionFailure |
| 99 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 99 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67 |
| 99 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 99 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 99 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 99 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 100 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 102 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | start.SetResult | resolved | void System.Threading.Tasks.TaskCompletionSource.SetResult() |
| 102 | Task.WhenAll | resolved | System.Threading.Tasks.Task<bool[]> System.Threading.Tasks.Task.WhenAll<bool>(params System.ReadOnlySpan<System.Threading.Tasks.Task<bool>>) |
| 102 | True | candidate | OverloadResolutionFailure |
| 102 | result.Count | resolved | int System.Collections.Generic.IEnumerable<bool>.Count<bool>(System.Func<bool, bool>) |
| 103 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 103 | True | candidate | OverloadResolutionFailure |
| 103 | active.Rows.Single | unresolved | None |
| 103 | True | candidate | OverloadResolutionFailure |
| 103 | f.Offsets.FindSourceApplication | candidate | OverloadResolutionFailure |
| 105 | Check | candidate | OverloadResolutionFailure |
| 107 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 107 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 107 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 108 | f.Offsets.SaveNewFromSourceIfUnchanged | candidate | OverloadResolutionFailure |
| 108 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | RejectCas | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | f.Offsets.SaveNewFromSourceIfUnchanged | candidate | OverloadResolutionFailure |
| 109 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | True | candidate | OverloadResolutionFailure |
| 109 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 110 | f.Offsets.SaveNewFromSourceIfUnchanged | candidate | OverloadResolutionFailure |
| 110 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | True | candidate | OverloadResolutionFailure |
| 110 | duplicate.Rows.Single | unresolved | None |
| 112 | Check | candidate | OverloadResolutionFailure |
| 114 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 114 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | f.Offsets.SaveNewIfLatestUnchanged | candidate | OverloadResolutionFailure |
| 115 | basis.Rows.Select(r=>r.CellId==2?r with{ReviewOffsetX=0,ReviewOffsetY=0}:r).ToArray | unresolved | None |
| 115 | basis.Rows.Select | unresolved | None |
| 116 | True | candidate | OverloadResolutionFailure |
| 116 | saved.Rows.Single | unresolved | None |
| 116 | saved.Rows.Single | unresolved | None |
| 116 | saved.Rows.Single | unresolved | None |
| 118 | Check | candidate | OverloadResolutionFailure |
| 120 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 120 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 120 | cancel.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 121 | RejectCas | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | f.Offsets.SaveNewIfLatestUnchanged | candidate | OverloadResolutionFailure |
| 121 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | RejectCas | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | f.Offsets.SaveNewIfLatestUnchanged | candidate | OverloadResolutionFailure |
| 121 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | True | candidate | OverloadResolutionFailure |
| 122 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | await | 비동기 완료를 기다립니다: await Check("final_offset_stage_design_parity_256_direction_head_flip_scale_combinations",()=> { var tested=0; foreach(var direction in new[]{-1,1})foreach(var head in Enumerable.Range(1,8))foreach(var bits in Enumerable.Range(0,8 |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_offset_stage_design_parity_256_direction_head_flip_scale_combinations",()=> { var tested=0; foreach(var direction in new[]{-1,1})foreach(var head in Enumerable.Range(1,8))foreach(var bits in Enumerable.Range… |
| 20 | local-declaration | 지역 변수를 선언합니다: var tested=0; |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: tested=0 |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,8) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0,8) |
| 21 | foreach | 컬렉션 요소를 순회합니다: foreach (var direction in new[]{-1,1}) |
| 21 | foreach | 컬렉션 요소를 순회합니다: foreach (var head in Enumerable.Range(1,8)) |
| 21 | foreach | 컬렉션 요소를 순회합니다: foreach (var bits in Enumerable.Range(0,8)) |
| 21 | foreach | 컬렉션 요소를 순회합니다: foreach (var scale in new[]{1d,.5d}) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.CreateVisionFlipType((bits&1)!=0,(bits&2)!=0,(bits&4)!=0) |
| 23 | local-declaration | 지역 변수를 선언합니다: var flip=CReviewManager.CreateVisionFlipType((bits&1)!=0,(bits&2)!=0,(bits&4)!=0); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: flip=CReviewManager.CreateVisionFlipType((bits&1)!=0,(bits&2)!=0,(bits&4)!=0) |
| 24 | assignment | 값을 대상에 대입합니다: ["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: direction.ToString(CultureInfo.InvariantCulture) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>{["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture), [$"H{head:00}_SCANNER_X_FLIP"]=(head&1)!=0?"ON":"OFF",[$"H{head:00}_SCANNER_Y_FLIP"]=(head&2)!=0?"ON":"OFF",[$"H{… |
| 24 | local-declaration | 지역 변수를 선언합니다: var p=new Dictionary<string,string>{["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture), [$"H{head:00}_SCANNER_X_FLIP"]=(head&1)!=0?"ON":"OFF",[$"H{head:00}_SCANNER_Y_FLIP"]=(head&2)!=0?"ON":"OFF",[$"H{head |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: p=new Dictionary<string,string>{["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture), [$"H{head:00}_SCANNER_X_FLIP"]=(head&1)!=0?"ON":"OFF",[$"H{head:00}_SCANNER_Y_FLIP"]=(head&2)!=0?"ON":"OFF",[$"H{head:00} |
| 25 | assignment | 값을 대상에 대입합니다: [$"H{head:00}_SCANNER_X_FLIP"]=(head&1)!=0?"ON":"OFF" |
| 25 | assignment | 값을 대상에 대입합니다: [$"H{head:00}_SCANNER_Y_FLIP"]=(head&2)!=0?"ON":"OFF" |
| 25 | assignment | 값을 대상에 대입합니다: [$"H{head:00}_SCANNER_XY_FLIP"]=(head&4)!=0?"ON":"OFF" |
| 25 | conditional-expression | 조건에 따라 결과식을 선택합니다: (head&1)!=0?"ON":"OFF" |
| 25 | conditional-expression | 조건에 따라 결과식을 선택합니다: (head&2)!=0?"ON":"OFF" |
| 25 | conditional-expression | 조건에 따라 결과식을 선택합니다: (head&4)!=0?"ON":"OFF" |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_PLAN_POINT(1,"CELL1_A1",head,1,1,1,1,true,1,2,0,0,.004,.006,EN_REVIEW_POINT_STATE.Ok,"OK") |
| 26 | local-declaration | 지역 변수를 선언합니다: var anchor=new ST_REVIEW_PLAN_POINT(1,"CELL1_A1",head,1,1,1,1,true,1,2,0,0,.004,.006,EN_REVIEW_POINT_STATE.Ok,"OK"); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: anchor=new ST_REVIEW_PLAN_POINT(1,"CELL1_A1",head,1,1,1,1,true,1,2,0,0,.004,.006,EN_REVIEW_POINT_STATE.Ok,"OK") |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.CalculateFineOffsets([anchor],[anchor],flip).Single() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.CalculateFineOffsets([anchor],[anchor],flip) |
| 27 | local-declaration | 지역 변수를 선언합니다: var stage=CReviewManager.CalculateFineOffsets([anchor],[anchor],flip).Single(); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: stage=CReviewManager.CalculateFineOffsets([anchor],[anchor],flip).Single() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewMeasurementOffset.StageToDesign(p,stage.X,stage.Y) |
| 28 | local-declaration | 지역 변수를 선언합니다: var design=CReviewMeasurementOffset.StageToDesign(p,stage.X,stage.Y); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: design=CReviewMeasurementOffset.StageToDesign(p,stage.X,stage.Y) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision(anchor.ErrorX,anchor.ErrorY,flip,p,head) |
| 29 | local-declaration | 지역 변수를 선언합니다: var manual=CManualInspectionCoordinateBridge.FromVision(anchor.ErrorX,anchor.ErrorY,flip,p,head); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: manual=CManualInspectionCoordinateBridge.FromVision(anchor.ErrorX,anchor.ErrorY,flip,p,head) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Close(design.X,manual.XUm/1000)&&Close(design.Y,manual.YUm/1000)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close(design.X,manual.XUm/1000) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close(design.Y,manual.YUm/1000) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ToScanner(p,head,design.X,design.Y,true) |
| 31 | local-declaration | 지역 변수를 선언합니다: var scanner=CReviewOffsetData.ToScanner(p,head,design.X,design.Y,true); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: scanner=CReviewOffsetData.ToScanner(p,head,design.X,design.Y,true) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.VisionErrorToScannerOffset(anchor.ErrorX,anchor.ErrorY,flip,CScannerAxisTransform.Read(p,head)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(p,head) |
| 32 | local-declaration | 지역 변수를 선언합니다: var expected=CReviewManager.VisionErrorToScannerOffset(anchor.ErrorX,anchor.ErrorY,flip,CScannerAxisTransform.Read(p,head)); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: expected=CReviewManager.VisionErrorToScannerOffset(anchor.ErrorX,anchor.ErrorY,flip,CScannerAxisTransform.Read(p,head)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Close(scanner.X*scale,expected.X*scale)&&Close(scanner.Y*scale,expected.Y*scale)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close(scanner.X*scale,expected.X*scale) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close(scanner.Y*scale,expected.Y*scale) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(tested==256) |
| 35 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 37 | await | 비동기 완료를 기다립니다: await Check("final_offset_review_data_all_result_types_add_design_delta_once_and_preserve_absolute_base",async()=> { foreach(var direction in new[]{-1,1})foreach(var type in new[]{"ALL_SHOT","ONE_SHOT","ONE_LINE","ROUGH","FINE","A |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_offset_review_data_all_result_types_add_design_delta_once_and_preserve_absolute_base",async()=> { foreach(var direction in new[]{-1,1})foreach(var type in new[]{"ALL_SHOT","ONE_SHOT","ONE_LINE","ROUGH","FINE… |
| 39 | foreach | 컬렉션 요소를 순회합니다: foreach (var direction in new[]{-1,1}) |
| 39 | foreach | 컬렉션 요소를 순회합니다: foreach (var type in new[]{"ALL_SHOT","ONE_SHOT","ONE_LINE","ROUGH","FINE","AUTO"}) |
| 39 | foreach | 컬렉션 요소를 순회합니다: foreach (var designSpace in new[]{false,true}) |
| 41 | assignment | 값을 대상에 대입합니다: ["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture)}) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture)} |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: direction.ToString(CultureInfo.InvariantCulture) |
| 41 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture)}); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture)}) |
| 42 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters(f) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11).Points.First(p=>p.Use&&p.HeadNo>0) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 42 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 42 | local-declaration | 지역 변수를 선언합니다: var parameters=Parameters(f); |
| 42 | local-declaration | 지역 변수를 선언합니다: var point=f.Review.CreateAllPlan(f.Recipe,11).Points.First(p=>p.Use&&p.HeadNo>0); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: parameters=Parameters(f) |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: point=f.Review.CreateAllPlan(f.Recipe,11).Points.First(p=>p.Use&&p.HeadNo>0) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo,point.PixelCountX) |
| 43 | local-declaration | 지역 변수를 선언합니다: var shot=CReviewShotNameFormatter.ToMatrixName(point.ShotNo,point.PixelCountX); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: shot=CReviewShotNameFormatter.ToMatrixName(point.ShotNo,point.PixelCountX) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.DesignOffsetToScanner(parameters,point.HeadNo,.012,-.021) |
| 44 | conditional-expression | 조건에 따라 결과식을 선택합니다: designSpace?(.012,-.021):CScannerAxisTransform.DesignOffsetToScanner(parameters,point.HeadNo,.012,-.021) |
| 44 | local-declaration | 지역 변수를 선언합니다: var stored=designSpace?(.012,-.021):CScannerAxisTransform.DesignOffsetToScanner(parameters,point.HeadNo,.012,-.021); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: stored=designSpace?(.012,-.021):CScannerAxisTransform.DesignOffsetToScanner(parameters,point.HeadNo,.012,-.021) |
| 45 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=designSpace |
| 45 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 45 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(point.CellNo,shot,stored.Item1,stored.Item2){IsDesignCoordinate=designSpace},new(99,"OUTSIDE",.08,.09){IsDesignCoordinate=true}]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(point.CellNo,shot,stored.Item1,stored.Item2){IsDesignCoordinate=designSpace},new(99,"OUTSIDE",.08,.09){IsDesignCoordinate=true}]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo,shot,stored.Item1,stored.Item2){IsDesignCoordinate=designSpace} |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99,"OUTSIDE",.08,.09){IsDesignCoordinate=true} |
| 45 | local-declaration | 지역 변수를 선언합니다: var latest=await f.Offsets.SaveNew("QA",[new(point.CellNo,shot,stored.Item1,stored.Item2){IsDesignCoordinate=designSpace},new(99,"OUTSIDE",.08,.09){IsDesignCoordinate=true}]); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: latest=await f.Offsets.SaveNew("QA",[new(point.CellNo,shot,stored.Item1,stored.Item2){IsDesignCoordinate=designSpace},new(99,"OUTSIDE",.08,.09){IsDesignCoordinate=true}]) |
| 46 | local-declaration | 지역 변수를 선언합니다: var at=DateTimeOffset.UtcNow; |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: at=DateTimeOffset.UtcNow |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RESULT_FILE_DATA("synthetic.csv","synthetic.csv","QA",at, [new(at,"QA",point.ShotKey,shot,point.HeadNo,point.CellNo,.004,.006,"OK"){BeamNo=11}]){ResultStatus="COMPLETED",BeamNo=11,RuleScope="HEAD_CELL",Line… |
| 46 | local-declaration | 지역 변수를 선언합니다: var result=new ST_REVIEW_RESULT_FILE_DATA("synthetic.csv","synthetic.csv","QA",at, [new(at,"QA",point.ShotKey,shot,point.HeadNo,point.CellNo,.004,.006,"OK"){BeamNo=11}]){ResultStatus="COMPLETED",BeamNo=11,RuleScope="HEAD_CELL",Lin |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: result=new ST_REVIEW_RESULT_FILE_DATA("synthetic.csv","synthetic.csv","QA",at, [new(at,"QA",point.ShotKey,shot,point.HeadNo,point.CellNo,.004,.006,"OK"){BeamNo=11}]){ResultStatus="COMPLETED",BeamNo=11,RuleScope="HEAD_CELL",LineCou |
| 47 | assignment | 값을 대상에 대입합니다: BeamNo=11 |
| 47 | assignment | 값을 대상에 대입합니다: ResultStatus="COMPLETED" |
| 47 | assignment | 값을 대상에 대입합니다: BeamNo=11 |
| 47 | assignment | 값을 대상에 대입합니다: RuleScope="HEAD_CELL" |
| 47 | assignment | 값을 대상에 대입합니다: LineCount=1 |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(at,"QA",point.ShotKey,shot,point.HeadNo,point.CellNo,.004,.006,"OK"){BeamNo=11} |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RESULT_CATALOG_ITEM(result.FilePath,result.FileName,"MANUAL",type,"QA",at,"COMPLETED","SYNTHETIC","MANUAL","P2P",1,"") |
| 48 | local-declaration | 지역 변수를 선언합니다: var catalog=new ST_REVIEW_RESULT_CATALOG_ITEM(result.FilePath,result.FileName,"MANUAL",type,"QA",at,"COMPLETED","SYNTHETIC","MANUAL","P2P",1,""); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: catalog=new ST_REVIEW_RESULT_CATALOG_ITEM(result.FilePath,result.FileName,"MANUAL",type,"QA",at,"COMPLETED","SYNTHETIC","MANUAL","P2P",1,"") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CMenuCorrection.CReviewDataPanel(f.Results,f.Offsets,f.Review,new(new RecipesFile(f)),f.Settings,()=>"QA",_=>{},()=>Task.CompletedTask,(_,_,_)=>throw new NotSupportedException()) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(new RecipesFile(f)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipesFile(f) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 49 | local-declaration | 지역 변수를 선언합니다: var panel=new CMenuCorrection.CReviewDataPanel(f.Results,f.Offsets,f.Review,new(new RecipesFile(f)),f.Settings,()=>"QA",_=>{},()=>Task.CompletedTask,(_,_,_)=>throw new NotSupportedException()); |
| 49 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: panel=new CMenuCorrection.CReviewDataPanel(f.Results,f.Offsets,f.Review,new(new RecipesFile(f)),f.Settings,()=>"QA",_=>{},()=>Task.CompletedTask,(_,_,_)=>throw new NotSupportedException()) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuCorrection.CReviewDataPanel).GetMethod("BuildOffsetApplyPlan",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(panel,[catalog,result,f.Recipe,parameters,latest]) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuCorrection.CReviewDataPanel).GetMethod("BuildOffsetApplyPlan",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 50 | local-declaration | 지역 변수를 선언합니다: var apply=typeof(CMenuCorrection.CReviewDataPanel).GetMethod("BuildOffsetApplyPlan",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(panel,[catalog,result,f.Recipe,parameters,latest])!; |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: apply=typeof(CMenuCorrection.CReviewDataPanel).GetMethod("BuildOffsetApplyPlan",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(panel,[catalog,result,f.Recipe,parameters,latest])! |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: apply.GetType().GetProperty("SavedRows")!.GetValue(apply) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: apply.GetType().GetProperty("SavedRows") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: apply.GetType() |
| 51 | local-declaration | 지역 변수를 선언합니다: var rows=(IReadOnlyList<ST_REVIEW_OFFSET_ROW>)apply.GetType().GetProperty("SavedRows")!.GetValue(apply)!; |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: rows=(IReadOnlyList<ST_REVIEW_OFFSET_ROW>)apply.GetType().GetProperty("SavedRows")!.GetValue(apply)! |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Single(r=>r.CellId==point.CellNo&&r.ShotId==shot) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewMeasurementOffset.StageToDesign(parameters,.004,.006) |
| 52 | local-declaration | 지역 변수를 선언합니다: var target=rows.Single(r=>r.CellId==point.CellNo&&r.ShotId==shot); |
| 52 | local-declaration | 지역 변수를 선언합니다: var delta=CReviewMeasurementOffset.StageToDesign(parameters,.004,.006); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: target=rows.Single(r=>r.CellId==point.CellNo&&r.ShotId==shot) |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: delta=CReviewMeasurementOffset.StageToDesign(parameters,.004,.006) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(target.IsDesignCoordinate&&Close(target.ReviewOffsetX,CAlignShotOffsetData.RoundValue(.012+delta.X))&&Close(target.ReviewOffsetY,CAlignShotOffsetData.RoundValue(-.021+delta.Y))) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close(target.ReviewOffsetX,CAlignShotOffsetData.RoundValue(.012+delta.X)) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.RoundValue(.012+delta.X) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close(target.ReviewOffsetY,CAlignShotOffsetData.RoundValue(-.021+delta.Y)) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.RoundValue(-.021+delta.Y) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rows.Single(r=>r.CellId==99)==latest.Rows.Single(r=>r.CellId==99)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Single(r=>r.CellId==99) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.Rows.Single(r=>r.CellId==99) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: apply.GetType().GetProperty("Rows")!.GetValue(apply) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: apply.GetType().GetProperty("Rows") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: apply.GetType() |
| 55 | local-declaration | 지역 변수를 선언합니다: var display=(System.Collections.IEnumerable)apply.GetType().GetProperty("Rows")!.GetValue(apply)!; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: display=(System.Collections.IEnumerable)apply.GetType().GetProperty("Rows")!.GetValue(apply)! |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: display.Cast<object>().First(r=>string.Equals((string?)r.GetType().GetProperty("ShotName")!.GetValue(r),shot,StringComparison.Ordinal)) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: display.Cast<object>() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals((string?)r.GetType().GetProperty("ShotName")!.GetValue(r),shot,StringComparison.Ordinal) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.GetType().GetProperty("ShotName")!.GetValue(r) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.GetType().GetProperty("ShotName") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.GetType() |
| 56 | local-declaration | 지역 변수를 선언합니다: var targetDisplay=display.Cast<object>().First(r=>string.Equals((string?)r.GetType().GetProperty("ShotName")!.GetValue(r),shot,StringComparison.Ordinal)); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: targetDisplay=display.Cast<object>().First(r=>string.Equals((string?)r.GetType().GetProperty("ShotName")!.GetValue(r),shot,StringComparison.Ordinal)) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Close((double)targetDisplay.GetType().GetProperty("AddY")!.GetValue(targetDisplay)!,delta.Y)) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close((double)targetDisplay.GetType().GetProperty("AddY")!.GetValue(targetDisplay)!,delta.Y) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetDisplay.GetType().GetProperty("AddY")!.GetValue(targetDisplay) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetDisplay.GetType().GetProperty("AddY") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetDisplay.GetType() |
| 60 | await | 비동기 완료를 기다립니다: await Check("final_offset_auto_actual_save_converts_new_delta_once_and_preserves_other_rows",async()=> { foreach(var direction in new[]{-1,1})foreach(var bits in Enumerable.Range(0,8)) { var f=new Fixture(settingOverrides:new(){[" |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_offset_auto_actual_save_converts_new_delta_once_and_preserves_other_rows",async()=> { foreach(var direction in new[]{-1,1})foreach(var bits in Enumerable.Range(0,8)) { var f=new Fixture(settingOverrides:new(… |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0,8) |
| 62 | foreach | 컬렉션 요소를 순회합니다: foreach (var direction in new[]{-1,1}) |
| 62 | foreach | 컬렉션 요소를 순회합니다: foreach (var bits in Enumerable.Range(0,8)) |
| 64 | assignment | 값을 대상에 대입합니다: ["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture) |
| 64 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture)}) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture)} |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: direction.ToString(CultureInfo.InvariantCulture) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters(f) |
| 64 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture)}); |
| 64 | local-declaration | 지역 변수를 선언합니다: var parameters=Parameters(f); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["STAGE_SCAN_DIRECTION_Y"]=direction.ToString(CultureInfo.InvariantCulture)}) |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: parameters=Parameters(f) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11).Points.First(p=>p.Use&&p.HeadNo>0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 65 | local-declaration | 지역 변수를 선언합니다: var target=f.Review.CreateAllPlan(f.Recipe,11).Points.First(p=>p.Use&&p.HeadNo>0); |
| 65 | local-declaration | 지역 변수를 선언합니다: var shot=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: target=f.Review.CreateAllPlan(f.Recipe,11).Points.First(p=>p.Use&&p.HeadNo>0) |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: shot=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 66 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 66 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 66 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(target.CellNo,shot,.012,-.021){IsDesignCoordinate=true},new(99,"OUTSIDE",.08,.09){IsDesignCoordinate=true}]) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(target.CellNo,shot,.012,-.021){IsDesignCoordinate=true},new(99,"OUTSIDE",.08,.09){IsDesignCoordinate=true}]) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(target.CellNo,shot,.012,-.021){IsDesignCoordinate=true} |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99,"OUTSIDE",.08,.09){IsDesignCoordinate=true} |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.CreateVisionFlipType((bits&1)!=0,(bits&2)!=0,(bits&4)!=0) |
| 67 | local-declaration | 지역 변수를 선언합니다: var flip=CReviewManager.CreateVisionFlipType((bits&1)!=0,(bits&2)!=0,(bits&4)!=0); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: flip=CReviewManager.CreateVisionFlipType((bits&1)!=0,(bits&2)!=0,(bits&4)!=0) |
| 68 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ok |
| 68 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 68 | assignment | 값을 대상에 대입합니다: ErrorX=.004 |
| 68 | assignment | 값을 대상에 대입합니다: ErrorY=.006 |
| 68 | local-declaration | 지역 변수를 선언합니다: var measured=target with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.004,ErrorY=.006}; |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: measured=target with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.004,ErrorY=.006} |
| 69 | assignment | 값을 대상에 대입합니다: StageScanDirectionY=direction |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_PLAN("QA",1,1,1,flip,DateTimeOffset.UtcNow,[measured]){StageScanDirectionY=direction} |
| 69 | local-declaration | 지역 변수를 선언합니다: var plan=new ST_REVIEW_PLAN("QA",1,1,1,flip,DateTimeOffset.UtcNow,[measured]){StageScanDirectionY=direction}; |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: plan=new ST_REVIEW_PLAN("QA",1,1,1,flip,DateTimeOffset.UtcNow,[measured]){StageScanDirectionY=direction} |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_FINE_REVIEW_LINE("SYNTHETIC-LINE",1,1,[measured],EN_FINE_REVIEW_LINE_STATE.Complete) |
| 70 | local-declaration | 지역 변수를 선언합니다: var lines=new[]{new ST_FINE_REVIEW_LINE("SYNTHETIC-LINE",1,1,[measured],EN_FINE_REVIEW_LINE_STATE.Complete)}; |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: lines=new[]{new ST_FINE_REVIEW_LINE("SYNTHETIC-LINE",1,1,[measured],EN_FINE_REVIEW_LINE_STATE.Complete)} |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_FINE_REVIEW_REQUEST(plan,lines,EN_FINE_INSPECTION_METHOD.PtoP) |
| 71 | local-declaration | 지역 변수를 선언합니다: var request=new ST_FINE_REVIEW_REQUEST(plan,lines,EN_FINE_INSPECTION_METHOD.PtoP); |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: request=new ST_FINE_REVIEW_REQUEST(plan,lines,EN_FINE_INSPECTION_METHOD.PtoP) |
| 72 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(resultFile,"synthetic result identity only") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"synthetic-auto-result.csv") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(resultFile,"synthetic result identity only") |
| 72 | local-declaration | 지역 변수를 선언합니다: var resultFile=Path.Combine(f.Root,"synthetic-auto-result.csv"); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: resultFile=Path.Combine(f.Root,"synthetic-auto-result.csv") |
| 73 | assignment | 값을 대상에 대입합니다: ResultFilePath=resultFile |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_FINE_REVIEW_SNAPSHOT("QA",lines,EN_REVIEW_SEQUENCE_STATE.Completed,"synthetic complete"){ResultFilePath=resultFile} |
| 73 | local-declaration | 지역 변수를 선언합니다: var snapshot=new ST_FINE_REVIEW_SNAPSHOT("QA",lines,EN_REVIEW_SEQUENCE_STATE.Completed,"synthetic complete"){ResultFilePath=resultFile}; |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=new ST_FINE_REVIEW_SNAPSHOT("QA",lines,EN_REVIEW_SEQUENCE_STATE.Completed,"synthetic complete"){ResultFilePath=resultFile} |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutoFineReviewCoordinator(f.Review,f.Offsets,_=>throw new NotSupportedException("No device prepare in save-boundary test")) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException("No device prepare in save-boundary test") |
| 74 | local-declaration | 지역 변수를 선언합니다: var coordinator=new CAutoFineReviewCoordinator(f.Review,f.Offsets,_=>throw new NotSupportedException("No device prepare in save-boundary test")); |
| 74 | throw | 예외를 발생/전달합니다: throw new NotSupportedException("No device prepare in save-boundary test") |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: coordinator=new CAutoFineReviewCoordinator(f.Review,f.Offsets,_=>throw new NotSupportedException("No device prepare in save-boundary test")) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CAutoFineReviewCoordinator).GetField("_prepared",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue(coordinator,new ST_AUTO_FINE_PLAN(request,[target],parameters)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CAutoFineReviewCoordinator).GetField("_prepared",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_AUTO_FINE_PLAN(request,[target],parameters) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CAutoFineReviewCoordinator).GetField("_result",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue(coordinator,snapshot) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CAutoFineReviewCoordinator).GetField("_result",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 77 | await | 비동기 완료를 기다립니다: await coordinator.Save(default) |
| 77 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: coordinator.Save(default) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single(r=>r.CellId==target.CellNo&&r.ShotId==shot) |
| 77 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 77 | local-declaration | 지역 변수를 선언합니다: var row=saved.Rows.Single(r=>r.CellId==target.CellNo&&r.ShotId==shot); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: row=saved.Rows.Single(r=>r.CellId==target.CellNo&&r.ShotId==shot) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision(.004,.006,flip,parameters,target.HeadNo) |
| 78 | local-declaration | 지역 변수를 선언합니다: var manual=CManualInspectionCoordinateBridge.FromVision(.004,.006,flip,parameters,target.HeadNo); |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: manual=CManualInspectionCoordinateBridge.FromVision(.004,.006,flip,parameters,target.HeadNo) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.IsDesignCoordinate&&Close(row.ReviewOffsetX,CAlignShotOffsetData.RoundValue(.012+manual.XUm/1000))&&Close(row.ReviewOffsetY,CAlignShotOffsetData.RoundValue(-.021+manual.YUm/1000))) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close(row.ReviewOffsetX,CAlignShotOffsetData.RoundValue(.012+manual.XUm/1000)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.RoundValue(.012+manual.XUm/1000) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close(row.ReviewOffsetY,CAlignShotOffsetData.RoundValue(-.021+manual.YUm/1000)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.RoundValue(-.021+manual.YUm/1000) |
| 80 | await | 비동기 완료를 기다립니다: await coordinator.Save(default) |
| 80 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(saved.Rows.Single(r=>r.CellId==99).ReviewOffsetX==.08) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single(r=>r.CellId==99) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: coordinator.Save(default) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==saved.FilePath) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 83 | await | 비동기 완료를 기다립니다: await Check("final_offset_cas_rejects_new_revision_without_overwriting_new_map_or_recording_source",async()=> { var f=new Fixture();var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]);var source=Path.Combine(f.Root,"so |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_offset_cas_rejects_new_revision_without_overwriting_new_map_or_recording_source",async()=> { var f=new Fixture();var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]);var source=Path.Combine(f.Root… |
| 85 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 85 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(source,"synthetic") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.001,.002) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"source.csv") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(source,"synthetic") |
| 85 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 85 | local-declaration | 지역 변수를 선언합니다: var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]); |
| 85 | local-declaration | 지역 변수를 선언합니다: var source=Path.Combine(f.Root,"source.csv"); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: source=Path.Combine(f.Root,"source.csv") |
| 86 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.03,.04),new(2,"B1",.05,.06)]) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.03,.04),new(2,"B1",.05,.06)]) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.03,.04) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(2,"B1",.05,.06) |
| 86 | local-declaration | 지역 변수를 선언합니다: var next=await f.Offsets.SaveNew("QA",[new(1,"A1",.03,.04),new(2,"B1",.05,.06)]); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: next=await f.Offsets.SaveNew("QA",[new(1,"A1",.03,.04),new(2,"B1",.05,.06)]) |
| 87 | await | 비동기 완료를 기다립니다: await RejectCas(()=>f.Offsets.SaveNewIfLatestUnchanged("QA",basis,[new(1,"A1",.9,.9)])) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RejectCas(()=>f.Offsets.SaveNewIfLatestUnchanged("QA",basis,[new(1,"A1",.9,.9)])) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewIfLatestUnchanged("QA",basis,[new(1,"A1",.9,.9)]) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.9,.9) |
| 88 | await | 비동기 완료를 기다립니다: await RejectCas(()=>f.Offsets.SaveNewFromSourceIfUnchanged("QA",basis,[new(1,"A1",.9,.9)],source,false)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RejectCas(()=>f.Offsets.SaveNewFromSourceIfUnchanged("QA",basis,[new(1,"A1",.9,.9)],source,false)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewFromSourceIfUnchanged("QA",basis,[new(1,"A1",.9,.9)],source,false) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.9,.9) |
| 89 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 89 | await | 비동기 완료를 기다립니다: await f.Offsets.FindSourceApplication("QA",source) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==next.FilePath&&await f.Offsets.FindSourceApplication("QA",source) is null) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.FindSourceApplication("QA",source) |
| 91 | await | 비동기 완료를 기다립니다: await Check("final_offset_cas_detects_same_path_same_timestamp_same_size_content_edit",async()=> { var f=new Fixture();var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]);var at=System.IO.File.GetLastWriteTimeUtc(basis |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_offset_cas_detects_same_path_same_timestamp_same_size_content_edit",async()=> { var f=new Fixture();var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]);var at=System.IO.File.GetLastWriteTimeUtc(b… |
| 93 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 93 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(basis.FilePath) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.001,.002) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.GetLastWriteTimeUtc(basis.FilePath) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(basis.FilePath) |
| 93 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 93 | local-declaration | 지역 변수를 선언합니다: var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]); |
| 93 | local-declaration | 지역 변수를 선언합니다: var at=System.IO.File.GetLastWriteTimeUtc(basis.FilePath); |
| 93 | local-declaration | 지역 변수를 선언합니다: var original=await System.IO.File.ReadAllTextAsync(basis.FilePath); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: at=System.IO.File.GetLastWriteTimeUtc(basis.FilePath) |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: original=await System.IO.File.ReadAllTextAsync(basis.FilePath) |
| 94 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(basis.FilePath,changed) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: original.Replace("0.001000","0.009000",StringComparison.Ordinal) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(changed!=original&&changed.Length==original.Length) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(basis.FilePath,changed) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.SetLastWriteTimeUtc(basis.FilePath,at) |
| 94 | local-declaration | 지역 변수를 선언합니다: var changed=original.Replace("0.001000","0.009000",StringComparison.Ordinal); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: changed=original.Replace("0.001000","0.009000",StringComparison.Ordinal) |
| 95 | await | 비동기 완료를 기다립니다: await RejectCas(()=>f.Offsets.SaveNewIfLatestUnchanged("QA",basis,[new(1,"A1",.9,.9)])) |
| 95 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(basis.FilePath) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RejectCas(()=>f.Offsets.SaveNewIfLatestUnchanged("QA",basis,[new(1,"A1",.9,.9)])) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewIfLatestUnchanged("QA",basis,[new(1,"A1",.9,.9)]) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.9,.9) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await System.IO.File.ReadAllTextAsync(basis.FilePath)==changed) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(basis.FilePath) |
| 97 | await | 비동기 완료를 기다립니다: await Check("final_offset_cas_two_stores_one_basis_publish_exactly_one_source_snapshot",async()=> { var f=new Fixture();var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]);var other=new CReviewOffsetFile(Path.Combine(f |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_offset_cas_two_stores_one_basis_publish_exactly_one_source_snapshot",async()=> { var f=new Fixture();var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]);var other=new CReviewOffsetFile(Path.Combi… |
| 99 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.001,.002) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(Path.Combine(f.Root,"Config")) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"Config") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"source-a.csv") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"source-b.csv") |
| 99 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 99 | local-declaration | 지역 변수를 선언합니다: var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]); |
| 99 | local-declaration | 지역 변수를 선언합니다: var other=new CReviewOffsetFile(Path.Combine(f.Root,"Config")); |
| 99 | local-declaration | 지역 변수를 선언합니다: var start=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 99 | local-declaration | 지역 변수를 선언합니다: var sourcePaths=new[]{Path.Combine(f.Root,"source-a.csv"),Path.Combine(f.Root,"source-b.csv")}; |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: other=new CReviewOffsetFile(Path.Combine(f.Root,"Config")) |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: start=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: sourcePaths=new[]{Path.Combine(f.Root,"source-a.csv"),Path.Combine(f.Root,"source-b.csv")} |
| 100 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,"synthetic source") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,"synthetic source") |
| 100 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in sourcePaths) |
| 102 | await | 비동기 완료를 기다립니다: await Task.WhenAll(a,b) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(f.Offsets,sourcePaths[0],.01) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(other,sourcePaths[1],.02) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: start.SetResult() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(a,b) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result.Count(x=>x)==1) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Count(x=>x) |
| 102 | local-declaration | 지역 변수를 선언합니다: var a=Save(f.Offsets,sourcePaths[0],.01); |
| 102 | local-declaration | 지역 변수를 선언합니다: var b=Save(other,sourcePaths[1],.02); |
| 102 | local-declaration | 지역 변수를 선언합니다: var result=await Task.WhenAll(a,b); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: a=Save(f.Offsets,sourcePaths[0],.01) |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: b=Save(other,sourcePaths[1],.02) |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: result=await Task.WhenAll(a,b) |
| 103 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 103 | await | 비동기 완료를 기다립니다: await f.Offsets.FindSourceApplication("QA",sourcePaths[result[0]?1:0]) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(active.Rows.Single().ReviewOffsetX==(result[0] ? .01 : .02)) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Rows.Single() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await f.Offsets.FindSourceApplication("QA",sourcePaths[result[0]?1:0]) is null) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.FindSourceApplication("QA",sourcePaths[result[0]?1:0]) |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: result[0] ? .01 : .02 |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: result[0]?1:0 |
| 103 | local-declaration | 지역 변수를 선언합니다: var active=await f.Offsets.LoadLatest("QA"); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: active=await f.Offsets.LoadLatest("QA") |
| 105 | await | 비동기 완료를 기다립니다: await Check("final_offset_cas_duplicate_source_policy_stays_explicit_with_current_basis",async()=> { var f=new Fixture();var source=Path.Combine(f.Root,"source.csv");await System.IO.File.WriteAllTextAsync(source,"synthetic");var b |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_offset_cas_duplicate_source_policy_stays_explicit_with_current_basis",async()=> { var f=new Fixture();var source=Path.Combine(f.Root,"source.csv");await System.IO.File.WriteAllTextAsync(source,"synthetic");v… |
| 107 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(source,"synthetic") |
| 107 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"source.csv") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(source,"synthetic") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 107 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 107 | local-declaration | 지역 변수를 선언합니다: var source=Path.Combine(f.Root,"source.csv"); |
| 107 | local-declaration | 지역 변수를 선언합니다: var basis=await f.Offsets.LoadLatest("QA"); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: source=Path.Combine(f.Root,"source.csv") |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: basis=await f.Offsets.LoadLatest("QA") |
| 108 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNewFromSourceIfUnchanged("QA",basis,[new(1,"A1",.001,.002)],source,false) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewFromSourceIfUnchanged("QA",basis,[new(1,"A1",.001,.002)],source,false) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.001,.002) |
| 108 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNewFromSourceIfUnchanged("QA",basis,[new(1,"A1",.001,.002)],source,false); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNewFromSourceIfUnchanged("QA",basis,[new(1,"A1",.001,.002)],source,false) |
| 109 | await | 비동기 완료를 기다립니다: await RejectCas(()=>f.Offsets.SaveNewFromSourceIfUnchanged("QA",saved,[new(1,"A1",.003,.004)],source,false)) |
| 109 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RejectCas(()=>f.Offsets.SaveNewFromSourceIfUnchanged("QA",saved,[new(1,"A1",.003,.004)],source,false)) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewFromSourceIfUnchanged("QA",saved,[new(1,"A1",.003,.004)],source,false) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.003,.004) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==saved.FilePath) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 110 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNewFromSourceIfUnchanged("QA",saved,[new(1,"A1",.003,.004)],source,true) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewFromSourceIfUnchanged("QA",saved,[new(1,"A1",.003,.004)],source,true) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.003,.004) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(duplicate.FilePath!=saved.FilePath&&duplicate.Rows.Single().ReviewOffsetX==.003) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: duplicate.Rows.Single() |
| 110 | local-declaration | 지역 변수를 선언합니다: var duplicate=await f.Offsets.SaveNewFromSourceIfUnchanged("QA",saved,[new(1,"A1",.003,.004)],source,true); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: duplicate=await f.Offsets.SaveNewFromSourceIfUnchanged("QA",saved,[new(1,"A1",.003,.004)],source,true) |
| 112 | await | 비동기 완료를 기다립니다: await Check("final_offset_cas_unrelated_init_epoch_and_real_zero_remain_separate",async()=> { var f=new Fixture();var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsMeasurementOffsetInitialized=true},new(2,"B1",.001,.002)]) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_offset_cas_unrelated_init_epoch_and_real_zero_remain_separate",async()=> { var f=new Fixture();var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsMeasurementOffsetInitialized=true},new(2,"B1",.001,.00… |
| 114 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 114 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsMeasurementOffsetInitialized=true},new(2,"B1",.001,.002)]) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsMeasurementOffsetInitialized=true},new(2,"B1",.001,.002)]) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsMeasurementOffsetInitialized=true} |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(2,"B1",.001,.002) |
| 114 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 114 | local-declaration | 지역 변수를 선언합니다: var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsMeasurementOffsetInitialized=true},new(2,"B1",.001,.002)]); |
| 114 | local-declaration | 지역 변수를 선언합니다: var epoch=basis.Rows[0].MeasurementInitializedAt; |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: basis=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsMeasurementOffsetInitialized=true},new(2,"B1",.001,.002)]) |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: epoch=basis.Rows[0].MeasurementInitializedAt |
| 115 | assignment | 값을 대상에 대입합니다: ReviewOffsetX=0 |
| 115 | assignment | 값을 대상에 대입합니다: ReviewOffsetY=0 |
| 115 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNewIfLatestUnchanged("QA",basis,basis.Rows.Select(r=>r.CellId==2?r with{ReviewOffsetX=0,ReviewOffsetY=0}:r).ToArray()) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewIfLatestUnchanged("QA",basis,basis.Rows.Select(r=>r.CellId==2?r with{ReviewOffsetX=0,ReviewOffsetY=0}:r).ToArray()) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Rows.Select(r=>r.CellId==2?r with{ReviewOffsetX=0,ReviewOffsetY=0}:r).ToArray() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Rows.Select(r=>r.CellId==2?r with{ReviewOffsetX=0,ReviewOffsetY=0}:r) |
| 115 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.CellId==2?r with{ReviewOffsetX=0,ReviewOffsetY=0}:r |
| 115 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNewIfLatestUnchanged("QA",basis,basis.Rows.Select(r=>r.CellId==2?r with{ReviewOffsetX=0,ReviewOffsetY=0}:r).ToArray()); |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNewIfLatestUnchanged("QA",basis,basis.Rows.Select(r=>r.CellId==2?r with{ReviewOffsetX=0,ReviewOffsetY=0}:r).ToArray()) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(saved.Rows.Single(r=>r.CellId==1).MeasurementInitializedAt==epoch&&saved.Rows.Single(r=>r.CellId==1).IsMeasurementOffsetInitialized&&!saved.Rows.Single(r=>r.CellId==2).IsMeasurementOffsetInitialized) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single(r=>r.CellId==1) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single(r=>r.CellId==1) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single(r=>r.CellId==2) |
| 118 | await | 비동기 완료를 기다립니다: await Check("final_offset_cas_cancelled_or_foreign_basis_does_not_publish",async()=> { var f=new Fixture();var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]);using var cancel=new CancellationTokenSource();cancel.Cance |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_offset_cas_cancelled_or_foreign_basis_does_not_publish",async()=> { var f=new Fixture();var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]);using var cancel=new CancellationTokenSource();cancel.C… |
| 120 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.001,.002) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancel.Cancel() |
| 120 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 120 | local-declaration | 지역 변수를 선언합니다: var basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]); |
| 120 | using-declaration | 정리할 자원을 선언합니다: using var cancel=new CancellationTokenSource(); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: basis=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002)]) |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: cancel=new CancellationTokenSource() |
| 121 | assignment | 값을 대상에 대입합니다: RecipeId="OTHER" |
| 121 | await | 비동기 완료를 기다립니다: await RejectCas(()=>f.Offsets.SaveNewIfLatestUnchanged("QA",basis,[new(1,"A1",.9,.9)],cancel.Token)) |
| 121 | await | 비동기 완료를 기다립니다: await RejectCas(()=>f.Offsets.SaveNewIfLatestUnchanged("QA",basis with{RecipeId="OTHER"},[new(1,"A1",.9,.9)])) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RejectCas(()=>f.Offsets.SaveNewIfLatestUnchanged("QA",basis,[new(1,"A1",.9,.9)],cancel.Token)) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewIfLatestUnchanged("QA",basis,[new(1,"A1",.9,.9)],cancel.Token) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.9,.9) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RejectCas(()=>f.Offsets.SaveNewIfLatestUnchanged("QA",basis with{RecipeId="OTHER"},[new(1,"A1",.9,.9)])) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewIfLatestUnchanged("QA",basis with{RecipeId="OTHER"},[new(1,"A1",.9,.9)]) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.9,.9) |
| 122 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==basis.FilePath) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunFinalOffsetParityChecks"]
 N0["L21 foreach"]
 M -->|포함| N0
 N1["L21 foreach"]
 M -->|포함| N1
 N2["L21 foreach"]
 M -->|포함| N2
 N3["L21 foreach"]
 M -->|포함| N3
 N4["L39 foreach"]
 M -->|포함| N4
 N5["L39 foreach"]
 M -->|포함| N5
 N6["L39 foreach"]
 M -->|포함| N6
 N7["L62 foreach"]
 M -->|포함| N7
 N8["L62 foreach"]
 M -->|포함| N8
 N9["L100 foreach"]
 M -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Close` · L15–15

[tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Close(double, double) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:284:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| a | double | None | False /  |
| b | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(a-b) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Parameters` · L16–17

[tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:16–17](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L16-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, string> Parameters(Program.Fixture) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:284:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | typeof(CManualInspectionBackend) .GetField("_parameters",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 16 | typeof(CManualInspectionBackend) .GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend) .GetField("_parameters",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.GetValue(f.Backend) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend) .GetField("_parameters",BindingFlags.Instance&#124;BindingFlags.NonPublic) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Save` · L101–101

[tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool> Save(Drilling.File.ReviewOffset.CReviewOffsetFile, string, double) |
| 접근/수식자 | Private / async |
| 반환/값 타입 | System.Threading.Tasks.Task<bool> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:284:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| store | Drilling.File.ReviewOffset.CReviewOffsetFile | None | False /  |
| path | string | None | False /  |
| x | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 101 | store.SaveNewFromSourceIfUnchanged | candidate | OverloadResolutionFailure |
| 101 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | await | 비동기 완료를 기다립니다: await start.Task |
| 101 | await | 비동기 완료를 기다립니다: await store.SaveNewFromSourceIfUnchanged("QA",basis,[new(1,"A1",x,.002)],path,false) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveNewFromSourceIfUnchanged("QA",basis,[new(1,"A1",x,.002)],path,false) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",x,.002) |
| 101 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 101 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 101 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 101 | try | 예외 처리 범위입니다: try |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Save"]
 N0["L101 catch"]
 M -->|포함| N0
 N1["L101 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RejectCas` · L125–125

[tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RejectCas(System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:284:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | System.Func<System.Threading.Tasks.Task> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 125 | action | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 125 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 125 | assignment | 값을 대상에 대입합니다: rejected=true |
| 125 | await | 비동기 완료를 기다립니다: await action() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rejected) |
| 125 | catch | 지정 예외를 처리합니다: catch  |
| 125 | local-declaration | 지역 변수를 선언합니다: var rejected=false; |
| 125 | try | 예외 처리 범위입니다: try |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: rejected=false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RejectCas"]
 N0["L125 catch"]
 M -->|포함| N0
 N1["L125 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
