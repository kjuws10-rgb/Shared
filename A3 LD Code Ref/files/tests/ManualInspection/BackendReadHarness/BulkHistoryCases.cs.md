# tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 44eea9a58d8ca75b11771418c4e29d42f387e4921e918d9d6daff490f489ef35 |
| 파일 분류 | code |
| 원본 크기/행 | 15,870 bytes / 134 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/5c1b4af45b4c0c282355.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 9–134 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunBulkHistoryChecks | MethodDeclaration | L11–133 | System.Threading.Tasks.Task Program.RunBulkHistoryChecks() |
| Working | LocalFunctionStatement | L13–14 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Working(Program.Fixture, Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| Desired | LocalFunctionStatement | L15–16 | Drilling.UI.Menu.Menus.CManualInspectionSource Desired(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlySet<string>) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunBulkHistoryChecks` · L11–133

[tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:11–133](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L11-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunBulkHistoryChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:222:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | Check | candidate | OverloadResolutionFailure |
| 19 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 20 | CReviewOffsetData.ApplyToParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.ApplyToParameters(System.Collections.Generic.IDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1193 |
| 20 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | CReviewOffsetData.HasMeasurementValue | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.HasMeasurementValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1213 |
| 21 | new ST_REVIEW_OFFSET_FILE_DATA | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | CReviewOffsetData.ApplyToParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.ApplyToParameters(System.Collections.Generic.IDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1193 |
| 22 | True | candidate | OverloadResolutionFailure |
| 22 | CReviewOffsetData.HasMeasurementValue | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.HasMeasurementValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1213 |
| 23 | CReviewOffsetData.ApplyToParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.ApplyToParameters(System.Collections.Generic.IDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1193 |
| 23 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | True | candidate | OverloadResolutionFailure |
| 23 | CReviewOffsetData.HasMeasurementValue | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.HasMeasurementValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1213 |
| 24 | CReviewOffsetData.RemoveFromParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.RemoveFromParameters(System.Collections.Generic.IDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1158 |
| 24 | True | candidate | OverloadResolutionFailure |
| 24 | p.Keys.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 24 | k.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 26 | Check | candidate | OverloadResolutionFailure |
| 28 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | CReviewOffsetData.HasMeasurementValue | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.HasMeasurementValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1213 |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | CReviewOffsetData.HasMeasurementValue | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.HasMeasurementValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1213 |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | CReviewOffsetData.HasMeasurementValue | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.HasMeasurementValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1213 |
| 30 | CReviewOffsetData.HasMeasurementValue | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.HasMeasurementValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1213 |
| 30 | True | candidate | OverloadResolutionFailure |
| 32 | Check | candidate | OverloadResolutionFailure |
| 34 | new CSimpleCorrectionInput | resolved | Drilling.UI.Menu.Menus.CSimpleCorrectionInput.CSimpleCorrectionInput(int, int, string, string) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:8594 |
| 34 | input.UpdateCurrent | resolved | void Drilling.UI.Menu.Menus.CSimpleCorrectionInput.UpdateCurrent(double, double, bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:8632 |
| 34 | True | candidate | OverloadResolutionFailure |
| 35 | input.UpdateCurrent | resolved | void Drilling.UI.Menu.Menus.CSimpleCorrectionInput.UpdateCurrent(double, double, bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:8632 |
| 35 | True | candidate | OverloadResolutionFailure |
| 37 | Check | candidate | OverloadResolutionFailure |
| 39 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | f.Review.CreateAllPlan(f.Recipe,11).Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 39 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | new CRoughCorrectionRow | resolved | Drilling.UI.Menu.Menus.CRoughCorrectionRow.CRoughCorrectionRow(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string, System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (double X, double Y)>) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7897 |
| 40 | row.SetCurrent | resolved | void Drilling.UI.Menu.Menus.CRoughCorrectionRow.SetCurrent((double X, double Y), bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7933 |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | row.SetCurrent | resolved | void Drilling.UI.Menu.Menus.CRoughCorrectionRow.SetCurrent((double X, double Y), bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7933 |
| 40 | True | candidate | OverloadResolutionFailure |
| 42 | Check | candidate | OverloadResolutionFailure |
| 44 | new ST_ALIGN_OFFSET_VIEW_ROW | resolved | Drilling.UI.Menu.Menus.ST_ALIGN_OFFSET_VIEW_ROW.ST_ALIGN_OFFSET_VIEW_ROW(string, string, double, double, double?, double?, string) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:6194 |
| 44 | True | candidate | OverloadResolutionFailure |
| 45 | new ST_CORRECTION_REVIEW_OFFSET_ROW | resolved | Drilling.UI.Menu.Menus.ST_CORRECTION_REVIEW_OFFSET_ROW.ST_CORRECTION_REVIEW_OFFSET_ROW(string, string, double, double, string) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7344 |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | real.OffsetX.Contains | resolved | bool string.Contains(string) |
| 47 | Check | candidate | OverloadResolutionFailure |
| 49 | new CMenuCorrection.ST_REVIEW_OFFSET_APPLY_GRID_ROW | resolved | Drilling.UI.Menu.Menus.CMenuCorrection.ST_REVIEW_OFFSET_APPLY_GRID_ROW.ST_REVIEW_OFFSET_APPLY_GRID_ROW(int, int, string, string, double, double, double, double, double, double) · Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs:725 |
| 50 | True | candidate | OverloadResolutionFailure |
| 52 | Check | candidate | OverloadResolutionFailure |
| 54 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | f.Review.CreateAllPlan(f.Recipe,11).Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 54 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | new CFineInspectionLine | resolved | Drilling.UI.Menu.Menus.CFineInspectionLine.CFineInspectionLine(string, int, int, int, double, bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_BEAM_POSITION?, Drilling.Common.Review.ST_REVIEW_BEAM_POSITION?) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7023 |
| 56 | typeof(CFineInspectionLine).GetMethod("ApplyResults",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | candidate | OverloadResolutionFailure |
| 56 | typeof(CFineInspectionLine).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 56 | new ST_FINE_SHOT_RESULT | resolved | Drilling.UI.Menu.Menus.ST_FINE_SHOT_RESULT.ST_FINE_SHOT_RESULT(string, double?, double?, string) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7020 |
| 57 | line.Update | resolved | void Drilling.UI.Menu.Menus.CFineInspectionLine.Update(Drilling.UI.Menu.Menus.EN_FINE_LINE_STATE) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7086 |
| 57 | new CFineCorrectionPanel | resolved | Drilling.UI.Menu.Menus.CFineCorrectionPanel.CFineCorrectionPanel(System.Action<string>?, System.Func<string, Drilling.UI.Popup.EN_REVIEW_RESUME_CHOICE>?) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:6283 |
| 57 | typeof(CFineCorrectionPanel).GetProperty("Lines")!.SetValue | resolved | void System.Reflection.PropertyInfo.SetValue(object?, object?) |
| 57 | typeof(CFineCorrectionPanel).GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 58 | True | candidate | OverloadResolutionFailure |
| 58 | line.Statistics.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS>.All<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS>(System.Func<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS, bool>) |
| 58 | panel.AcceptOffsetSave | resolved | void Drilling.UI.Menu.Menus.CFineCorrectionPanel.AcceptOffsetSave(bool, string) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:6980 |
| 59 | True | candidate | OverloadResolutionFailure |
| 59 | line.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.All<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 59 | line.ShotResults.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_FINE_SHOT_DETAIL>.All<Drilling.UI.Menu.Menus.ST_FINE_SHOT_DETAIL>(System.Func<Drilling.UI.Menu.Menus.ST_FINE_SHOT_DETAIL, bool>) |
| 59 | line.Statistics.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS>.All<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS>(System.Func<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS, bool>) |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | line.ShotResults.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_FINE_SHOT_DETAIL>.All<Drilling.UI.Menu.Menus.ST_FINE_SHOT_DETAIL>(System.Func<Drilling.UI.Menu.Menus.ST_FINE_SHOT_DETAIL, bool>) |
| 60 | line.Statistics.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS>.All<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS>(System.Func<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS, bool>) |
| 62 | Check | candidate | OverloadResolutionFailure |
| 64 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | True | candidate | OverloadResolutionFailure |
| 64 | s.Points.Select(p=>p.OffsetKey).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 64 | s.Points.Select(p=>p.OffsetKey).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>() |
| 64 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 65 | True | candidate | OverloadResolutionFailure |
| 65 | s.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 67 | Check | candidate | OverloadResolutionFailure |
| 69 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 69 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 70 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 70 | True | candidate | OverloadResolutionFailure |
| 70 | bundle.ReviewRows.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, bool>) |
| 72 | Check | candidate | OverloadResolutionFailure |
| 74 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | s.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 74 | s.Points.Select(p=>p.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 74 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 74 | initialized.Remove | resolved | bool System.Collections.Generic.HashSet<string>.Remove(string) |
| 75 | Working | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Desired | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 76 | True | candidate | OverloadResolutionFailure |
| 76 | rows.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ContainsKey(string) |
| 77 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 77 | rows.Values.ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 77 | True | candidate | OverloadResolutionFailure |
| 79 | Check | candidate | OverloadResolutionFailure |
| 81 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | plan.Points.Where(p=>p.Use).Take(2).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 81 | plan.Points.Where(p=>p.Use).Take | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Take<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(int) |
| 81 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 81 | True | candidate | OverloadResolutionFailure |
| 82 | new CReviewResultFile | resolved | Drilling.File.ReviewResult.CReviewResultFile.CReviewResultFile(string) · Drilling.File/ReviewResult/CReviewResultFile.cs:9 |
| 82 | result.Save | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.ReviewResult.CReviewResultFile.Save(Drilling.Common.Review.ST_REVIEW_RESULT_DATA, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:121 |
| 82 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_DATA.ST_REVIEW_RESULT_DATA(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, System.DateTimeOffset, string, string) · Drilling.Common/Review/CReviewManager.cs:4224 |
| 83 | result.Load | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.File.ReviewResult.CReviewResultFile.Load(string, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:61 |
| 83 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | s.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 83 | s.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 84 | s.Points.Select(p=>p.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 84 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 84 | initialized.Remove | resolved | bool System.Collections.Generic.HashSet<string>.Remove(string) |
| 84 | s.Values.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 84 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 85 | Working | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Desired | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 85 | True | candidate | OverloadResolutionFailure |
| 85 | rows.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ContainsKey(string) |
| 86 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 86 | rows.Values.ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 86 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | loaded.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 87 | True | candidate | OverloadResolutionFailure |
| 87 | loaded.AppliedOffsetKeys.Contains | unresolved | None |
| 89 | Check | candidate | OverloadResolutionFailure |
| 91 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | plan.Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 95 | new CFineInspectionLine | resolved | Drilling.UI.Menu.Menus.CFineInspectionLine.CFineInspectionLine(string, int, int, int, double, bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_BEAM_POSITION?, Drilling.Common.Review.ST_REVIEW_BEAM_POSITION?) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7023 |
| 95 | new CFineCorrectionPanel | resolved | Drilling.UI.Menu.Menus.CFineCorrectionPanel.CFineCorrectionPanel(System.Action<string>?, System.Func<string, Drilling.UI.Popup.EN_REVIEW_RESUME_CHOICE>?) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:6283 |
| 96 | typeof(CFineCorrectionPanel).GetField("_source",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 96 | typeof(CFineCorrectionPanel).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 97 | typeof(CFineCorrectionPanel).GetProperty("RecipeId")!.SetValue | resolved | void System.Reflection.PropertyInfo.SetValue(object?, object?) |
| 97 | typeof(CFineCorrectionPanel).GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 97 | typeof(CFineCorrectionPanel).GetProperty("Lines")!.SetValue | resolved | void System.Reflection.PropertyInfo.SetValue(object?, object?) |
| 97 | typeof(CFineCorrectionPanel).GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 98 | panel.ApplyProgress | resolved | void Drilling.UI.Menu.Menus.CFineCorrectionPanel.ApplyProgress(Drilling.Common.Review.ST_FINE_REVIEW_SNAPSHOT, int) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:6664 |
| 98 | new | resolved | Drilling.Common.Review.ST_FINE_REVIEW_SNAPSHOT.ST_FINE_REVIEW_SNAPSHOT(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_FINE_REVIEW_LINE>, Drilling.Common.Review.EN_REVIEW_SEQUENCE_STATE, string, bool) · Drilling.Common/Review/CReviewManager.cs:4483 |
| 98 | new | resolved | Drilling.Common.Review.ST_FINE_REVIEW_LINE.ST_FINE_REVIEW_LINE(string, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_FINE_REVIEW_LINE_STATE) · Drilling.Common/Review/CReviewManager.cs:4472 |
| 99 | DateTimeOffset.UtcNow.AddSeconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddSeconds(double) |
| 99 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 99 | new ST_REVIEW_OFFSET_FILE_DATA | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | panel.ObserveOffsetInitializations | resolved | void Drilling.UI.Menu.Menus.CFineCorrectionPanel.ObserveOffsetInitializations(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:6929 |
| 100 | True | candidate | OverloadResolutionFailure |
| 100 | line.Points.Single | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Single<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 100 | line.Points.Single | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Single<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 100 | line.ShotResults.Single | candidate | OverloadResolutionFailure |
| 100 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 103 | Check | candidate | OverloadResolutionFailure |
| 105 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | plan.Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 106 | new CFineInspectionLine | resolved | Drilling.UI.Menu.Menus.CFineInspectionLine.CFineInspectionLine(string, int, int, int, double, bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_BEAM_POSITION?, Drilling.Common.Review.ST_REVIEW_BEAM_POSITION?) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7023 |
| 106 | new CFineCorrectionPanel | resolved | Drilling.UI.Menu.Menus.CFineCorrectionPanel.CFineCorrectionPanel(System.Action<string>?, System.Func<string, Drilling.UI.Popup.EN_REVIEW_RESUME_CHOICE>?) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:6283 |
| 107 | typeof(CFineCorrectionPanel).GetField("_source",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 107 | typeof(CFineCorrectionPanel).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 107 | typeof(CFineCorrectionPanel).GetProperty("RecipeId")!.SetValue | resolved | void System.Reflection.PropertyInfo.SetValue(object?, object?) |
| 107 | typeof(CFineCorrectionPanel).GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 107 | typeof(CFineCorrectionPanel).GetProperty("Lines")!.SetValue | resolved | void System.Reflection.PropertyInfo.SetValue(object?, object?) |
| 107 | typeof(CFineCorrectionPanel).GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 108 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 108 | new ST_REVIEW_OFFSET_FILE_DATA | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 109 | panel.ApplyProgress | resolved | void Drilling.UI.Menu.Menus.CFineCorrectionPanel.ApplyProgress(Drilling.Common.Review.ST_FINE_REVIEW_SNAPSHOT, int) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:6664 |
| 109 | new | resolved | Drilling.Common.Review.ST_FINE_REVIEW_SNAPSHOT.ST_FINE_REVIEW_SNAPSHOT(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_FINE_REVIEW_LINE>, Drilling.Common.Review.EN_REVIEW_SEQUENCE_STATE, string, bool) · Drilling.Common/Review/CReviewManager.cs:4483 |
| 109 | new | resolved | Drilling.Common.Review.ST_FINE_REVIEW_LINE.ST_FINE_REVIEW_LINE(string, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_FINE_REVIEW_LINE_STATE) · Drilling.Common/Review/CReviewManager.cs:4472 |
| 110 | panel.ObserveOffsetInitializations | resolved | void Drilling.UI.Menu.Menus.CFineCorrectionPanel.ObserveOffsetInitializations(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:6929 |
| 110 | panel.ObserveOffsetInitializations | resolved | void Drilling.UI.Menu.Menus.CFineCorrectionPanel.ObserveOffsetInitializations(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:6929 |
| 110 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 111 | True | candidate | OverloadResolutionFailure |
| 111 | line.Points.Single | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Single<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 111 | line.Statistics.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS>.All<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS>(System.Func<Drilling.UI.Menu.Menus.ST_FINE_AXIS_STATISTICS, bool>) |
| 113 | Check | candidate | OverloadResolutionFailure |
| 115 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | plan.Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 116 | new CSimpleCorrectionPanel | resolved | Drilling.UI.Menu.Menus.CSimpleCorrectionPanel.CSimpleCorrectionPanel(System.Func<string, System.Threading.Tasks.Task>?, bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7969 |
| 116 | new CRoughCorrectionPanel | resolved | Drilling.UI.Menu.Menus.CRoughCorrectionPanel.CRoughCorrectionPanel(Drilling.UI.Menu.Menus.CSimpleCorrectionPanel) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7553 |
| 116 | new CRoughCorrectionRow | resolved | Drilling.UI.Menu.Menus.CRoughCorrectionRow.CRoughCorrectionRow(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string, System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (double X, double Y)>) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7897 |
| 117 | typeof(CRoughCorrectionPanel).GetField("_recipe",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 117 | typeof(CRoughCorrectionPanel).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 117 | typeof(CRoughCorrectionPanel).GetProperty("Rows")!.SetValue | resolved | void System.Reflection.PropertyInfo.SetValue(object?, object?) |
| 117 | typeof(CRoughCorrectionPanel).GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 118 | new ST_SIMPLE_CORRECTION_SHOT | resolved | Drilling.UI.Menu.Menus.ST_SIMPLE_CORRECTION_SHOT.ST_SIMPLE_CORRECTION_SHOT(string, string, int, int, int, bool, string, bool, bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:8552 |
| 119 | typeof(CRoughCorrectionPanel).GetField("_assigned",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 119 | typeof(CRoughCorrectionPanel).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 120 | panel.ApplyProgress | resolved | void Drilling.UI.Menu.Menus.CRoughCorrectionPanel.ApplyProgress(Drilling.Common.Review.ST_ROUGH_REVIEW_SNAPSHOT, int) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7747 |
| 120 | new | resolved | Drilling.Common.Review.ST_ROUGH_REVIEW_SNAPSHOT.ST_ROUGH_REVIEW_SNAPSHOT(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_REVIEW_SEQUENCE_STATE, string) · Drilling.Common/Review/CReviewManager.cs:4518 |
| 121 | DateTimeOffset.UtcNow.AddSeconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddSeconds(double) |
| 121 | panel.ObserveOffsetInitializations | resolved | void Drilling.UI.Menu.Menus.CRoughCorrectionPanel.ObserveOffsetInitializations(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7817 |
| 121 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | True | candidate | OverloadResolutionFailure |
| 122 | panel.HasApplicableMeasurement | resolved | bool Drilling.UI.Menu.Menus.CRoughCorrectionPanel.HasApplicableMeasurement(int, int) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7812 |
| 124 | Check | candidate | OverloadResolutionFailure |
| 126 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | f.Review.CreateAllPlan(f.Recipe,11).Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 126 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | new CSimpleCorrectionPanel | resolved | Drilling.UI.Menu.Menus.CSimpleCorrectionPanel.CSimpleCorrectionPanel(System.Func<string, System.Threading.Tasks.Task>?, bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7969 |
| 126 | new CRoughCorrectionPanel | resolved | Drilling.UI.Menu.Menus.CRoughCorrectionPanel.CRoughCorrectionPanel(Drilling.UI.Menu.Menus.CSimpleCorrectionPanel) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7553 |
| 126 | new CRoughCorrectionRow | resolved | Drilling.UI.Menu.Menus.CRoughCorrectionRow.CRoughCorrectionRow(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string, System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (double X, double Y)>) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7897 |
| 127 | typeof(CRoughCorrectionPanel).GetField("_recipe",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 127 | typeof(CRoughCorrectionPanel).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 127 | typeof(CRoughCorrectionPanel).GetProperty("Rows")!.SetValue | resolved | void System.Reflection.PropertyInfo.SetValue(object?, object?) |
| 127 | typeof(CRoughCorrectionPanel).GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 128 | typeof(CRoughCorrectionPanel).GetField("_assigned",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 128 | typeof(CRoughCorrectionPanel).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 128 | new ST_SIMPLE_CORRECTION_SHOT | resolved | Drilling.UI.Menu.Menus.ST_SIMPLE_CORRECTION_SHOT.ST_SIMPLE_CORRECTION_SHOT(string, string, int, int, int, bool, string, bool, bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:8552 |
| 129 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 129 | new ST_REVIEW_OFFSET_FILE_DATA | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | panel.ApplyProgress | resolved | void Drilling.UI.Menu.Menus.CRoughCorrectionPanel.ApplyProgress(Drilling.Common.Review.ST_ROUGH_REVIEW_SNAPSHOT, int) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7747 |
| 130 | new | resolved | Drilling.Common.Review.ST_ROUGH_REVIEW_SNAPSHOT.ST_ROUGH_REVIEW_SNAPSHOT(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_REVIEW_SEQUENCE_STATE, string) · Drilling.Common/Review/CReviewManager.cs:4518 |
| 130 | panel.ObserveOffsetInitializations | resolved | void Drilling.UI.Menu.Menus.CRoughCorrectionPanel.ObserveOffsetInitializations(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7817 |
| 130 | True | candidate | OverloadResolutionFailure |
| 131 | panel.ApplyProgress | resolved | void Drilling.UI.Menu.Menus.CRoughCorrectionPanel.ApplyProgress(Drilling.Common.Review.ST_ROUGH_REVIEW_SNAPSHOT, int) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7747 |
| 131 | new | resolved | Drilling.Common.Review.ST_ROUGH_REVIEW_SNAPSHOT.ST_ROUGH_REVIEW_SNAPSHOT(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_REVIEW_SEQUENCE_STATE, string) · Drilling.Common/Review/CReviewManager.cs:4518 |
| 131 | panel.ObserveOffsetInitializations | resolved | void Drilling.UI.Menu.Menus.CRoughCorrectionPanel.ObserveOffsetInitializations(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:7817 |
| 131 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 131 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | await | 비동기 완료를 기다립니다: await Check("empty_review_metadata_distinguishes_missing_initialized_and_real_measured_zero",()=> { const string prefix="CELL1_A1_REVIEW_OFFSET_";var p=new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","12"}}; CReviewOffsetDat |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_review_metadata_distinguishes_missing_initialized_and_real_measured_zero",()=> { const string prefix="CELL1_A1_REVIEW_OFFSET_";var p=new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","12"}}; CReviewOffse… |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","12"}} |
| 19 | local-declaration | 지역 변수를 선언합니다: const string prefix="CELL1_A1_REVIEW_OFFSET_"; |
| 19 | local-declaration | 지역 변수를 선언합니다: var p=new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","12"}}; |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: prefix="CELL1_A1_REVIEW_OFFSET_" |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: p=new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","12"}} |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(p,ST_REVIEW_OFFSET_FILE_DATA.Empty("QA")) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty("QA") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!CReviewOffsetData.HasMeasurementValue(p,prefix)&&p["H01_DEFAULT_OFFSET_X"]=="12") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.HasMeasurementValue(p,prefix) |
| 21 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 21 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_FILE_DATA("QA","","",DateTimeOffset.Now,[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true} |
| 21 | local-declaration | 지역 변수를 선언합니다: var f=new ST_REVIEW_OFFSET_FILE_DATA("QA","","",DateTimeOffset.Now,[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: f=new ST_REVIEW_OFFSET_FILE_DATA("QA","","",DateTimeOffset.Now,[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(p,f) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p[prefix+"STATE"]=="INITIALIZED"&&!CReviewOffsetData.HasMeasurementValue(p,prefix)) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.HasMeasurementValue(p,prefix) |
| 23 | assignment | 값을 대상에 대입합니다: Rows=[new(1,"A1",0,0){IsDesignCoordinate=true}] |
| 23 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(p,f with{Rows=[new(1,"A1",0,0){IsDesignCoordinate=true}]}) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true} |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CReviewOffsetData.HasMeasurementValue(p,prefix)&&p[prefix+"STATE"]=="MEASURED") |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.HasMeasurementValue(p,prefix) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.RemoveFromParameters(p) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!p.Keys.Any(k=>k.StartsWith(prefix,StringComparison.Ordinal))&&p["H01_DEFAULT_OFFSET_X"]=="12") |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Keys.Any(k=>k.StartsWith(prefix,StringComparison.Ordinal)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: k.StartsWith(prefix,StringComparison.Ordinal) |
| 24 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 26 | await | 비동기 완료를 기다립니다: await Check("empty_review_legacy_pair_is_explicit_value_but_default_global_zero_is_not",()=> { const string prefix="CELL1_A1_REVIEW_OFFSET_";var p=new Dictionary<string,string>{{"REVIEW_OFFSET_X","0"},{"REVIEW_OFFSET_Y","0"}};True |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_review_legacy_pair_is_explicit_value_but_default_global_zero_is_not",()=> { const string prefix="CELL1_A1_REVIEW_OFFSET_";var p=new Dictionary<string,string>{{"REVIEW_OFFSET_X","0"},{"REVIEW_OFFSET_Y","0"}};… |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>{{"REVIEW_OFFSET_X","0"},{"REVIEW_OFFSET_Y","0"}} |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!CReviewOffsetData.HasMeasurementValue(p,prefix)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.HasMeasurementValue(p,prefix) |
| 28 | local-declaration | 지역 변수를 선언합니다: const string prefix="CELL1_A1_REVIEW_OFFSET_"; |
| 28 | local-declaration | 지역 변수를 선언합니다: var p=new Dictionary<string,string>{{"REVIEW_OFFSET_X","0"},{"REVIEW_OFFSET_Y","0"}}; |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: prefix="CELL1_A1_REVIEW_OFFSET_" |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: p=new Dictionary<string,string>{{"REVIEW_OFFSET_X","0"},{"REVIEW_OFFSET_Y","0"}} |
| 29 | assignment | 값을 대상에 대입합니다: p[prefix+"X"]="0" |
| 29 | assignment | 값을 대상에 대입합니다: p[prefix+"Y"]="0" |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!CReviewOffsetData.HasMeasurementValue(p,prefix)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.HasMeasurementValue(p,prefix) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CReviewOffsetData.HasMeasurementValue(p,prefix)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.HasMeasurementValue(p,prefix) |
| 30 | assignment | 값을 대상에 대입합니다: p[prefix+"STATE"]="INVALID" |
| 30 | assignment | 값을 대상에 대입합니다: rejected=true |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.HasMeasurementValue(p,prefix) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rejected) |
| 30 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 30 | local-declaration | 지역 변수를 선언합니다: var rejected=false; |
| 30 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 30 | try | 예외 처리 범위입니다: try |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: rejected=false |
| 32 | await | 비동기 완료를 기다립니다: await Check("empty_simple_current_display_is_absent_and_real_zero_remains_numeric",()=> { var input=new CSimpleCorrectionInput(1,1,"S1","A1");input.UpdateCurrent(0,0,false);True(input.CurrentX=="—"&&input.CurrentY=="—"); input.Upd |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_simple_current_display_is_absent_and_real_zero_remains_numeric",()=> { var input=new CSimpleCorrectionInput(1,1,"S1","A1");input.UpdateCurrent(0,0,false);True(input.CurrentX=="—"&&input.CurrentY=="—"); input… |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSimpleCorrectionInput(1,1,"S1","A1") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: input.UpdateCurrent(0,0,false) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(input.CurrentX=="—"&&input.CurrentY=="—") |
| 34 | local-declaration | 지역 변수를 선언합니다: var input=new CSimpleCorrectionInput(1,1,"S1","A1"); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: input=new CSimpleCorrectionInput(1,1,"S1","A1") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: input.UpdateCurrent(0,0,true) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(input.CurrentX=="0.000"&&input.CurrentY=="0.000") |
| 35 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 37 | await | 비동기 완료를 기다립니다: await Check("empty_rough_current_display_is_absent_and_real_zero_remains_numeric",()=> { var f=new Fixture();var point=f.Review.CreateAllPlan(f.Recipe,11).Points.First();var row=new CRoughCorrectionRow(point,"A1",_ =>(0d,0d)); row |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_rough_current_display_is_absent_and_real_zero_remains_numeric",()=> { var f=new Fixture();var point=f.Review.CreateAllPlan(f.Recipe,11).Points.First();var row=new CRoughCorrectionRow(point,"A1",_ =>(0d,0d));… |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11).Points.First() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRoughCorrectionRow(point,"A1",_ =>(0d,0d)) |
| 39 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 39 | local-declaration | 지역 변수를 선언합니다: var point=f.Review.CreateAllPlan(f.Recipe,11).Points.First(); |
| 39 | local-declaration | 지역 변수를 선언합니다: var row=new CRoughCorrectionRow(point,"A1",_ =>(0d,0d)); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: point=f.Review.CreateAllPlan(f.Recipe,11).Points.First() |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: row=new CRoughCorrectionRow(point,"A1",_ =>(0d,0d)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.SetCurrent((0,0),false) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.CurrentX=="—"&&row.CurrentY=="—") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.SetCurrent((0,0),true) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.CurrentX=="0.000"&&row.CurrentY=="0.000") |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 42 | await | 비동기 완료를 기다립니다: await Check("empty_review_viewer_and_cell_rows_never_print_zero_as_precision",()=> { var row=new ST_ALIGN_OFFSET_VIEW_ROW("A1","H01",0,0,0,0,""){HasMeasurementValue=false};True(row.DesignOffsetX=="—"&&row.ScannerOffsetGx=="—"); va |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_review_viewer_and_cell_rows_never_print_zero_as_precision",()=> { var row=new ST_ALIGN_OFFSET_VIEW_ROW("A1","H01",0,0,0,0,""){HasMeasurementValue=false};True(row.DesignOffsetX=="—"&&row.ScannerOffsetGx=="—")… |
| 44 | assignment | 값을 대상에 대입합니다: HasMeasurementValue=false |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_ALIGN_OFFSET_VIEW_ROW("A1","H01",0,0,0,0,""){HasMeasurementValue=false} |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.DesignOffsetX=="—"&&row.ScannerOffsetGx=="—") |
| 44 | local-declaration | 지역 변수를 선언합니다: var row=new ST_ALIGN_OFFSET_VIEW_ROW("A1","H01",0,0,0,0,""){HasMeasurementValue=false}; |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: row=new ST_ALIGN_OFFSET_VIEW_ROW("A1","H01",0,0,0,0,""){HasMeasurementValue=false} |
| 45 | assignment | 값을 대상에 대입합니다: State="MEASURED" |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CORRECTION_REVIEW_OFFSET_ROW("A1","H01",0,0,"EMPTY") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(empty.OffsetX=="—"&&empty.OffsetY=="—"&&real.OffsetX.Contains("0.000")) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: real.OffsetX.Contains("0.000") |
| 45 | local-declaration | 지역 변수를 선언합니다: var empty=new ST_CORRECTION_REVIEW_OFFSET_ROW("A1","H01",0,0,"EMPTY"); |
| 45 | local-declaration | 지역 변수를 선언합니다: var real=empty with{State="MEASURED"}; |
| 45 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: empty=new ST_CORRECTION_REVIEW_OFFSET_ROW("A1","H01",0,0,"EMPTY") |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: real=empty with{State="MEASURED"} |
| 47 | await | 비동기 완료를 기다립니다: await Check("empty_review_apply_preview_distinguishes_missing_current_value_from_real_zero",()=> { var row=new CMenuCorrection.ST_REVIEW_OFFSET_APPLY_GRID_ROW(1,1,"A1","S1",0,0,1,2,1,2){HasCurrentMeasurementValue=false}; True(row. |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_review_apply_preview_distinguishes_missing_current_value_from_real_zero",()=> { var row=new CMenuCorrection.ST_REVIEW_OFFSET_APPLY_GRID_ROW(1,1,"A1","S1",0,0,1,2,1,2){HasCurrentMeasurementValue=false}; True(… |
| 49 | assignment | 값을 대상에 대입합니다: HasCurrentMeasurementValue=false |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CMenuCorrection.ST_REVIEW_OFFSET_APPLY_GRID_ROW(1,1,"A1","S1",0,0,1,2,1,2){HasCurrentMeasurementValue=false} |
| 49 | local-declaration | 지역 변수를 선언합니다: var row=new CMenuCorrection.ST_REVIEW_OFFSET_APPLY_GRID_ROW(1,1,"A1","S1",0,0,1,2,1,2){HasCurrentMeasurementValue=false}; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: row=new CMenuCorrection.ST_REVIEW_OFFSET_APPLY_GRID_ROW(1,1,"A1","S1",0,0,1,2,1,2){HasCurrentMeasurementValue=false} |
| 50 | assignment | 값을 대상에 대입합니다: HasCurrentMeasurementValue=true |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.CurrentXText=="—"&&row.CurrentYText=="—"&&row.AddXText=="1.000"&&(row with{HasCurrentMeasurementValue=true}).CurrentXText=="0.000") |
| 50 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 52 | await | 비동기 완료를 기다립니다: await Check("empty_fine_init_clears_raw_eligibility_but_real_zero_apply_keeps_measurement_"+initialize,()=> { var f=new Fixture();var p=f.Review.CreateAllPlan(f.Recipe,11).Points.First() with{State=EN_REVIEW_POINT_STATE.Ok,Judge=" |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_fine_init_clears_raw_eligibility_but_real_zero_apply_keeps_measurement_"+initialize,()=> { var f=new Fixture();var p=f.Review.CreateAllPlan(f.Recipe,11).Points.First() with{State=EN_REVIEW_POINT_STATE.Ok,Jud… |
| 52 | foreach | 컬렉션 요소를 순회합니다: foreach (var initialize in new[]{true,false}) |
| 54 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ok |
| 54 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 54 | assignment | 값을 대상에 대입합니다: ErrorX=0 |
| 54 | assignment | 값을 대상에 대입합니다: ErrorY=0 |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11).Points.First() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 54 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 54 | local-declaration | 지역 변수를 선언합니다: var p=f.Review.CreateAllPlan(f.Recipe,11).Points.First() with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=0,ErrorY=0}; |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: p=f.Review.CreateAllPlan(f.Recipe,11).Points.First() with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=0,ErrorY=0} |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CFineInspectionLine("L1",1,1,1,0,true,[p]) |
| 55 | local-declaration | 지역 변수를 선언합니다: var line=new CFineInspectionLine("L1",1,1,1,0,true,[p]); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: line=new CFineInspectionLine("L1",1,1,1,0,true,[p]) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineInspectionLine).GetMethod("ApplyResults",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(line,[new[]{new ST_FINE_SHOT_RESULT(p.ShotKey,0,0,"OK")},EN_VISION_FLIP_TYPE.Normal]) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineInspectionLine).GetMethod("ApplyResults",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_FINE_SHOT_RESULT(p.ShotKey,0,0,"OK") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Update(EN_FINE_LINE_STATE.Complete) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CFineCorrectionPanel() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetProperty("Lines")!.SetValue(panel,new[]{line}) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetProperty("Lines") |
| 57 | local-declaration | 지역 변수를 선언합니다: var panel=new CFineCorrectionPanel(); |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: panel=new CFineCorrectionPanel() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(line.MeasuredCount==1&&line.Statistics.All(s=>s.Average=="0.000")) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Statistics.All(s=>s.Average=="0.000") |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.AcceptOffsetSave(initialize,"synthetic.csv") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(line.State==EN_FINE_LINE_STATE.Wait&&line.Points.All(x=>x.State==EN_REVIEW_POINT_STATE.Ready&&x.Judge=="WAIT")&&line.MeasuredCount==0&&line.ShotResults.All(x=>x.ReceivedX is null&&x.ReceivedY is null)&&line.Statisti… |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Points.All(x=>x.State==EN_REVIEW_POINT_STATE.Ready&&x.Judge=="WAIT") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.ShotResults.All(x=>x.ReceivedX is null&&x.ReceivedY is null) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Statistics.All(s=>s.Average=="-") |
| 59 | if | 조건에 따라 분기합니다: if (initialize) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(line.State==EN_FINE_LINE_STATE.Complete&&line.MeasuredCount==1&&line.ShotResults.All(x=>x.ReceivedX==0)&&line.Statistics.All(s=>s.Average=="0.000")) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.ShotResults.All(x=>x.ReceivedX==0) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Statistics.All(s=>s.Average=="0.000") |
| 60 | else | 앞 조건이 거짓인 경로입니다: else |
| 60 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 62 | await | 비동기 완료를 기다립니다: await Check("empty_native_model_has_no_measured_offsets_and_retains_missing_keys_for_undo",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);True(s.AppliedOffsetKeys.Count==0&&s.StoredInitializedOffsetK |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_native_model_has_no_measured_offsets_and_retains_missing_keys_for_undo",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);True(s.AppliedOffsetKeys.Count==0&&s.StoredInitializedOff… |
| 64 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(s.AppliedOffsetKeys.Count==0&&s.StoredInitializedOffsetKeys is not null&&s.StoredInitializedOffsetKeys.Count==s.Points.Select(p=>p.OffsetKey).Distinct().Count()) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey).Distinct().Count() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey).Distinct() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey) |
| 64 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 64 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(s.Points.All(p=>p.IsMeasurementOffsetInitialized&&!p.HasFiniteError)) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.All(p=>p.IsMeasurementOffsetInitialized&&!p.HasFiniteError) |
| 67 | await | 비동기 완료를 기다립니다: await Check("empty_native_missing_zero_rows_export_as_absent_not_measured_precision",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var path=Path.Combine(f.Root,"missing-zero.json");await f.Backend.E |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_native_missing_zero_rows_export_as_absent_not_measured_precision",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var path=Path.Combine(f.Root,"missing-zero.json");await f.Backe… |
| 69 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 69 | await | 비동기 완료를 기다립니다: await f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"missing-zero.json") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default) |
| 69 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 69 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 69 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"missing-zero.json"); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"missing-zero.json") |
| 70 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(bundle.ReviewRows.All(r=>r.IsMeasurementOffsetInitialized&&r.XMm==0&&r.YMm==0)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.ReviewRows.All(r=>r.IsMeasurementOffsetInitialized&&r.XMm==0&&r.YMm==0) |
| 70 | local-declaration | 지역 변수를 선언합니다: var bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 72 | await | 비동기 완료를 기다립니다: await Check("empty_native_first_real_zero_save_creates_measured_row_without_untouched_missing_rows",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var first=s.Points.First(p=>!p.Masked);var initializ |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_native_first_real_zero_save_creates_measured_row_without_untouched_missing_rows",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var first=s.Points.First(p=>!p.Masked);var initi… |
| 74 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.First(p=>!p.Masked) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey).ToHashSet() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Remove(first.OffsetKey) |
| 74 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 74 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 74 | local-declaration | 지역 변수를 선언합니다: var first=s.Points.First(p=>!p.Masked); |
| 74 | local-declaration | 지역 변수를 선언합니다: var initialized=s.Points.Select(p=>p.OffsetKey).ToHashSet(); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: first=s.Points.First(p=>!p.Masked) |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: initialized=s.Points.Select(p=>p.OffsetKey).ToHashSet() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Working(f,Desired(s,initialized),s.Values) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Desired(s,initialized) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(first.ShotNo,8) |
| 75 | local-declaration | 지역 변수를 선언합니다: var rows=Working(f,Desired(s,initialized),s.Values); |
| 75 | local-declaration | 지역 변수를 선언합니다: var key=$"{first.CellNo}:{CReviewShotNameFormatter.ToMatrixName(first.ShotNo,8)}"; |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: rows=Working(f,Desired(s,initialized),s.Values) |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: key=$"{first.CellNo}:{CReviewShotNameFormatter.ToMatrixName(first.ShotNo,8)}" |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rows.Count==1&&rows.ContainsKey(key)&&rows[key].ReviewOffsetX==0&&!rows[key].IsMeasurementOffsetInitialized) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.ContainsKey(key) |
| 77 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",rows.Values.ToArray()) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",rows.Values.ToArray()) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.ToArray() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(saved.Rows.Count==1&&!saved.Rows[0].IsMeasurementOffsetInitialized) |
| 77 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",rows.Values.ToArray()); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",rows.Values.ToArray()) |
| 79 | await | 비동기 완료를 기다립니다: await Check("empty_native_partial_bulk_does_not_synthesize_init_rows_that_erase_unsaved_ng",async()=> { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var selected=plan.Points.Where(p=>p.Use).Take(2).ToArray();Tr |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_native_partial_bulk_does_not_synthesize_init_rows_that_erase_unsaved_ng",async()=> { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var selected=plan.Points.Where(p=>p.Use).Take(2).ToArray(… |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(p=>p.Use).Take(2).ToArray() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(p=>p.Use).Take(2) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(p=>p.Use) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(selected.Length==2) |
| 81 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 81 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 81 | local-declaration | 지역 변수를 선언합니다: var selected=plan.Points.Where(p=>p.Use).Take(2).ToArray(); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: selected=plan.Points.Where(p=>p.Use).Take(2).ToArray() |
| 82 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ok |
| 82 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 82 | assignment | 값을 대상에 대입합니다: ErrorX=.002 |
| 82 | assignment | 값을 대상에 대입합니다: ErrorY=-.003 |
| 82 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ng |
| 82 | assignment | 값을 대상에 대입합니다: Judge="NG" |
| 82 | assignment | 값을 대상에 대입합니다: ErrorX=.009 |
| 82 | assignment | 값을 대상에 대입합니다: ErrorY=-.008 |
| 82 | await | 비동기 완료를 기다립니다: await result.Save(new(plan,[selected[0] with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.002,ErrorY=-.003},selected[1] with{State=EN_REVIEW_POINT_STATE.Ng,Judge="NG",ErrorX=.009,ErrorY=-.008}],DateTimeOffset.Now,"QA-GLASS")) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewResultFile(f.Root+"/Config") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Save(new(plan,[selected[0] with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.002,ErrorY=-.003},selected[1] with{State=EN_REVIEW_POINT_STATE.Ng,Judge="NG",ErrorX=.009,ErrorY=-.008}],DateTimeOffset.Now,"QA-GLAS… |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(plan,[selected[0] with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.002,ErrorY=-.003},selected[1] with{State=EN_REVIEW_POINT_STATE.Ng,Judge="NG",ErrorX=.009,ErrorY=-.008}],DateTimeOffset.Now,"QA-GLASS") |
| 82 | local-declaration | 지역 변수를 선언합니다: var result=new CReviewResultFile(f.Root+"/Config"); |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: result=new CReviewResultFile(f.Root+"/Config") |
| 83 | assignment | 값을 대상에 대입합니다: f.Results.Files[path]=await result.Load(path) |
| 83 | await | 비동기 완료를 기다립니다: await result.Load(path) |
| 83 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path,default) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Load(path) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path,default) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Single(p=>p.ShotNo==selected[0].ShotNo) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Single(p=>p.ShotNo==selected[1].ShotNo) |
| 83 | local-declaration | 지역 변수를 선언합니다: var path=result.LastSavedPath!; |
| 83 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(path,default); |
| 83 | local-declaration | 지역 변수를 선언합니다: var ok=s.Points.Single(p=>p.ShotNo==selected[0].ShotNo); |
| 83 | local-declaration | 지역 변수를 선언합니다: var ng=s.Points.Single(p=>p.ShotNo==selected[1].ShotNo); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: path=result.LastSavedPath! |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(path,default) |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: ok=s.Points.Single(p=>p.ShotNo==selected[0].ShotNo) |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: ng=s.Points.Single(p=>p.ShotNo==selected[1].ShotNo) |
| 84 | assignment | 값을 대상에 대입합니다: values[ok.Key]=new(2,3) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey).ToHashSet() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Remove(ok.OffsetKey) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Values.ToDictionary(p=>p.Key,p=>p.Value) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(2,3) |
| 84 | local-declaration | 지역 변수를 선언합니다: var initialized=s.Points.Select(p=>p.OffsetKey).ToHashSet(); |
| 84 | local-declaration | 지역 변수를 선언합니다: var values=s.Values.ToDictionary(p=>p.Key,p=>p.Value); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: initialized=s.Points.Select(p=>p.OffsetKey).ToHashSet() |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: values=s.Values.ToDictionary(p=>p.Key,p=>p.Value) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Working(f,Desired(s,initialized),values) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Desired(s,initialized) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(ng.ShotNo,8) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!rows.ContainsKey($"{ng.CellNo}:{ngName}")) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.ContainsKey($"{ng.CellNo}:{ngName}") |
| 85 | local-declaration | 지역 변수를 선언합니다: var rows=Working(f,Desired(s,initialized),values); |
| 85 | local-declaration | 지역 변수를 선언합니다: var ngName=CReviewShotNameFormatter.ToMatrixName(ng.ShotNo,8); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: rows=Working(f,Desired(s,initialized),values) |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: ngName=CReviewShotNameFormatter.ToMatrixName(ng.ShotNo,8) |
| 86 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",rows.Values.ToArray()) |
| 86 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path,default) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",rows.Values.ToArray()) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.ToArray() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path,default) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Points.Single(p=>p.Key==ng.Key) |
| 86 | local-declaration | 지역 변수를 선언합니다: var loaded=await f.Backend.LoadAsync(path,default); |
| 86 | local-declaration | 지역 변수를 선언합니다: var kept=loaded.Points.Single(p=>p.Key==ng.Key); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: loaded=await f.Backend.LoadAsync(path,default) |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: kept=loaded.Points.Single(p=>p.Key==ng.Key) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(kept.Judge=="NG"&&kept.HasFiniteError&&!kept.IsMeasurementOffsetInitialized&&!loaded.AppliedOffsetKeys.Contains(ng.Key)) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.AppliedOffsetKeys.Contains(ng.Key) |
| 89 | await | 비동기 완료를 기다립니다: await Check("empty_fine_external_init_invalidates_whole_column_including_unmeasured_target_shot_only",()=> { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var seed=plan.Points.First(); var a=seed with{ShotKey="F |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_fine_external_init_invalidates_whole_column_including_unmeasured_target_shot_only",()=> { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var seed=plan.Points.First(); var a=seed with{ShotKe… |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.First() |
| 91 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 91 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 91 | local-declaration | 지역 변수를 선언합니다: var seed=plan.Points.First(); |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: seed=plan.Points.First() |
| 92 | assignment | 값을 대상에 대입합니다: ShotKey="FINE-A" |
| 92 | assignment | 값을 대상에 대입합니다: ShotNo=1 |
| 92 | assignment | 값을 대상에 대입합니다: DesignX=1 |
| 92 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ok |
| 92 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 92 | assignment | 값을 대상에 대입합니다: ErrorX=.001 |
| 92 | assignment | 값을 대상에 대입합니다: ErrorY=.002 |
| 92 | local-declaration | 지역 변수를 선언합니다: var a=seed with{ShotKey="FINE-A",ShotNo=1,DesignX=1,State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.001,ErrorY=.002}; |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: a=seed with{ShotKey="FINE-A",ShotNo=1,DesignX=1,State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.001,ErrorY=.002} |
| 93 | assignment | 값을 대상에 대입합니다: ShotKey="FINE-B" |
| 93 | assignment | 값을 대상에 대입합니다: ShotNo=2 |
| 93 | assignment | 값을 대상에 대입합니다: DesignX=2 |
| 93 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ready |
| 93 | assignment | 값을 대상에 대입합니다: Judge="ERROR" |
| 93 | assignment | 값을 대상에 대입합니다: ErrorX=0 |
| 93 | assignment | 값을 대상에 대입합니다: ErrorY=0 |
| 93 | local-declaration | 지역 변수를 선언합니다: var b=seed with{ShotKey="FINE-B",ShotNo=2,DesignX=2,State=EN_REVIEW_POINT_STATE.Ready,Judge="ERROR",ErrorX=0,ErrorY=0}; |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: b=seed with{ShotKey="FINE-B",ShotNo=2,DesignX=2,State=EN_REVIEW_POINT_STATE.Ready,Judge="ERROR",ErrorX=0,ErrorY=0} |
| 94 | assignment | 값을 대상에 대입합니다: ShotKey="FINE-HIDDEN" |
| 94 | assignment | 값을 대상에 대입합니다: ShotNo=17 |
| 94 | assignment | 값을 대상에 대입합니다: DesignX=1 |
| 94 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ready |
| 94 | assignment | 값을 대상에 대입합니다: Judge="WAIT" |
| 94 | local-declaration | 지역 변수를 선언합니다: var hidden=seed with{ShotKey="FINE-HIDDEN",ShotNo=17,DesignX=1,State=EN_REVIEW_POINT_STATE.Ready,Judge="WAIT"}; |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: hidden=seed with{ShotKey="FINE-HIDDEN",ShotNo=17,DesignX=1,State=EN_REVIEW_POINT_STATE.Ready,Judge="WAIT"} |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CFineInspectionLine("FINE-L",1,1,1,0,true,[a,b]) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CFineCorrectionPanel() |
| 95 | local-declaration | 지역 변수를 선언합니다: var line=new CFineInspectionLine("FINE-L",1,1,1,0,true,[a,b]); |
| 95 | local-declaration | 지역 변수를 선언합니다: var panel=new CFineCorrectionPanel(); |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: line=new CFineInspectionLine("FINE-L",1,1,1,0,true,[a,b]) |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: panel=new CFineCorrectionPanel() |
| 96 | assignment | 값을 대상에 대입합니다: Points=[a,b,hidden] |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetField("_source",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.SetValue(panel,plan with{Points=[a,b,hidden]}) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetField("_source",BindingFlags.NonPublic&#124;BindingFlags.Instance) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetProperty("RecipeId")!.SetValue(panel,"QA") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetProperty("RecipeId") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetProperty("Lines")!.SetValue(panel,new[]{line}) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetProperty("Lines") |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ApplyProgress(new("QA",[new("FINE-L",1,1,[a,b],EN_FINE_REVIEW_LINE_STATE.Complete)],EN_REVIEW_SEQUENCE_STATE.Completed,"synthetic measured"),panel.SourceVersion) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA",[new("FINE-L",1,1,[a,b],EN_FINE_REVIEW_LINE_STATE.Complete)],EN_REVIEW_SEQUENCE_STATE.Completed,"synthetic measured") |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("FINE-L",1,1,[a,b],EN_FINE_REVIEW_LINE_STATE.Complete) |
| 99 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 99 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=epoch |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddSeconds(1) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(hidden.ShotNo,hidden.PixelCountX) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_FILE_DATA("QA","synthetic.csv","synthetic.csv",epoch,[new(1,name,0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=epoch}]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,name,0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=epoch} |
| 99 | local-declaration | 지역 변수를 선언합니다: var epoch=DateTimeOffset.UtcNow.AddSeconds(1); |
| 99 | local-declaration | 지역 변수를 선언합니다: var name=CReviewShotNameFormatter.ToMatrixName(hidden.ShotNo,hidden.PixelCountX); |
| 99 | local-declaration | 지역 변수를 선언합니다: var file=new ST_REVIEW_OFFSET_FILE_DATA("QA","synthetic.csv","synthetic.csv",epoch,[new(1,name,0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=epoch}]); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: epoch=DateTimeOffset.UtcNow.AddSeconds(1) |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: name=CReviewShotNameFormatter.ToMatrixName(hidden.ShotNo,hidden.PixelCountX) |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: file=new ST_REVIEW_OFFSET_FILE_DATA("QA","synthetic.csv","synthetic.csv",epoch,[new(1,name,0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=epoch}]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ObserveOffsetInitializations(file) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(line.Points.Single(x=>x.ShotKey==a.ShotKey).Judge=="WAIT"&&line.Points.Single(x=>x.ShotKey==b.ShotKey).Judge=="ERROR"&&line.MeasuredCount==0&&line.ShotResults.Single(x=>x.Shot==CReviewShotNameFormatter.ToMatrixName(… |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Points.Single(x=>x.ShotKey==a.ShotKey) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Points.Single(x=>x.ShotKey==b.ShotKey) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.ShotResults.Single(x=>x.Shot==CReviewShotNameFormatter.ToMatrixName(b.ShotNo,b.PixelCountX)) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(b.ShotNo,b.PixelCountX) |
| 101 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 103 | await | 비동기 완료를 기다립니다: await Check("empty_fine_repeated_old_init_epoch_does_not_erase_newly_measured_zero",()=> { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var a=plan.Points.First() with{ShotKey="FINE-NEW",State=EN_REVIEW_POINT_ST |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_fine_repeated_old_init_epoch_does_not_erase_newly_measured_zero",()=> { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var a=plan.Points.First() with{ShotKey="FINE-NEW",State=EN_REVIEW_POIN… |
| 105 | assignment | 값을 대상에 대입합니다: ShotKey="FINE-NEW" |
| 105 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ok |
| 105 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 105 | assignment | 값을 대상에 대입합니다: ErrorX=0 |
| 105 | assignment | 값을 대상에 대입합니다: ErrorY=0 |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.First() |
| 105 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 105 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 105 | local-declaration | 지역 변수를 선언합니다: var a=plan.Points.First() with{ShotKey="FINE-NEW",State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=0,ErrorY=0}; |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: a=plan.Points.First() with{ShotKey="FINE-NEW",State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=0,ErrorY=0} |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CFineInspectionLine("FINE-L",1,1,1,0,true,[a]) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CFineCorrectionPanel() |
| 106 | local-declaration | 지역 변수를 선언합니다: var line=new CFineInspectionLine("FINE-L",1,1,1,0,true,[a]); |
| 106 | local-declaration | 지역 변수를 선언합니다: var panel=new CFineCorrectionPanel(); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: line=new CFineInspectionLine("FINE-L",1,1,1,0,true,[a]) |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: panel=new CFineCorrectionPanel() |
| 107 | assignment | 값을 대상에 대입합니다: Points=[a] |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetField("_source",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.SetValue(panel,plan with{Points=[a]}) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetField("_source",BindingFlags.NonPublic&#124;BindingFlags.Instance) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetProperty("RecipeId")!.SetValue(panel,"QA") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetProperty("RecipeId") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetProperty("Lines")!.SetValue(panel,new[]{line}) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CFineCorrectionPanel).GetProperty("Lines") |
| 108 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 108 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=old |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(-1) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_FILE_DATA("QA","old.csv","old.csv",old,[new(a.CellNo,CReviewShotNameFormatter.ToMatrixName(a.ShotNo,a.PixelCountX),0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=old}]) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(a.CellNo,CReviewShotNameFormatter.ToMatrixName(a.ShotNo,a.PixelCountX),0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=old} |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(a.ShotNo,a.PixelCountX) |
| 108 | local-declaration | 지역 변수를 선언합니다: var old=DateTimeOffset.UtcNow.AddMinutes(-1); |
| 108 | local-declaration | 지역 변수를 선언합니다: var file=new ST_REVIEW_OFFSET_FILE_DATA("QA","old.csv","old.csv",old,[new(a.CellNo,CReviewShotNameFormatter.ToMatrixName(a.ShotNo,a.PixelCountX),0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=old}]); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: old=DateTimeOffset.UtcNow.AddMinutes(-1) |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: file=new ST_REVIEW_OFFSET_FILE_DATA("QA","old.csv","old.csv",old,[new(a.CellNo,CReviewShotNameFormatter.ToMatrixName(a.ShotNo,a.PixelCountX),0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=old}]) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ApplyProgress(new("QA",[new("FINE-L",1,1,[a],EN_FINE_REVIEW_LINE_STATE.Complete)],EN_REVIEW_SEQUENCE_STATE.Completed,"fresh real zero"),panel.SourceVersion) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA",[new("FINE-L",1,1,[a],EN_FINE_REVIEW_LINE_STATE.Complete)],EN_REVIEW_SEQUENCE_STATE.Completed,"fresh real zero") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("FINE-L",1,1,[a],EN_FINE_REVIEW_LINE_STATE.Complete) |
| 110 | assignment | 값을 대상에 대입합니다: FilePath="later.csv" |
| 110 | assignment | 값을 대상에 대입합니다: SavedAt=DateTimeOffset.UtcNow.AddMinutes(1) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ObserveOffsetInitializations(file) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ObserveOffsetInitializations(file with{FilePath="later.csv",SavedAt=DateTimeOffset.UtcNow.AddMinutes(1)}) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(line.Points.Single().Judge=="OK"&&line.MeasuredCount==1&&line.Statistics.All(s=>s.Average=="0.000")) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Points.Single() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Statistics.All(s=>s.Average=="0.000") |
| 111 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 113 | await | 비동기 완료를 기다립니다: await Check("empty_rough_external_init_clears_representative_scope_from_another_assigned_shot",()=> { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var a=plan.Points.First() with{ShotKey="ROUGH-A",State=EN_REVIE |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_rough_external_init_clears_representative_scope_from_another_assigned_shot",()=> { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var a=plan.Points.First() with{ShotKey="ROUGH-A",State=EN_R… |
| 115 | assignment | 값을 대상에 대입합니다: ShotKey="ROUGH-A" |
| 115 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ok |
| 115 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 115 | assignment | 값을 대상에 대입합니다: ErrorX=.001 |
| 115 | assignment | 값을 대상에 대입합니다: ErrorY=.002 |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.First() |
| 115 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 115 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 115 | local-declaration | 지역 변수를 선언합니다: var a=plan.Points.First() with{ShotKey="ROUGH-A",State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.001,ErrorY=.002}; |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: a=plan.Points.First() with{ShotKey="ROUGH-A",State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.001,ErrorY=.002} |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSimpleCorrectionPanel() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRoughCorrectionPanel(owner) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRoughCorrectionRow(a,"A1",_ =>(0d,0d)) |
| 116 | local-declaration | 지역 변수를 선언합니다: var owner=new CSimpleCorrectionPanel(); |
| 116 | local-declaration | 지역 변수를 선언합니다: var panel=new CRoughCorrectionPanel(owner); |
| 116 | local-declaration | 지역 변수를 선언합니다: var row=new CRoughCorrectionRow(a,"A1",_ =>(0d,0d)); |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: owner=new CSimpleCorrectionPanel() |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: panel=new CRoughCorrectionPanel(owner) |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: row=new CRoughCorrectionRow(a,"A1",_ =>(0d,0d)) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetField("_recipe",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue(panel,f.Recipe) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetField("_recipe",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetProperty("Rows")!.SetValue(panel,new[]{row}) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetProperty("Rows") |
| 118 | assignment | 값을 대상에 대입합니다: CellNo=a.CellNo |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SIMPLE_CORRECTION_SHOT("UNMEASURED-TARGET","B1",a.HeadNo,1,0,true,"READY",false,false){CellNo=a.CellNo} |
| 118 | local-declaration | 지역 변수를 선언합니다: var target=new ST_SIMPLE_CORRECTION_SHOT("UNMEASURED-TARGET","B1",a.HeadNo,1,0,true,"READY",false,false){CellNo=a.CellNo}; |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: target=new ST_SIMPLE_CORRECTION_SHOT("UNMEASURED-TARGET","B1",a.HeadNo,1,0,true,"READY",false,false){CellNo=a.CellNo} |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetField("_assigned",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue(panel,new[]{target}) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetField("_assigned",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ApplyProgress(new("QA",[a],EN_REVIEW_SEQUENCE_STATE.Completed,"synthetic rough measurement"),panel.SourceVersion) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA",[a],EN_REVIEW_SEQUENCE_STATE.Completed,"synthetic rough measurement") |
| 121 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 121 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=epoch |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddSeconds(1) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ObserveOffsetInitializations(new("QA","future.csv","future.csv",epoch,[new(a.CellNo,"B1",0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=epoch}])) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA","future.csv","future.csv",epoch,[new(a.CellNo,"B1",0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=epoch}]) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(a.CellNo,"B1",0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=epoch} |
| 121 | local-declaration | 지역 변수를 선언합니다: var epoch=DateTimeOffset.UtcNow.AddSeconds(1); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: epoch=DateTimeOffset.UtcNow.AddSeconds(1) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.Point.Judge=="WAIT"&&row.Point.State==EN_REVIEW_POINT_STATE.Ready&&!panel.HasApplicableMeasurement(a.HeadNo,a.CellNo)) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.HasApplicableMeasurement(a.HeadNo,a.CellNo) |
| 122 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 124 | await | 비동기 완료를 기다립니다: await Check("empty_rough_first_seen_old_init_and_repeated_epoch_keep_fresh_zero_and_error",()=> { var f=new Fixture();var seed=f.Review.CreateAllPlan(f.Recipe,11).Points.First();var a=seed with{ShotKey="ROUGH-REALZERO",State=EN_RE |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_rough_first_seen_old_init_and_repeated_epoch_keep_fresh_zero_and_error",()=> { var f=new Fixture();var seed=f.Review.CreateAllPlan(f.Recipe,11).Points.First();var a=seed with{ShotKey="ROUGH-REALZERO",State=E… |
| 126 | assignment | 값을 대상에 대입합니다: ShotKey="ROUGH-REALZERO" |
| 126 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ok |
| 126 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 126 | assignment | 값을 대상에 대입합니다: ErrorX=0 |
| 126 | assignment | 값을 대상에 대입합니다: ErrorY=0 |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11).Points.First() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSimpleCorrectionPanel() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRoughCorrectionPanel(owner) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRoughCorrectionRow(a,"A1",_ =>(0d,0d)) |
| 126 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 126 | local-declaration | 지역 변수를 선언합니다: var seed=f.Review.CreateAllPlan(f.Recipe,11).Points.First(); |
| 126 | local-declaration | 지역 변수를 선언합니다: var a=seed with{ShotKey="ROUGH-REALZERO",State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=0,ErrorY=0}; |
| 126 | local-declaration | 지역 변수를 선언합니다: var owner=new CSimpleCorrectionPanel(); |
| 126 | local-declaration | 지역 변수를 선언합니다: var panel=new CRoughCorrectionPanel(owner); |
| 126 | local-declaration | 지역 변수를 선언합니다: var row=new CRoughCorrectionRow(a,"A1",_ =>(0d,0d)); |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: seed=f.Review.CreateAllPlan(f.Recipe,11).Points.First() |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: a=seed with{ShotKey="ROUGH-REALZERO",State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=0,ErrorY=0} |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: owner=new CSimpleCorrectionPanel() |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: panel=new CRoughCorrectionPanel(owner) |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: row=new CRoughCorrectionRow(a,"A1",_ =>(0d,0d)) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetField("_recipe",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue(panel,f.Recipe) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetField("_recipe",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetProperty("Rows")!.SetValue(panel,new[]{row}) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetProperty("Rows") |
| 128 | assignment | 값을 대상에 대입합니다: CellNo=a.CellNo |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetField("_assigned",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue(panel,new[]{new ST_SIMPLE_CORRECTION_SHOT(a.ShotKey,"A1",a.HeadNo,0,0,true,"READY",false,false){CellNo=a.CellNo}}… |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CRoughCorrectionPanel).GetField("_assigned",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SIMPLE_CORRECTION_SHOT(a.ShotKey,"A1",a.HeadNo,0,0,true,"READY",false,false){CellNo=a.CellNo} |
| 129 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 129 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=old |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(-1) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_FILE_DATA("QA","old.csv","old.csv",old,[new(a.CellNo,"A1",0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=old}]) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(a.CellNo,"A1",0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=old} |
| 129 | local-declaration | 지역 변수를 선언합니다: var old=DateTimeOffset.UtcNow.AddMinutes(-1); |
| 129 | local-declaration | 지역 변수를 선언합니다: var file=new ST_REVIEW_OFFSET_FILE_DATA("QA","old.csv","old.csv",old,[new(a.CellNo,"A1",0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=old}]); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: old=DateTimeOffset.UtcNow.AddMinutes(-1) |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: file=new ST_REVIEW_OFFSET_FILE_DATA("QA","old.csv","old.csv",old,[new(a.CellNo,"A1",0,0){IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=old}]) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ApplyProgress(new("QA",[a],EN_REVIEW_SEQUENCE_STATE.Completed,"fresh zero"),panel.SourceVersion) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA",[a],EN_REVIEW_SEQUENCE_STATE.Completed,"fresh zero") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ObserveOffsetInitializations(file) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.Point.Judge=="OK") |
| 131 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ready |
| 131 | assignment | 값을 대상에 대입합니다: Judge="ERROR" |
| 131 | assignment | 값을 대상에 대입합니다: FilePath="later.csv" |
| 131 | assignment | 값을 대상에 대입합니다: SavedAt=DateTimeOffset.UtcNow.AddMinutes(1) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ApplyProgress(new("QA",[a with{State=EN_REVIEW_POINT_STATE.Ready,Judge="ERROR"}],EN_REVIEW_SEQUENCE_STATE.Completed,"fresh ERROR"),panel.SourceVersion) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA",[a with{State=EN_REVIEW_POINT_STATE.Ready,Judge="ERROR"}],EN_REVIEW_SEQUENCE_STATE.Completed,"fresh ERROR") |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ObserveOffsetInitializations(file with{FilePath="later.csv",SavedAt=DateTimeOffset.UtcNow.AddMinutes(1)}) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.Point.Judge=="ERROR") |
| 131 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBulkHistoryChecks"]
 N0["L30 catch"]
 M -->|포함| N0
 N1["L30 try"]
 M -->|포함| N1
 N2["L52 foreach"]
 M -->|포함| N2
 N3["L59 if"]
 N2 -->|포함| N3
 N4["L60 else"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Working` · L13–14

[tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:13–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L13-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Working(Program.Fixture, Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:222:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | typeof(CManualInspectionBackend).GetMethod("BuildWorkingRows",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 14 | typeof(CManualInspectionBackend).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("BuildWorkingRows",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(f.Backend,[s,values,false]) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("BuildWorkingRows",BindingFlags.Instance&#124;BindingFlags.NonPublic) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Desired` · L15–16

[tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:15–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L15-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource Desired(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlySet<string>) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:222:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| initialized | System.Collections.Generic.IReadOnlySet<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey)}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 16 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 16 | initialized.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=true |
| 16 | assignment | 값을 대상에 대입합니다: Points=s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey)}).ToArray() |
| 16 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey)}).ToArray() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=initialized.Contains(p.OffsetKey)}) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Contains(p.OffsetKey) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
