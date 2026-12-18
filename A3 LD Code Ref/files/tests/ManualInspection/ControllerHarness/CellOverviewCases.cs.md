# tests/ManualInspection/ControllerHarness/CellOverviewCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 6da296b355cb2620ed7f6805a7955141d19336c261f9989fcefb4a8f4a1d5764 |
| 파일 분류 | code |
| 원본 크기/행 | 13,314 bytes / 150 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/846be6a848523595b127.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–150 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunCellOverviewChecks | MethodDeclaration | L8–137 | System.Threading.Tasks.Task Program.RunCellOverviewChecks() |
| OpenFile | MethodDeclaration | L138–138 | System.Threading.Tasks.Task Program.OpenFile(Drilling.UI.Menu.Menus.CManualInspectionController, string) |
| Archive | MethodDeclaration | L139–149 | Drilling.UI.Menu.Menus.CManualInspectionSource Program.Archive(Program.FakeBackend, string, double) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunCellOverviewChecks` · L8–137

[tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:8–137](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs#L8-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunCellOverviewChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Check | candidate | OverloadResolutionFailure |
| 12 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | True | candidate | OverloadResolutionFailure |
| 13 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | True | candidate | OverloadResolutionFailure |
| 16 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | True | candidate | OverloadResolutionFailure |
| 19 | Check | candidate | OverloadResolutionFailure |
| 21 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | True | candidate | OverloadResolutionFailure |
| 25 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 27 | Check | candidate | OverloadResolutionFailure |
| 29 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | True | candidate | OverloadResolutionFailure |
| 33 | Check | candidate | OverloadResolutionFailure |
| 35 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | c.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | c.Snapshot.Points.Select(p=>p.MeasurementToken).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 43 | c.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 43 | before.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | c.Snapshot.LevelBoundsUm.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<double>.SequenceEqual<double>(System.Collections.Generic.IEnumerable<double>) |
| 44 | c.Snapshot.LevelNames.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 45 | True | candidate | OverloadResolutionFailure |
| 47 | Check | candidate | OverloadResolutionFailure |
| 49 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 50 | True | candidate | OverloadResolutionFailure |
| 51 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 53 | True | candidate | OverloadResolutionFailure |
| 54 | True | candidate | OverloadResolutionFailure |
| 56 | Check | candidate | OverloadResolutionFailure |
| 58 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | True | candidate | OverloadResolutionFailure |
| 61 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | f.Executed.Last | resolved | string System.Collections.Generic.IEnumerable<string>.Last<string>() |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | True | candidate | OverloadResolutionFailure |
| 71 | Check | candidate | OverloadResolutionFailure |
| 73 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | True | candidate | OverloadResolutionFailure |
| 77 | Check | candidate | OverloadResolutionFailure |
| 79 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 81 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | c.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:426 |
| 82 | True | candidate | OverloadResolutionFailure |
| 84 | Check | candidate | OverloadResolutionFailure |
| 86 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | WithRun | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | True | candidate | OverloadResolutionFailure |
| 88 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 88 | p.MeasurementToken.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 89 | True | candidate | OverloadResolutionFailure |
| 91 | Check | candidate | OverloadResolutionFailure |
| 93 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | True | candidate | OverloadResolutionFailure |
| 98 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | True | candidate | OverloadResolutionFailure |
| 100 | Check | candidate | OverloadResolutionFailure |
| 102 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | True | candidate | OverloadResolutionFailure |
| 105 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | True | candidate | OverloadResolutionFailure |
| 107 | Check | candidate | OverloadResolutionFailure |
| 109 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").ToDictionary | candidate | OverloadResolutionFailure |
| 109 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 109 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 109 | File.ReadAllText | unresolved | None |
| 110 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | True | candidate | OverloadResolutionFailure |
| 112 | nativeSession.All | unresolved | None |
| 112 | File.ReadAllText | unresolved | None |
| 113 | new FakeBackend | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 113 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | True | candidate | OverloadResolutionFailure |
| 115 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | True | candidate | OverloadResolutionFailure |
| 117 | Check | candidate | OverloadResolutionFailure |
| 121 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | True | candidate | OverloadResolutionFailure |
| 126 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | Check | candidate | OverloadResolutionFailure |
| 131 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 133 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | True | candidate | OverloadResolutionFailure |
| 134 | c.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 135 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | await | 비동기 완료를 기다립니다: await Check("file_workspace_has_explicit_return_without_implicit_device_work", async () => { var (f,c)=await Loaded(); True(!c.Snapshot.CanReturnToPreviousWorkspace); var file=Archive(f,"one",7); f.FileSources[file.SourcePath]=fil |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_workspace_has_explicit_return_without_implicit_device_work", async () => { var (f,c)=await Loaded(); True(!c.Snapshot.CanReturnToPreviousWorkspace); var file=Archive(f,"one",7); f.FileSources[file.SourcePath]… |
| 12 | assignment | 값을 대상에 대입합니다: var (f,c)=await Loaded() |
| 12 | await | 비동기 완료를 기다립니다: await Loaded() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanReturnToPreviousWorkspace) |
| 13 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"one",7) |
| 13 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"one",7); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"one",7) |
| 14 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CanReturnToPreviousWorkspace && !c.Snapshot.IsReadOnly && c.Snapshot.SourcePath==file.SourcePath) |
| 16 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanReturnToPreviousWorkspace && c.Snapshot.SourcePath.Length==0 && f.Executed.Count==0 && f.Saves==0) |
| 19 | await | 비동기 완료를 기다립니다: await Check("file_workspace_executes_move_measure_and_correction_with_native_interlocks", async () => { var(f,c)=await Loaded(); var file=Archive(f,"executable",7); f.FileSources[file.SourcePath]=file; await OpenFile(c,file.Source |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_workspace_executes_move_measure_and_correction_with_native_interlocks", async () => { var(f,c)=await Loaded(); var file=Archive(f,"executable",7); f.FileSources[file.SourcePath]=file; await OpenFile(c,file.So… |
| 21 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 21 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 21 | await | 비동기 완료를 기다립니다: await Loaded() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"executable",7) |
| 21 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"executable",7); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"executable",7) |
| 22 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 22 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 23 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"]) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"]) |
| 24 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P2"]) |
| 24 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 24 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P2"]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1","P2"]) && f.Saves==1 && !c.Snapshot.IsReadOnly) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P2"]) |
| 27 | await | 비동기 완료를 기다립니다: await Check("file_workspace_reconnects_legacy_source_and_requires_fresh_measurement_before_correction", async () => { var(f,c)=await Loaded(); var file=Archive(f,"unsafe",7) with {ReadOnly=true};file=file with{Context=file.Context |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_workspace_reconnects_legacy_source_and_requires_fresh_measurement_before_correction", async () => { var(f,c)=await Loaded(); var file=Archive(f,"unsafe",7) with {ReadOnly=true};file=file with{Context=file.Con… |
| 29 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 29 | assignment | 값을 대상에 대입합니다: ReadOnly=true |
| 29 | assignment | 값을 대상에 대입합니다: file=file with{Context=file.Context with{LineageValid=false}} |
| 29 | assignment | 값을 대상에 대입합니다: Context=file.Context with{LineageValid=false} |
| 29 | assignment | 값을 대상에 대입합니다: LineageValid=false |
| 29 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 29 | await | 비동기 완료를 기다립니다: await Loaded() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"unsafe",7) |
| 29 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"unsafe",7) with {ReadOnly=true}; |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"unsafe",7) with {ReadOnly=true} |
| 30 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 30 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 31 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"])) |
| 31 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 31 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"])) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==2&&f.Saves==0&&c.Snapshot.CanApply) |
| 33 | await | 비동기 완료를 기다립니다: await Check("return_restores_native_candidate_raw_limits_and_level_options", async () => { var(f,c)=await Loaded(); await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r with{DeltaLimitUm=40,TotalLimitUm=250,ScannerFiel |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("return_restores_native_candidate_raw_limits_and_level_options", async () => { var(f,c)=await Loaded(); await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r with{DeltaLimitUm=40,TotalLimitUm=250,Scanner… |
| 35 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 35 | await | 비동기 완료를 기다립니다: await Loaded() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 36 | assignment | 값을 대상에 대입합니다: DeltaLimitUm=40 |
| 36 | assignment | 값을 대상에 대입합니다: TotalLimitUm=250 |
| 36 | assignment | 값을 대상에 대입합니다: ScannerFieldMm=6 |
| 36 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r with{DeltaLimitUm=40,TotalLimitUm=250,ScannerFieldMm=6}) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r with{DeltaLimitUm=40,TotalLimitUm=250,ScannerFieldMm=6}) |
| 37 | assignment | 값을 대상에 대입합니다: LevelMetric="RADIAL" |
| 37 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=[2,4,8] |
| 37 | assignment | 값을 대상에 대입합니다: LevelNames=["A","B","C","D"] |
| 37 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="RADIAL",LevelBoundsUm=[2,4,8],LevelNames=["A","B","C","D"]}) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="RADIAL",LevelBoundsUm=[2,4,8],LevelNames=["A","B","C","D"]}) |
| 38 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 38 | local-declaration | 지역 변수를 선언합니다: var before=c.Snapshot; |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: before=c.Snapshot |
| 39 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 39 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"different",9) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 39 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"different",9); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"different",9) |
| 40 | assignment | 값을 대상에 대입합니다: LevelMetric="MAX_AXIS" |
| 40 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=[5,10,20] |
| 40 | assignment | 값을 대상에 대입합니다: LevelNames=["N","O","W","E"] |
| 40 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=[5,10,20],LevelNames=["N","O","W","E"]}) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=[5,10,20],LevelNames=["N","O","W","E"]}) |
| 41 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CanApply && c.Snapshot.CandidateRows.SequenceEqual(before.CandidateRows)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(before.CandidateRows) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Select(p=>p.MeasurementToken).SequenceEqual(before.Points.Select(p=>p.MeasurementToken))) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>p.MeasurementToken).SequenceEqual(before.Points.Select(p=>p.MeasurementToken)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>p.MeasurementToken) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Points.Select(p=>p.MeasurementToken) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LevelMetric=="RADIAL" && c.Snapshot.LevelBoundsUm.SequenceEqual([2d,4,8]) && c.Snapshot.LevelNames.SequenceEqual(["A","B","C","D"])) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.LevelBoundsUm.SequenceEqual([2d,4,8]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.LevelNames.SequenceEqual(["A","B","C","D"]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.DeltaLimitUm==40 && c.Snapshot.TotalLimitUm==250 && c.Snapshot.ScannerFieldMm==6 && f.Saves==0) |
| 47 | await | 비동기 완료를 기다립니다: await Check("return_keeps_copied_native_working_values_and_original_provenance", async () => { var(f,c)=await Loaded(); await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="native copy |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("return_keeps_copied_native_working_values_and_original_provenance", async () => { var(f,c)=await Loaded(); await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="native … |
| 49 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 49 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 49 | assignment | 값을 대상에 대입합니다: Reason="native copy before file" |
| 49 | await | 비동기 완료를 기다립니다: await Loaded() |
| 49 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="native copy before file"}) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="native copy before file"}) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 50 | local-declaration | 지역 변수를 선언합니다: var old=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: old=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 51 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 51 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"copied-native",8) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 51 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"copied-native",8); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"copied-native",8) |
| 52 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 52 | local-declaration | 지역 변수를 선언합니다: var actual=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: actual=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(actual.IsProxy && actual.WorkingXUm==old.WorkingXUm && actual.OriginalXUm==old.OriginalXUm && actual.ReferenceKey==old.ReferenceKey) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.AllowManual && !c.Snapshot.CanApply && f.Executed.Count==0 && f.Saves==0) |
| 56 | await | 비동기 완료를 기다립니다: await Check("file_open_cannot_replace_interrupted_native_measurement_without_cleanup", async () => { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])); var count= |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_open_cannot_replace_interrupted_native_measurement_without_cleanup", async () => { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])); var co… |
| 58 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 58 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 58 | await | 비동기 완료를 기다립니다: await Loaded() |
| 58 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 59 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 59 | await | 비동기 완료를 기다립니다: await Throws(()=>OpenFile(c,file.SourcePath)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"while-paused",6) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>OpenFile(c,file.SourcePath)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 59 | local-declaration | 지역 변수를 선언합니다: var count=f.Executed.Count; |
| 59 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"while-paused",6); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: count=f.Executed.Count |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"while-paused",6) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete && c.Snapshot.CompletedCount==1 && c.Snapshot.RemainingCount==1 && !c.Snapshot.CanReturnToPreviousWorkspace && !c.Snapshot.IsReadOnly && f.Executed.Count==count && f.Saves==0) |
| 61 | assignment | 값을 대상에 대입합니다: f.FailKey=null |
| 61 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete && f.Executed.Last()=="P2") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.Last() |
| 63 | await | 비동기 완료를 기다립니다: await Check("multiple_file_loads_return_to_first_native_workspace", async () => { var(f,c)=await Loaded(); var original=c.Snapshot.Points[0].WorkingXUm; var first=Archive(f,"first",7);var second=Archive(f,"second",13);f.FileSource |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("multiple_file_loads_return_to_first_native_workspace", async () => { var(f,c)=await Loaded(); var original=c.Snapshot.Points[0].WorkingXUm; var first=Archive(f,"first",7);var second=Archive(f,"second",13);f.FileSo… |
| 65 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 65 | await | 비동기 완료를 기다립니다: await Loaded() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 65 | local-declaration | 지역 변수를 선언합니다: var original=c.Snapshot.Points[0].WorkingXUm; |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: original=c.Snapshot.Points[0].WorkingXUm |
| 66 | assignment | 값을 대상에 대입합니다: f.FileSources[first.SourcePath]=first |
| 66 | assignment | 값을 대상에 대입합니다: f.FileSources[second.SourcePath]=second |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"first",7) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"second",13) |
| 66 | local-declaration | 지역 변수를 선언합니다: var first=Archive(f,"first",7); |
| 66 | local-declaration | 지역 변수를 선언합니다: var second=Archive(f,"second",13); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: first=Archive(f,"first",7) |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: second=Archive(f,"second",13) |
| 67 | await | 비동기 완료를 기다립니다: await OpenFile(c,first.SourcePath) |
| 67 | await | 비동기 완료를 기다립니다: await OpenFile(c,second.SourcePath) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,first.SourcePath) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,second.SourcePath) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].WorkingXUm!.Value,13) |
| 68 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.SourcePath.Length==0 && c.Snapshot.Points[0].WorkingXUm==original && !c.Snapshot.CanReturnToPreviousWorkspace) |
| 71 | await | 비동기 완료를 기다립니다: await Check("cancelled_file_picker_does_not_create_return_bookmark", async () => { var(f,c)=await Loaded();c.ChooseFile=(_,_)=>null;var token=c.Snapshot.Points[0].MeasurementToken; await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadRes |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("cancelled_file_picker_does_not_create_return_bookmark", async () => { var(f,c)=await Loaded();c.ChooseFile=(_,_)=>null;var token=c.Snapshot.Points[0].MeasurementToken; await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Loa… |
| 73 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 73 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>null |
| 73 | await | 비동기 완료를 기다립니다: await Loaded() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 73 | local-declaration | 지역 변수를 선언합니다: var token=c.Snapshot.Points[0].MeasurementToken; |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: token=c.Snapshot.Points[0].MeasurementToken |
| 74 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanReturnToPreviousWorkspace && c.Snapshot.Points[0].MeasurementToken==token && f.Loads==1 && f.Saves==0) |
| 77 | await | 비동기 완료를 기다립니다: await Check("returned_workspace_invalidates_old_file_confirmation_before_movement", async () => { var(f,c)=await Loaded();var file=Archive(f,"stale-confirmation",7);f.FileSources[file.SourcePath]=file;await OpenFile(c,file.SourceP |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("returned_workspace_invalidates_old_file_confirmation_before_movement", async () => { var(f,c)=await Loaded();var file=Archive(f,"stale-confirmation",7);f.FileSources[file.SourcePath]=file;await OpenFile(c,file.Sou… |
| 79 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 79 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 79 | await | 비동기 완료를 기다립니다: await Loaded() |
| 79 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"stale-confirmation",7) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 79 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"stale-confirmation",7); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"stale-confirmation",7) |
| 80 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version |
| 80 | assignment | 값을 대상에 대입합니다: Keys=["P1"] |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=["P1"]} |
| 80 | local-declaration | 지역 변수를 선언합니다: var stale=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=["P1"]}; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: stale=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=["P1"]} |
| 81 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 82 | await | 비동기 완료를 기다립니다: await Throws(()=>c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,stale)) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,stale)) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,stale) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==0&&f.Saves==0) |
| 84 | await | 비동기 완료를 기다립니다: await Check("new_product_during_file_view_returns_without_promoting_old_raw", async () => { var(f,c)=await Loaded();var file=Archive(f,"old-product",7);f.FileSources[file.SourcePath]=file;await OpenFile(c,file.SourcePath); f.Sourc |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("new_product_during_file_view_returns_without_promoting_old_raw", async () => { var(f,c)=await Loaded();var file=Archive(f,"old-product",7);f.FileSources[file.SourcePath]=file;await OpenFile(c,file.SourcePath); f.S… |
| 86 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 86 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 86 | await | 비동기 완료를 기다립니다: await Loaded() |
| 86 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"old-product",7) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 86 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"old-product",7); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"old-product",7) |
| 87 | assignment | 값을 대상에 대입합니다: f.Source=WithRun(f.Source,"RUN-NEW") |
| 87 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithRun(f.Source,"RUN-NEW") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.RunId=="RUN-NEW" && c.Snapshot.Points.All(p=>p.MeasurementToken.StartsWith("RUN-NEW:",StringComparison.Ordinal))) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.MeasurementToken.StartsWith("RUN-NEW:",StringComparison.Ordinal)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.MeasurementToken.StartsWith("RUN-NEW:",StringComparison.Ordinal) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CandidateRows.Count==0 && f.Executed.Count==0 && f.Saves==0) |
| 91 | await | 비동기 완료를 기다립니다: await Check("file_apply_rebases_returned_base_and_invalidates_pre_file_candidate", async () => { var(f,c)=await Loaded();await Prepared(c);var nativeRaw=c.Snapshot.Points[0].OriginalXUm; var file=Archive(f,"applied",2);f.FileSourc |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_apply_rebases_returned_base_and_invalidates_pre_file_candidate", async () => { var(f,c)=await Loaded();await Prepared(c);var nativeRaw=c.Snapshot.Points[0].OriginalXUm; var file=Archive(f,"applied",2);f.FileS… |
| 93 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 93 | await | 비동기 완료를 기다립니다: await Loaded() |
| 93 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 93 | local-declaration | 지역 변수를 선언합니다: var nativeRaw=c.Snapshot.Points[0].OriginalXUm; |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: nativeRaw=c.Snapshot.Points[0].OriginalXUm |
| 94 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 94 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"applied",2) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 94 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"applied",2); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"applied",2) |
| 95 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 95 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 96 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.ActiveRevisionId=="REV-1" && !c.Snapshot.CanApply && c.Snapshot.CandidateRows.Count==0 && !c.Snapshot.IsReadOnly) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,2) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[0].OriginalXUm==nativeRaw && f.Saves==1) |
| 100 | await | 비동기 완료를 기다립니다: await Check("file_apply_does_not_make_old_native_hole_measurement_fresh_again", async () => { var(f,c)=await Loaded();var file=Archive(f,"same-hole-other-token",2);f.FileSources[file.SourcePath]=file;await OpenFile(c,file.SourcePa |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_apply_does_not_make_old_native_hole_measurement_fresh_again", async () => { var(f,c)=await Loaded();var file=Archive(f,"same-hole-other-token",2);f.FileSources[file.SourcePath]=file;await OpenFile(c,file.Sour… |
| 102 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 102 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 102 | await | 비동기 완료를 기다립니다: await Loaded() |
| 102 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"same-hole-other-token",2) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 102 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"same-hole-other-token",2); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"same-hole-other-token",2) |
| 103 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 103 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 103 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 104 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"])) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"])) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 105 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanApply && f.Saves==1) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 107 | await | 비동기 완료를 기다립니다: await Check("file_checkpoints_cannot_replace_native_saved_session", async () => { var(f,c)=await Loaded();await Prepared(c);var nativeSession=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").ToDictionary(p=>p |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_checkpoints_cannot_replace_native_saved_session", async () => { var(f,c)=await Loaded();await Prepared(c);var nativeSession=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").ToDictionary(… |
| 109 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 109 | await | 비동기 완료를 기다립니다: await Loaded() |
| 109 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").ToDictionary(p=>p,p=>File.ReadAllText(p)) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(p) |
| 109 | local-declaration | 지역 변수를 선언합니다: var nativeSession=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").ToDictionary(p=>p,p=>File.ReadAllText(p)); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: nativeSession=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").ToDictionary(p=>p,p=>File.ReadAllText(p)) |
| 110 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 110 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"checkpoint",9) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 110 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"checkpoint",9); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"checkpoint",9) |
| 111 | assignment | 값을 대상에 대입합니다: LevelMetric="RADIAL" |
| 111 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=[1,2,3] |
| 111 | assignment | 값을 대상에 대입합니다: LevelNames=["F1","F2","F3","F4"] |
| 111 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="RADIAL",LevelBoundsUm=[1,2,3],LevelNames=["F1","F2","F3","F4"]}) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="RADIAL",LevelBoundsUm=[1,2,3],LevelNames=["F1","F2","F3","F4"]}) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(nativeSession.Count>0 && nativeSession.All(p=>File.ReadAllText(p.Key)==p.Value)) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nativeSession.All(p=>File.ReadAllText(p.Key)==p.Value) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(p.Key) |
| 113 | await | 비동기 완료를 기다립니다: await Do(fresh,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeBackend(f.StateDirectory,false,false) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(other) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(fresh,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 113 | local-declaration | 지역 변수를 선언합니다: var other=new FakeBackend(f.StateDirectory,false,false); |
| 113 | local-declaration | 지역 변수를 선언합니다: var fresh=new CManualInspectionController(other); |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: other=new FakeBackend(f.StateDirectory,false,false) |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new CManualInspectionController(other) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Snapshot.SourcePath.Length==0 && !fresh.Snapshot.CanApply && fresh.Snapshot.CandidateRows.Count==1 && fresh.Snapshot.Points[0].WorkingXUm==3 && other.Saves==0) |
| 115 | await | 비동기 완료를 기다립니다: await Do(fresh,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(fresh,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Snapshot.CanApply) |
| 117 | await | 비동기 완료를 기다립니다: await Check("reopening_file_cannot_erase_incomplete_file_measurement_and_bypass_correction_guard", async () => { foreach(var sameFile in new[]{true,false}) { var(f,c)=await Loaded();var file=Archive(f,"interrupted",2);var second=A |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reopening_file_cannot_erase_incomplete_file_measurement_and_bypass_correction_guard", async () => { foreach(var sameFile in new[]{true,false}) { var(f,c)=await Loaded();var file=Archive(f,"interrupted",2);var seco… |
| 119 | foreach | 컬렉션 요소를 순회합니다: foreach (var sameFile in new[]{true,false}) |
| 121 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 121 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 121 | assignment | 값을 대상에 대입합니다: f.FileSources[second.SourcePath]=second |
| 121 | await | 비동기 완료를 기다립니다: await Loaded() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"interrupted",2) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"other-after-interruption",4) |
| 121 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"interrupted",2); |
| 121 | local-declaration | 지역 변수를 선언합니다: var second=Archive(f,"other-after-interruption",4); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"interrupted",2) |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: second=Archive(f,"other-after-interruption",4) |
| 122 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 122 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 122 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 123 | local-declaration | 지역 변수를 선언합니다: var prior=c.Snapshot.SourcePath; |
| 123 | local-declaration | 지역 변수를 선언합니다: var measured=c.Snapshot.Points[0].WorkingXUm; |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: prior=c.Snapshot.SourcePath |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: measured=c.Snapshot.Points[0].WorkingXUm |
| 124 | await | 비동기 완료를 기다립니다: await Throws(()=>OpenFile(c,sameFile?file.SourcePath:second.SourcePath)) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>OpenFile(c,sameFile?file.SourcePath:second.SourcePath)) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,sameFile?file.SourcePath:second.SourcePath) |
| 124 | conditional-expression | 조건에 따라 결과식을 선택합니다: sameFile?file.SourcePath:second.SourcePath |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&c.Snapshot.RemainingCount==1&&c.Snapshot.SourcePath==prior&&c.Snapshot.Points[0].WorkingXUm==measured&&f.Saves==0) |
| 126 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"])) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"])) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 129 | await | 비동기 완료를 기다립니다: await Check("failed_first_file_load_preserves_native_candidate_and_does_not_create_return_bookmark", async () => { var(f,c)=await Loaded();await Prepared(c);var native=c.Snapshot;var file=Archive(f,"broken",2);f.FileSources[file.S |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("failed_first_file_load_preserves_native_candidate_and_does_not_create_return_bookmark", async () => { var(f,c)=await Loaded();await Prepared(c);var native=c.Snapshot;var file=Archive(f,"broken",2);f.FileSources[fi… |
| 131 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 131 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 131 | await | 비동기 완료를 기다립니다: await Loaded() |
| 131 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"broken",2) |
| 131 | local-declaration | 지역 변수를 선언합니다: var native=c.Snapshot; |
| 131 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"broken",2); |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: native=c.Snapshot |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"broken",2) |
| 132 | assignment | 값을 대상에 대입합니다: f.LoadHook=(captured,_)=>captured.SourcePath==file.SourcePath?throw new IOException("Synthetic file read failure"):Task.CompletedTask |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Synthetic file read failure") |
| 132 | conditional-expression | 조건에 따라 결과식을 선택합니다: captured.SourcePath==file.SourcePath?throw new IOException("Synthetic file read failure"):Task.CompletedTask |
| 132 | throw | 예외를 발생/전달합니다: throw new IOException("Synthetic file read failure") |
| 133 | await | 비동기 완료를 기다립니다: await Throws(()=>OpenFile(c,file.SourcePath)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>OpenFile(c,file.SourcePath)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.SourcePath.Length==0&&!c.Snapshot.CanReturnToPreviousWorkspace&&!c.Snapshot.IsReadOnly&&c.Snapshot.CanApply&&c.Snapshot.CandidateRows.SequenceEqual(native.CandidateRows)) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(native.CandidateRows) |
| 135 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunCellOverviewChecks"]
 N0["L119 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenFile` · L138–138

[tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs#L138-L138)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.OpenFile(Drilling.UI.Menu.Menus.CManualInspectionController, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| path | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 138 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 138 | assignment | 값을 대상에 대입합니다: ResultPath=path |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,null,r=>r with{ResultPath=path}) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Archive` · L139–149

[tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:139–149](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs#L139-L149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource Program.Archive(Program.FakeBackend, string, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellOverviewCases.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.FakeBackend | None | False /  |
| name | string | None | False /  |
| dx | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 141 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 141 | DateTimeOffset.UtcNow.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 142 | source.Points.Select(p=> { var measurement=new ST_MANUAL_MEASUREMENT("OK",dx,-1,"FILE-"+name+"-"+p.Key,source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic explicit-file raw",MeasuredAt=at}; return p with{Source="IMPORTED",Judge="OK",ErrorXUm=dx,ErrorYUm=-1,MeasurementVersion=0,OriginalMeasurement=meas… | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 142 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 144 | new ST_MANUAL_MEASUREMENT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 148 | points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.UI.Menu.Menus.CManualInspectionImportedResult>) |
| 148 | new CManualInspectionImportedResult | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,name+".csv") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddMinutes(1) |
| 141 | local-declaration | 지역 변수를 선언합니다: var source=f.Source; |
| 141 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.StateDirectory,name+".csv"); |
| 141 | local-declaration | 지역 변수를 선언합니다: var at=DateTimeOffset.UtcNow.AddMinutes(1); |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: source=f.Source |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.StateDirectory,name+".csv") |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: at=DateTimeOffset.UtcNow.AddMinutes(1) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=> { var measurement=new ST_MANUAL_MEASUREMENT("OK",dx,-1,"FILE-"+name+"-"+p.Key,source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic explicit-file raw… |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=> { var measurement=new ST_MANUAL_MEASUREMENT("OK",dx,-1,"FILE-"+name+"-"+p.Key,source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic explicit-file raw… |
| 142 | local-declaration | 지역 변수를 선언합니다: var points=source.Points.Select(p=> { var measurement=new ST_MANUAL_MEASUREMENT("OK",dx,-1,"FILE-"+name+"-"+p.Key,source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic explicit-file ra |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: points=source.Points.Select(p=> { var measurement=new ST_MANUAL_MEASUREMENT("OK",dx,-1,"FILE-"+name+"-"+p.Key,source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic explicit-file raw",M |
| 144 | assignment | 값을 대상에 대입합니다: RawData="Synthetic explicit-file raw" |
| 144 | assignment | 값을 대상에 대입합니다: MeasuredAt=at |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MEASUREMENT("OK",dx,-1,"FILE-"+name+"-"+p.Key,source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic explicit-file raw",MeasuredAt=at} |
| 144 | local-declaration | 지역 변수를 선언합니다: var measurement=new ST_MANUAL_MEASUREMENT("OK",dx,-1,"FILE-"+name+"-"+p.Key,source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic explicit-file raw",MeasuredAt=at}; |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: measurement=new ST_MANUAL_MEASUREMENT("OK",dx,-1,"FILE-"+name+"-"+p.Key,source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic explicit-file raw",MeasuredAt=at} |
| 145 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 145 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 145 | assignment | 값을 대상에 대입합니다: ErrorXUm=dx |
| 145 | assignment | 값을 대상에 대입합니다: ErrorYUm=-1 |
| 145 | assignment | 값을 대상에 대입합니다: MeasurementVersion=0 |
| 145 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=measurement |
| 145 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=measurement |
| 145 | assignment | 값을 대상에 대입합니다: ExternalObservedAt=at |
| 145 | return | 호출자에게 값 또는 제어를 반환합니다: return p with{Source="IMPORTED",Judge="OK",ErrorXUm=dx,ErrorYUm=-1,MeasurementVersion=0,OriginalMeasurement=measurement,AdoptedFileMeasurement=measurement,ExternalObservedAt=at}; |
| 147 | assignment | 값을 대상에 대입합니다: SourcePath=path |
| 147 | assignment | 값을 대상에 대입합니다: Description="Synthetic selected file "+name |
| 147 | assignment | 값을 대상에 대입합니다: ReadOnly=false |
| 147 | assignment | 값을 대상에 대입합니다: Points=points |
| 147 | return | 호출자에게 값 또는 제어를 반환합니다: return source with{SourcePath=path,Description="Synthetic selected file "+name,ReadOnly=false,Points=points, Context=source.Context with{SourceResultPath=path},ImportedResults=points.ToDictionary(p=>p.Key,_=>new CManualInspectionI |
| 148 | assignment | 값을 대상에 대입합니다: Context=source.Context with{SourceResultPath=path} |
| 148 | assignment | 값을 대상에 대입합니다: SourceResultPath=path |
| 148 | assignment | 값을 대상에 대입합니다: ImportedResults=points.ToDictionary(p=>p.Key,_=>new CManualInspectionImportedResult(path,at,"MANUAL FILE")) |
| 148 | assignment | 값을 대상에 대입합니다: ObservationFingerprint="FILE-"+name |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToDictionary(p=>p.Key,_=>new CManualInspectionImportedResult(path,at,"MANUAL FILE")) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionImportedResult(path,at,"MANUAL FILE") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/CellOverviewCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
