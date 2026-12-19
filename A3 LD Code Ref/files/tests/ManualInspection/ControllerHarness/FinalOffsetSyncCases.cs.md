# tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 28a840c2766f389d63b8e9813372e4d203707ac81013c37362e57e8a63d42e9b |
| 파일 분류 | code |
| 원본 크기/행 | 20,539 bytes / 218 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/bd9c2a948da35c33da8a.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–218 | Program |
| FinalBackend | ClassDeclaration | 187–217 | FinalBackend:IManualInspectionBackend |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunFinalOffsetSyncChecks | MethodDeclaration | L8–174 | System.Threading.Tasks.Task Program.RunFinalOffsetSyncChecks() |
| Saved | MethodDeclaration | L176–179 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot Program.Saved(Drilling.UI.Menu.Menus.CManualInspectionSource, string, double) |
| LoadedFinal | MethodDeclaration | L181–185 | System.Threading.Tasks.Task<(Program.FakeBackend Fake, Program.FinalBackend Backend, Drilling.UI.Menu.Menus.CManualInspectionController Controller)> Program.LoadedFinal() |
| WatchRoots | PropertyDeclaration | L189–189 | System.Collections.Generic.IReadOnlyList<string> Program.FinalBackend.WatchRoots |
| Saved | FieldDeclaration | L190–190 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Program.FinalBackend.Saved |
| Exported | FieldDeclaration | L190–190 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Program.FinalBackend.Exported |
| FailRead | FieldDeclaration | L191–191 | bool Program.FinalBackend.FailRead |
| UseCurrent | FieldDeclaration | L191–191 | bool Program.FinalBackend.UseCurrent |
| CaptureBeforeRead | FieldDeclaration | L191–191 | bool Program.FinalBackend.CaptureBeforeRead |
| Reads | FieldDeclaration | L191–191 | int Program.FinalBackend.Reads |
| Exports | FieldDeclaration | L191–191 | int Program.FinalBackend.Exports |
| ExportedPath | FieldDeclaration | L191–191 | string? Program.FinalBackend.ExportedPath |
| ReadHook | FieldDeclaration | L192–192 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FinalBackend.ReadHook |
| IsSimulation | PropertyDeclaration | L193–193 | bool Program.FinalBackend.IsSimulation |
| StateDirectory | PropertyDeclaration | L193–193 | string Program.FinalBackend.StateDirectory |
| ConsumedMeasurements | PropertyDeclaration | L194–194 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Program.FinalBackend.ConsumedMeasurements |
| LoadAsync | MethodDeclaration | L195–195 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.FinalBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| EnsureCurrentAsync | MethodDeclaration | L196–196 | System.Threading.Tasks.Task Program.FinalBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| GuardOperation | MethodDeclaration | L197–197 | void Program.FinalBackend.GuardOperation() |
| ExecutePointAsync | MethodDeclaration | L198–199 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.FinalBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L200–201 | System.Threading.Tasks.Task Program.FinalBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| SaveAsync | MethodDeclaration | L202–203 | System.Threading.Tasks.Task<string> Program.FinalBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| SaveCumulativeAsync | MethodDeclaration | L204–205 | System.Threading.Tasks.Task<string> Program.FinalBackend.SaveCumulativeAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| ReadSavedOffsetSnapshotAsync | MethodDeclaration | L206–213 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.FinalBackend.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| Current | LocalFunctionStatement | L208–209 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Current() |
| ExportFinalOffsetBundleAsync | MethodDeclaration | L214–215 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.FinalBackend.ExportFinalOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| Stop | MethodDeclaration | L216–216 | void Program.FinalBackend.Stop() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunFinalOffsetSyncChecks` · L8–174

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:8–174](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L8-L174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunFinalOffsetSyncChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Check | candidate | OverloadResolutionFailure |
| 12 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 15 | True | candidate | OverloadResolutionFailure |
| 16 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | True | candidate | OverloadResolutionFailure |
| 18 | Check | candidate | OverloadResolutionFailure |
| 20 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | c.Snapshot.CandidateRows.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 20 | c.Snapshot.Points.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 21 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 22 | True | candidate | OverloadResolutionFailure |
| 22 | c.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 22 | c.Snapshot.Points.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 23 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | True | candidate | OverloadResolutionFailure |
| 25 | Check | candidate | OverloadResolutionFailure |
| 27 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | c.Snapshot.CandidateRows.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 28 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | c.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 30 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | True | candidate | OverloadResolutionFailure |
| 32 | Check | candidate | OverloadResolutionFailure |
| 34 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | c.Snapshot.CandidateRows.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 36 | c.Snapshot.Points.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 37 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 38 | True | candidate | OverloadResolutionFailure |
| 39 | True | candidate | OverloadResolutionFailure |
| 39 | c.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 39 | c.Snapshot.Points.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 40 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | True | candidate | OverloadResolutionFailure |
| 42 | Check | candidate | OverloadResolutionFailure |
| 44 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 46 | True | candidate | OverloadResolutionFailure |
| 47 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | True | candidate | OverloadResolutionFailure |
| 49 | Check | candidate | OverloadResolutionFailure |
| 51 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | f.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 52 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 52 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | c.RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1479 |
| 54 | f.CancelObserved.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 54 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 54 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 55 | True | candidate | OverloadResolutionFailure |
| 56 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 56 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | True | candidate | OverloadResolutionFailure |
| 58 | Check | candidate | OverloadResolutionFailure |
| 60 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>) |
| 61 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>) |
| 62 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | c.Snapshot.FinalOffsetPoints.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiOffset>.All<Drilling.UI.Views.CManualInspectionUiOffset>(System.Func<Drilling.UI.Views.CManualInspectionUiOffset, bool>) |
| 63 | True | candidate | OverloadResolutionFailure |
| 63 | c.Snapshot.FinalInitializedPointKeys.SetEquals | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 63 | c.Snapshot.FinalAppliedPointKeys.SetEquals | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 64 | True | candidate | OverloadResolutionFailure |
| 66 | Check | candidate | OverloadResolutionFailure |
| 68 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | True | candidate | OverloadResolutionFailure |
| 69 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 70 | True | candidate | OverloadResolutionFailure |
| 71 | c.Snapshot.FinalOffsetStatusText.Contains | resolved | bool string.Contains(string) |
| 73 | Check | candidate | OverloadResolutionFailure |
| 75 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 75 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 76 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 76 | True | candidate | OverloadResolutionFailure |
| 78 | Check | candidate | OverloadResolutionFailure |
| 80 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | f.Source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 81 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 82 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 82 | True | candidate | OverloadResolutionFailure |
| 83 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Check | candidate | OverloadResolutionFailure |
| 87 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | True | candidate | OverloadResolutionFailure |
| 88 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | True | candidate | OverloadResolutionFailure |
| 89 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | True | candidate | OverloadResolutionFailure |
| 90 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | True | candidate | OverloadResolutionFailure |
| 92 | Check | candidate | OverloadResolutionFailure |
| 94 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | c.Snapshot.CandidateRows.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 95 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 96 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | True | candidate | OverloadResolutionFailure |
| 97 | c.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 98 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | True | candidate | OverloadResolutionFailure |
| 100 | Check | candidate | OverloadResolutionFailure |
| 102 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | c.Snapshot.CandidateRows.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 103 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 103 | True | candidate | OverloadResolutionFailure |
| 103 | c.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 105 | Check | candidate | OverloadResolutionFailure |
| 107 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 107 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 108 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 108 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 109 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 109 | entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 109 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 110 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 110 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 110 | True | candidate | OverloadResolutionFailure |
| 111 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 111 | Task.WhenAll | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WhenAll(params System.ReadOnlySpan<System.Threading.Tasks.Task>) |
| 111 | True | candidate | OverloadResolutionFailure |
| 113 | Check | candidate | OverloadResolutionFailure |
| 115 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 116 | f.Source.Points.Select(point=>point.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 116 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 117 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 117 | True | candidate | OverloadResolutionFailure |
| 118 | c.Snapshot.FinalOffsetStatusText.Contains | resolved | bool string.Contains(string) |
| 120 | Check | candidate | OverloadResolutionFailure |
| 122 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 123 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 124 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 124 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 125 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 125 | entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 125 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 126 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 126 | Task.WhenAll | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WhenAll(params System.ReadOnlySpan<System.Threading.Tasks.Task>) |
| 127 | True | candidate | OverloadResolutionFailure |
| 127 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | Check | candidate | OverloadResolutionFailure |
| 131 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 132 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 133 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 133 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 134 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 134 | entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 134 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 135 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 136 | f.Source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 136 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 137 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 137 | Task.WhenAll | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WhenAll(params System.ReadOnlySpan<System.Threading.Tasks.Task>) |
| 138 | True | candidate | OverloadResolutionFailure |
| 138 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | Check | candidate | OverloadResolutionFailure |
| 142 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | f.Source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 142 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 143 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 143 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 144 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 144 | True | candidate | OverloadResolutionFailure |
| 146 | Check | candidate | OverloadResolutionFailure |
| 148 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | c.Snapshot.CandidateRows.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 151 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 151 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 152 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 152 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 152 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 153 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 153 | entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 153 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 154 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 154 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 155 | True | candidate | OverloadResolutionFailure |
| 156 | c.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 158 | Check | candidate | OverloadResolutionFailure |
| 160 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 162 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 162 | True | candidate | OverloadResolutionFailure |
| 163 | Until | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | True | candidate | OverloadResolutionFailure |
| 165 | Check | candidate | OverloadResolutionFailure |
| 167 | LoadedFinal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 167 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 168 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 169 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 169 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 170 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 170 | entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 170 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 170 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 171 | cancel.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 171 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 171 | True | candidate | OverloadResolutionFailure |
| 172 | c.NotifyExternalReviewChangedAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.NotifyExternalReviewChangedAsync(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:262 |
| 172 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | await | 비동기 완료를 기다립니다: await Check("final_saved_snapshot_is_separate_from_residual_and_engine_baseline",async()=> { var(f,backend,c)=await LoadedFinal();var raw=c.Snapshot.Points[0].WorkingXUm; backend.Saved=Saved(f.Source,"EXTERNAL-FINE",12); await c.N |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_snapshot_is_separate_from_residual_and_engine_baseline",async()=> { var(f,backend,c)=await LoadedFinal();var raw=c.Snapshot.Points[0].WorkingXUm; backend.Saved=Saved(f.Source,"EXTERNAL-FINE",12); await… |
| 12 | assignment | 값을 대상에 대입합니다: var(f,backend,c)=await LoadedFinal() |
| 12 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 12 | local-declaration | 지역 변수를 선언합니다: var raw=c.Snapshot.Points[0].WorkingXUm; |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: raw=c.Snapshot.Points[0].WorkingXUm |
| 13 | assignment | 값을 대상에 대입합니다: backend.Saved=Saved(f.Source,"EXTERNAL-FINE",12) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"EXTERNAL-FINE",12) |
| 14 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.FinalOffsetFileName=="EXTERNAL-FINE.csv") |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,12) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[0].WorkingXUm==raw&&f.Saves==0&&f.Executed.Count==0) |
| 18 | await | 비동기 완료를 기다립니다: await Check("final_saved_refresh_preserves_unapplied_candidate_and_native_raw",async()=> { var(f,b,c)=await LoadedFinal();await Prepared(c);var before=c.Snapshot.CandidateRows.ToArray();var raw=c.Snapshot.Points.ToArray();var load |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_refresh_preserves_unapplied_candidate_and_native_raw",async()=> { var(f,b,c)=await LoadedFinal();await Prepared(c);var before=c.Snapshot.CandidateRows.ToArray();var raw=c.Snapshot.Points.ToArray();var … |
| 20 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 20 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 20 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.ToArray() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.ToArray() |
| 20 | local-declaration | 지역 변수를 선언합니다: var before=c.Snapshot.CandidateRows.ToArray(); |
| 20 | local-declaration | 지역 변수를 선언합니다: var raw=c.Snapshot.Points.ToArray(); |
| 20 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: before=c.Snapshot.CandidateRows.ToArray() |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: raw=c.Snapshot.Points.ToArray() |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 21 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"ROUGH-AFTER-DRAFT",18) |
| 21 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"ROUGH-AFTER-DRAFT",18) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.SyncPending&&c.Snapshot.CandidateRows.SequenceEqual(before)&&c.Snapshot.Points.SequenceEqual(raw)&&f.Loads==loads) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(before) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.SequenceEqual(raw) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,18) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.ActiveRevisionId=="INITIAL"&&f.Saves==0) |
| 25 | await | 비동기 완료를 기다립니다: await Check("final_saved_refresh_during_offset_init_preserves_pending_replacement",async()=> { var(f,b,c)=await LoadedFinal();await StageLegacyInitDraft(c);var before=c.Snapshot.CandidateRows.ToArray(); b.Saved=Saved(f.Source,"SIM |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_refresh_during_offset_init_preserves_pending_replacement",async()=> { var(f,b,c)=await LoadedFinal();await StageLegacyInitDraft(c);var before=c.Snapshot.CandidateRows.ToArray(); b.Saved=Saved(f.Source,… |
| 27 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 27 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 27 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.ToArray() |
| 27 | local-declaration | 지역 변수를 선언합니다: var before=c.Snapshot.CandidateRows.ToArray(); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: before=c.Snapshot.CandidateRows.ToArray() |
| 28 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"SIMPLE-WHILE-INIT",9) |
| 28 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"SIMPLE-WHILE-INIT",9) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&c.Snapshot.OffsetInitPending&&c.Snapshot.CandidateRows.SequenceEqual(before)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(before) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,9) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Executed.Count==0) |
| 32 | await | 비동기 완료를 기다립니다: await Check("final_saved_refresh_preserves_explicit_file_workspace_and_its_candidate",async()=> { var(f,b,c)=await LoadedFinal();f.FileSources["selected-archive.csv"]=f.Source with { SourcePath="selected-archive.csv" }; await Do(c |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_refresh_preserves_explicit_file_workspace_and_its_candidate",async()=> { var(f,b,c)=await LoadedFinal();f.FileSources["selected-archive.csv"]=f.Source with { SourcePath="selected-archive.csv" }; await … |
| 34 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 34 | assignment | 값을 대상에 대입합니다: f.FileSources["selected-archive.csv"]=f.Source with { SourcePath="selected-archive.csv" } |
| 34 | assignment | 값을 대상에 대입합니다: SourcePath="selected-archive.csv" |
| 34 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 35 | assignment | 값을 대상에 대입합니다: ResultPath="selected-archive.csv" |
| 35 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="selected-archive.csv" }) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="selected-archive.csv" }) |
| 36 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.ToArray() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.ToArray() |
| 36 | local-declaration | 지역 변수를 선언합니다: var candidate=c.Snapshot.CandidateRows.ToArray(); |
| 36 | local-declaration | 지역 변수를 선언합니다: var points=c.Snapshot.Points.ToArray(); |
| 36 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: candidate=c.Snapshot.CandidateRows.ToArray() |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: points=c.Snapshot.Points.ToArray() |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 37 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"LATEST-WHILE-ARCHIVE",21) |
| 37 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"LATEST-WHILE-ARCHIVE",21) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.SourcePath=="selected-archive.csv") |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CanReturnToPreviousWorkspace&&c.Snapshot.CandidateRows.SequenceEqual(candidate)&&c.Snapshot.Points.SequenceEqual(points)&&f.Loads==loads) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(candidate) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.SequenceEqual(points) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,21) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 42 | await | 비동기 완료를 기다립니다: await Check("final_saved_refresh_during_incomplete_measurement_preserves_remaining",async()=> { var(f,b,c)=await LoadedFinal();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var loads |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_refresh_during_incomplete_measurement_preserves_remaining",async()=> { var(f,b,c)=await LoadedFinal();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var l… |
| 44 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 44 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 44 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 44 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 44 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 45 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"FINAL-WITH-REMAINING",7) |
| 45 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"FINAL-WITH-REMAINING",7) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&c.Snapshot.RemainingCount==1&&c.Snapshot.CompletedCount==1&&f.Loads==loads) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,7) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 49 | await | 비동기 완료를 기다립니다: await Check("final_saved_refresh_during_busy_does_not_reenter_live_adapter",async()=> { var(f,b,c)=await LoadedFinal();f.Hold=true;var run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]); await f.Entered.Task.WaitAsyn |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_refresh_during_busy_does_not_reenter_live_adapter",async()=> { var(f,b,c)=await LoadedFinal();f.Hold=true;var run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]); await f.Entered.Task.Wait… |
| 51 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 51 | assignment | 값을 대상에 대입합니다: f.Hold=true |
| 51 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 51 | local-declaration | 지역 변수를 선언합니다: var run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 52 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"BUSY-FINAL",8) |
| 52 | await | 비동기 완료를 기다립니다: await f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"BUSY-FINAL",8) |
| 52 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 52 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 52 | local-declaration | 지역 변수를 선언합니다: var previous=c.Snapshot.FinalOffsetPoints["P1"].XUm; |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: previous=c.Snapshot.FinalOffsetPoints["P1"].XUm |
| 53 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy&&f.Loads==loads&&b.Reads==reads&&c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.SyncPending) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,previous) |
| 54 | await | 비동기 완료를 기다립니다: await f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 54 | await | 비동기 완료를 기다립니다: await run |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.RequestStop() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&f.Saves==0) |
| 56 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,8) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==loads&&b.Reads>reads) |
| 58 | await | 비동기 완료를 기다립니다: await Check("final_saved_empty_init_and_real_zero_remain_distinct",async()=> { var(f,b,c)=await LoadedFinal();b.Saved=Saved(f.Source,"ZERO-STATE",0) with { RowCount=2,InitializedRowCount=1,InitializedOffsetKeys=new HashSet<string> |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_empty_init_and_real_zero_remain_distinct",async()=> { var(f,b,c)=await LoadedFinal();b.Saved=Saved(f.Source,"ZERO-STATE",0) with { RowCount=2,InitializedRowCount=1,InitializedOffsetKeys=new HashSet<str… |
| 60 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 60 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"ZERO-STATE",0) |
| 60 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"ZERO-STATE",0) with { RowCount=2,InitializedRowCount=1,InitializedOffsetKeys=new HashSet<string>([f.Source.Points[1].OffsetKey,f.Source.Points[2].OffsetKey]),AppliedPointKeys=new HashSet<string>(["P1","P3"] |
| 61 | assignment | 값을 대상에 대입합니다: RowCount=2 |
| 61 | assignment | 값을 대상에 대입합니다: InitializedRowCount=1 |
| 61 | assignment | 값을 대상에 대입합니다: InitializedOffsetKeys=new HashSet<string>([f.Source.Points[1].OffsetKey,f.Source.Points[2].OffsetKey]) |
| 61 | assignment | 값을 대상에 대입합니다: AppliedPointKeys=new HashSet<string>(["P1","P3"]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>([f.Source.Points[1].OffsetKey,f.Source.Points[2].OffsetKey]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(["P1","P3"]) |
| 62 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.FinalOffsetPoints.Values.All(value=>value.XUm==0)) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.FinalOffsetPoints.Values.All(value=>value.XUm==0) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.FinalInitializedPointKeys.SetEquals(["P2","P3"])&&c.Snapshot.FinalAppliedPointKeys.SetEquals(["P1","P3"])) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.FinalInitializedPointKeys.SetEquals(["P2","P3"]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.FinalAppliedPointKeys.SetEquals(["P1","P3"]) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.FinalOffsetRowCount==2&&c.Snapshot.FinalOffsetInitializedRowCount==1&&f.Saves==0) |
| 66 | await | 비동기 완료를 기다립니다: await Check("final_saved_model_frame_mismatch_clears_old_saved_projection",async()=> { var(f,b,c)=await LoadedFinal();True(c.Snapshot.HasFinalOffsetSnapshot); b.Saved=Saved(f.Source,"WRONG",13) with { RecipeId="OTHER" };await c.No |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_model_frame_mismatch_clears_old_saved_projection",async()=> { var(f,b,c)=await LoadedFinal();True(c.Snapshot.HasFinalOffsetSnapshot); b.Saved=Saved(f.Source,"WRONG",13) with { RecipeId="OTHER" };await … |
| 68 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 68 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasFinalOffsetSnapshot) |
| 69 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"WRONG",13) with { RecipeId="OTHER" } |
| 69 | assignment | 값을 대상에 대입합니다: RecipeId="OTHER" |
| 69 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"WRONG",13) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.FinalOffsetPoints.Count==0&&c.Snapshot.FinalOffsetFilePath=="" &&c.Snapshot.FinalOffsetStatusText.Contains("실패")&&f.Saves==0) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.FinalOffsetStatusText.Contains("실패") |
| 73 | await | 비동기 완료를 기다립니다: await Check("final_saved_nonfinite_or_missing_display_key_is_not_published",async()=> { var(f,b,c)=await LoadedFinal();b.Saved=Saved(f.Source,"INVALID",1) with { ValuesByPointKey=new Dictionary<string,ST_MANUAL_OFFSET>{["P1"]=new( |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_nonfinite_or_missing_display_key_is_not_published",async()=> { var(f,b,c)=await LoadedFinal();b.Saved=Saved(f.Source,"INVALID",1) with { ValuesByPointKey=new Dictionary<string,ST_MANUAL_OFFSET>{["P1"]=… |
| 75 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 75 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"INVALID",1) with { ValuesByPointKey=new Dictionary<string,ST_MANUAL_OFFSET>{["P1"]=new(double.NaN,0)} } |
| 75 | assignment | 값을 대상에 대입합니다: ValuesByPointKey=new Dictionary<string,ST_MANUAL_OFFSET>{["P1"]=new(double.NaN,0)} |
| 75 | assignment | 값을 대상에 대입합니다: ["P1"]=new(double.NaN,0) |
| 75 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"INVALID",1) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{["P1"]=new(double.NaN,0)} |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(double.NaN,0) |
| 76 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasFinalOffsetSnapshot&&f.Saves==0) |
| 78 | await | 비동기 완료를 기다립니다: await Check("final_saved_same_path_changed_sha_replaces_display_without_raw_rewrite",async()=> { var(f,b,c)=await LoadedFinal();var raw=c.Snapshot.Points[0].OriginalXUm;var old=c.Snapshot.FinalOffsetFilePath; b.Saved=b.Saved! with |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_same_path_changed_sha_replaces_display_without_raw_rewrite",async()=> { var(f,b,c)=await LoadedFinal();var raw=c.Snapshot.Points[0].OriginalXUm;var old=c.Snapshot.FinalOffsetFilePath; b.Saved=b.Saved! … |
| 80 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 80 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 80 | local-declaration | 지역 변수를 선언합니다: var raw=c.Snapshot.Points[0].OriginalXUm; |
| 80 | local-declaration | 지역 변수를 선언합니다: var old=c.Snapshot.FinalOffsetFilePath; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: raw=c.Snapshot.Points[0].OriginalXUm |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: old=c.Snapshot.FinalOffsetFilePath |
| 81 | assignment | 값을 대상에 대입합니다: b.Saved=b.Saved! with { ContentSha256="DIFFERENT",RevisionId="REPLACED-IN-PLACE",ValuesByPointKey=f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(19,-2)) } |
| 81 | assignment | 값을 대상에 대입합니다: ContentSha256="DIFFERENT" |
| 81 | assignment | 값을 대상에 대입합니다: RevisionId="REPLACED-IN-PLACE" |
| 81 | assignment | 값을 대상에 대입합니다: ValuesByPointKey=f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(19,-2)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(19,-2)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(19,-2) |
| 82 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.FinalOffsetFilePath==old&&c.Snapshot.FinalOffsetContentSha256=="DIFFERENT"&&c.Snapshot.Points[0].OriginalXUm==raw) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,19) |
| 85 | await | 비동기 완료를 기다립니다: await Check("final_saved_successful_apply_and_undo_immediately_update_saved_metadata",async()=> { var(f,b,c)=await LoadedFinal();b.UseCurrent=true;await Prepared(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply); True(c.Snapshot |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_successful_apply_and_undo_immediately_update_saved_metadata",async()=> { var(f,b,c)=await LoadedFinal();b.UseCurrent=true;await Prepared(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply); True(c.Snap… |
| 87 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 87 | assignment | 값을 대상에 대입합니다: b.UseCurrent=true |
| 87 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 87 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 87 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.FinalOffsetRevisionId=="REV-1") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,3) |
| 89 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.FinalOffsetRevisionId=="REV-2") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,0) |
| 90 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.FinalOffsetRevisionId=="REV-3") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,3) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==3) |
| 92 | await | 비동기 완료를 기다립니다: await Check("final_export_ignores_pending_draft_and_keeps_candidate_unchanged",async()=> { var(f,b,c)=await LoadedFinal();await StageLegacyInitDraft(c);var before=c.Snapshot.CandidateRows.ToArray(); b.Saved=Saved(f.Source,"EXPORT- |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_export_ignores_pending_draft_and_keeps_candidate_unchanged",async()=> { var(f,b,c)=await LoadedFinal();await StageLegacyInitDraft(c);var before=c.Snapshot.CandidateRows.ToArray(); b.Saved=Saved(f.Source,"EXP… |
| 94 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 94 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 94 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.ToArray() |
| 94 | local-declaration | 지역 변수를 선언합니다: var before=c.Snapshot.CandidateRows.ToArray(); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: before=c.Snapshot.CandidateRows.ToArray() |
| 95 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"EXPORT-NEWEST",16) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"EXPORT-NEWEST",16) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"final.json") |
| 95 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.StateDirectory,"final.json"); |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.StateDirectory,"final.json") |
| 96 | assignment | 값을 대상에 대입합니다: ResultPath=path |
| 96 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportFinalOffsets,null,r=>r with { ResultPath=path }) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportFinalOffsets,null,r=>r with { ResultPath=path }) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.Exports==1&&b.ExportedPath==path&&c.Snapshot.IsOffsetEditPending&&c.Snapshot.CandidateRows.SequenceEqual(before)&&f.Saves==0) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(before) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(b.Exported!.ValuesByPointKey["P1"].XUm,16) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.FinalOffsetRevisionId=="EXPORT-NEWEST") |
| 100 | await | 비동기 완료를 기다립니다: await Check("final_snapshot_failed_read_does_not_discard_pending_work",async()=> { var(f,b,c)=await LoadedFinal();await Prepared(c);var before=c.Snapshot.CandidateRows.ToArray();b.FailRead=true; await c.NotifyExternalReviewChanged |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_snapshot_failed_read_does_not_discard_pending_work",async()=> { var(f,b,c)=await LoadedFinal();await Prepared(c);var before=c.Snapshot.CandidateRows.ToArray();b.FailRead=true; await c.NotifyExternalReviewCha… |
| 102 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 102 | assignment | 값을 대상에 대입합니다: b.FailRead=true |
| 102 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 102 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.ToArray() |
| 102 | local-declaration | 지역 변수를 선언합니다: var before=c.Snapshot.CandidateRows.ToArray(); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: before=c.Snapshot.CandidateRows.ToArray() |
| 103 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.CandidateRows.SequenceEqual(before)&&c.Snapshot.SyncPending&&f.Saves==0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(before) |
| 105 | await | 비동기 완료를 기다립니다: await Check("final_snapshot_read_is_single_flight_and_does_not_starve_on_repeated_notifications",async()=> { var(f,b,c)=await LoadedFinal();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously);v |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_snapshot_read_is_single_flight_and_does_not_starve_on_repeated_notifications",async()=> { var(f,b,c)=await LoadedFinal();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronousl… |
| 107 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 107 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 107 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 107 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 108 | assignment | 값을 대상에 대입합니다: b.ReadHook=async token=>{entered.TrySetResult();await release.Task.WaitAsync(token);} |
| 108 | await | 비동기 완료를 기다립니다: await release.Task.WaitAsync(token) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 108 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 109 | await | 비동기 완료를 기다립니다: await entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 109 | local-declaration | 지역 변수를 선언합니다: var first=c.NotifyExternalReviewChangedAsync(); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: first=c.NotifyExternalReviewChangedAsync() |
| 110 | await | 비동기 완료를 기다립니다: await Task.Delay(20) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(20) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.Reads==reads+1) |
| 110 | local-declaration | 지역 변수를 선언합니다: var second=c.NotifyExternalReviewChangedAsync(); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: second=c.NotifyExternalReviewChangedAsync() |
| 111 | assignment | 값을 대상에 대입합니다: b.ReadHook=null |
| 111 | await | 비동기 완료를 기다립니다: await Task.WhenAll(first,second) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(first,second) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasFinalOffsetSnapshot&&f.Saves==0) |
| 113 | await | 비동기 완료를 기다립니다: await Check("final_no_file_snapshot_has_empty_metadata_not_a_saved_zero_file",async()=> { var(f,b,c)=await LoadedFinal();b.Saved=Saved(f.Source,"INITIAL_ZERO",0) with { FilePath="",FileName="",SavedAt=null,ContentSha256="",RowCoun |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_no_file_snapshot_has_empty_metadata_not_a_saved_zero_file",async()=> { var(f,b,c)=await LoadedFinal();b.Saved=Saved(f.Source,"INITIAL_ZERO",0) with { FilePath="",FileName="",SavedAt=null,ContentSha256="",Row… |
| 115 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 115 | assignment | 값을 대상에 대입합니다: FilePath="" |
| 115 | assignment | 값을 대상에 대입합니다: FileName="" |
| 115 | assignment | 값을 대상에 대입합니다: SavedAt=null |
| 115 | assignment | 값을 대상에 대입합니다: ContentSha256="" |
| 115 | assignment | 값을 대상에 대입합니다: RowCount=0 |
| 115 | assignment | 값을 대상에 대입합니다: InitializedRowCount=0 |
| 115 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"INITIAL_ZERO",0) |
| 115 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"INITIAL_ZERO",0) with { FilePath="",FileName="",SavedAt=null,ContentSha256="",RowCount=0,InitializedRowCount=0, AppliedPointKeys=new HashSet<string>(),InitializedOffsetKeys=f.Source.Points.Select(point=>poi |
| 116 | assignment | 값을 대상에 대입합니다: AppliedPointKeys=new HashSet<string>() |
| 116 | assignment | 값을 대상에 대입합니다: InitializedOffsetKeys=f.Source.Points.Select(point=>point.OffsetKey).ToHashSet() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(point=>point.OffsetKey).ToHashSet() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(point=>point.OffsetKey) |
| 117 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.FinalOffsetFilePath==""&&c.Snapshot.FinalOffsetSavedAt is null &&c.Snapshot.FinalAppliedPointKeys.Count==0&&c.Snapshot.FinalInitializedPointKeys.Count==3&&c.Snapshot.Fin… |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.FinalOffsetStatusText.Contains("파일 없음") |
| 120 | await | 비동기 완료를 기다립니다: await Check("final_own_save_waits_for_old_inflight_read_then_reloads_committed_revision",async()=> { var(f,b,c)=await LoadedFinal();b.UseCurrent=true;b.CaptureBeforeRead=true;await Prepared(c); var entered=new TaskCompletionSource |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_own_save_waits_for_old_inflight_read_then_reloads_committed_revision",async()=> { var(f,b,c)=await LoadedFinal();b.UseCurrent=true;b.CaptureBeforeRead=true;await Prepared(c); var entered=new TaskCompletionSo… |
| 122 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 122 | assignment | 값을 대상에 대입합니다: b.UseCurrent=true |
| 122 | assignment | 값을 대상에 대입합니다: b.CaptureBeforeRead=true |
| 122 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 122 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 123 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 123 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 124 | assignment | 값을 대상에 대입합니다: b.ReadHook=async token=>{b.ReadHook=null;entered.TrySetResult();await release.Task.WaitAsync(token);} |
| 124 | assignment | 값을 대상에 대입합니다: b.ReadHook=null |
| 124 | await | 비동기 완료를 기다립니다: await release.Task.WaitAsync(token) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 125 | await | 비동기 완료를 기다립니다: await entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 125 | local-declaration | 지역 변수를 선언합니다: var notification=c.NotifyExternalReviewChangedAsync(); |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: notification=c.NotifyExternalReviewChangedAsync() |
| 126 | await | 비동기 완료를 기다립니다: await Until(()=>f.Saves==1) |
| 126 | await | 비동기 완료를 기다립니다: await Task.WhenAll(notification,apply) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(()=>f.Saves==1) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(notification,apply) |
| 126 | local-declaration | 지역 변수를 선언합니다: var apply=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply); |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: apply=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.FinalOffsetRevisionId=="REV-1"&&c.Snapshot.ActiveRevisionId=="REV-1"&&f.Saves==1) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,3) |
| 129 | await | 비동기 완료를 기다립니다: await Check("final_delayed_old_frame_read_cannot_replace_new_model_frame_preview",async()=> { var(f,b,c)=await LoadedFinal();b.UseCurrent=true;b.CaptureBeforeRead=true;await Prepared(c); var entered=new TaskCompletionSource(TaskCr |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_delayed_old_frame_read_cannot_replace_new_model_frame_preview",async()=> { var(f,b,c)=await LoadedFinal();b.UseCurrent=true;b.CaptureBeforeRead=true;await Prepared(c); var entered=new TaskCompletionSource(Ta… |
| 131 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 131 | assignment | 값을 대상에 대입합니다: b.UseCurrent=true |
| 131 | assignment | 값을 대상에 대입합니다: b.CaptureBeforeRead=true |
| 131 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 131 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 132 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 132 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 133 | assignment | 값을 대상에 대입합니다: b.ReadHook=async token=>{b.ReadHook=null;entered.TrySetResult();await release.Task.WaitAsync(token);} |
| 133 | assignment | 값을 대상에 대입합니다: b.ReadHook=null |
| 133 | await | 비동기 완료를 기다립니다: await release.Task.WaitAsync(token) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 134 | await | 비동기 완료를 기다립니다: await entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 134 | local-declaration | 지역 변수를 선언합니다: var notification=c.NotifyExternalReviewChangedAsync(); |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: notification=c.NotifyExternalReviewChangedAsync() |
| 135 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 136 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Context=f.Source.Context with { RunId="NEXT-RUN" },Values=f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(17,0)) } |
| 136 | assignment | 값을 대상에 대입합니다: Context=f.Source.Context with { RunId="NEXT-RUN" } |
| 136 | assignment | 값을 대상에 대입합니다: RunId="NEXT-RUN" |
| 136 | assignment | 값을 대상에 대입합니다: Values=f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(17,0)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(17,0)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(17,0) |
| 137 | await | 비동기 완료를 기다립니다: await Task.WhenAll(notification,load) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(notification,load) |
| 137 | local-declaration | 지역 변수를 선언합니다: var load=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: load=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.RunId=="NEXT-RUN"&&c.Snapshot.HasFinalOffsetSnapshot&&f.Saves==0) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,17) |
| 140 | await | 비동기 완료를 기다립니다: await Check("final_saved_snapshot_copies_read_values_before_publishing",async()=> { var(f,b,c)=await LoadedFinal();var values=f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(4,0)); b.Saved=Saved(f.Source,"IMM |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_saved_snapshot_copies_read_values_before_publishing",async()=> { var(f,b,c)=await LoadedFinal();var values=f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(4,0)); b.Saved=Saved(f.Source,… |
| 142 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 142 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(4,0)) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(4,0) |
| 142 | local-declaration | 지역 변수를 선언합니다: var values=f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(4,0)); |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: values=f.Source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(4,0)) |
| 143 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"IMMUTABLE",4) with { ValuesByPointKey=values } |
| 143 | assignment | 값을 대상에 대입합니다: ValuesByPointKey=values |
| 143 | assignment | 값을 대상에 대입합니다: values["P1"]=new(999,999) |
| 143 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"IMMUTABLE",4) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(999,999) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm,4) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 146 | await | 비동기 완료를 기다립니다: await Check("final_coalesced_notification_retries_failed_old_read_in_explicit_file_workspace",async()=> { var(f,b,c)=await LoadedFinal();f.FileSources["archive.csv"]=f.Source with { SourcePath="archive.csv" }; await Do(c,EN_MANUAL |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_coalesced_notification_retries_failed_old_read_in_explicit_file_workspace",async()=> { var(f,b,c)=await LoadedFinal();f.FileSources["archive.csv"]=f.Source with { SourcePath="archive.csv" }; await Do(c,EN_MA… |
| 148 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 148 | assignment | 값을 대상에 대입합니다: f.FileSources["archive.csv"]=f.Source with { SourcePath="archive.csv" } |
| 148 | assignment | 값을 대상에 대입합니다: SourcePath="archive.csv" |
| 148 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 149 | assignment | 값을 대상에 대입합니다: ResultPath="archive.csv" |
| 149 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="archive.csv" }) |
| 149 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="archive.csv" }) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.ToArray() |
| 150 | local-declaration | 지역 변수를 선언합니다: var candidate=c.Snapshot.CandidateRows.ToArray(); |
| 150 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 150 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: candidate=c.Snapshot.CandidateRows.ToArray() |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 151 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 151 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 152 | assignment | 값을 대상에 대입합니다: b.ReadHook=async token=>{b.ReadHook=null;entered.TrySetResult();await release.Task.WaitAsync(token);throw new IOException("old revision changed before read completed");} |
| 152 | assignment | 값을 대상에 대입합니다: b.ReadHook=null |
| 152 | await | 비동기 완료를 기다립니다: await release.Task.WaitAsync(token) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("old revision changed before read completed") |
| 152 | throw | 예외를 발생/전달합니다: throw new IOException("old revision changed before read completed"); |
| 153 | await | 비동기 완료를 기다립니다: await entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 153 | local-declaration | 지역 변수를 선언합니다: var first=c.NotifyExternalReviewChangedAsync(); |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: first=c.NotifyExternalReviewChangedAsync() |
| 154 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"COALESCED-NEWEST",24) |
| 154 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 154 | await | 비동기 완료를 기다립니다: await first |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"COALESCED-NEWEST",24) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.Reads==reads+2&&c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.FinalOffsetRevisionId=="COALESCED-NEWEST" &&c.Snapshot.SourcePath=="archive.csv"&&c.Snapshot.CandidateRows.SequenceEqual(candidate)&&f.Loads==loads&&f.… |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(candidate) |
| 158 | await | 비동기 완료를 기다립니다: await Check("final_continuous_notifications_yield_after_one_coalesced_read",async()=> { var(f,b,c)=await LoadedFinal();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="archive.csv" }); var roun |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_continuous_notifications_yield_after_one_coalesced_read",async()=> { var(f,b,c)=await LoadedFinal();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="archive.csv" }); var … |
| 160 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 160 | assignment | 값을 대상에 대입합니다: ResultPath="archive.csv" |
| 160 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 160 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="archive.csv" }) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="archive.csv" }) |
| 161 | assignment | 값을 대상에 대입합니다: b.ReadHook=async _=>{rounds++;if(rounds==3)b.ReadHook=null;await c.NotifyExternalReviewChangedAsync();} |
| 161 | assignment | 값을 대상에 대입합니다: b.ReadHook=null |
| 161 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 161 | if | 조건에 따라 분기합니다: if (rounds==3) |
| 161 | local-declaration | 지역 변수를 선언합니다: var rounds=0; |
| 161 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: rounds=0 |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 162 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rounds==2&&b.Reads==reads+2) |
| 163 | await | 비동기 완료를 기다립니다: await Until(()=>b.Reads>=reads+4) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Until(()=>b.Reads>=reads+4) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.Reads==reads+4&&c.Snapshot.HasFinalOffsetSnapshot&&f.Saves==0&&f.Executed.Count==0) |
| 165 | await | 비동기 완료를 기다립니다: await Check("final_cancelled_read_clears_coalesced_pending_without_unrequested_retry",async()=> { var(f,b,c)=await LoadedFinal();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="archive.csv" }) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_cancelled_read_clears_coalesced_pending_without_unrequested_retry",async()=> { var(f,b,c)=await LoadedFinal();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="archive.csv… |
| 167 | assignment | 값을 대상에 대입합니다: var(f,b,c)=await LoadedFinal() |
| 167 | assignment | 값을 대상에 대입합니다: ResultPath="archive.csv" |
| 167 | await | 비동기 완료를 기다립니다: await LoadedFinal() |
| 167 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="archive.csv" }) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedFinal() |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with { ResultPath="archive.csv" }) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 168 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 168 | using-declaration | 정리할 자원을 선언합니다: using var cancel=new CancellationTokenSource(); |
| 168 | variable-initializer | 변수의 초기값을 지정합니다: cancel=new CancellationTokenSource() |
| 168 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 169 | assignment | 값을 대상에 대입합니다: b.ReadHook=async token=>{entered.TrySetResult();await Task.Delay(Timeout.Infinite,token);} |
| 169 | await | 비동기 완료를 기다립니다: await Task.Delay(Timeout.Infinite,token) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(Timeout.Infinite,token) |
| 169 | local-declaration | 지역 변수를 선언합니다: var reads=b.Reads; |
| 169 | variable-initializer | 변수의 초기값을 지정합니다: reads=b.Reads |
| 170 | await | 비동기 완료를 기다립니다: await entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 170 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync(cancel.Token) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 170 | local-declaration | 지역 변수를 선언합니다: var first=c.NotifyExternalReviewChangedAsync(cancel.Token); |
| 170 | variable-initializer | 변수의 초기값을 지정합니다: first=c.NotifyExternalReviewChangedAsync(cancel.Token) |
| 171 | await | 비동기 완료를 기다립니다: await Throws(()=>first) |
| 171 | await | 비동기 완료를 기다립니다: await Task.Delay(30) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancel.Cancel() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>first) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(30) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.Reads==reads+1&&!c.Snapshot.HasFinalOffsetSnapshot&&f.Saves==0) |
| 172 | assignment | 값을 대상에 대입합니다: b.ReadHook=null |
| 172 | await | 비동기 완료를 기다립니다: await c.NotifyExternalReviewChangedAsync() |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyExternalReviewChangedAsync() |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasFinalOffsetSnapshot&&b.Reads==reads+2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunFinalOffsetSyncChecks"]
 N0["L161 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Saved` · L176–179

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:176–179](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L176-L179)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot Program.Saved(Drilling.UI.Menu.Menus.CManualInspectionSource, string, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| revision | string | None | False /  |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 177 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 179 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 179 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 179 | source.Points.Select(point=>point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 179 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature,revision, revision+".csv",revision+".csv",DateTimeOffset.UtcNow,"SHA-"+revision,source.Points.Count,0, source.Points.ToDictionary(point=… |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.ToDictionary(point=>point.Key,_=>new ST_MANUAL_OFFSET(value,-value)) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(value,-value) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.Key).ToHashSet(StringComparer.Ordinal) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.Key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadedFinal` · L181–185

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:181–185](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L181-L185)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<(Program.FakeBackend Fake, Program.FinalBackend Backend, Drilling.UI.Menu.Menus.CManualInspectionController Controller)> Program.LoadedFinal() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<(Program.FakeBackend Fake, Program.FinalBackend Backend, Drilling.UI.Menu.Menus.CManualInspectionController Controller)> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 183 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | new FinalBackend | candidate | OverloadResolutionFailure |
| 183 | Saved | candidate | OverloadResolutionFailure |
| 183 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 184 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 183 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 183 | assignment | 값을 대상에 대입합니다: Saved=Saved(f.Source,"INITIAL",0) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f){Saved=Saved(f.Source,"INITIAL",0)} |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"INITIAL",0) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 183 | local-declaration | 지역 변수를 선언합니다: var backend=new FinalBackend(f){Saved=Saved(f.Source,"INITIAL",0)}; |
| 183 | local-declaration | 지역 변수를 선언합니다: var controller=new CManualInspectionController(backend); |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: backend=new FinalBackend(f){Saved=Saved(f.Source,"INITIAL",0)} |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: controller=new CManualInspectionController(backend) |
| 184 | await | 비동기 완료를 기다립니다: await Do(controller,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(controller,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 184 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,backend,controller); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WatchRoots` · L189–189

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L189-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Program.FinalBackend.WatchRoots |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Saved` · L190–190

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L190-L190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Program.FinalBackend.Saved |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Exported` · L190–190

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L190-L190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Program.FinalBackend.Exported |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FailRead` · L191–191

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L191-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FinalBackend.FailRead |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `UseCurrent` · L191–191

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L191-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FinalBackend.UseCurrent |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CaptureBeforeRead` · L191–191

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L191-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FinalBackend.CaptureBeforeRead |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Reads` · L191–191

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L191-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.FinalBackend.Reads |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Exports` · L191–191

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L191-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.FinalBackend.Exports |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ExportedPath` · L191–191

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L191-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Program.FinalBackend.ExportedPath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ReadHook` · L192–192

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:192–192](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L192-L192)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FinalBackend.ReadHook |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L193–193

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L193-L193)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FinalBackend.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L193–193

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L193-L193)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.FinalBackend.StateDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ConsumedMeasurements` · L194–194

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L194-L194)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Program.FinalBackend.ConsumedMeasurements |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L195–195

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L195-L195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.FinalBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 195 | inner.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.LoadAsync(path,token,keys) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L196–196

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L196-L196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.FinalBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 196 | inner.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.EnsureCurrentAsync(source,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L197–197

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L197-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.FinalBackend.GuardOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 197 | inner.GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.GuardOperation() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L198–199

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:198–199](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L198-L199)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.FinalBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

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
| 199 | inner.ExecutePointAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.ExecutePointAsync(source,key,kind,progress,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L200–201

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:200–201](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L200-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.FinalBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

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
| 201 | inner.ExecuteFlyingAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.ExecuteFlyingAsync(source,keys,measured,progress,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L202–203

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:202–203](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L202-L203)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Program.FinalBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| identity | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumed | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 203 | inner.SaveAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.SaveAsync(source,values,identity,rows,token,consumed) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveCumulativeAsync` · L204–205

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:204–205](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L204-L205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Program.FinalBackend.SaveCumulativeAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| identity | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| initialize | bool | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumed | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 205 | inner.SaveCumulativeAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.SaveCumulativeAsync(source,values,identity,rows,initialize,token,consumed) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedOffsetSnapshotAsync` · L206–213

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:206–213](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L206-L213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.FinalBackend.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 210 | Current | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | ReadHook | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |
| 211 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 211 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 212 | Current | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current() |
| 210 | conditional-expression | 조건에 따라 결과식을 선택합니다: CaptureBeforeRead?Current():null |
| 210 | local-declaration | 지역 변수를 선언합니다: var captured=CaptureBeforeRead?Current():null; |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: captured=CaptureBeforeRead?Current():null |
| 211 | await | 비동기 완료를 기다립니다: await ReadHook(token) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHook(token) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("saved read failed") |
| 211 | if | 조건에 따라 분기합니다: if (ReadHook is not null) |
| 211 | if | 조건에 따라 분기합니다: if (FailRead) |
| 211 | throw | 예외를 발생/전달합니다: throw new IOException("saved read failed"); |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Current() |
| 212 | conditional-expression | 조건에 따라 결과식을 선택합니다: CaptureBeforeRead?captured:Current() |
| 212 | return | 호출자에게 값 또는 제어를 반환합니다: return CaptureBeforeRead?captured:Current(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadSavedOffsetSnapshotAsync"]
 N0["L211 if"]
 M -->|포함| N0
 N1["L211 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Current` · L208–209

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:208–209](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L208-L209)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? Current() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 208 | Program.Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 209 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Program.Saved(inner.Source,inner.Source.Context.RevisionId,0) |
| 208 | conditional-expression | 조건에 따라 결과식을 선택합니다: UseCurrent?Program.Saved(inner.Source,inner.Source.Context.RevisionId,0) with { ValuesByPointKey=inner.Source.Values,InitializedOffsetKeys=inner.Source.StoredInitializedOffsetKeys??new HashSet<string>() }:Saved |
| 209 | assignment | 값을 대상에 대입합니다: ValuesByPointKey=inner.Source.Values |
| 209 | assignment | 값을 대상에 대입합니다: InitializedOffsetKeys=inner.Source.StoredInitializedOffsetKeys??new HashSet<string>() |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportFinalOffsetBundleAsync` · L214–215

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:214–215](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L214-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.FinalBackend.ExportFinalOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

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
| 215 | ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 215 | assignment | 값을 대상에 대입합니다: ExportedPath=path |
| 215 | assignment | 값을 대상에 대입합니다: Exported=snapshot |
| 215 | await | 비동기 완료를 기다립니다: await ReadSavedOffsetSnapshotAsync(source,token) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSavedOffsetSnapshotAsync(source,token) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("wrong model") |
| 215 | if | 조건에 따라 분기합니다: if (snapshot?.RecipeId!=source.Context.RecipeId) |
| 215 | local-declaration | 지역 변수를 선언합니다: var snapshot=await ReadSavedOffsetSnapshotAsync(source,token); |
| 215 | return | 호출자에게 값 또는 제어를 반환합니다: return Exported=snapshot; |
| 215 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("wrong model"); |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=await ReadSavedOffsetSnapshotAsync(source,token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportFinalOffsetBundleAsync"]
 N0["L215 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L216–216

[tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs#L216-L216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.FinalBackend.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs:17126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 216 | inner.Stop | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.Stop() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/FinalOffsetSyncCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
