# tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | c558f1ed9af3f784eb1f225956fb049205bc8d6fb04751397b38e8d8490a827f |
| 파일 분류 | code |
| 원본 크기/행 | 10,703 bytes / 122 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/13c862c65841775a3927.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–122 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| FileEpoch | MethodDeclaration | L10–10 | long Program.FileEpoch(Drilling.UI.Menu.Menus.CManualInspectionController) |
| RefreshFixture | MethodDeclaration | L11–14 | System.Threading.Tasks.Task<(Program.FakeBackend Fake, Program.FinalBackend Backend, Drilling.UI.Menu.Menus.CManualInspectionController Controller)> Program.RefreshFixture() |
| RunRefreshScopeChecks | MethodDeclaration | L15–121 | System.Threading.Tasks.Task Program.RunRefreshScopeChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `FileEpoch` · L10–10

[tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Program.FileEpoch(Drilling.UI.Menu.Menus.CManualInspectionController) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | long |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:174:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | typeof(CManualInspectionController).GetField("_fileChangeVersion",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 10 | typeof(CManualInspectionController).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetField("_fileChangeVersion",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.GetValue(controller) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetField("_fileChangeVersion",BindingFlags.Instance&#124;BindingFlags.NonPublic) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshFixture` · L11–14

[tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:11–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L11-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<(Program.FakeBackend Fake, Program.FinalBackend Backend, Drilling.UI.Menu.Menus.CManualInspectionController Controller)> Program.RefreshFixture() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<(Program.FakeBackend Fake, Program.FinalBackend Backend, Drilling.UI.Menu.Menus.CManualInspectionController Controller)> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:174:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | new FinalBackend | candidate | OverloadResolutionFailure |
| 13 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 13 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 13 | assignment | 값을 대상에 대입합니다: UseCurrent=true |
| 13 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f){UseCurrent=true} |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 13 | local-declaration | 지역 변수를 선언합니다: var b=new FinalBackend(f){UseCurrent=true}; |
| 13 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 13 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,b,c); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: b=new FinalBackend(f){UseCurrent=true} |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunRefreshScopeChecks` · L15–121

[tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:15–121](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L15-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunRefreshScopeChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs:174:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | Check | candidate | OverloadResolutionFailure |
| 19 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | c.Snapshot.Points.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 20 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 21 | True | candidate | OverloadResolutionFailure |
| 21 | c.Snapshot.Points.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 23 | Check | candidate | OverloadResolutionFailure |
| 25 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Application.Current.Dispatcher.CheckAccess | unresolved | None |
| 27 | Application.Current.Dispatcher.CheckAccess | unresolved | None |
| 28 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Func<System.Threading.Tasks.Task?>) |
| 28 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 29 | True | candidate | OverloadResolutionFailure |
| 31 | Check | candidate | OverloadResolutionFailure |
| 33 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 33 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 34 | FileEpoch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | c.EnableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.EnableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:197 |
| 37 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 38 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 38 | File.WriteAllTextAsync | unresolved | None |
| 39 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | FileEpoch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | File.Exists | unresolved | None |
| 41 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 41 | True | candidate | OverloadResolutionFailure |
| 42 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 42 | True | candidate | OverloadResolutionFailure |
| 44 | c.DisableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:209 |
| 46 | Check | candidate | OverloadResolutionFailure |
| 48 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 48 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 49 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 49 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 50 | FileEpoch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 50 | phases.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 50 | c.EnableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.EnableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:197 |
| 51 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | f.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 54 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 54 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 55 | File.WriteAllTextAsync | unresolved | None |
| 55 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 55 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | FileEpoch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | True | candidate | OverloadResolutionFailure |
| 56 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | phases.Contains | resolved | bool System.Collections.Generic.List<string>.Contains(string) |
| 58 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 58 | True | candidate | OverloadResolutionFailure |
| 60 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 60 | c.DisableAutomaticUpdates | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.DisableAutomaticUpdates() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:209 |
| 62 | Check | candidate | OverloadResolutionFailure |
| 64 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 64 | phases.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 65 | c.NotifyFilesChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:256 |
| 65 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | c.NotifyFilesChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:256 |
| 67 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | True | candidate | OverloadResolutionFailure |
| 70 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 70 | phases.Contains | resolved | bool System.Collections.Generic.List<string>.Contains(string) |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 71 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 73 | Check | candidate | OverloadResolutionFailure |
| 75 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 75 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 76 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | f.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 79 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 79 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 80 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 82 | True | candidate | OverloadResolutionFailure |
| 83 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 83 | True | candidate | OverloadResolutionFailure |
| 85 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 87 | Check | candidate | OverloadResolutionFailure |
| 89 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | c.NotifyFilesChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:256 |
| 92 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | True | candidate | OverloadResolutionFailure |
| 94 | True | candidate | OverloadResolutionFailure |
| 94 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 96 | Check | candidate | OverloadResolutionFailure |
| 98 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | c.NotifyFilesChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:256 |
| 99 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | True | candidate | OverloadResolutionFailure |
| 100 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | c2.NotifyFilesChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:256 |
| 100 | c2.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray | resolved | double?[] System.Collections.Generic.IEnumerable<double?>.ToArray<double?>() |
| 100 | c2.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<double?> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double?>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double?>) |
| 101 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | True | candidate | OverloadResolutionFailure |
| 102 | c2.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 102 | raw.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<double?>.SequenceEqual<double?>(System.Collections.Generic.IEnumerable<double?>) |
| 102 | c2.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<double?> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double?>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double?>) |
| 103 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | True | candidate | OverloadResolutionFailure |
| 105 | Check | candidate | OverloadResolutionFailure |
| 107 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 107 | c.NotifyFilesChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:256 |
| 108 | SetIncoming | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 108 | c.NotifyFilesChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:256 |
| 109 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 109 | True | candidate | OverloadResolutionFailure |
| 110 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 110 | True | candidate | OverloadResolutionFailure |
| 111 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 111 | True | candidate | OverloadResolutionFailure |
| 113 | Check | candidate | OverloadResolutionFailure |
| 115 | RefreshFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | c.NotifyFilesChanged | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.NotifyFilesChanged() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:256 |
| 116 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | True | candidate | OverloadResolutionFailure |
| 118 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 118 | True | candidate | OverloadResolutionFailure |
| 119 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 119 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | await | 비동기 완료를 기다립니다: await Check("refresh_scope_clean_tab_entry_checks_current_authority_without_catalog_or_final_reload",async()=> { var(f,b,c)=await RefreshFixture();var loads=f.Loads;var reads=b.Reads;var checks=f.Ensures;var raw=c.Snapshot.Points. |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_scope_clean_tab_entry_checks_current_authority_without_catalog_or_final_reload",async()=> { var(f,b,c)=await RefreshFixture();var loads=f.Loads;var reads=b.Reads;var checks=f.Ensures;var raw=c.Snapshot.Poi… |
| 19 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await RefreshFixture() |
| 19 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.ToArray() |
| 19 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 19 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 19 | local-declaration | 지역 변수를 선언합니다: var checks=f.Ensures; |
| 19 | local-declaration | 지역 변수를 선언합니다: var raw=c.Snapshot.Points.ToArray(); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: checks=f.Ensures |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: raw=c.Snapshot.Points.ToArray() |
| 20 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 20 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=0; i<3; i++) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: i=0 |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads&&b.Reads==reads&&f.Ensures==checks+3&&c.Snapshot.Points.SequenceEqual(raw)&&f.Executed.Count==0&&f.Saves==0&&!c.IsBusy) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.SequenceEqual(raw) |
| 23 | await | 비동기 완료를 기다립니다: await Check("refresh_scope_clean_ensureloaded_from_worker_keeps_selection_checks_and_changed_observers_on_owner",async()=> { var(f,b,c)=await RefreshFixture();var wrong=false;var calls=0;var loads=f.Loads;var reads=b.Reads; f.Ensu |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_scope_clean_ensureloaded_from_worker_keeps_selection_checks_and_changed_observers_on_owner",async()=> { var(f,b,c)=await RefreshFixture();var wrong=false;var calls=0;var loads=f.Loads;var reads=b.Reads; f.… |
| 25 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await RefreshFixture() |
| 25 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 25 | local-declaration | 지역 변수를 선언합니다: var wrong=false; |
| 25 | local-declaration | 지역 변수를 선언합니다: var calls=0; |
| 25 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 25 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: wrong=false |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: calls=0 |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 26 | assignment | 값을 대상에 대입합니다: f.EnsureHook=()=>{calls++;wrong&#124;=!Application.Current.Dispatcher.CheckAccess();} |
| 26 | assignment | 값을 대상에 대입합니다: wrong&#124;=!Application.Current.Dispatcher.CheckAccess() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Application.Current.Dispatcher.CheckAccess() |
| 27 | assignment | 값을 대상에 대입합니다: wrong&#124;=!Application.Current.Dispatcher.CheckAccess() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Application.Current.Dispatcher.CheckAccess() |
| 27 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>wrong&#124;=!Application.Current.Dispatcher.CheckAccess() |
| 28 | await | 비동기 완료를 기다립니다: await Task.Run(()=>c.EnsureLoaded()) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>c.EnsureLoaded()) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!wrong&&calls==1&&f.Loads==loads&&b.Reads==reads&&!c.IsBusy&&f.Executed.Count==0&&f.Saves==0) |
| 31 | await | 비동기 완료를 기다립니다: await Check("refresh_scope_actual_idle_csv_watcher_marks_dirty_without_reads_then_tab_entry_merges_once",async()=> { var(f,b,c)=await RefreshFixture();var directory=Path.Combine(f.StateDirectory,"Watch");Directory.CreateDirectory( |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_scope_actual_idle_csv_watcher_marks_dirty_without_reads_then_tab_entry_merges_once",async()=> { var(f,b,c)=await RefreshFixture();var directory=Path.Combine(f.StateDirectory,"Watch");Directory.CreateDirect… |
| 33 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await RefreshFixture() |
| 33 | assignment | 값을 대상에 대입합니다: f.WatchRoots=[directory] |
| 33 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Watch") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 33 | local-declaration | 지역 변수를 선언합니다: var directory=Path.Combine(f.StateDirectory,"Watch"); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.Combine(f.StateDirectory,"Watch") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileEpoch(c) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnableAutomaticUpdates() |
| 34 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 34 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 34 | local-declaration | 지역 변수를 선언합니다: var epoch=FileEpoch(c); |
| 34 | local-declaration | 지역 변수를 선언합니다: var raw=c.Snapshot.Points[0].OriginalXUm; |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: epoch=FileEpoch(c) |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: raw=c.Snapshot.Points[0].OriginalXUm |
| 35 | try | 예외 처리 범위입니다: try |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f,"watched-external",7,DateTimeOffset.UtcNow.AddMinutes(2)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 38 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(path,"synthetic notification "+n) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,"external.csv") |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(path,"synthetic notification "+n) |
| 38 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=0; n<10; n++) |
| 38 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(directory,"external.csv"); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(directory,"external.csv") |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: n=0 |
| 39 | await | 비동기 완료를 기다립니다: await Until(()=>FileEpoch(c)>epoch) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(()=>FileEpoch(c)>epoch) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileEpoch(c) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads&&b.Reads==reads&&c.Snapshot.Points[0].OriginalXUm==raw&&!c.IsBusy&&File.Exists(path)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Exists(path) |
| 41 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads+1&&b.Reads>reads&&c.Snapshot.Points[0].WorkingXUm==7&&c.Snapshot.Points[0].Source=="IMPORTED") |
| 42 | assignment | 값을 대상에 대입합니다: loads=f.Loads |
| 42 | assignment | 값을 대상에 대입합니다: reads=b.Reads |
| 42 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads&&b.Reads==reads&&f.Saves==0&&f.Executed.Count==0) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.DisableAutomaticUpdates() |
| 44 | finally | 종료 정리 구간입니다: finally |
| 46 | await | 비동기 완료를 기다립니다: await Check("refresh_scope_actual_busy_csv_watcher_does_not_delay_successful_measurement_with_catalog_or_final_read",async()=> { var(f,b,c)=await RefreshFixture();var directory=Path.Combine(f.StateDirectory,"Watch");Directory.Crea |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_scope_actual_busy_csv_watcher_does_not_delay_successful_measurement_with_catalog_or_final_read",async()=> { var(f,b,c)=await RefreshFixture();var directory=Path.Combine(f.StateDirectory,"Watch");Directory.… |
| 48 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await RefreshFixture() |
| 48 | assignment | 값을 대상에 대입합니다: f.WatchRoots=[directory] |
| 48 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Watch") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 48 | local-declaration | 지역 변수를 선언합니다: var directory=Path.Combine(f.StateDirectory,"Watch"); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.Combine(f.StateDirectory,"Watch") |
| 49 | assignment | 값을 대상에 대입합니다: f.BeforePointResult=(_,token)=>release.Task.WaitAsync(token) |
| 49 | assignment | 값을 대상에 대입합니다: f.NewX=2.5 |
| 49 | assignment | 값을 대상에 대입합니다: f.NewY=-1.25 |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 49 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileEpoch(c) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: phases.Add(c.Snapshot.ProgressStage) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnableAutomaticUpdates() |
| 50 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>phases.Add(c.Snapshot.ProgressStage) |
| 50 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 50 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 50 | local-declaration | 지역 변수를 선언합니다: var epoch=FileEpoch(c); |
| 50 | local-declaration | 지역 변수를 선언합니다: var phases=new List<string>(); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: epoch=FileEpoch(c) |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: phases=new List<string>() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 51 | local-declaration | 지역 변수를 선언합니다: var measuring=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: measuring=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 52 | try | 예외 처리 범위입니다: try |
| 54 | await | 비동기 완료를 기다립니다: await f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f,"watched-while-measuring",9,DateTimeOffset.UtcNow.AddMinutes(2)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 55 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(Path.Combine(directory,"measurement.csv"),"synthetic source notification") |
| 55 | await | 비동기 완료를 기다립니다: await Until(()=>FileEpoch(c)>epoch) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(Path.Combine(directory,"measurement.csv"),"synthetic source notification") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,"measurement.csv") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(()=>FileEpoch(c)>epoch) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileEpoch(c) |
| 56 | await | 비동기 완료를 기다립니다: await measuring |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy&&f.Loads==loads&&b.Reads==reads) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&f.Loads==loads&&b.Reads==reads&&c.Snapshot.Points[0].WorkingXUm==2.5&&c.Snapshot.Points[0].OriginalXUm==2.5&&!phases.Contains("REFRESHING")&&f.Saves==0) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: phases.Contains("REFRESHING") |
| 58 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads+1&&c.Snapshot.Points[0].WorkingXUm==9) |
| 60 | await | 비동기 완료를 기다립니다: await measuring |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.DisableAutomaticUpdates() |
| 60 | finally | 종료 정리 구간입니다: finally |
| 62 | await | 비동기 완료를 기다립니다: await Check("refresh_scope_dirty_file_notifications_do_not_attach_full_sync_to_measure_move_force_copy_or_level_changes",async()=> { var(f,b,c)=await RefreshFixture();var loads=f.Loads;var reads=b.Reads;var ensures=f.Ensures;var p |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_scope_dirty_file_notifications_do_not_attach_full_sync_to_measure_move_force_copy_or_level_changes",async()=> { var(f,b,c)=await RefreshFixture();var loads=f.Loads;var reads=b.Reads;var ensures=f.Ensures;v… |
| 64 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await RefreshFixture() |
| 64 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: phases.Add(c.Snapshot.ProgressStage) |
| 64 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>phases.Add(c.Snapshot.ProgressStage) |
| 64 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 64 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 64 | local-declaration | 지역 변수를 선언합니다: var ensures=f.Ensures; |
| 64 | local-declaration | 지역 변수를 선언합니다: var phases=new List<string>(); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: ensures=f.Ensures |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: phases=new List<string>() |
| 65 | assignment | 값을 대상에 대입합니다: f.PointHook=_=>c.NotifyFilesChanged() |
| 65 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyFilesChanged() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 66 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P3"]) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P3"]) |
| 67 | assignment | 값을 대상에 대입합니다: ForcedXUm=4 |
| 67 | assignment | 값을 대상에 대입합니다: ForcedYUm=-1 |
| 67 | assignment | 값을 대상에 대입합니다: Reason="explicit residual input" |
| 67 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=4,ForcedYUm=-1,Reason="explicit residual input"}) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyFilesChanged() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=4,ForcedYUm=-1,Reason="explicit residual input"}) |
| 68 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 68 | assignment | 값을 대상에 대입합니다: Reason="working copy only" |
| 68 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="working copy only"}) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="working copy only"}) |
| 69 | assignment | 값을 대상에 대입합니다: LevelMetric="MAX_AXIS" |
| 69 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=[3,6,12] |
| 69 | assignment | 값을 대상에 대입합니다: LevelNames=["A","B","C","D"] |
| 69 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,[],r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=[3,6,12],LevelNames=["A","B","C","D"]}) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,[],r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=[3,6,12],LevelNames=["A","B","C","D"]}) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads&&b.Reads==reads&&f.Ensures>=ensures+4&&f.Saves==0&&f.Executed.SequenceEqual(["P1","P3"])&&!phases.Contains("REFRESHING")) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P3"]) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: phases.Contains("REFRESHING") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p=>p.Key=="P2").WorkingXUm==4&&c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm==1) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 73 | await | 비동기 완료를 기다립니다: await Check("refresh_scope_busy_explicit_review_notification_defers_both_reads_until_later_explicit_sync",async()=> { var(f,b,c)=await RefreshFixture();var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsync |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_scope_busy_explicit_review_notification_defers_both_reads_until_later_explicit_sync",async()=> { var(f,b,c)=await RefreshFixture();var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsA… |
| 75 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await RefreshFixture() |
| 75 | assignment | 값을 대상에 대입합니다: f.BeforePointResult=(_,token)=>release.Task.WaitAsync(token) |
| 75 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 75 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 76 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 76 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 76 | local-declaration | 지역 변수를 선언합니다: var measuring=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]); |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: measuring=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 77 | try | 예외 처리 범위입니다: try |
| 79 | await | 비동기 완료를 기다립니다: await f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f,"real-other-review",8,DateTimeOffset.UtcNow.AddMinutes(2)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 80 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 80 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=0; n<4; n++) |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: n=0 |
| 81 | await | 비동기 완료를 기다립니다: await measuring |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy&&c.Snapshot.SyncPending&&f.Loads==loads&&b.Reads==reads) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&c.Snapshot.SyncPending&&f.Loads==loads&&b.Reads==reads&&c.Snapshot.Points[0].OriginalXUm==f.NewX) |
| 83 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads+1&&b.Reads>reads&&!c.Snapshot.SyncPending&&c.Snapshot.Points[0].WorkingXUm==8&&f.Saves==0) |
| 85 | await | 비동기 완료를 기다립니다: await measuring |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 85 | finally | 종료 정리 구간입니다: finally |
| 87 | await | 비동기 완료를 기다립니다: await Check("refresh_scope_saved_bulk_init_undo_redo_still_read_final_snapshot_without_catalog_reload",async()=> { var(f,b,c)=await RefreshFixture();var loads=f.Loads;var reads=b.Reads;f.SaveHook=_=>{c.NotifyFilesChanged();return  |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_scope_saved_bulk_init_undo_redo_still_read_final_snapshot_without_catalog_reload",async()=> { var(f,b,c)=await RefreshFixture();var loads=f.Loads;var reads=b.Reads;f.SaveHook=_=>{c.NotifyFilesChanged();ret… |
| 89 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await RefreshFixture() |
| 89 | assignment | 값을 대상에 대입합니다: f.SaveHook=_=>{c.NotifyFilesChanged();return Task.CompletedTask;} |
| 89 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyFilesChanged() |
| 89 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 89 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 89 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 90 | foreach | 컬렉션 요소를 순회합니다: foreach (var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets}) |
| 92 | assignment | 값을 대상에 대입합니다: reads=b.Reads |
| 92 | await | 비동기 완료를 기다립니다: await Do(c,action) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,action) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads&&b.Reads>reads&&c.Snapshot.LastSaveVerificationCode=="VERIFIED"&&c.Snapshot.FinalOffsetRevisionId==c.Snapshot.ActiveRevisionId) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==4&&f.Executed.Count==0&&c.Snapshot.Points.All(p=>p.BaseXUm==0&&p.IsMeasurementOffsetInitialized)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.BaseXUm==0&&p.IsMeasurementOffsetInitialized) |
| 96 | await | 비동기 완료를 기다립니다: await Check("refresh_scope_failed_measurement_and_failed_write_do_not_start_queued_catalog_reload",async()=> { var(f,b,c)=await RefreshFixture();var loads=f.Loads;var reads=b.Reads;c.NotifyFilesChanged();f.FailKey="P1"; await Thro |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_scope_failed_measurement_and_failed_write_do_not_start_queued_catalog_reload",async()=> { var(f,b,c)=await RefreshFixture();var loads=f.Loads;var reads=b.Reads;c.NotifyFilesChanged();f.FailKey="P1"; await … |
| 98 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await RefreshFixture() |
| 98 | assignment | 값을 대상에 대입합니다: f.FailKey="P1" |
| 98 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyFilesChanged() |
| 98 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 98 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 99 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"])) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"])) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads&&b.Reads==reads&&c.Snapshot.HasIncomplete&&!c.IsBusy&&f.Saves==0) |
| 100 | assignment | 값을 대상에 대입합니다: var(g,b2,c2)=await RefreshFixture() |
| 100 | assignment | 값을 대상에 대입합니다: loads=g.Loads |
| 100 | assignment | 값을 대상에 대입합니다: reads=b2.Reads |
| 100 | assignment | 값을 대상에 대입합니다: g.FailSave=true |
| 100 | assignment | 값을 대상에 대입합니다: g.SaveHook=_=>{c2.NotifyFilesChanged();return Task.CompletedTask;} |
| 100 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c2.NotifyFilesChanged() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c2.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c2.Snapshot.Points.Select(p=>p.OriginalXUm) |
| 100 | local-declaration | 지역 변수를 선언합니다: var raw=c2.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray(); |
| 100 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: raw=c2.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray() |
| 101 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c2,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c2,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c2,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(g.Loads==loads&&b2.Reads==reads&&g.Saves==0&&c2.Snapshot.Points.All(p=>p.BaseXUm==0)&&raw.SequenceEqual(c2.Snapshot.Points.Select(p=>p.OriginalXUm))) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c2.Snapshot.Points.All(p=>p.BaseXUm==0) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: raw.SequenceEqual(c2.Snapshot.Points.Select(p=>p.OriginalXUm)) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c2.Snapshot.Points.Select(p=>p.OriginalXUm) |
| 103 | assignment | 값을 대상에 대입합니다: g.FailSave=false |
| 103 | await | 비동기 완료를 기다립니다: await Do(c2,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c2,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(g.Saves==1&&g.Loads==loads&&b2.Reads>reads) |
| 105 | await | 비동기 완료를 기다립니다: await Check("refresh_scope_file_epoch_arriving_during_load_is_retained_for_next_tab_entry_not_lost_or_drained",async()=> { var(f,b,c)=await RefreshFixture();SetIncoming(f,"first-observed",7,DateTimeOffset.UtcNow.AddMinutes(2));c.N |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_scope_file_epoch_arriving_during_load_is_retained_for_next_tab_entry_not_lost_or_drained",async()=> { var(f,b,c)=await RefreshFixture();SetIncoming(f,"first-observed",7,DateTimeOffset.UtcNow.AddMinutes(2))… |
| 107 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await RefreshFixture() |
| 107 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f,"first-observed",7,DateTimeOffset.UtcNow.AddMinutes(2)) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(2) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyFilesChanged() |
| 107 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 108 | assignment | 값을 대상에 대입합니다: f.LoadHook=(_,_)=>{f.LoadHook=null;SetIncoming(f,"during-load-newer",9,DateTimeOffset.UtcNow.AddMinutes(3));c.NotifyFilesChanged();return Task.CompletedTask;} |
| 108 | assignment | 값을 대상에 대입합니다: f.LoadHook=null |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIncoming(f,"during-load-newer",9,DateTimeOffset.UtcNow.AddMinutes(3)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(3) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyFilesChanged() |
| 108 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 109 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads+1&&c.Snapshot.Points[0].WorkingXUm==7) |
| 110 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads+2&&c.Snapshot.Points[0].WorkingXUm==9) |
| 111 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads+2&&b.Reads==reads&&f.Saves==0&&f.Executed.Count==0) |
| 111 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 113 | await | 비동기 완료를 기다립니다: await Check("refresh_scope_dirty_notification_does_not_bypass_required_current_authority_or_stale_action_guard",async()=> { var(f,b,c)=await RefreshFixture();var loads=f.Loads;var ensures=f.Ensures;c.NotifyFilesChanged();f.Stale=t |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_scope_dirty_notification_does_not_bypass_required_current_authority_or_stale_action_guard",async()=> { var(f,b,c)=await RefreshFixture();var loads=f.Loads;var ensures=f.Ensures;c.NotifyFilesChanged();f.Sta… |
| 115 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await RefreshFixture() |
| 115 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 115 | await | 비동기 완료를 기다립니다: await RefreshFixture() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFixture() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyFilesChanged() |
| 115 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 115 | local-declaration | 지역 변수를 선언합니다: var ensures=f.Ensures; |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: ensures=f.Ensures |
| 116 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"])) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"])) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Ensures>ensures&&f.Executed.Count==0&&f.Saves==0) |
| 118 | assignment | 값을 대상에 대입합니다: f.Stale=false |
| 118 | assignment | 값을 대상에 대입합니다: loads=f.Loads |
| 118 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Ensures>ensures&&!c.IsBusy) |
| 118 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 119 | assignment | 값을 대상에 대입합니다: ensures=f.Ensures |
| 119 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Ensures==ensures+1&&f.Loads>=loads&&f.Executed.Count==0&&f.Saves==0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunRefreshScopeChecks"]
 N0["L20 for"]
 M -->|포함| N0
 N1["L35 try"]
 M -->|포함| N1
 N2["L38 for"]
 N1 -->|포함| N2
 N3["L44 finally"]
 N1 -->|포함| N3
 N4["L52 try"]
 M -->|포함| N4
 N5["L60 finally"]
 N4 -->|포함| N5
 N6["L77 try"]
 M -->|포함| N6
 N7["L80 for"]
 N6 -->|포함| N7
 N8["L85 finally"]
 N6 -->|포함| N8
 N9["L90 foreach"]
 M -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
