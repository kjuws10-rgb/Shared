# tests/ManualInspection/ControllerHarness/HardeningCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 9eb0f110d07c78b2c445a24b910713c20d4d9ecb3fd554ed58694f3cb51eb907 |
| 파일 분류 | code |
| 원본 크기/행 | 18,812 bytes / 241 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/7867e2bc45cb3241fb24.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–241 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunHardeningChecks | MethodDeclaration | L8–233 | System.Threading.Tasks.Task Program.RunHardeningChecks() |
| WithRun | MethodDeclaration | L235–240 | Drilling.UI.Menu.Menus.CManualInspectionSource Program.WithRun(Drilling.UI.Menu.Menus.CManualInspectionSource, string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunHardeningChecks` · L8–233

[tests/ManualInspection/ControllerHarness/HardeningCases.cs:8–233](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L8-L233)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunHardeningChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/HardeningCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Check | candidate | OverloadResolutionFailure |
| 12 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 14 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 15 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |
| 16 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | c.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:466 |
| 17 | True | candidate | OverloadResolutionFailure |
| 19 | Check | candidate | OverloadResolutionFailure |
| 21 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | WithRun | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | True | candidate | OverloadResolutionFailure |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 26 | p.MeasurementToken.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 27 | True | candidate | OverloadResolutionFailure |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | WithRun | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | True | candidate | OverloadResolutionFailure |
| 36 | True | candidate | OverloadResolutionFailure |
| 38 | Check | candidate | OverloadResolutionFailure |
| 40 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | True | candidate | OverloadResolutionFailure |
| 45 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Check | candidate | OverloadResolutionFailure |
| 49 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 50 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | WithRun | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | True | candidate | OverloadResolutionFailure |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | True | candidate | OverloadResolutionFailure |
| 56 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 58 | Check | candidate | OverloadResolutionFailure |
| 60 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 62 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 68 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |
| 69 | True | candidate | OverloadResolutionFailure |
| 70 | True | candidate | OverloadResolutionFailure |
| 70 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 71 | True | candidate | OverloadResolutionFailure |
| 73 | Check | candidate | OverloadResolutionFailure |
| 75 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 79 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | True | candidate | OverloadResolutionFailure |
| 82 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | True | candidate | OverloadResolutionFailure |
| 83 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 85 | Check | candidate | OverloadResolutionFailure |
| 87 | new FakeBackend | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 87 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 87 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 88 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 88 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 89 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | True | candidate | OverloadResolutionFailure |
| 91 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 93 | Check | candidate | OverloadResolutionFailure |
| 95 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 96 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 97 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 99 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | True | candidate | OverloadResolutionFailure |
| 102 | Check | candidate | OverloadResolutionFailure |
| 104 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | f.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 106 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 107 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 110 | c.StopAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1495 |
| 110 | f.CancelObserved.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 110 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 111 | True | candidate | OverloadResolutionFailure |
| 112 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 112 | stop.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 112 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 113 | True | candidate | OverloadResolutionFailure |
| 115 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 116 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | True | candidate | OverloadResolutionFailure |
| 119 | Check | candidate | OverloadResolutionFailure |
| 121 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |
| 122 | True | candidate | OverloadResolutionFailure |
| 123 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | True | candidate | OverloadResolutionFailure |
| 125 | True | candidate | OverloadResolutionFailure |
| 126 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |
| 126 | True | candidate | OverloadResolutionFailure |
| 128 | Check | candidate | OverloadResolutionFailure |
| 130 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 131 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | f.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 132 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 133 | c.StopAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1495 |
| 133 | f.CancelObserved.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 133 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 134 | True | candidate | OverloadResolutionFailure |
| 135 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 136 | stop.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 136 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 137 | True | candidate | OverloadResolutionFailure |
| 137 | c.Snapshot.Message.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 138 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 139 | True | candidate | OverloadResolutionFailure |
| 141 | Check | candidate | OverloadResolutionFailure |
| 143 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 144 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | f.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 145 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 146 | c.StopAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1495 |
| 146 | f.CancelObserved.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 146 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 147 | True | candidate | OverloadResolutionFailure |
| 148 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 149 | stop.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 149 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 150 | True | candidate | OverloadResolutionFailure |
| 150 | c.Snapshot.Message.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 151 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 152 | True | candidate | OverloadResolutionFailure |
| 154 | Check | candidate | OverloadResolutionFailure |
| 156 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 157 | cancel.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 157 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 158 | c.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:466 |
| 158 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 159 | True | candidate | OverloadResolutionFailure |
| 160 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | True | candidate | OverloadResolutionFailure |
| 161 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | True | candidate | OverloadResolutionFailure |
| 162 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | True | candidate | OverloadResolutionFailure |
| 164 | Check | candidate | OverloadResolutionFailure |
| 166 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 167 | f.Source.Points.Take(2).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 167 | f.Source.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Take<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(int) |
| 167 | f.Source.Values.Where(p => p.Key != "P3").ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 167 | f.Source.Values.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.Where<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 168 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |
| 169 | True | candidate | OverloadResolutionFailure |
| 170 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | True | candidate | OverloadResolutionFailure |
| 172 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 174 | Check | candidate | OverloadResolutionFailure |
| 176 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 176 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 176 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 179 | f.Source.Points.Append(sibling).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 179 | f.Source.Points.Append | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Append<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 179 | f.Source.Values.Append(new(sibling.Key, f.Source.Values["P1"])).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 179 | f.Source.Values.Append | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.Append<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 179 | new | resolved | System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.KeyValuePair(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 180 | c.SynchronizeExternalAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.SynchronizeExternalAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:389 |
| 181 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 182 | True | candidate | OverloadResolutionFailure |
| 183 | True | candidate | OverloadResolutionFailure |
| 183 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 184 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | True | candidate | OverloadResolutionFailure |
| 185 | c.Snapshot.Points.Where(p => p.ShotNo == 1).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 185 | c.Snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 187 | Check | candidate | OverloadResolutionFailure |
| 189 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 189 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 189 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 190 | c.EnableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.EnableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:197 |
| 190 | c.EnableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.EnableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:197 |
| 193 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 193 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 194 | FileEpoch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 194 | File.WriteAllText | unresolved | None |
| 194 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 195 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | FileEpoch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 196 | True | candidate | OverloadResolutionFailure |
| 196 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 197 | c.DisableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:209 |
| 197 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 198 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 199 | File.WriteAllText | unresolved | None |
| 199 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 199 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 200 | True | candidate | OverloadResolutionFailure |
| 200 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 201 | c.EnableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.EnableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:197 |
| 201 | FileEpoch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 201 | File.WriteAllText | unresolved | None |
| 201 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 202 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 202 | FileEpoch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 202 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 203 | True | candidate | OverloadResolutionFailure |
| 203 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 204 | True | candidate | OverloadResolutionFailure |
| 206 | c.DisableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:209 |
| 208 | Check | candidate | OverloadResolutionFailure |
| 210 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 212 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 213 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 214 | System.Text.Json.JsonDocument.Parse | candidate | OverloadResolutionFailure |
| 214 | File.ReadAllTextAsync | unresolved | None |
| 215 | copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray().Single(p => p.GetProperty("Key").GetString() == "P2") .GetProperty("ProxySource").GetProperty("ReferenceMeasurementToken").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 215 | copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray().Single(p => p.GetProperty("Key").GetString() == "P2") .GetProperty("ProxySource").GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 215 | copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray().Single(p => p.GetProperty("Key").GetString() == "P2") .GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 215 | copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray().Single | resolved | System.Text.Json.JsonElement System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Single<System.Text.Json.JsonElement>(System.Func<System.Text.Json.JsonElement, bool>) |
| 215 | copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 215 | copy.RootElement.GetProperty("Session").GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 215 | copy.RootElement.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 215 | p.GetProperty("Key").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 215 | p.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 217 | True | candidate | OverloadResolutionFailure |
| 217 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 218 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | System.Text.Json.JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 220 | f.SourceIds.Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 221 | appliedCopy.RootElement.GetProperty("Tokens").EnumerateArray().Single | resolved | System.Text.Json.JsonElement System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Single<System.Text.Json.JsonElement>(System.Func<System.Text.Json.JsonElement, bool>) |
| 221 | appliedCopy.RootElement.GetProperty("Tokens").EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 221 | appliedCopy.RootElement.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 221 | r.GetProperty("Key").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 221 | r.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 222 | True | candidate | OverloadResolutionFailure |
| 222 | manualRow.GetProperty("Source").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 222 | manualRow.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 222 | manualRow.GetProperty("ReferenceKey").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 222 | manualRow.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 223 | True | candidate | OverloadResolutionFailure |
| 223 | manualRow.GetProperty("ReferenceRaw").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 223 | manualRow.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 223 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 224 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 225 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 226 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 227 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 228 | System.Text.Json.JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 228 | f.SourceIds.Last | resolved | string System.Collections.Generic.IEnumerable<string>.Last<string>() |
| 229 | direct.RootElement.GetProperty("Tokens").EnumerateArray().Single | resolved | System.Text.Json.JsonElement System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Single<System.Text.Json.JsonElement>() |
| 229 | direct.RootElement.GetProperty("Tokens").EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 229 | direct.RootElement.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 230 | True | candidate | OverloadResolutionFailure |
| 230 | directRow.GetProperty("Source").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 230 | directRow.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 230 | directRow.GetProperty("ReferenceRaw").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 230 | directRow.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 230 | directRow.GetProperty("MeasurementToken").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 230 | directRow.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 231 | True | candidate | OverloadResolutionFailure |
| 231 | directRow.GetProperty("ReferenceRaw").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 231 | directRow.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | await | 비동기 완료를 기다립니다: await Check("hardening_stale_confirmation_after_external_refresh_never_moves", async () => { var (f, c) = await Loaded(); var confirmed = new CManualInspectionUiRequest { ExpectedVersion = c.Snapshot.Version, Keys = ["P1"] }; SetI |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_stale_confirmation_after_external_refresh_never_moves", async () => { var (f, c) = await Loaded(); var confirmed = new CManualInspectionUiRequest { ExpectedVersion = c.Snapshot.Version, Keys = ["P1"] }; … |
| 12 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 12 | await | 비동기 완료를 기다립니다: await Loaded() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 13 | assignment | 값을 대상에 대입합니다: ExpectedVersion = c.Snapshot.Version |
| 13 | assignment | 값을 대상에 대입합니다: Keys = ["P1"] |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest { ExpectedVersion = c.Snapshot.Version, Keys = ["P1"] } |
| 13 | local-declaration | 지역 변수를 선언합니다: var confirmed = new CManualInspectionUiRequest { ExpectedVersion = c.Snapshot.Version, Keys = ["P1"] }; |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: confirmed = new CManualInspectionUiRequest { ExpectedVersion = c.Snapshot.Version, Keys = ["P1"] } |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "confirmed-before-refresh", 8, DateTimeOffset.UtcNow.AddMinutes(1)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 15 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 16 | await | 비동기 완료를 기다립니다: await Throws(() => c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect, confirmed)) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect, confirmed)) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect, confirmed) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count == 0 && f.Saves == 0 && !c.IsBusy) |
| 19 | await | 비동기 완료를 기다립니다: await Check("hardening_new_product_run_does_not_restore_previous_measurements_or_copy", async () => { var (f, c) = await Loaded(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, ["P2"], r => r with { ReferenceKey = "P1" |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_new_product_run_does_not_restore_previous_measurements_or_copy", async () => { var (f, c) = await Loaded(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, ["P2"], r => r with { ReferenceKey = … |
| 21 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 21 | await | 비동기 완료를 기다립니다: await Loaded() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 22 | assignment | 값을 대상에 대입합니다: ReferenceKey = "P1" |
| 22 | assignment | 값을 대상에 대입합니다: Reason = "Old product only" |
| 22 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, ["P2"], r => r with { ReferenceKey = "P1", Reason = "Old product only" }) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, ["P2"], r => r with { ReferenceKey = "P1", Reason = "Old product only" }) |
| 23 | assignment | 값을 대상에 대입합니다: f.Source = WithRun(f.Source, "RUN-2") |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithRun(f.Source, "RUN-2") |
| 24 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.RunId == "RUN-2" && c.Snapshot.CandidateRows.Count == 0 && !c.Snapshot.HasIncomplete) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p => !p.IsProxy && p.ReferenceKey.Length == 0 && p.MeasurementToken.StartsWith("RUN-2:", StringComparison.Ordinal))) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p => !p.IsProxy && p.ReferenceKey.Length == 0 && p.MeasurementToken.StartsWith("RUN-2:", StringComparison.Ordinal)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.MeasurementToken.StartsWith("RUN-2:", StringComparison.Ordinal) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsReadOnly && f.Executed.Count == 0 && f.Saves == 0) |
| 29 | await | 비동기 완료를 기다립니다: await Check("hardening_new_run_can_replace_old_interrupted_run_without_resuming_motion", async () => { var (f, c) = await Loaded(); f.FailKey = "P2"; await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2" |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_new_run_can_replace_old_interrupted_run_without_resuming_motion", async () => { var (f, c) = await Loaded(); f.FailKey = "P2"; await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", … |
| 31 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 31 | assignment | 값을 대상에 대입합니다: f.FailKey = "P2" |
| 31 | await | 비동기 완료를 기다립니다: await Loaded() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 32 | await | 비동기 완료를 기다립니다: await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"])) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"])) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 33 | assignment | 값을 대상에 대입합니다: f.Source = WithRun(f.Source, "RUN-2") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithRun(f.Source, "RUN-2") |
| 33 | local-declaration | 지역 변수를 선언합니다: var operations = f.Executed.Count; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: operations = f.Executed.Count |
| 34 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.RunId == "RUN-2" && !c.Snapshot.HasIncomplete && c.Snapshot.CompletedCount == 0) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count == operations && f.Saves == 0) |
| 38 | await | 비동기 완료를 기다립니다: await Check("hardening_same_run_revision_change_cannot_silently_clear_interrupted_work", async () => { var (f, c) = await Loaded(); f.FailKey = "P2"; await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2" |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_same_run_revision_change_cannot_silently_clear_interrupted_work", async () => { var (f, c) = await Loaded(); f.FailKey = "P2"; await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", … |
| 40 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 40 | assignment | 값을 대상에 대입합니다: f.FailKey = "P2" |
| 40 | await | 비동기 완료를 기다립니다: await Loaded() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 41 | await | 비동기 완료를 기다립니다: await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"])) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"])) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 42 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Context = f.Source.Context with { RevisionId = "EXTERNAL-REV" } } |
| 42 | assignment | 값을 대상에 대입합니다: Context = f.Source.Context with { RevisionId = "EXTERNAL-REV" } |
| 42 | assignment | 값을 대상에 대입합니다: RevisionId = "EXTERNAL-REV" |
| 43 | await | 비동기 완료를 기다립니다: await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Refresh)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Refresh)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsReadOnly && c.Snapshot.HasIncomplete && c.Snapshot.RemainingCount == 1 && f.Saves == 0) |
| 45 | await | 비동기 완료를 기다립니다: await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 47 | await | 비동기 완료를 기다립니다: await Check("hardening_old_run_session_import_is_rejected_before_native_operation", async () => { var (f, c) = await Loaded(); var session = Path.Combine(f.StateDirectory, "run-one.json"); c.ChooseFile = (_, _) => session; await D |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_old_run_session_import_is_rejected_before_native_operation", async () => { var (f, c) = await Loaded(); var session = Path.Combine(f.StateDirectory, "run-one.json"); c.ChooseFile = (_, _) => session; awa… |
| 49 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 49 | await | 비동기 완료를 기다립니다: await Loaded() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory, "run-one.json") |
| 49 | local-declaration | 지역 변수를 선언합니다: var session = Path.Combine(f.StateDirectory, "run-one.json"); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: session = Path.Combine(f.StateDirectory, "run-one.json") |
| 50 | assignment | 값을 대상에 대입합니다: c.ChooseFile = (_, _) => session |
| 50 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 51 | assignment | 값을 대상에 대입합니다: f.Source = WithRun(f.Source, "RUN-2") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithRun(f.Source, "RUN-2") |
| 52 | await | 비동기 완료를 기다립니다: await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ImportSession)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ImportSession)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsReadOnly && c.Snapshot.RunId == "RUN-1" && f.Executed.Count == 0 && f.Saves == 0) |
| 54 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 54 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 54 | try | 예외 처리 범위입니다: try |
| 55 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 55 | if | 조건에 따라 분기합니다: if (f.Executed.Count==0) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"])&&c.Snapshot.Points.Count==f.Source.Points.Count&&!c.Snapshot.CanApply) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 58 | await | 비동기 완료를 기다립니다: await Check("hardening_import_native_session_exits_explicit_archive_view_and_resumes_live_sync", async () => { var (f, c) = await Loaded(); var native = f.Source; var session = Path.Combine(f.StateDirectory, "native.json"); c.Choo |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_import_native_session_exits_explicit_archive_view_and_resumes_live_sync", async () => { var (f, c) = await Loaded(); var native = f.Source; var session = Path.Combine(f.StateDirectory, "native.json"); c.… |
| 60 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 60 | await | 비동기 완료를 기다립니다: await Loaded() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 60 | local-declaration | 지역 변수를 선언합니다: var native = f.Source; |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: native = f.Source |
| 61 | assignment | 값을 대상에 대입합니다: c.ChooseFile = (_, _) => session |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory, "native.json") |
| 61 | local-declaration | 지역 변수를 선언합니다: var session = Path.Combine(f.StateDirectory, "native.json"); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: session = Path.Combine(f.StateDirectory, "native.json") |
| 62 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 63 | assignment | 값을 대상에 대입합니다: f.Source = native with { ReadOnly = true, SourcePath = "archive.csv" } |
| 63 | assignment | 값을 대상에 대입합니다: ReadOnly = true |
| 63 | assignment | 값을 대상에 대입합니다: SourcePath = "archive.csv" |
| 64 | assignment | 값을 대상에 대입합니다: ResultPath = "archive.csv" |
| 64 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile, null, r => r with { ResultPath = "archive.csv" }) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile, null, r => r with { ResultPath = "archive.csv" }) |
| 65 | assignment | 값을 대상에 대입합니다: f.Source = native |
| 66 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "live-after-native-import", 11, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 68 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 68 | local-declaration | 지역 변수를 선언합니다: var loads = f.Loads; |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: loads = f.Loads |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads == loads + 1 && !c.Snapshot.IsReadOnly && c.Snapshot.SourcePath.Length == 0) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p => p.Key == "P1").MeasurementSourcePath == "live-after-native-import.csv") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count == 0 && f.Saves == 0) |
| 73 | await | 비동기 완료를 기다립니다: await Check("hardening_throwing_changed_subscriber_does_not_leak_command_or_hide_later_subscribers", async () => { var (f, c) = await Loaded(); var delivered = 0; EventHandler bad = (_, _) => throw new InvalidOperationException("S |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_throwing_changed_subscriber_does_not_leak_command_or_hide_later_subscribers", async () => { var (f, c) = await Loaded(); var delivered = 0; EventHandler bad = (_, _) => throw new InvalidOperationExceptio… |
| 75 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 75 | await | 비동기 완료를 기다립니다: await Loaded() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 75 | local-declaration | 지역 변수를 선언합니다: var delivered = 0; |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: delivered = 0 |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Synthetic view render fault") |
| 76 | local-declaration | 지역 변수를 선언합니다: EventHandler bad = (_, _) => throw new InvalidOperationException("Synthetic view render fault"); |
| 76 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Synthetic view render fault") |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: bad = (_, _) => throw new InvalidOperationException("Synthetic view render fault") |
| 77 | local-declaration | 지역 변수를 선언합니다: EventHandler good = (_, _) => delivered++; |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: good = (_, _) => delivered++ |
| 78 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed += bad |
| 78 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed += good |
| 79 | assignment | 값을 대상에 대입합니다: LevelMetric = "RADIAL" |
| 79 | assignment | 값을 대상에 대입합니다: LevelBoundsUm = [5, 10, 20] |
| 79 | assignment | 값을 대상에 대입합니다: LevelNames = ["A", "B", "C", "D"] |
| 79 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels, null, r => r with { LevelMetric = "RADIAL", LevelBoundsUm = [5, 10, 20], LevelNames = ["A", "B", "C", "D"] }) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels, null, r => r with { LevelMetric = "RADIAL", LevelBoundsUm = [5, 10, 20], LevelNames = ["A", "B", "C", "D"] }) |
| 79 | try | 예외 처리 범위입니다: try |
| 80 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed -= bad |
| 80 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed -= good |
| 80 | finally | 종료 정리 구간입니다: finally |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(delivered > 0 && !c.IsBusy && c.Snapshot.LevelMetric == "RADIAL") |
| 82 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"]) && f.Saves == 0) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 85 | await | 비동기 완료를 기다립니다: await Check("hardening_throwing_report_observer_does_not_leak_command_gate", async () => { var f = new FakeBackend(Path.Combine(Root, Guid.NewGuid().ToString("N")), false, false); var c = new CManualInspectionController(f, _ => th |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_throwing_report_observer_does_not_leak_command_gate", async () => { var f = new FakeBackend(Path.Combine(Root, Guid.NewGuid().ToString("N")), false, false); var c = new CManualInspectionController(f, _ =… |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeBackend(Path.Combine(Root, Guid.NewGuid().ToString("N")), false, false) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Root, Guid.NewGuid().ToString("N")) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 87 | local-declaration | 지역 변수를 선언합니다: var f = new FakeBackend(Path.Combine(Root, Guid.NewGuid().ToString("N")), false, false); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: f = new FakeBackend(Path.Combine(Root, Guid.NewGuid().ToString("N")), false, false) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f, _ => throw new IOException("Synthetic log reporter fault")) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Synthetic log reporter fault") |
| 88 | local-declaration | 지역 변수를 선언합니다: var c = new CManualInspectionController(f, _ => throw new IOException("Synthetic log reporter fault")); |
| 88 | throw | 예외를 발생/전달합니다: throw new IOException("Synthetic log reporter fault") |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: c = new CManualInspectionController(f, _ => throw new IOException("Synthetic log reporter fault")) |
| 89 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 90 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy && f.Executed.SequenceEqual(["P1"]) && f.Saves == 0) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 93 | await | 비동기 완료를 기다립니다: await Check("hardening_throwing_view_during_sync_keeps_external_observation_and_gate_usable", async () => { var (f, c) = await Loaded(); SetIncoming(f, "view-fault-sync", 9, DateTimeOffset.UtcNow.AddMinutes(2)); EventHandler bad = |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_throwing_view_during_sync_keeps_external_observation_and_gate_usable", async () => { var (f, c) = await Loaded(); SetIncoming(f, "view-fault-sync", 9, DateTimeOffset.UtcNow.AddMinutes(2)); EventHandler b… |
| 95 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 95 | await | 비동기 완료를 기다립니다: await Loaded() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "view-fault-sync", 9, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Synthetic sync paint failure") |
| 96 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed += bad |
| 96 | local-declaration | 지역 변수를 선언합니다: EventHandler bad = (_, _) => throw new InvalidOperationException("Synthetic sync paint failure"); |
| 96 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Synthetic sync paint failure") |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: bad = (_, _) => throw new InvalidOperationException("Synthetic sync paint failure") |
| 97 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 97 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed -= bad |
| 97 | finally | 종료 정리 구간입니다: finally |
| 97 | try | 예외 처리 범위입니다: try |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy && c.Snapshot.Points.Single(p => p.Key == "P1").WorkingXUm == 9) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 99 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count == 1 && f.Saves == 0) |
| 102 | await | 비동기 완료를 기다립니다: await Check("hardening_stop_cleanup_survives_throwing_view_observer", async () => { var (f, c) = await Loaded(); f.Hold = true; var running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]); await f.Entered.Task.Wa |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_stop_cleanup_survives_throwing_view_observer", async () => { var (f, c) = await Loaded(); f.Hold = true; var running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]); await f.Entered.Tas… |
| 104 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 104 | assignment | 값을 대상에 대입합니다: f.Hold = true |
| 104 | await | 비동기 완료를 기다립니다: await Loaded() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 105 | local-declaration | 지역 변수를 선언합니다: var running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 106 | await | 비동기 완료를 기다립니다: await f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Synthetic STOP paint failure") |
| 107 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed += bad |
| 107 | local-declaration | 지역 변수를 선언합니다: EventHandler bad = (_, _) => throw new InvalidOperationException("Synthetic STOP paint failure"); |
| 107 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Synthetic STOP paint failure") |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: bad = (_, _) => throw new InvalidOperationException("Synthetic STOP paint failure") |
| 108 | try | 예외 처리 범위입니다: try |
| 110 | await | 비동기 완료를 기다립니다: await f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.StopAsync() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 110 | local-declaration | 지역 변수를 선언합니다: var stop = c.StopAsync(); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: stop = c.StopAsync() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!stop.IsCompleted && c.IsBusy && f.StopCalls == 1) |
| 112 | await | 비동기 완료를 기다립니다: await running |
| 112 | await | 비동기 완료를 기다립니다: await stop.WaitAsync(TimeSpan.FromSeconds(3)) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stop.WaitAsync(TimeSpan.FromSeconds(3)) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy && c.Snapshot.HasIncomplete && c.Snapshot.RemainingCount == 2) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 115 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed -= bad |
| 115 | finally | 종료 정리 구간입니다: finally |
| 116 | assignment | 값을 대상에 대입합니다: f.Hold = false |
| 116 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete && f.Saves == 0) |
| 119 | await | 비동기 완료를 기다립니다: await Check("hardening_external_notification_during_apply_is_deferred_until_committed_revision", async () => { var (f, c) = await Loaded(); await Prepared(c); var loads = f.Loads; f.SaveHook = async _ => { await c.SynchronizeExter |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_external_notification_during_apply_is_deferred_until_committed_revision", async () => { var (f, c) = await Loaded(); await Prepared(c); var loads = f.Loads; f.SaveHook = async _ => { await c.SynchronizeE… |
| 121 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 121 | await | 비동기 완료를 기다립니다: await Loaded() |
| 121 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 121 | local-declaration | 지역 변수를 선언합니다: var loads = f.Loads; |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: loads = f.Loads |
| 122 | assignment | 값을 대상에 대입합니다: f.SaveHook = async _ => { await c.SynchronizeExternalAsync(); True(c.IsBusy && c.Snapshot.SyncPending && f.Loads == loads); } |
| 122 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy && c.Snapshot.SyncPending && f.Loads == loads) |
| 123 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 1 && f.Loads == loads && c.Snapshot.ActiveRevisionId == "REV-1" && !c.IsBusy) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.SyncPending && !c.Snapshot.CanApply) |
| 126 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads+1&&!c.Snapshot.SyncPending&&f.Saves==1) |
| 128 | await | 비동기 완료를 기다립니다: await Check("hardening_backend_stop_failure_does_not_skip_cleanup_wait_or_leak_gate", async () => { var (f, c) = await Loaded(); f.Hold = true; f.StopHook = () => throw new IOException("Synthetic stop command failure"); var runnin |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_backend_stop_failure_does_not_skip_cleanup_wait_or_leak_gate", async () => { var (f, c) = await Loaded(); f.Hold = true; f.StopHook = () => throw new IOException("Synthetic stop command failure"); var ru… |
| 130 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 130 | assignment | 값을 대상에 대입합니다: f.Hold = true |
| 130 | assignment | 값을 대상에 대입합니다: f.StopHook = () => throw new IOException("Synthetic stop command failure") |
| 130 | await | 비동기 완료를 기다립니다: await Loaded() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Synthetic stop command failure") |
| 130 | throw | 예외를 발생/전달합니다: throw new IOException("Synthetic stop command failure") |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 131 | local-declaration | 지역 변수를 선언합니다: var running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]); |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 132 | await | 비동기 완료를 기다립니다: await f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 133 | await | 비동기 완료를 기다립니다: await f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.StopAsync() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 133 | local-declaration | 지역 변수를 선언합니다: var stop = c.StopAsync(); |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: stop = c.StopAsync() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!stop.IsCompleted && c.IsBusy && f.StopCalls == 1) |
| 134 | try | 예외 처리 범위입니다: try |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 135 | finally | 종료 정리 구간입니다: finally |
| 136 | await | 비동기 완료를 기다립니다: await running |
| 136 | await | 비동기 완료를 기다립니다: await stop.WaitAsync(TimeSpan.FromSeconds(3)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stop.WaitAsync(TimeSpan.FromSeconds(3)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy && c.Snapshot.HasIncomplete && f.Saves == 0 && c.Snapshot.Message.Contains("Synthetic stop command failure", StringComparison.Ordinal)) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Message.Contains("Synthetic stop command failure", StringComparison.Ordinal) |
| 138 | assignment | 값을 대상에 대입합니다: f.Hold = false |
| 138 | assignment | 값을 대상에 대입합니다: f.StopHook = null |
| 138 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete) |
| 141 | await | 비동기 완료를 기다립니다: await Check("hardening_throwing_cancellation_callback_still_requests_backend_stop_and_waits_cleanup", async () => { var (f, c) = await Loaded(); f.Hold = true; f.CancellationCallbackThrows = true; var running = Do(c, EN_MANUAL_INS |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_throwing_cancellation_callback_still_requests_backend_stop_and_waits_cleanup", async () => { var (f, c) = await Loaded(); f.Hold = true; f.CancellationCallbackThrows = true; var running = Do(c, EN_MANUAL… |
| 143 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 143 | assignment | 값을 대상에 대입합니다: f.Hold = true |
| 143 | assignment | 값을 대상에 대입합니다: f.CancellationCallbackThrows = true |
| 143 | await | 비동기 완료를 기다립니다: await Loaded() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 144 | local-declaration | 지역 변수를 선언합니다: var running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]); |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: running = Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1", "P2"]) |
| 145 | await | 비동기 완료를 기다립니다: await f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 146 | await | 비동기 완료를 기다립니다: await f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.StopAsync() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 146 | local-declaration | 지역 변수를 선언합니다: var stop = c.StopAsync(); |
| 146 | variable-initializer | 변수의 초기값을 지정합니다: stop = c.StopAsync() |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!stop.IsCompleted && c.IsBusy && f.StopCalls == 1) |
| 147 | try | 예외 처리 범위입니다: try |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 148 | finally | 종료 정리 구간입니다: finally |
| 149 | await | 비동기 완료를 기다립니다: await running |
| 149 | await | 비동기 완료를 기다립니다: await stop.WaitAsync(TimeSpan.FromSeconds(3)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stop.WaitAsync(TimeSpan.FromSeconds(3)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy && c.Snapshot.HasIncomplete && f.Saves == 0 && c.Snapshot.Message.Contains("Synthetic cancellation callback failure", StringComparison.Ordinal)) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Message.Contains("Synthetic cancellation callback failure", StringComparison.Ordinal) |
| 151 | assignment | 값을 대상에 대입합니다: f.Hold = false |
| 151 | assignment | 값을 대상에 대입합니다: f.CancellationCallbackThrows = false |
| 151 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete) |
| 154 | await | 비동기 완료를 기다립니다: await Check("hardening_cancelled_apply_before_persist_does_not_commit_or_allow_duplicate_write", async () => { var (f, c) = await Loaded(); await Prepared(c); using var cancel = new CancellationTokenSource(); f.SaveHook = token => |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_cancelled_apply_before_persist_does_not_commit_or_allow_duplicate_write", async () => { var (f, c) = await Loaded(); await Prepared(c); using var cancel = new CancellationTokenSource(); f.SaveHook = toke… |
| 156 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 156 | await | 비동기 완료를 기다립니다: await Loaded() |
| 156 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 156 | using-declaration | 정리할 자원을 선언합니다: using var cancel = new CancellationTokenSource(); |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: cancel = new CancellationTokenSource() |
| 157 | assignment | 값을 대상에 대입합니다: f.SaveHook = token => { cancel.Cancel(); token.ThrowIfCancellationRequested(); return Task.CompletedTask; } |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancel.Cancel() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 157 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 158 | assignment | 값을 대상에 대입합니다: ExpectedVersion = c.Snapshot.Version |
| 158 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 158 | await | 비동기 완료를 기다립니다: await c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Apply, new() { ExpectedVersion = c.Snapshot.Version,CurrentCellNo=1 }, cancel.Token) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Apply, new() { ExpectedVersion = c.Snapshot.Version,CurrentCellNo=1 }, cancel.Token) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ExpectedVersion = c.Snapshot.Version,CurrentCellNo=1 } |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 0 && c.Snapshot.ActiveRevisionId == "INITIAL" && !c.IsBusy && !c.Snapshot.CanApply) |
| 160 | assignment | 값을 대상에 대입합니다: f.SaveHook = null |
| 160 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 161 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 162 | await | 비동기 완료를 기다립니다: await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 1) |
| 164 | await | 비동기 완료를 기다립니다: await Check("hardening_geometry_shrink_requires_current_target_reconfirmation_instead_of_erasing_saved_point", async () => { var (f, c) = await Loaded(); f.Source = f.Source with { Points = f.Source.Points.Take(2).ToArray(), Value |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_geometry_shrink_requires_current_target_reconfirmation_instead_of_erasing_saved_point", async () => { var (f, c) = await Loaded(); f.Source = f.Source with { Points = f.Source.Points.Take(2).ToArray(), V… |
| 166 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 166 | await | 비동기 완료를 기다립니다: await Loaded() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 167 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Points = f.Source.Points.Take(2).ToArray(), Values = f.Source.Values.Where(p => p.Key != "P3").ToDictionary(p => p.Key, p => p.Value), ObservationFingerprint = "geometry-shrunk" } |
| 167 | assignment | 값을 대상에 대입합니다: Points = f.Source.Points.Take(2).ToArray() |
| 167 | assignment | 값을 대상에 대입합니다: Values = f.Source.Values.Where(p => p.Key != "P3").ToDictionary(p => p.Key, p => p.Value) |
| 167 | assignment | 값을 대상에 대입합니다: ObservationFingerprint = "geometry-shrunk" |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Take(2).ToArray() |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Take(2) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Where(p => p.Key != "P3").ToDictionary(p => p.Key, p => p.Value) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Where(p => p.Key != "P3") |
| 168 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsReadOnly && !c.Snapshot.CanApply && f.Executed.Count == 0 && f.Saves == 0) |
| 170 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move, ["P1"]) |
| 170 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 170 | try | 예외 처리 범위입니다: try |
| 171 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 171 | if | 조건에 따라 분기합니다: if (f.Executed.Count==0) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"])&&c.Snapshot.Points.Count==f.Source.Points.Count&&!c.Snapshot.CanApply) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 174 | await | 비동기 완료를 기다립니다: await Check("hardening_beam_growth_preserves_native_raw_and_shared_offset_revision", async () => { var (f, c) = await Loaded(); await Prepared(c); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply); var prior = c.Snapshot.Points.Si |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_beam_growth_preserves_native_raw_and_shared_offset_revision", async () => { var (f, c) = await Loaded(); await Prepared(c); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply); var prior = c.Snapshot.Point… |
| 176 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 176 | await | 비동기 완료를 기다립니다: await Loaded() |
| 176 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 176 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 177 | local-declaration | 지역 변수를 선언합니다: var prior = c.Snapshot.Points.Single(p => p.Key == "P1"); |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: prior = c.Snapshot.Points.Single(p => p.Key == "P1") |
| 178 | assignment | 값을 대상에 대입합니다: Key = "P1/B1" |
| 178 | assignment | 값을 대상에 대입합니다: BeamNo = 1 |
| 178 | assignment | 값을 대상에 대입합니다: Judge = "UNMEASURED" |
| 178 | assignment | 값을 대상에 대입합니다: Source = "KEPT" |
| 178 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = null |
| 178 | assignment | 값을 대상에 대입합니다: ErrorXUm = null |
| 178 | assignment | 값을 대상에 대입합니다: ErrorYUm = null |
| 178 | local-declaration | 지역 변수를 선언합니다: var sibling = f.Source.Points[0] with { Key = "P1/B1", BeamNo = 1, Judge = "UNMEASURED", Source = "KEPT", OriginalMeasurement = null, ErrorXUm = null, ErrorYUm = null }; |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: sibling = f.Source.Points[0] with { Key = "P1/B1", BeamNo = 1, Judge = "UNMEASURED", Source = "KEPT", OriginalMeasurement = null, ErrorXUm = null, ErrorYUm = null } |
| 179 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Points = f.Source.Points.Append(sibling).ToArray(), Values = f.Source.Values.Append(new(sibling.Key, f.Source.Values["P1"])).ToDictionary(p => p.Key, p => p.Value), ObservationFingerprint = "newly-visibl |
| 179 | assignment | 값을 대상에 대입합니다: Points = f.Source.Points.Append(sibling).ToArray() |
| 179 | assignment | 값을 대상에 대입합니다: Values = f.Source.Values.Append(new(sibling.Key, f.Source.Values["P1"])).ToDictionary(p => p.Key, p => p.Value) |
| 179 | assignment | 값을 대상에 대입합니다: ObservationFingerprint = "newly-visible-real-beam" |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Append(sibling).ToArray() |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Append(sibling) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Append(new(sibling.Key, f.Source.Values["P1"])).ToDictionary(p => p.Key, p => p.Value) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Append(new(sibling.Key, f.Source.Values["P1"])) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(sibling.Key, f.Source.Values["P1"]) |
| 180 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 181 | local-declaration | 지역 변수를 선언합니다: var after = c.Snapshot.Points.Single(p => p.Key == "P1"); |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: after = c.Snapshot.Points.Single(p => p.Key == "P1") |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsReadOnly && c.Snapshot.Points.Count == 4 && after.MeasurementToken == prior.MeasurementToken && after.WorkingXUm == prior.WorkingXUm) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p => p.Key == sibling.Key).BaseXUm == prior.BaseXUm && f.Saves == 1) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == sibling.Key) |
| 184 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Rollback) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Rollback) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Where(p => p.ShotNo == 1).All(p => p.BaseXUm == 0) && f.Saves == 2) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p => p.ShotNo == 1).All(p => p.BaseXUm == 0) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p => p.ShotNo == 1) |
| 187 | await | 비동기 완료를 기다립니다: await Check("hardening_real_file_watcher_enable_disable_reenable_never_executes_device", async () => { var (f, c) = await Loaded(); var directory = Path.Combine(f.StateDirectory, "Watched"); Directory.CreateDirectory(directory); f |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_real_file_watcher_enable_disable_reenable_never_executes_device", async () => { var (f, c) = await Loaded(); var directory = Path.Combine(f.StateDirectory, "Watched"); Directory.CreateDirectory(directory… |
| 189 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 189 | await | 비동기 완료를 기다립니다: await Loaded() |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory, "Watched") |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 189 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(f.StateDirectory, "Watched"); |
| 189 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(f.StateDirectory, "Watched") |
| 190 | assignment | 값을 대상에 대입합니다: f.WatchRoots = [directory] |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnableAutomaticUpdates() |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnableAutomaticUpdates() |
| 191 | try | 예외 처리 범위입니다: try |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "watch-enabled", 8, DateTimeOffset.UtcNow.AddMinutes(2)) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileEpoch(c) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(directory, "first.csv"), "synthetic") |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "first.csv") |
| 194 | local-declaration | 지역 변수를 선언합니다: var epoch=FileEpoch(c); |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: epoch=FileEpoch(c) |
| 195 | await | 비동기 완료를 기다립니다: await Until(() => FileEpoch(c)>epoch) |
| 195 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(() => FileEpoch(c)>epoch) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileEpoch(c) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p => p.Key == "P1").WorkingXUm == 8) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 197 | await | 비동기 완료를 기다립니다: await Task.Delay(150) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.DisableAutomaticUpdates() |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(150) |
| 197 | local-declaration | 지역 변수를 선언합니다: var loads = f.Loads; |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: loads = f.Loads |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f, "watch-disabled", 9, DateTimeOffset.UtcNow.AddMinutes(3)) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(3) |
| 199 | await | 비동기 완료를 기다립니다: await Task.Delay(850) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(directory, "second.csv"), "synthetic") |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "second.csv") |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(850) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads == loads && c.Snapshot.Points.Single(p => p.Key == "P1").WorkingXUm == 8) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 201 | assignment | 값을 대상에 대입합니다: epoch=FileEpoch(c) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnableAutomaticUpdates() |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileEpoch(c) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(directory, "third.csv"), "synthetic") |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "third.csv") |
| 202 | await | 비동기 완료를 기다립니다: await Until(() => FileEpoch(c)>epoch) |
| 202 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(() => FileEpoch(c)>epoch) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileEpoch(c) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p => p.Key == "P1").WorkingXUm == 9) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count == 0 && f.Saves == 0) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.DisableAutomaticUpdates() |
| 206 | finally | 종료 정리 구간입니다: finally |
| 208 | await | 비동기 완료를 기다립니다: await Check("hardening_applied_copy_audits_captured_reference_raw_after_reference_remeasurement", async () => { var (f, c) = await Loaded(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, ["P2"], r => r with { Reference |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_applied_copy_audits_captured_reference_raw_after_reference_remeasurement", async () => { var (f, c) = await Loaded(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, ["P2"], r => r with { Refer… |
| 210 | assignment | 값을 대상에 대입합니다: var (f, c) = await Loaded() |
| 210 | await | 비동기 완료를 기다립니다: await Loaded() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 211 | assignment | 값을 대상에 대입합니다: ReferenceKey = "P1" |
| 211 | assignment | 값을 대상에 대입합니다: Reason = "Freeze the captured reference" |
| 211 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, ["P2"], r => r with { ReferenceKey = "P1", Reason = "Freeze the captured reference" }) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, ["P2"], r => r with { ReferenceKey = "P1", Reason = "Freeze the captured reference" }) |
| 212 | assignment | 값을 대상에 대입합니다: c.ChooseFile = (_, _) => session |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory, "captured-copy.json") |
| 212 | local-declaration | 지역 변수를 선언합니다: var session = Path.Combine(f.StateDirectory, "captured-copy.json"); |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: session = Path.Combine(f.StateDirectory, "captured-copy.json") |
| 213 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 214 | await | 비동기 완료를 기다립니다: await File.ReadAllTextAsync(session) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Json.JsonDocument.Parse(await File.ReadAllTextAsync(session)) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllTextAsync(session) |
| 214 | using-declaration | 정리할 자원을 선언합니다: using var copy = System.Text.Json.JsonDocument.Parse(await File.ReadAllTextAsync(session)); |
| 214 | variable-initializer | 변수의 초기값을 지정합니다: copy = System.Text.Json.JsonDocument.Parse(await File.ReadAllTextAsync(session)) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray().Single(p => p.GetProperty("Key").GetString() == "P2") |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray() |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.RootElement.GetProperty("Session").GetProperty("Points") |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.RootElement.GetProperty("Session") |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.GetProperty("Key").GetString() |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.GetProperty("Key") |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray().Single(p => p.GetProperty("Key").GetString() == "P2") .GetProperty("ProxySource").GetProperty("ReferenceMeasurementToken").GetString() |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray().Single(p => p.GetProperty("Key").GetString() == "P2") .GetProperty("ProxySource").GetProperty("ReferenceMeasurementToken") |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray().Single(p => p.GetProperty("Key").GetString() == "P2") .GetProperty("ProxySource") |
| 215 | local-declaration | 지역 변수를 선언합니다: var oldReferenceRaw = copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray().Single(p => p.GetProperty("Key").GetString() == "P2") .GetProperty("ProxySource").GetProperty("ReferenceMeasurementToken").GetStr |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: oldReferenceRaw = copy.RootElement.GetProperty("Session").GetProperty("Points").EnumerateArray().Single(p => p.GetProperty("Key").GetString() == "P2") .GetProperty("ProxySource").GetProperty("ReferenceMeasurementToken").GetString( |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!string.IsNullOrEmpty(oldReferenceRaw)) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(oldReferenceRaw) |
| 218 | assignment | 값을 대상에 대입합니다: f.NewX = 8 |
| 218 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1"]) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1"]) |
| 219 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Json.JsonDocument.Parse(f.SourceIds.Single()) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SourceIds.Single() |
| 220 | using-declaration | 정리할 자원을 선언합니다: using var appliedCopy = System.Text.Json.JsonDocument.Parse(f.SourceIds.Single()); |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: appliedCopy = System.Text.Json.JsonDocument.Parse(f.SourceIds.Single()) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: appliedCopy.RootElement.GetProperty("Tokens").EnumerateArray().Single(r=>r.GetProperty("Key").GetString()=="P2") |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: appliedCopy.RootElement.GetProperty("Tokens").EnumerateArray() |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: appliedCopy.RootElement.GetProperty("Tokens") |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.GetProperty("Key").GetString() |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.GetProperty("Key") |
| 221 | local-declaration | 지역 변수를 선언합니다: var manualRow = appliedCopy.RootElement.GetProperty("Tokens").EnumerateArray().Single(r=>r.GetProperty("Key").GetString()=="P2"); |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: manualRow = appliedCopy.RootElement.GetProperty("Tokens").EnumerateArray().Single(r=>r.GetProperty("Key").GetString()=="P2") |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(manualRow.GetProperty("Source").GetString() == "MANUAL" && manualRow.GetProperty("ReferenceKey").GetString() == "P1") |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manualRow.GetProperty("Source").GetString() |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manualRow.GetProperty("Source") |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manualRow.GetProperty("ReferenceKey").GetString() |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manualRow.GetProperty("ReferenceKey") |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(manualRow.GetProperty("ReferenceRaw").GetString() == oldReferenceRaw && c.Snapshot.Points.Single(p => p.Key == "P2").BaseXUm == 3) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manualRow.GetProperty("ReferenceRaw").GetString() |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manualRow.GetProperty("ReferenceRaw") |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P2") |
| 224 | assignment | 값을 대상에 대입합니다: f.NewX=9 |
| 224 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 225 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Calculate, ["P1"]) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Calculate, ["P1"]) |
| 226 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 227 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Json.JsonDocument.Parse(f.SourceIds.Last()) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SourceIds.Last() |
| 228 | using-declaration | 정리할 자원을 선언합니다: using var direct = System.Text.Json.JsonDocument.Parse(f.SourceIds.Last()); |
| 228 | variable-initializer | 변수의 초기값을 지정합니다: direct = System.Text.Json.JsonDocument.Parse(f.SourceIds.Last()) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: direct.RootElement.GetProperty("Tokens").EnumerateArray().Single() |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: direct.RootElement.GetProperty("Tokens").EnumerateArray() |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: direct.RootElement.GetProperty("Tokens") |
| 229 | local-declaration | 지역 변수를 선언합니다: var directRow = direct.RootElement.GetProperty("Tokens").EnumerateArray().Single(); |
| 229 | variable-initializer | 변수의 초기값을 지정합니다: directRow = direct.RootElement.GetProperty("Tokens").EnumerateArray().Single() |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(directRow.GetProperty("Source").GetString() == "MEASURED" && directRow.GetProperty("ReferenceRaw").GetString() == directRow.GetProperty("MeasurementToken").GetString()) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: directRow.GetProperty("Source").GetString() |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: directRow.GetProperty("Source") |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: directRow.GetProperty("ReferenceRaw").GetString() |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: directRow.GetProperty("ReferenceRaw") |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: directRow.GetProperty("MeasurementToken").GetString() |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: directRow.GetProperty("MeasurementToken") |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(directRow.GetProperty("ReferenceRaw").GetString() != oldReferenceRaw && f.Saves == 2) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: directRow.GetProperty("ReferenceRaw").GetString() |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: directRow.GetProperty("ReferenceRaw") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunHardeningChecks"]
 N0["L54 catch"]
 M -->|포함| N0
 N1["L54 try"]
 M -->|포함| N1
 N2["L55 if"]
 M -->|포함| N2
 N3["L79 try"]
 M -->|포함| N3
 N4["L80 finally"]
 N3 -->|포함| N4
 N5["L97 finally"]
 M -->|포함| N5
 N6["L97 try"]
 M -->|포함| N6
 N7["L108 try"]
 M -->|포함| N7
 N8["L115 finally"]
 N7 -->|포함| N8
 N9["L134 try"]
 M -->|포함| N9
 N10["L135 finally"]
 N9 -->|포함| N10
 N11["L147 try"]
 M -->|포함| N11
 N12["L148 finally"]
 N11 -->|포함| N12
 N13["L170 catch"]
 M -->|포함| N13
 N14["L170 try"]
 M -->|포함| N14
 N15["L171 if"]
 M -->|포함| N15
 N16["L191 try"]
 M -->|포함| N16
 N17["L206 finally"]
 N16 -->|포함| N17
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WithRun` · L235–240

[tests/ManualInspection/ControllerHarness/HardeningCases.cs:235–240](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/HardeningCases.cs#L235-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource Program.WithRun(Drilling.UI.Menu.Menus.CManualInspectionSource, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/HardeningCases.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| run | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 238 | new Dictionary<string, CManualInspectionImportedResult> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>.Dictionary() |
| 239 | source.Points.Select(p => p with { OriginalMeasurement = p.OriginalMeasurement! with { RunId = run, RawToken = run + ":" + p.Key } }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 239 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 237 | assignment | 값을 대상에 대입합니다: RunId = run |
| 237 | local-declaration | 지역 변수를 선언합니다: var context = source.Context with { RunId = run }; |
| 237 | variable-initializer | 변수의 초기값을 지정합니다: context = source.Context with { RunId = run } |
| 238 | assignment | 값을 대상에 대입합니다: Context = context |
| 238 | assignment | 값을 대상에 대입합니다: ObservationFingerprint = run |
| 238 | assignment | 값을 대상에 대입합니다: ImportedResults = new Dictionary<string, CManualInspectionImportedResult>() |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionImportedResult>() |
| 238 | return | 호출자에게 값 또는 제어를 반환합니다: return source with { Context = context, ObservationFingerprint = run, ImportedResults = new Dictionary<string, CManualInspectionImportedResult>(), Points = source.Points.Select(p => p with { OriginalMeasurement = p.OriginalMeasure |
| 239 | assignment | 값을 대상에 대입합니다: Points = source.Points.Select(p => p with { OriginalMeasurement = p.OriginalMeasurement! with { RunId = run, RawToken = run + ":" + p.Key } }).ToArray() |
| 239 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = p.OriginalMeasurement! with { RunId = run, RawToken = run + ":" + p.Key } |
| 239 | assignment | 값을 대상에 대입합니다: RunId = run |
| 239 | assignment | 값을 대상에 대입합니다: RawToken = run + ":" + p.Key |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p => p with { OriginalMeasurement = p.OriginalMeasurement! with { RunId = run, RawToken = run + ":" + p.Key } }).ToArray() |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p => p with { OriginalMeasurement = p.OriginalMeasurement! with { RunId = run, RawToken = run + ":" + p.Key } }) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/HardeningCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
