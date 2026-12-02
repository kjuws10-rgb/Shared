# tests/ManualInspection/ControllerHarness/SyncCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 311f67d17de6905765a932d78a5ad8289023c4f4afd718155223bb99240335ac |
| 파일 분류 | code |
| 원본 크기/행 | 26,190 bytes / 361 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/SyncCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/defe1991bebc72effa5c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–361 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunSynchronizationChecks | MethodDeclaration | L8–330 | System.Threading.Tasks.Task Program.RunSynchronizationChecks() |
| SetIncoming | MethodDeclaration | L332–343 | void Program.SetIncoming(Program.FakeBackend, string, double, System.DateTimeOffset) |
| EngineFixture | MethodDeclaration | L345–351 | (Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Engine, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] Points) Program.EngineFixture() |
| Import | MethodDeclaration | L353–354 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Program.Import(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, double, System.DateTimeOffset) |
| Until | MethodDeclaration | L356–360 | System.Threading.Tasks.Task Program.Until(System.Func<bool>) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunSynchronizationChecks` · L8–330

[tests/ManualInspection/ControllerHarness/SyncCases.cs:8–330](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/SyncCases.cs#L8-L330)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunSynchronizationChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/SyncCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Check | candidate | OverloadResolutionFailure |
| 14 | True | candidate | OverloadResolutionFailure |
| 14 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |
| 15 | True | candidate | OverloadResolutionFailure |
| 15 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |
| 16 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | CManualInspectionLevels.Metric | resolved | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:159 |
| 17 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | CManualInspectionLevels.Metric | resolved | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:159 |
| 18 | True | candidate | OverloadResolutionFailure |
| 18 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |
| 23 | Check | candidate | OverloadResolutionFailure |
| 25 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT", OriginalMeasurement = null, ErrorXUm = null, ErrorYUm = null }).ToArray | unresolved | None |
| 28 | f.Source.Points.Select | unresolved | None |
| 29 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 29 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 29 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 29 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 30 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 32 | Do | candidate | OverloadResolutionFailure |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | c.Snapshot.Points.Select(p => p.AppliedLevel).SequenceEqual | unresolved | None |
| 33 | c.Snapshot.Points.Select | unresolved | None |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | c.Snapshot.Points.All | unresolved | None |
| 35 | True | candidate | OverloadResolutionFailure |
| 37 | Check | candidate | OverloadResolutionFailure |
| 39 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 41 | True | candidate | OverloadResolutionFailure |
| 43 | Check | candidate | OverloadResolutionFailure |
| 45 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 47 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 48 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 49 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | p.MeasurementSourcePath.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 51 | True | candidate | OverloadResolutionFailure |
| 51 | p.DisplayedMeasurementOrigin.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 52 | True | candidate | OverloadResolutionFailure |
| 54 | Check | candidate | OverloadResolutionFailure |
| 56 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 62 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 63 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 65 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 66 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 67 | True | candidate | OverloadResolutionFailure |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | c.Snapshot.Points.Single(p => p.Key == "P1").MeasurementSourcePath.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 68 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 70 | Check | candidate | OverloadResolutionFailure |
| 72 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 77 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 78 | True | candidate | OverloadResolutionFailure |
| 80 | Check | candidate | OverloadResolutionFailure |
| 82 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 84 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 85 | cancel.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 85 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 86 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 87 | True | candidate | OverloadResolutionFailure |
| 88 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 91 | True | candidate | OverloadResolutionFailure |
| 93 | Check | candidate | OverloadResolutionFailure |
| 95 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 97 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | DateTimeOffset.UtcNow.AddYears | resolved | System.DateTimeOffset System.DateTimeOffset.AddYears(int) |
| 98 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 99 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 100 | True | candidate | OverloadResolutionFailure |
| 102 | Check | candidate | OverloadResolutionFailure |
| 104 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | c.Snapshot.CandidateRows.Single | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.Single<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 106 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 108 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 109 | True | candidate | OverloadResolutionFailure |
| 110 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | True | candidate | OverloadResolutionFailure |
| 113 | Check | candidate | OverloadResolutionFailure |
| 115 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 119 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 119 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 119 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 120 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 123 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 124 | True | candidate | OverloadResolutionFailure |
| 125 | True | candidate | OverloadResolutionFailure |
| 125 | c.Snapshot.Points.Select(p => p.AppliedLevel).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int?>.SequenceEqual<int?>(System.Collections.Generic.IEnumerable<int?>) |
| 125 | c.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int?> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int?>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int?>) |
| 126 | True | candidate | OverloadResolutionFailure |
| 128 | Check | candidate | OverloadResolutionFailure |
| 130 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 134 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 135 | True | candidate | OverloadResolutionFailure |
| 136 | True | candidate | OverloadResolutionFailure |
| 138 | Check | candidate | OverloadResolutionFailure |
| 140 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | f.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 142 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 144 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 144 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 145 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 146 | True | candidate | OverloadResolutionFailure |
| 147 | c.RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1375 |
| 147 | f.CancelObserved.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 147 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 148 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 149 | True | candidate | OverloadResolutionFailure |
| 151 | Check | candidate | OverloadResolutionFailure |
| 153 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 157 | True | candidate | OverloadResolutionFailure |
| 158 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | True | candidate | OverloadResolutionFailure |
| 161 | Check | candidate | OverloadResolutionFailure |
| 163 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 164 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 164 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 165 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:302 |
| 166 | True | candidate | OverloadResolutionFailure |
| 166 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 167 | True | candidate | OverloadResolutionFailure |
| 169 | Check | candidate | OverloadResolutionFailure |
| 171 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 172 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 172 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 172 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 172 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>) |
| 173 | Do | candidate | OverloadResolutionFailure |
| 174 | c.Snapshot.Points.Select(p => p.MeasurementToken).ToArray | unresolved | None |
| 174 | c.Snapshot.Points.Select | unresolved | None |
| 175 | Do | candidate | OverloadResolutionFailure |
| 176 | True | candidate | OverloadResolutionFailure |
| 176 | c.Snapshot.Points.Select(p => p.AppliedLevel).SequenceEqual | unresolved | None |
| 176 | c.Snapshot.Points.Select | unresolved | None |
| 177 | True | candidate | OverloadResolutionFailure |
| 177 | c.Snapshot.Points.Select(p => p.MeasurementToken).SequenceEqual | unresolved | None |
| 177 | c.Snapshot.Points.Select | unresolved | None |
| 179 | Check | candidate | OverloadResolutionFailure |
| 181 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | f.Source.Points.Select(p => p.Key == "P1" ? p with { ErrorXUm = 12, OriginalMeasurement = p.OriginalMeasurement! with { ErrorXUm = 12 } } : p with { CellNo = p.CellNo + p.ShotNo, HeadNo = p.ShotNo == 2 ? 8 : 2 }).ToArray | unresolved | None |
| 184 | f.Source.Points.Select | unresolved | None |
| 188 | Do | candidate | OverloadResolutionFailure |
| 189 | Do | candidate | OverloadResolutionFailure |
| 190 | True | candidate | OverloadResolutionFailure |
| 190 | c.Snapshot.Points.Where(p => p.Key != "P1").All | unresolved | None |
| 190 | c.Snapshot.Points.Where | unresolved | None |
| 191 | True | candidate | OverloadResolutionFailure |
| 191 | Do | candidate | OverloadResolutionFailure |
| 192 | True | candidate | OverloadResolutionFailure |
| 192 | c.Snapshot.Points.Where(p => p.Key != "P1").All | unresolved | None |
| 192 | c.Snapshot.Points.Where | unresolved | None |
| 193 | True | candidate | OverloadResolutionFailure |
| 193 | c.Snapshot.Points.Single | unresolved | None |
| 195 | Check | candidate | OverloadResolutionFailure |
| 197 | EngineFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | Import | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 199 | True | candidate | OverloadResolutionFailure |
| 199 | engine.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 199 | new Dictionary<string, DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 200 | True | candidate | OverloadResolutionFailure |
| 200 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 200 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 203 | Check | candidate | OverloadResolutionFailure |
| 205 | EngineFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | engine.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1450 |
| 206 | new | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 207 | engine.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 207 | True | candidate | OverloadResolutionFailure |
| 207 | engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 208 | Import | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 208 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 209 | True | candidate | OverloadResolutionFailure |
| 209 | engine.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 209 | new Dictionary<string, DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 210 | True | candidate | OverloadResolutionFailure |
| 210 | engine.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 210 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 211 | True | candidate | OverloadResolutionFailure |
| 212 | engine.History.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY, bool>) |
| 215 | Check | candidate | OverloadResolutionFailure |
| 217 | EngineFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 218 | Import | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 218 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 219 | new Dictionary<string, DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 220 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | Task.Run | resolved | System.Threading.Tasks.Task<int> System.Threading.Tasks.Task.Run<int>(System.Func<int>) |
| 220 | engine.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 221 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 221 | Task.Run | resolved | System.Threading.Tasks.Task<int> System.Threading.Tasks.Task.Run<int>(System.Func<int>) |
| 221 | engine.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 222 | True | candidate | OverloadResolutionFailure |
| 222 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 224 | Check | candidate | OverloadResolutionFailure |
| 226 | EngineFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 227 | Import | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 227 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 228 | True | candidate | OverloadResolutionFailure |
| 228 | engine.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 228 | new Dictionary<string, DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 228 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 229 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 230 | True | candidate | OverloadResolutionFailure |
| 231 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 231 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW>) |
| 231 | engine.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 233 | Check | candidate | OverloadResolutionFailure |
| 235 | EngineFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 236 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 237 | Import | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 238 | True | candidate | OverloadResolutionFailure |
| 238 | engine.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 238 | new Dictionary<string, DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 239 | True | candidate | OverloadResolutionFailure |
| 239 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 239 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 240 | engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 241 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 242 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 242 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 244 | True | candidate | OverloadResolutionFailure |
| 244 | restored.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 244 | new Dictionary<string, DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 244 | now.AddSeconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddSeconds(double) |
| 245 | True | candidate | OverloadResolutionFailure |
| 245 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 245 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 246 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 249 | Check | candidate | OverloadResolutionFailure |
| 251 | EngineFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 252 | engine.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 252 | engine.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 253 | engine.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 254 | Import | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 254 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 255 | True | candidate | OverloadResolutionFailure |
| 255 | engine.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 255 | new Dictionary<string, DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 256 | True | candidate | OverloadResolutionFailure |
| 256 | engine.Operation!.RemainingKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 256 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 259 | Check | candidate | OverloadResolutionFailure |
| 261 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 261 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 261 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 261 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 263 | new CManualInspectionUpdateMonitor | resolved | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.CManualInspectionUpdateMonitor(System.Collections.Generic.IEnumerable<string>, System.Action, System.TimeSpan?) · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:18 |
| 263 | Interlocked.Increment | resolved | int System.Threading.Interlocked.Increment(ref int) |
| 263 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 264 | File.WriteAllText | unresolved | None |
| 264 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 264 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 264 | True | candidate | OverloadResolutionFailure |
| 265 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 266 | File.WriteAllText | unresolved | None |
| 267 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 267 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 268 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 268 | True | candidate | OverloadResolutionFailure |
| 269 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 269 | File.Move | unresolved | None |
| 269 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 270 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 270 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 271 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 271 | File.Delete | unresolved | None |
| 271 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 272 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 272 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 274 | Check | candidate | OverloadResolutionFailure |
| 276 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 276 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 276 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 276 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 277 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 278 | new CManualInspectionUpdateMonitor | resolved | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.CManualInspectionUpdateMonitor(System.Collections.Generic.IEnumerable<string>, System.Action, System.TimeSpan?) · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:18 |
| 278 | Interlocked.Increment | resolved | int System.Threading.Interlocked.Increment(ref int) |
| 278 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 279 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 279 | File.WriteAllText | unresolved | None |
| 279 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 280 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 280 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 281 | monitor.Dispose | resolved | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Dispose() · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:63 |
| 281 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 281 | File.WriteAllText | unresolved | None |
| 281 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 282 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 282 | True | candidate | OverloadResolutionFailure |
| 284 | Check | candidate | OverloadResolutionFailure |
| 286 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 286 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 286 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 286 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 287 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 287 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 288 | File.WriteAllText | unresolved | None |
| 288 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 289 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 289 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 291 | new CManualInspectionUpdateMonitor | resolved | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.CManualInspectionUpdateMonitor(System.Collections.Generic.IEnumerable<string>, System.Action, System.TimeSpan?) · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:18 |
| 291 | Interlocked.Increment | resolved | int System.Threading.Interlocked.Increment(ref int) |
| 291 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 292 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 292 | Directory.Move | resolved | void System.IO.Directory.Move(string, string) |
| 293 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 293 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 294 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 294 | Directory.Move | resolved | void System.IO.Directory.Move(string, string) |
| 294 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 295 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 295 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | await | 비동기 완료를 기다립니다: await Check("common_level_inclusive_boundaries_and_sign", async () => { double[] bounds = [5, 10, 20]; foreach (var (x, expected) in new[] { (0d, 0), (5d, 0), (-5d, 0), (5.0001, 1), (10d, 1), (10.0001, 2), (20d, 2), (20.0001, 3) } |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("common_level_inclusive_boundaries_and_sign", async () => { double[] bounds = [5, 10, 20]; foreach (var (x, expected) in new[] { (0d, 0), (5d, 0), (-5d, 0), (5.0001, 1), (10d, 1), (10.0001, 2), (20d, 2), (20.0001, … |
| 12 | local-declaration | 지역 변수를 선언합니다: double[] bounds = [5, 10, 20]; |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: bounds = [5, 10, 20] |
| 13 | foreach | 컬렉션 요소를 순회합니다: foreach (var (x, expected) in new[] { (0d, 0), (5d, 0), (-5d, 0), (5.0001, 1), (10d, 1), (10.0001, 2), (20d, 2), (20.0001, 3) }) True(CManualInspectionLevels.Evaluate(x, 0, "MAX_AXIS", bounds) == expected); |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionLevels.Evaluate(x, 0, "MAX_AXIS", bounds) == expected) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(x, 0, "MAX_AXIS", bounds) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionLevels.Evaluate(3, 4, "RADIAL", bounds) == 0) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(3, 4, "RADIAL", bounds) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(CManualInspectionLevels.Metric(3, 4, "RADIAL")!.Value, 5) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Metric(3, 4, "RADIAL") |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(CManualInspectionLevels.Metric(3, -4, "MAX_AXIS")!.Value, 4) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Metric(3, -4, "MAX_AXIS") |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionLevels.Evaluate(null, 0, "MAX_AXIS", bounds) is null) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(null, 0, "MAX_AXIS", bounds) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionLevels.Evaluate(double.NaN, 0, "MAX_AXIS", bounds) is null) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(double.NaN, 0, "MAX_AXIS", bounds) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionLevels.Evaluate(0, double.PositiveInfinity, "RADIAL", bounds) is null) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(0, double.PositiveInfinity, "RADIAL", bounds) |
| 21 | await | 비동기 완료를 기다립니다: await Task.CompletedTask |
| 23 | await | 비동기 완료를 기다립니다: await Check("active_offsets_color_unmeasured_points_without_inventing_results", async () => { var (f, c) = Fixture(); f.Source = f.Source with { Points = f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT",  |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("active_offsets_color_unmeasured_points_without_inventing_results", async () => { var (f, c) = Fixture(); f.Source = f.Source with { Points = f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEP… |
| 25 | assignment | 값을 대상에 대입합니다: var (f, c) = Fixture() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 26 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Points = f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT", OriginalMeasurement = null, ErrorXUm = null, ErrorYUm = null }).ToArray(), Values = new Dictionary<string, ST_MANUAL_O |
| 28 | assignment | 값을 대상에 대입합니다: Points = f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT", OriginalMeasurement = null, ErrorXUm = null, ErrorYUm = null }).ToArray() |
| 28 | assignment | 값을 대상에 대입합니다: Judge = "UNMEASURED" |
| 28 | assignment | 값을 대상에 대입합니다: Source = "KEPT" |
| 28 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = null |
| 28 | assignment | 값을 대상에 대입합니다: ErrorXUm = null |
| 28 | assignment | 값을 대상에 대입합니다: ErrorYUm = null |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT", OriginalMeasurement = null, ErrorXUm = null, ErrorYUm = null }).ToArray() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT", OriginalMeasurement = null, ErrorXUm = null, ErrorYUm = null }) |
| 29 | assignment | 값을 대상에 대입합니다: Values = new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(3, 4), ["P2"] = new(6, 8), ["P3"] = new(15, 0) } |
| 29 | assignment | 값을 대상에 대입합니다: ["P1"] = new(3, 4) |
| 29 | assignment | 값을 대상에 대입합니다: ["P2"] = new(6, 8) |
| 29 | assignment | 값을 대상에 대입합니다: ["P3"] = new(15, 0) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(3, 4), ["P2"] = new(6, 8), ["P3"] = new(15, 0) } |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(3, 4) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(6, 8) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(15, 0) |
| 30 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys = new HashSet<string>(["P1", "P2", "P3"], StringComparer.Ordinal) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(["P1", "P2", "P3"], StringComparer.Ordinal) |
| 32 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Select(p => p.AppliedLevel).SequenceEqual(new int?[] { 0, 1, 2 })) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p => p.AppliedLevel).SequenceEqual(new int?[] { 0, 1, 2 }) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p => p.AppliedLevel) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p => p.HasAppliedOffset && p.WorkingJudge == "UNMEASURED" && p.WorkingXUm is null && p.OriginalXUm is null)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p => p.HasAppliedOffset && p.WorkingJudge == "UNMEASURED" && p.WorkingXUm is null && p.OriginalXUm is null) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 0 && f.Executed.Count == 0) |
| 37 | await | 비동기 완료를 기다립니다: await Check("missing_active_row_is_not_a_zero_level_measurement", async () => { var (f, c) = await Loaded(); True(c.Snapshot.Points.All(p => !p.HasAppliedOffset && p.AppliedLevel is null)); True(f.Saves == 0); }) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("missing_active_row_is_not_a_zero_level_measurement", async () => { var (f, c) = await Loaded(); True(c.Snapshot.Points.All(p => !p.HasAppliedOffset && p.AppliedLevel is null)); True(f.Saves == 0); }) |
| 39 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 39 | await | 비동기 완료를 기다립니다: await Loaded() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p => !p.HasAppliedOffset && p.AppliedLevel is null)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p => !p.HasAppliedOffset && p.AppliedLevel is null) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 0) |
| 43 | await | 비동기 완료를 기다립니다: await Check("external_new_measurement_sync_is_imported_and_has_provenance", async () => { var (f, c) = await Loaded(); SetIncoming(f, "external-1", 7, DateTimeOffset.UtcNow.AddMinutes(2)); await c.SynchronizeExternalAsync(); var p |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("external_new_measurement_sync_is_imported_and_has_provenance", async () => { var (f, c) = await Loaded(); SetIncoming(f, "external-1", 7, DateTimeOffset.UtcNow.AddMinutes(2)); await c.SynchronizeExternalAsync(); v… |
| 45 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 45 | await | 비동기 완료를 기다립니다: await Loaded() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "external-1", 7, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 47 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 48 | local-declaration | 지역 변수를 선언합니다: var p = c.Snapshot.Points.Single(p => p.Key == "P1"); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: p = c.Snapshot.Points.Single(p => p.Key == "P1") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(p.WorkingXUm!.Value, 7) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.Source == "IMPORTED" && p.CanBeReference && !p.CanCopyAsReference && p.MeasurementSourcePath.EndsWith("external-1.csv", StringComparison.Ordinal)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.MeasurementSourcePath.EndsWith("external-1.csv", StringComparison.Ordinal) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.DisplayedMeasurementOrigin.Contains("FINE", StringComparison.OrdinalIgnoreCase)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.DisplayedMeasurementOrigin.Contains("FINE", StringComparison.OrdinalIgnoreCase) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.SyncPending && f.Saves == 0 && f.Executed.Count == 0) |
| 54 | await | 비동기 완료를 기다립니다: await Check("notification_during_load_is_replayed_after_first_snapshot", async () => { var (f, c) = await Loaded(); SetIncoming(f, "first-captured", 7, DateTimeOffset.UtcNow.AddMinutes(2)); var loads = f.Loads; f.LoadHook = async  |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("notification_during_load_is_replayed_after_first_snapshot", async () => { var (f, c) = await Loaded(); SetIncoming(f, "first-captured", 7, DateTimeOffset.UtcNow.AddMinutes(2)); var loads = f.Loads; f.LoadHook = as… |
| 56 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 56 | await | 비동기 완료를 기다립니다: await Loaded() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "first-captured", 7, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 58 | local-declaration | 지역 변수를 선언합니다: var loads = f.Loads; |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: loads = f.Loads |
| 59 | assignment | 값을 대상에 대입합니다: f.LoadHook = async (_, _) => { f.LoadHook = null; SetIncoming(f, "mid-load-next", 9, DateTimeOffset.UtcNow.AddMinutes(3)); await c.SynchronizeExternalAsync(); } |
| 61 | assignment | 값을 대상에 대입합니다: f.LoadHook = null |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "mid-load-next", 9, DateTimeOffset.UtcNow.AddMinutes(3)) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(3) |
| 63 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 65 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 66 | await | 비동기 완료를 기다립니다: await Until(() => !c.IsBusy && c.Snapshot.Points.Single(p => p.Key == "P1").WorkingXUm == 9) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(() => !c.IsBusy && c.Snapshot.Points.Single(p => p.Key == "P1").WorkingXUm == 9) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads == loads + 2 && !c.Snapshot.SyncPending && f.Saves == 0 && f.Executed.Count == 0) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p => p.Key == "P1").MeasurementSourcePath.EndsWith("mid-load-next.csv", StringComparison.Ordinal)) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1").MeasurementSourcePath.EndsWith("mid-load-next.csv", StringComparison.Ordinal) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 70 | await | 비동기 완료를 기다립니다: await Check("explicit_file_view_is_not_replaced_by_live_sync", async () => { var (f, c) = await Loaded(); f.Source = f.Source with { SourcePath = "selected-archive.csv", ReadOnly = true }; await Do(c, EN_MANUAL_INSPECTION_UI_ACTIO |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("explicit_file_view_is_not_replaced_by_live_sync", async () => { var (f, c) = await Loaded(); f.Source = f.Source with { SourcePath = "selected-archive.csv", ReadOnly = true }; await Do(c, EN_MANUAL_INSPECTION_UI_A… |
| 72 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 72 | await | 비동기 완료를 기다립니다: await Loaded() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 73 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { SourcePath = "selected-archive.csv", ReadOnly = true } |
| 73 | assignment | 값을 대상에 대입합니다: SourcePath = "selected-archive.csv" |
| 73 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 74 | assignment | 값을 대상에 대입합니다: ResultPath = "selected-archive.csv" |
| 74 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile, null, r => r with { ResultPath = "selected-archive.csv" }) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile, null, r => r with { ResultPath = "selected-archive.csv" }) |
| 75 | local-declaration | 지역 변수를 선언합니다: var loads = f.Loads; |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: loads = f.Loads |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "new-live-while-archive", 8, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 77 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads == loads && c.Snapshot.SourcePath == "selected-archive.csv" && !c.Snapshot.IsReadOnly && f.Executed.Count == 0) |
| 80 | await | 비동기 완료를 기다립니다: await Check("cancelled_sync_retries_current_context_without_permanent_readonly_mode", async () => { var (f, c) = await Loaded(); using var cancel = new CancellationTokenSource(); SetIncoming(f, "cancelled-rebuild", 9, DateTimeOffs |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("cancelled_sync_retries_current_context_without_permanent_readonly_mode", async () => { var (f, c) = await Loaded(); using var cancel = new CancellationTokenSource(); SetIncoming(f, "cancelled-rebuild", 9, DateTime… |
| 82 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 82 | await | 비동기 완료를 기다립니다: await Loaded() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 83 | using-declaration | 정리할 자원을 선언합니다: using var cancel = new CancellationTokenSource(); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: cancel = new CancellationTokenSource() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "cancelled-rebuild", 9, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 85 | assignment | 값을 대상에 대입합니다: f.LoadHook = (_, token) => { cancel.Cancel(); token.ThrowIfCancellationRequested(); return Task.CompletedTask; } |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancel.Cancel() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 85 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 86 | await | 비동기 완료를 기다립니다: await Throws(() => c.SynchronizeExternalAsync(cancel.Token)) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => c.SynchronizeExternalAsync(cancel.Token)) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync(cancel.Token) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsReadOnly && c.Snapshot.SyncPending && !c.IsBusy) |
| 88 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 89 | assignment | 값을 대상에 대입합니다: f.LoadHook = null |
| 90 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsReadOnly && !c.Snapshot.SyncPending && f.Executed.Count == 1) |
| 93 | await | 비동기 완료를 기다립니다: await Check("older_external_measurement_does_not_replace_native_raw", async () => { var (f, c) = await Loaded(); var before = c.Snapshot.Points.Single(p => p.Key == "P1"); SetIncoming(f, "external-old", 9, DateTimeOffset.UtcNow.Ad |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("older_external_measurement_does_not_replace_native_raw", async () => { var (f, c) = await Loaded(); var before = c.Snapshot.Points.Single(p => p.Key == "P1"); SetIncoming(f, "external-old", 9, DateTimeOffset.UtcNo… |
| 95 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 95 | await | 비동기 완료를 기다립니다: await Loaded() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 96 | local-declaration | 지역 변수를 선언합니다: var before = c.Snapshot.Points.Single(p => p.Key == "P1"); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: before = c.Snapshot.Points.Single(p => p.Key == "P1") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "external-old", 9, DateTimeOffset.UtcNow.AddYears(-1)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddYears(-1) |
| 98 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 99 | local-declaration | 지역 변수를 선언합니다: var after = c.Snapshot.Points.Single(p => p.Key == "P1"); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: after = c.Snapshot.Points.Single(p => p.Key == "P1") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(after.WorkingXUm == before.WorkingXUm && after.MeasurementToken == before.MeasurementToken && after.Source == before.Source) |
| 102 | await | 비동기 완료를 기다립니다: await Check("same_revision_external_measurement_does_not_authorize_old_candidate", async () => { var (f, c) = await Loaded(); await Prepared(c); var before = c.Snapshot.CandidateRows.Single().FinalXUm; SetIncoming(f, "external-can |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_revision_external_measurement_does_not_authorize_old_candidate", async () => { var (f, c) = await Loaded(); await Prepared(c); var before = c.Snapshot.CandidateRows.Single().FinalXUm; SetIncoming(f, "external… |
| 104 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 104 | await | 비동기 완료를 기다립니다: await Loaded() |
| 104 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.Single() |
| 105 | local-declaration | 지역 변수를 선언합니다: var before = c.Snapshot.CandidateRows.Single().FinalXUm; |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: before = c.Snapshot.CandidateRows.Single().FinalXUm |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "external-candidate", 8, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 107 | local-declaration | 지역 변수를 선언합니다: var loads = f.Loads; |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: loads = f.Loads |
| 108 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.SyncPending && c.Snapshot.CandidateRows.Count == 1 && f.Loads == loads) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.CandidateRows[0].FinalXUm, before) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 0 && f.Executed.Count == 0) |
| 113 | await | 비동기 완료를 기다립니다: await Check("external_revision_sync_colors_every_point_with_fresh_actual_values", async () => { var (f, c) = await Loaded(); f.Source = f.Source with { Context = f.Source.Context with { RevisionId = "EXTERNAL-FINE-REV" }, Values = |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("external_revision_sync_colors_every_point_with_fresh_actual_values", async () => { var (f, c) = await Loaded(); f.Source = f.Source with { Context = f.Source.Context with { RevisionId = "EXTERNAL-FINE-REV" }, Valu… |
| 115 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 115 | await | 비동기 완료를 기다립니다: await Loaded() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 116 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Context = f.Source.Context with { RevisionId = "EXTERNAL-FINE-REV" }, Values = new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(4, -4), ["P2"] = new(6, -6), ["P3"] = new(25, 0) }, AppliedOffsetKey |
| 118 | assignment | 값을 대상에 대입합니다: Context = f.Source.Context with { RevisionId = "EXTERNAL-FINE-REV" } |
| 118 | assignment | 값을 대상에 대입합니다: RevisionId = "EXTERNAL-FINE-REV" |
| 119 | assignment | 값을 대상에 대입합니다: Values = new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(4, -4), ["P2"] = new(6, -6), ["P3"] = new(25, 0) } |
| 119 | assignment | 값을 대상에 대입합니다: ["P1"] = new(4, -4) |
| 119 | assignment | 값을 대상에 대입합니다: ["P2"] = new(6, -6) |
| 119 | assignment | 값을 대상에 대입합니다: ["P3"] = new(25, 0) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(4, -4), ["P2"] = new(6, -6), ["P3"] = new(25, 0) } |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(4, -4) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(6, -6) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(25, 0) |
| 120 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys = new HashSet<string>(["P1", "P2", "P3"], StringComparer.Ordinal) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(["P1", "P2", "P3"], StringComparer.Ordinal) |
| 121 | assignment | 값을 대상에 대입합니다: ObservationFingerprint = "external-offset-revision" |
| 123 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.ActiveRevisionId == "EXTERNAL-FINE-REV") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Select(p => p.AppliedLevel).SequenceEqual(new int?[] { 0, 1, 3 })) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p => p.AppliedLevel).SequenceEqual(new int?[] { 0, 1, 3 }) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p => p.AppliedLevel) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanApply && f.Saves == 0 && f.Executed.Count == 0) |
| 128 | await | 비동기 완료를 기다립니다: await Check("external_sync_keeps_incomplete_and_does_not_reload_backend", async () => { var (f, c) = await Loaded(); f.FailKey = "P2"; await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"])); var loads  |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("external_sync_keeps_incomplete_and_does_not_reload_backend", async () => { var (f, c) = await Loaded(); f.FailKey = "P2"; await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"])); var lo… |
| 130 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 130 | assignment | 값을 대상에 대입합니다: f.FailKey = "P2" |
| 130 | await | 비동기 완료를 기다립니다: await Loaded() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 131 | await | 비동기 완료를 기다립니다: await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"])) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"])) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 132 | local-declaration | 지역 변수를 선언합니다: var loads = f.Loads; |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: loads = f.Loads |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "external-pending", 8, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 134 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.SyncPending && c.Snapshot.HasIncomplete && c.Snapshot.CompletedCount == 1 && c.Snapshot.RemainingCount == 1 && f.Loads == loads) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanApply && f.Saves == 0) |
| 138 | await | 비동기 완료를 기다립니다: await Check("external_sync_during_busy_does_not_reenter_load_or_clear_remaining", async () => { var (f, c) = await Loaded(); f.Hold = true; var running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]); await f.Ent |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("external_sync_during_busy_does_not_reenter_load_or_clear_remaining", async () => { var (f, c) = await Loaded(); f.Hold = true; var running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]); await f… |
| 140 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 140 | assignment | 값을 대상에 대입합니다: f.Hold = true |
| 140 | await | 비동기 완료를 기다립니다: await Loaded() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 141 | local-declaration | 지역 변수를 선언합니다: var running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]); |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 142 | await | 비동기 완료를 기다립니다: await f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 143 | local-declaration | 지역 변수를 선언합니다: var loads = f.Loads; |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: loads = f.Loads |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "external-busy", 9, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 145 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy && c.Snapshot.SyncPending && f.Loads == loads) |
| 147 | await | 비동기 완료를 기다립니다: await f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.RequestStop() |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 148 | await | 비동기 완료를 기다립니다: await running |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy && c.Snapshot.HasIncomplete && f.Saves == 0) |
| 151 | await | 비동기 완료를 기다립니다: await Check("external_revision_with_candidate_preserves_work_and_blocks_stale_write", async () => { var (f, c) = await Loaded(); await Prepared(c); f.Stale = true; f.Source = f.Source with { Context = f.Source.Context with { Revis |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("external_revision_with_candidate_preserves_work_and_blocks_stale_write", async () => { var (f, c) = await Loaded(); await Prepared(c); f.Stale = true; f.Source = f.Source with { Context = f.Source.Context with { R… |
| 153 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 153 | await | 비동기 완료를 기다립니다: await Loaded() |
| 153 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 154 | assignment | 값을 대상에 대입합니다: f.Stale = true |
| 155 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Context = f.Source.Context with { RevisionId = "FOREIGN-REV" }, ObservationFingerprint = "foreign-revision-during-candidate" } |
| 155 | assignment | 값을 대상에 대입합니다: Context = f.Source.Context with { RevisionId = "FOREIGN-REV" } |
| 155 | assignment | 값을 대상에 대입합니다: RevisionId = "FOREIGN-REV" |
| 155 | assignment | 값을 대상에 대입합니다: ObservationFingerprint = "foreign-revision-during-candidate" |
| 156 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.SyncPending && c.Snapshot.CandidateRows.Count == 1) |
| 158 | await | 비동기 완료를 기다립니다: await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 0 && c.Snapshot.ActiveRevisionId == "FOREIGN-REV" && c.Snapshot.CandidateRows.Count==0) |
| 161 | await | 비동기 완료를 기다립니다: await Check("applied_candidate_does_not_permanently_block_external_refresh", async () => { var (f, c) = await Loaded(); await Prepared(c); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply); SetIncoming(f, "after-apply", 9, DateTim |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("applied_candidate_does_not_permanently_block_external_refresh", async () => { var (f, c) = await Loaded(); await Prepared(c); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply); SetIncoming(f, "after-apply", 9, Dat… |
| 163 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 163 | await | 비동기 완료를 기다립니다: await Loaded() |
| 163 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 163 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "after-apply", 9, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 165 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.SyncPending && c.Snapshot.ActiveRevisionId == "REV-1" && c.Snapshot.Points.Single(p => p.Key == "P1").Source == "IMPORTED") |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 1) |
| 169 | await | 비동기 완료를 기다립니다: await Check("level_change_recolors_offsets_and_preserves_original_measurement", async () => { var (f, c) = Fixture(); f.Source = f.Source with { Values = new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(3, 4), ["P2"] = new( |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("level_change_recolors_offsets_and_preserves_original_measurement", async () => { var (f, c) = Fixture(); f.Source = f.Source with { Values = new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(3, 4), ["P2"] = … |
| 171 | assignment | 값을 대상에 대입합니다: var (f, c) = Fixture() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 172 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Values = new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(3, 4), ["P2"] = new(6, 8), ["P3"] = new(0, 0) }, AppliedOffsetKeys = new HashSet<string>(["P1", "P2", "P3"]) } |
| 172 | assignment | 값을 대상에 대입합니다: Values = new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(3, 4), ["P2"] = new(6, 8), ["P3"] = new(0, 0) } |
| 172 | assignment | 값을 대상에 대입합니다: ["P1"] = new(3, 4) |
| 172 | assignment | 값을 대상에 대입합니다: ["P2"] = new(6, 8) |
| 172 | assignment | 값을 대상에 대입합니다: ["P3"] = new(0, 0) |
| 172 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys = new HashSet<string>(["P1", "P2", "P3"]) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(3, 4), ["P2"] = new(6, 8), ["P3"] = new(0, 0) } |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(3, 4) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(6, 8) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(["P1", "P2", "P3"]) |
| 173 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p => p.MeasurementToken).ToArray() |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p => p.MeasurementToken) |
| 174 | local-declaration | 지역 변수를 선언합니다: var raw = c.Snapshot.Points.Select(p => p.MeasurementToken).ToArray(); |
| 174 | variable-initializer | 변수의 초기값을 지정합니다: raw = c.Snapshot.Points.Select(p => p.MeasurementToken).ToArray() |
| 175 | assignment | 값을 대상에 대입합니다: LevelMetric = "RADIAL" |
| 175 | assignment | 값을 대상에 대입합니다: LevelBoundsUm = [4, 9, 20] |
| 175 | assignment | 값을 대상에 대입합니다: LevelNames = ["A", "B", "C", "D"] |
| 175 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels, null, r => r with { LevelMetric = "RADIAL", LevelBoundsUm = [4, 9, 20], LevelNames = ["A", "B", "C", "D"] }) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels, null, r => r with { LevelMetric = "RADIAL", LevelBoundsUm = [4, 9, 20], LevelNames = ["A", "B", "C", "D"] }) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Select(p => p.AppliedLevel).SequenceEqual(new int?[] { 1, 2, 0 })) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p => p.AppliedLevel).SequenceEqual(new int?[] { 1, 2, 0 }) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p => p.AppliedLevel) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Select(p => p.MeasurementToken).SequenceEqual(raw) && f.Saves == 0) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p => p.MeasurementToken).SequenceEqual(raw) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p => p.MeasurementToken) |
| 179 | await | 비동기 완료를 기다립니다: await Check("representative_copy_colors_target_cells_only_after_actual_apply", async () => { var (f, c) = Fixture(); f.Source = f.Source with { Points = f.Source.Points.Select(p => p.Key == "P1" ? p with { ErrorXUm = 12, OriginalM |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("representative_copy_colors_target_cells_only_after_actual_apply", async () => { var (f, c) = Fixture(); f.Source = f.Source with { Points = f.Source.Points.Select(p => p.Key == "P1" ? p with { ErrorXUm = 12, Origi… |
| 181 | assignment | 값을 대상에 대입합니다: var (f, c) = Fixture() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 182 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Points = f.Source.Points.Select(p => p.Key == "P1" ? p with { ErrorXUm = 12, OriginalMeasurement = p.OriginalMeasurement! with { ErrorXUm = 12 } } : p with { CellNo = p.CellNo + p.ShotNo, HeadNo = p.Shot |
| 184 | assignment | 값을 대상에 대입합니다: Points = f.Source.Points.Select(p => p.Key == "P1" ? p with { ErrorXUm = 12, OriginalMeasurement = p.OriginalMeasurement! with { ErrorXUm = 12 } } : p with { CellNo = p.CellNo + p.ShotNo, HeadNo = p.ShotNo == 2 ? 8 : 2 }).ToArray( |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p => p.Key == "P1" ? p with { ErrorXUm = 12, OriginalMeasurement = p.OriginalMeasurement! with { ErrorXUm = 12 } } : p with { CellNo = p.CellNo + p.ShotNo, HeadNo = p.ShotNo == 2 ? 8 : 2 }).ToArray… |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p => p.Key == "P1" ? p with { ErrorXUm = 12, OriginalMeasurement = p.OriginalMeasurement! with { ErrorXUm = 12 } } : p with { CellNo = p.CellNo + p.ShotNo, HeadNo = p.ShotNo == 2 ? 8 : 2 }) |
| 184 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == "P1" ? p with { ErrorXUm = 12, OriginalMeasurement = p.OriginalMeasurement! with { ErrorXUm = 12 } } : p with { CellNo = p.CellNo + p.ShotNo, HeadNo = p.ShotNo == 2 ? 8 : 2 } |
| 185 | assignment | 값을 대상에 대입합니다: ErrorXUm = 12 |
| 185 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = p.OriginalMeasurement! with { ErrorXUm = 12 } |
| 185 | assignment | 값을 대상에 대입합니다: ErrorXUm = 12 |
| 186 | assignment | 값을 대상에 대입합니다: CellNo = p.CellNo + p.ShotNo |
| 186 | assignment | 값을 대상에 대입합니다: HeadNo = p.ShotNo == 2 ? 8 : 2 |
| 186 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.ShotNo == 2 ? 8 : 2 |
| 188 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 189 | assignment | 값을 대상에 대입합니다: ReferenceKey = "P1" |
| 189 | assignment | 값을 대상에 대입합니다: Reason = "Cross Cell representative" |
| 189 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, ["P2", "P3"], r => r with { ReferenceKey = "P1", Reason = "Cross Cell representative" }) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, ["P2", "P3"], r => r with { ReferenceKey = "P1", Reason = "Cross Cell representative" }) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Where(p => p.Key != "P1").All(p => p.WorkingXUm == 12)) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p => p.Key != "P1").All(p => p.WorkingXUm == 12) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p => p.Key != "P1") |
| 191 | assignment | 값을 대상에 대입합니다: CurrentCellNo=cell |
| 191 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=cell}) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=cell}) |
| 191 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in new[]{3,4}) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Where(p => p.Key != "P1").All(p => p.BaseXUm == 12 && p.AppliedLevel == 2 && p.HasAppliedOffset && p.OriginalXUm == 1)) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p => p.Key != "P1").All(p => p.BaseXUm == 12 && p.AppliedLevel == 2 && p.HasAppliedOffset && p.OriginalXUm == 1) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p => p.Key != "P1") |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.Points.Single(p => p.Key == "P1").HasAppliedOffset && f.Saves == 2) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 195 | await | 비동기 완료를 기다립니다: await Check("import_merge_preserves_native_when_own_saved_values_are_identical", async () => { var (engine, points) = EngineFixture(); var old = points[0]; var incoming = Import(old, 3, DateTimeOffset.UtcNow.AddMinutes(1)); True(e |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("import_merge_preserves_native_when_own_saved_values_are_identical", async () => { var (engine, points) = EngineFixture(); var old = points[0]; var incoming = Import(old, 3, DateTimeOffset.UtcNow.AddMinutes(1)); Tr… |
| 197 | assignment | 값을 대상에 대입합니다: var (engine, points) = EngineFixture() |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EngineFixture() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Import(old, 3, DateTimeOffset.UtcNow.AddMinutes(1)) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 198 | local-declaration | 지역 변수를 선언합니다: var old = points[0]; |
| 198 | local-declaration | 지역 변수를 선언합니다: var incoming = Import(old, 3, DateTimeOffset.UtcNow.AddMinutes(1)); |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: old = points[0] |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: incoming = Import(old, 3, DateTimeOffset.UtcNow.AddMinutes(1)) |
| 199 | assignment | 값을 대상에 대입합니다: [old.Key] = incoming.OriginalMeasurement!.MeasuredAt |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.MergeImportedObservations([incoming], new Dictionary<string, DateTimeOffset> { [old.Key] = incoming.OriginalMeasurement!.MeasuredAt }) == 0) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.MergeImportedObservations([incoming], new Dictionary<string, DateTimeOffset> { [old.Key] = incoming.OriginalMeasurement!.MeasuredAt }) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, DateTimeOffset> { [old.Key] = incoming.OriginalMeasurement!.MeasuredAt } |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.GetPoint(old.Key).Source == "MEASURED" && engine.GetPoint(old.Key).OriginalMeasurement!.RawToken == old.OriginalMeasurement!.RawToken) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(old.Key) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(old.Key) |
| 201 | await | 비동기 완료를 기다립니다: await Task.CompletedTask |
| 203 | await | 비동기 완료를 기다립니다: await Check("import_merge_newer_value_invalidates_candidate_and_keeps_ledger", async () => { var (engine, points) = EngineFixture(); engine.SeedConsumedMeasurements([new(points[0].Key, "HISTORICAL-RAW")]); engine.BuildDirectCandid |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("import_merge_newer_value_invalidates_candidate_and_keeps_ledger", async () => { var (engine, points) = EngineFixture(); engine.SeedConsumedMeasurements([new(points[0].Key, "HISTORICAL-RAW")]); engine.BuildDirectCa… |
| 205 | assignment | 값을 대상에 대입합니다: var (engine, points) = EngineFixture() |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EngineFixture() |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.SeedConsumedMeasurements([new(points[0].Key, "HISTORICAL-RAW")]) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points[0].Key, "HISTORICAL-RAW") |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildDirectCandidate([points[1].Key]) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.ValidateCandidate(false).Ok) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ValidateCandidate(false) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 208 | local-declaration | 지역 변수를 선언합니다: var incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)); |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) |
| 209 | assignment | 값을 대상에 대입합니다: [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.MergeImportedObservations([incoming], new Dictionary<string, DateTimeOffset> { [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt }) == 1) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.MergeImportedObservations([incoming], new Dictionary<string, DateTimeOffset> { [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt }) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, DateTimeOffset> { [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt } |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.WasConsumed(points[0].Key, "HISTORICAL-RAW") && engine.GetPoint(points[0].Key).Source == "IMPORTED") |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.WasConsumed(points[0].Key, "HISTORICAL-RAW") |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(points[0].Key) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.Candidate is { State: EN_MANUAL_CANDIDATE_STATE.Draft, Validation: null } && engine.History.Any(h => h.Key == points[0].Key && h.Kind == "EXTERNAL_OBSERVATION")) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.History.Any(h => h.Key == points[0].Key && h.Kind == "EXTERNAL_OBSERVATION") |
| 213 | await | 비동기 완료를 기다립니다: await Task.CompletedTask |
| 215 | await | 비동기 완료를 기다립니다: await Check("import_merge_rejects_wrong_geometry_or_run_before_mutation", async () => { var (engine, points) = EngineFixture(); var incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)); var times = new Dictionary<s |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("import_merge_rejects_wrong_geometry_or_run_before_mutation", async () => { var (engine, points) = EngineFixture(); var incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)); var times = new Dictiona… |
| 217 | assignment | 값을 대상에 대입합니다: var (engine, points) = EngineFixture() |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EngineFixture() |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 218 | local-declaration | 지역 변수를 선언합니다: var incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)); |
| 218 | variable-initializer | 변수의 초기값을 지정합니다: incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) |
| 219 | assignment | 값을 대상에 대입합니다: [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, DateTimeOffset> { [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt } |
| 219 | local-declaration | 지역 변수를 선언합니다: var times = new Dictionary<string, DateTimeOffset> { [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt }; |
| 219 | variable-initializer | 변수의 초기값을 지정합니다: times = new Dictionary<string, DateTimeOffset> { [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt } |
| 220 | assignment | 값을 대상에 대입합니다: XMm = incoming.XMm + 1 |
| 220 | await | 비동기 완료를 기다립니다: await Throws(() => Task.Run(() => engine.MergeImportedObservations([incoming with { XMm = incoming.XMm + 1 }], times))) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Task.Run(() => engine.MergeImportedObservations([incoming with { XMm = incoming.XMm + 1 }], times))) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => engine.MergeImportedObservations([incoming with { XMm = incoming.XMm + 1 }], times)) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.MergeImportedObservations([incoming with { XMm = incoming.XMm + 1 }], times) |
| 221 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = incoming.OriginalMeasurement! with { RunId = "WRONG-RUN" } |
| 221 | assignment | 값을 대상에 대입합니다: RunId = "WRONG-RUN" |
| 221 | await | 비동기 완료를 기다립니다: await Throws(() => Task.Run(() => engine.MergeImportedObservations([incoming with { OriginalMeasurement = incoming.OriginalMeasurement! with { RunId = "WRONG-RUN" } }], times))) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Task.Run(() => engine.MergeImportedObservations([incoming with { OriginalMeasurement = incoming.OriginalMeasurement! with { RunId = "WRONG-RUN" } }], times))) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => engine.MergeImportedObservations([incoming with { OriginalMeasurement = incoming.OriginalMeasurement! with { RunId = "WRONG-RUN" } }], times)) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.MergeImportedObservations([incoming with { OriginalMeasurement = incoming.OriginalMeasurement! with { RunId = "WRONG-RUN" } }], times) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.GetPoint(points[0].Key) == points[0]) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(points[0].Key) |
| 224 | await | 비동기 완료를 기다립니다: await Check("import_merge_edited_value_does_not_invent_original_or_direct_anchor", async () => { var (engine, points) = EngineFixture(); var incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) with { OriginalMeasu |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("import_merge_edited_value_does_not_invent_original_or_direct_anchor", async () => { var (engine, points) = EngineFixture(); var incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) with { OriginalM… |
| 226 | assignment | 값을 대상에 대입합니다: var (engine, points) = EngineFixture() |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EngineFixture() |
| 227 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = null |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 227 | local-declaration | 지역 변수를 선언합니다: var incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) with { OriginalMeasurement = null }; |
| 227 | variable-initializer | 변수의 초기값을 지정합니다: incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) with { OriginalMeasurement = null } |
| 228 | assignment | 값을 대상에 대입합니다: [incoming.Key] = DateTimeOffset.UtcNow.AddMinutes(1) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.MergeImportedObservations([incoming], new Dictionary<string, DateTimeOffset> { [incoming.Key] = DateTimeOffset.UtcNow.AddMinutes(1) }) == 1) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.MergeImportedObservations([incoming], new Dictionary<string, DateTimeOffset> { [incoming.Key] = DateTimeOffset.UtcNow.AddMinutes(1) }) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, DateTimeOffset> { [incoming.Key] = DateTimeOffset.UtcNow.AddMinutes(1) } |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(points[0].Key) |
| 229 | local-declaration | 지역 변수를 선언합니다: var result = engine.GetPoint(points[0].Key); |
| 229 | variable-initializer | 변수의 초기값을 지정합니다: result = engine.GetPoint(points[0].Key) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result.OriginalMeasurement is null && !result.IsDirectMeasurement && result.ErrorXUm == 9) |
| 231 | await | 비동기 완료를 기다립니다: await Throws(() => Task.Run(() => engine.PreviewReferenceCopy(result.Key, [points[1].Key]))) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Task.Run(() => engine.PreviewReferenceCopy(result.Key, [points[1].Key]))) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => engine.PreviewReferenceCopy(result.Key, [points[1].Key])) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewReferenceCopy(result.Key, [points[1].Key]) |
| 233 | await | 비동기 완료를 기다립니다: await Check("edited_observation_timestamp_blocks_older_values_after_session_restore", async () => { var (engine, points) = EngineFixture(); var now = DateTimeOffset.UtcNow.AddMinutes(1); var edited = Import(points[0], 12, now) wit |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("edited_observation_timestamp_blocks_older_values_after_session_restore", async () => { var (engine, points) = EngineFixture(); var now = DateTimeOffset.UtcNow.AddMinutes(1); var edited = Import(points[0], 12, now)… |
| 235 | assignment | 값을 대상에 대입합니다: var (engine, points) = EngineFixture() |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EngineFixture() |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 236 | local-declaration | 지역 변수를 선언합니다: var now = DateTimeOffset.UtcNow.AddMinutes(1); |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: now = DateTimeOffset.UtcNow.AddMinutes(1) |
| 237 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = null |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Import(points[0], 12, now) |
| 237 | local-declaration | 지역 변수를 선언합니다: var edited = Import(points[0], 12, now) with { OriginalMeasurement = null }; |
| 237 | variable-initializer | 변수의 초기값을 지정합니다: edited = Import(points[0], 12, now) with { OriginalMeasurement = null } |
| 238 | assignment | 값을 대상에 대입합니다: [edited.Key] = now |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.MergeImportedObservations([edited], new Dictionary<string, DateTimeOffset> { [edited.Key] = now }) == 1) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.MergeImportedObservations([edited], new Dictionary<string, DateTimeOffset> { [edited.Key] = now }) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, DateTimeOffset> { [edited.Key] = now } |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.GetPoint(edited.Key).ExternalObservedAt == now && engine.GetPoint(edited.Key).OriginalMeasurement is null) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(edited.Key) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(edited.Key) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.CaptureSession() |
| 240 | local-declaration | 지역 변수를 선언합니다: var session = engine.CaptureSession(); |
| 240 | variable-initializer | 변수의 초기값을 지정합니다: session = engine.CaptureSession() |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 241 | local-declaration | 지역 변수를 선언합니다: var restored = new CManualInspectionWorkspace(); |
| 241 | variable-initializer | 변수의 초기값을 지정합니다: restored = new CManualInspectionWorkspace() |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(session, session.Context, points, session.ActiveValuesByPointKey, (_, _, _) => new(true, "synthetic field")) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(true, "synthetic field") |
| 243 | assignment | 값을 대상에 대입합니다: ErrorXUm = 9 |
| 243 | local-declaration | 지역 변수를 선언합니다: var older = edited with { ErrorXUm = 9 }; |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: older = edited with { ErrorXUm = 9 } |
| 244 | assignment | 값을 대상에 대입합니다: [older.Key] = now.AddSeconds(-1) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.MergeImportedObservations([older], new Dictionary<string, DateTimeOffset> { [older.Key] = now.AddSeconds(-1) }) == 0) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.MergeImportedObservations([older], new Dictionary<string, DateTimeOffset> { [older.Key] = now.AddSeconds(-1) }) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, DateTimeOffset> { [older.Key] = now.AddSeconds(-1) } |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: now.AddSeconds(-1) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(edited.Key) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(edited.Key) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.GetPoint(edited.Key).ErrorXUm == 12 && restored.GetPoint(edited.Key).OriginalMeasurement is null && restored.GetPoint(edited.Key).ExternalObservedAt == now) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(edited.Key) |
| 247 | await | 비동기 완료를 기다립니다: await Task.CompletedTask |
| 249 | await | 비동기 완료를 기다립니다: await Check("import_merge_does_not_erase_incomplete_operation", async () => { var (engine, points) = EngineFixture(); var op = engine.BeginOperation(engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [points[0].Key]));  |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("import_merge_does_not_erase_incomplete_operation", async () => { var (engine, points) = EngineFixture(); var op = engine.BeginOperation(engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [points[0].Key]… |
| 251 | assignment | 값을 대상에 대입합니다: var (engine, points) = EngineFixture() |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EngineFixture() |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BeginOperation(engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [points[0].Key])) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [points[0].Key]) |
| 252 | local-declaration | 지역 변수를 선언합니다: var op = engine.BeginOperation(engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [points[0].Key])); |
| 252 | variable-initializer | 변수의 초기값을 지정합니다: op = engine.BeginOperation(engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [points[0].Key])) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.CompleteOperation(op.Id, EN_MANUAL_OPERATION_STATE.Stopped, "synthetic stop") |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 254 | local-declaration | 지역 변수를 선언합니다: var incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)); |
| 254 | variable-initializer | 변수의 초기값을 지정합니다: incoming = Import(points[0], 9, DateTimeOffset.UtcNow.AddMinutes(1)) |
| 255 | assignment | 값을 대상에 대입합니다: [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.MergeImportedObservations([incoming], new Dictionary<string, DateTimeOffset> { [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt }) == 0) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.MergeImportedObservations([incoming], new Dictionary<string, DateTimeOffset> { [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt }) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, DateTimeOffset> { [incoming.Key] = incoming.OriginalMeasurement!.MeasuredAt } |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.HasIncompleteMeasurements && engine.Operation!.RemainingKeys.SequenceEqual([points[0].Key]) && engine.GetPoint(points[0].Key) == points[0]) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Operation!.RemainingKeys.SequenceEqual([points[0].Key]) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(points[0].Key) |
| 257 | await | 비동기 완료를 기다립니다: await Task.CompletedTask |
| 259 | await | 비동기 완료를 기다립니다: await Check("file_monitor_coalesces_csv_updates_and_ignores_unrelated_files", async () => { var directory = Path.Combine(Root, Guid.NewGuid().ToString("N")); Directory.CreateDirectory(directory); var count = 0; using var monitor = |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_monitor_coalesces_csv_updates_and_ignores_unrelated_files", async () => { var directory = Path.Combine(Root, Guid.NewGuid().ToString("N")); Directory.CreateDirectory(directory); var count = 0; using var monit… |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Root, Guid.NewGuid().ToString("N")) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 261 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(Root, Guid.NewGuid().ToString("N")); |
| 261 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(Root, Guid.NewGuid().ToString("N")) |
| 262 | local-declaration | 지역 변수를 선언합니다: var count = 0; |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: count = 0 |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUpdateMonitor([directory], () => Interlocked.Increment(ref count), TimeSpan.FromMilliseconds(100)) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref count) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(100) |
| 263 | using-declaration | 정리할 자원을 선언합니다: using var monitor = new CManualInspectionUpdateMonitor([directory], () => Interlocked.Increment(ref count), TimeSpan.FromMilliseconds(100)); |
| 263 | variable-initializer | 변수의 초기값을 지정합니다: monitor = new CManualInspectionUpdateMonitor([directory], () => Interlocked.Increment(ref count), TimeSpan.FromMilliseconds(100)) |
| 264 | await | 비동기 완료를 기다립니다: await Task.Delay(250) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(directory, "unrelated.txt"), "no CSV") |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "unrelated.txt") |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(250) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(count == 0) |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "result.csv") |
| 265 | local-declaration | 지역 변수를 선언합니다: var csv = Path.Combine(directory, "result.csv"); |
| 265 | variable-initializer | 변수의 초기값을 지정합니다: csv = Path.Combine(directory, "result.csv") |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(csv, "synthetic " + i) |
| 266 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < 20; i++) |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 267 | await | 비동기 완료를 기다립니다: await Until(() => Volatile.Read(ref count) > 0) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(() => Volatile.Read(ref count) > 0) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref count) |
| 268 | await | 비동기 완료를 기다립니다: await Task.Delay(250) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(250) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(count < 20) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref count) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Move(csv, Path.Combine(directory, "renamed.csv")) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "renamed.csv") |
| 269 | local-declaration | 지역 변수를 선언합니다: var before = Volatile.Read(ref count); |
| 269 | variable-initializer | 변수의 초기값을 지정합니다: before = Volatile.Read(ref count) |
| 270 | await | 비동기 완료를 기다립니다: await Until(() => Volatile.Read(ref count) > before) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(() => Volatile.Read(ref count) > before) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref count) |
| 271 | assignment | 값을 대상에 대입합니다: before = Volatile.Read(ref count) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref count) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Delete(Path.Combine(directory, "renamed.csv")) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "renamed.csv") |
| 272 | await | 비동기 완료를 기다립니다: await Until(() => Volatile.Read(ref count) > before) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(() => Volatile.Read(ref count) > before) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref count) |
| 274 | await | 비동기 완료를 기다립니다: await Check("file_monitor_handles_initially_missing_root_and_disposal", async () => { var ancestor = Path.Combine(Root, Guid.NewGuid().ToString("N")); Directory.CreateDirectory(ancestor); var directory = Path.Combine(ancestor, "Re |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_monitor_handles_initially_missing_root_and_disposal", async () => { var ancestor = Path.Combine(Root, Guid.NewGuid().ToString("N")); Directory.CreateDirectory(ancestor); var directory = Path.Combine(ancestor,… |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Root, Guid.NewGuid().ToString("N")) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(ancestor) |
| 276 | local-declaration | 지역 변수를 선언합니다: var ancestor = Path.Combine(Root, Guid.NewGuid().ToString("N")); |
| 276 | variable-initializer | 변수의 초기값을 지정합니다: ancestor = Path.Combine(Root, Guid.NewGuid().ToString("N")) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(ancestor, "Review") |
| 277 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(ancestor, "Review"); |
| 277 | local-declaration | 지역 변수를 선언합니다: var count = 0; |
| 277 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(ancestor, "Review") |
| 277 | variable-initializer | 변수의 초기값을 지정합니다: count = 0 |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUpdateMonitor([directory], () => Interlocked.Increment(ref count), TimeSpan.FromMilliseconds(100)) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref count) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(100) |
| 278 | local-declaration | 지역 변수를 선언합니다: var monitor = new CManualInspectionUpdateMonitor([directory], () => Interlocked.Increment(ref count), TimeSpan.FromMilliseconds(100)); |
| 278 | variable-initializer | 변수의 초기값을 지정합니다: monitor = new CManualInspectionUpdateMonitor([directory], () => Interlocked.Increment(ref count), TimeSpan.FromMilliseconds(100)) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(directory, "new.csv"), "synthetic") |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "new.csv") |
| 280 | await | 비동기 완료를 기다립니다: await Until(() => Volatile.Read(ref count) > 0) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(() => Volatile.Read(ref count) > 0) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref count) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.Dispose() |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref count) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(directory, "after-dispose.csv"), "synthetic") |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "after-dispose.csv") |
| 281 | local-declaration | 지역 변수를 선언합니다: var before = Volatile.Read(ref count); |
| 281 | variable-initializer | 변수의 초기값을 지정합니다: before = Volatile.Read(ref count) |
| 282 | await | 비동기 완료를 기다립니다: await Task.Delay(250) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(250) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(count == before) |
| 284 | await | 비동기 완료를 기다립니다: await Check("file_monitor_observes_whole_result_directory_moves", async () => { var ancestor = Path.Combine(Root, Guid.NewGuid().ToString("N")); Directory.CreateDirectory(ancestor); var incoming = Path.Combine(ancestor, "incoming" |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_monitor_observes_whole_result_directory_moves", async () => { var ancestor = Path.Combine(Root, Guid.NewGuid().ToString("N")); Directory.CreateDirectory(ancestor); var incoming = Path.Combine(ancestor, "incom… |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Root, Guid.NewGuid().ToString("N")) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(ancestor) |
| 286 | local-declaration | 지역 변수를 선언합니다: var ancestor = Path.Combine(Root, Guid.NewGuid().ToString("N")); |
| 286 | variable-initializer | 변수의 초기값을 지정합니다: ancestor = Path.Combine(Root, Guid.NewGuid().ToString("N")) |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(ancestor, "incoming") |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(incoming) |
| 287 | local-declaration | 지역 변수를 선언합니다: var incoming = Path.Combine(ancestor, "incoming"); |
| 287 | variable-initializer | 변수의 초기값을 지정합니다: incoming = Path.Combine(ancestor, "incoming") |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(incoming, "result.csv"), "synthetic") |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(incoming, "result.csv") |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(ancestor, "Review") |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(review) |
| 289 | local-declaration | 지역 변수를 선언합니다: var review = Path.Combine(ancestor, "Review"); |
| 289 | variable-initializer | 변수의 초기값을 지정합니다: review = Path.Combine(ancestor, "Review") |
| 290 | local-declaration | 지역 변수를 선언합니다: var count = 0; |
| 290 | variable-initializer | 변수의 초기값을 지정합니다: count = 0 |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUpdateMonitor([review], () => Interlocked.Increment(ref count), TimeSpan.FromMilliseconds(100)) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref count) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(100) |
| 291 | using-declaration | 정리할 자원을 선언합니다: using var monitor = new CManualInspectionUpdateMonitor([review], () => Interlocked.Increment(ref count), TimeSpan.FromMilliseconds(100)); |
| 291 | variable-initializer | 변수의 초기값을 지정합니다: monitor = new CManualInspectionUpdateMonitor([review], () => Interlocked.Increment(ref count), TimeSpan.FromMilliseconds(100)) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(review, "ImportedBatch") |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Move(incoming, target) |
| 292 | local-declaration | 지역 변수를 선언합니다: var target = Path.Combine(review, "ImportedBatch"); |
| 292 | variable-initializer | 변수의 초기값을 지정합니다: target = Path.Combine(review, "ImportedBatch") |
| 293 | await | 비동기 완료를 기다립니다: await Until(() => Volatile.Read(ref count) > 0) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(() => Volatile.Read(ref count) > 0) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref count) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref count) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Move(target, Path.Combine(ancestor, "archived")) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(ancestor, "archived") |
| 294 | local-declaration | 지역 변수를 선언합니다: var before = Volatile.Read(ref count); |
| 294 | variable-initializer | 변수의 초기값을 지정합니다: before = Volatile.Read(ref count) |
| 295 | await | 비동기 완료를 기다립니다: await Until(() => Volatile.Read(ref count) > before) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(() => Volatile.Read(ref count) > before) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref count) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSynchronizationChecks"]
 N0["L13 foreach"]
 M -->|포함| N0
 N1["L191 foreach"]
 M -->|포함| N1
 N2["L266 for"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIncoming` · L332–343

[tests/ManualInspection/ControllerHarness/SyncCases.cs:332–343](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/SyncCases.cs#L332-L343)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.SetIncoming(Program.FakeBackend, string, double, System.DateTimeOffset) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/SyncCases.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.FakeBackend | None | False /  |
| identity | string | None | False /  |
| x | double | None | False /  |
| observedAt | System.DateTimeOffset | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 334 | f.Source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 335 | new ST_MANUAL_MEASUREMENT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 339 | f.Source.Points.Select(p => p.Key == point.Key ? p with { Source = "IMPORTED", Judge = "OK", ErrorXUm = x, ErrorYUm = -1, OriginalMeasurement = raw, MeasurementVersion = 0 } : p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 339 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 340 | new Dictionary<string, CManualInspectionImportedResult> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary() |
| 340 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Single(p => p.Key == "P1") |
| 334 | local-declaration | 지역 변수를 선언합니다: var point = f.Source.Points.Single(p => p.Key == "P1"); |
| 334 | variable-initializer | 변수의 초기값을 지정합니다: point = f.Source.Points.Single(p => p.Key == "P1") |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MEASUREMENT("OK", x, -1, "IMPORTED-" + identity, f.Source.Context.RecipeId, f.Source.Context.RunId, f.Source.Context.CoordinateSignature) { MeasuredAt = observedAt, RawData = "Imported synthetic " + identit… |
| 335 | local-declaration | 지역 변수를 선언합니다: var raw = new ST_MANUAL_MEASUREMENT("OK", x, -1, "IMPORTED-" + identity, f.Source.Context.RecipeId, f.Source.Context.RunId, f.Source.Context.CoordinateSignature) { MeasuredAt = observedAt, RawData = "Imported synthetic " + identit |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: raw = new ST_MANUAL_MEASUREMENT("OK", x, -1, "IMPORTED-" + identity, f.Source.Context.RecipeId, f.Source.Context.RunId, f.Source.Context.CoordinateSignature) { MeasuredAt = observedAt, RawData = "Imported synthetic " + identity } |
| 336 | assignment | 값을 대상에 대입합니다: MeasuredAt = observedAt |
| 336 | assignment | 값을 대상에 대입합니다: RawData = "Imported synthetic " + identity |
| 337 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Points = f.Source.Points.Select(p => p.Key == point.Key ? p with { Source = "IMPORTED", Judge = "OK", ErrorXUm = x, ErrorYUm = -1, OriginalMeasurement = raw, MeasurementVersion = 0 } : p).ToArray(), Impo |
| 339 | assignment | 값을 대상에 대입합니다: Points = f.Source.Points.Select(p => p.Key == point.Key ? p with { Source = "IMPORTED", Judge = "OK", ErrorXUm = x, ErrorYUm = -1, OriginalMeasurement = raw, MeasurementVersion = 0 } : p).ToArray() |
| 339 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 339 | assignment | 값을 대상에 대입합니다: Judge = "OK" |
| 339 | assignment | 값을 대상에 대입합니다: ErrorXUm = x |
| 339 | assignment | 값을 대상에 대입합니다: ErrorYUm = -1 |
| 339 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = raw |
| 339 | assignment | 값을 대상에 대입합니다: MeasurementVersion = 0 |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p => p.Key == point.Key ? p with { Source = "IMPORTED", Judge = "OK", ErrorXUm = x, ErrorYUm = -1, OriginalMeasurement = raw, MeasurementVersion = 0 } : p).ToArray() |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p => p.Key == point.Key ? p with { Source = "IMPORTED", Judge = "OK", ErrorXUm = x, ErrorYUm = -1, OriginalMeasurement = raw, MeasurementVersion = 0 } : p) |
| 339 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == point.Key ? p with { Source = "IMPORTED", Judge = "OK", ErrorXUm = x, ErrorYUm = -1, OriginalMeasurement = raw, MeasurementVersion = 0 } : p |
| 340 | assignment | 값을 대상에 대입합니다: ImportedResults = new Dictionary<string, CManualInspectionImportedResult> { [point.Key] = new(identity + ".csv", observedAt, "FINE · external synthetic") } |
| 340 | assignment | 값을 대상에 대입합니다: [point.Key] = new(identity + ".csv", observedAt, "FINE · external synthetic") |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionImportedResult> { [point.Key] = new(identity + ".csv", observedAt, "FINE · external synthetic") } |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(identity + ".csv", observedAt, "FINE · external synthetic") |
| 341 | assignment | 값을 대상에 대입합니다: ObservationFingerprint = identity |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EngineFixture` · L345–351

[tests/ManualInspection/ControllerHarness/SyncCases.cs:345–351](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/SyncCases.cs#L345-L351)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Engine, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] Points) Program.EngineFixture() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Engine, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] Points) |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/SyncCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 347 | new FakeBackend | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 347 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 347 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 347 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 348 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 349 | engine.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 350 | f.Source.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeBackend(Path.Combine(Root, Guid.NewGuid().ToString("N")), false, false) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Root, Guid.NewGuid().ToString("N")) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 347 | local-declaration | 지역 변수를 선언합니다: var f = new FakeBackend(Path.Combine(Root, Guid.NewGuid().ToString("N")), false, false); |
| 347 | variable-initializer | 변수의 초기값을 지정합니다: f = new FakeBackend(Path.Combine(Root, Guid.NewGuid().ToString("N")), false, false) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 348 | local-declaration | 지역 변수를 선언합니다: var engine = new CManualInspectionWorkspace(); |
| 348 | variable-initializer | 변수의 초기값을 지정합니다: engine = new CManualInspectionWorkspace() |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Load(f.Source.Context, f.Source.Points, f.Source.Values, f.Source.Limits, f.Source.FieldEvaluator) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToArray() |
| 350 | return | 호출자에게 값 또는 제어를 반환합니다: return (engine, f.Source.Points.ToArray()); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Import` · L353–354

[tests/ManualInspection/ControllerHarness/SyncCases.cs:353–354](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/SyncCases.cs#L353-L354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Program.Import(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, double, System.DateTimeOffset) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/SyncCases.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| previous | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |
| x | double | None | False /  |
| observedAt | System.DateTimeOffset | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 354 | assignment | 값을 대상에 대입합니다: ErrorXUm = x |
| 354 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = previous.OriginalMeasurement! with { ErrorXUm = x, MeasuredAt = observedAt, RawToken = "EXTERNAL-RAW" } |
| 354 | assignment | 값을 대상에 대입합니다: ErrorXUm = x |
| 354 | assignment | 값을 대상에 대입합니다: MeasuredAt = observedAt |
| 354 | assignment | 값을 대상에 대입합니다: RawToken = "EXTERNAL-RAW" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Until` · L356–360

[tests/ManualInspection/ControllerHarness/SyncCases.cs:356–360](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/SyncCases.cs#L356-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.Until(System.Func<bool>) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/SyncCases.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| condition | System.Func<bool> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 358 | DateTimeOffset.UtcNow.AddSeconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddSeconds(double) |
| 359 | condition | resolved · 동적 구현 선택 가능 | bool System.Func<bool>.Invoke() |
| 359 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |
| 359 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddSeconds(5) |
| 358 | local-declaration | 지역 변수를 선언합니다: var end = DateTimeOffset.UtcNow.AddSeconds(5); |
| 358 | variable-initializer | 변수의 초기값을 지정합니다: end = DateTimeOffset.UtcNow.AddSeconds(5) |
| 359 | await | 비동기 완료를 기다립니다: await Task.Delay(20) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: condition() |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException("Synthetic file change was not observed.") |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(20) |
| 359 | if | 조건에 따라 분기합니다: if (DateTimeOffset.UtcNow > end) |
| 359 | throw | 예외를 발생/전달합니다: throw new TimeoutException("Synthetic file change was not observed."); |
| 359 | while | 조건을 먼저 확인하며 반복합니다: while (!condition()) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Until"]
 N0["L359 if"]
 M -->|포함| N0
 N1["L359 while"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 비활성 전처리 범위

현재 분석 조건에서 비활성인 영역입니다. 원문 주석본에는 해당 텍스트도 보존했습니다.

| 시작 | 끝 | 구분 |
| --- | --- | --- |
| 298 | 329 | disabled |

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/SyncCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
